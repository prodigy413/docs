```
data "aws_caller_identity" "current" {}

data "aws_ami" "windows" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["Windows_Server-2025-Japanese-Full-Base-*"]
  }
}





locals {
  windows_name_suffixes = {
    "1a-1" = "mg-1"
    "1a-2" = "sv-1"
    "1c-1" = "mg-2"
    "1c-2" = "sv-2"
  }
}

resource "tls_private_key" "rdp" {
  algorithm = "RSA"
}

resource "aws_key_pair" "rdp" {
  key_name   = "jobcenter-test-rdp"
  public_key = tls_private_key.rdp.public_key_openssh
}

resource "aws_instance" "windows" {
  for_each = aws_subnet.test

  ami                    = data.aws_ami.windows.id
  instance_type          = "t3.medium"
  subnet_id              = each.value.id
  private_ip             = cidrhost(each.value.cidr_block, 10)
  vpc_security_group_ids = [aws_security_group.test.id]
  key_name               = aws_key_pair.rdp.key_name
  iam_instance_profile   = aws_iam_instance_profile.windows.name

  root_block_device {
    volume_size           = 50
    delete_on_termination = true

    tags = {
      Name = "jobcenter-test-windows-${local.windows_name_suffixes[each.key]}-root"
    }
  }

  lifecycle {
    ignore_changes = [ami]
  }

  tags = {
    Name = "jobcenter-test-windows-${local.windows_name_suffixes[each.key]}"
  }

  depends_on = [
    aws_iam_role_policy_attachment.ssm,
    aws_iam_role_policy.download,
    aws_vpc_endpoint.services,
    aws_vpc_security_group_ingress_rule.self,
    aws_vpc_security_group_egress_rule.self,
  ]
}
/*
resource "aws_eip" "windows" {
  for_each = aws_instance.windows

  domain   = "vpc"
  instance = each.value.id

  tags = {
    Name = "jobcenter-test-windows-${each.key}-eip"
  }

  depends_on = [aws_route.internet]
}

output "windows_instances" {
  value = {
    for name, instance in aws_instance.windows : name => {
      instance_id = instance.id
      public_ip   = aws_eip.windows[name].public_ip
    }
  }
}
*/

output "windows_instances" {
  value = {
    for name, instance in aws_instance.windows : name => {
      instance_id = instance.id
    }
  }
}

output "rdp_private_key_pem" {
  description = "Fleet Managerで4台のWindows Serverに接続するためのRSA秘密鍵。"
  value       = tls_private_key.rdp.private_key_pem
  sensitive   = true
}





resource "aws_iam_role" "windows" {
  name = "jobcenter-test-windows-role"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.windows.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_role_policy" "download" {
  name = "download-test-files"
  role = aws_iam_role.windows.name
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "s3:GetObject"
      Resource = "${aws_s3_bucket.files.arn}/*"
    }]
  })
}

resource "aws_iam_instance_profile" "windows" {
  name = "jobcenter-test-windows-profile"
  role = aws_iam_role.windows.name
}





terraform {
  required_version = "~> 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    tls = {
      source  = "hashicorp/tls"
      version = "~> 4.0"
    }
  }
}

provider "aws" {
  region = "ap-northeast-1"
}





```
terraform output -raw rdp_private_key_pem > test.pem

aws ec2 get-password-data --region ap-northeast-1 --instance-id i-04fcffb2ff93b3e28 --priv-launch-key test.pem --query PasswordData --output text

Test-NetConnection -ComputerName s3.ap-northeast-1.amazonaws.com -Port 443

Read-S3Object -BucketName "jobcenter-test-files-844065555252" -Key "wallpaper01.jpeg" -File "C:\temp\wallpaper01.jpeg" -Region "ap-northeast-1"
```

```
Set-LocalUser -Name "Administrator" -Password (Read-Host "P@ssw0rd" -AsSecureString)
> P@ssw0rdをもう一度入力

Rename-Computer -NewName "JobCenter-mg-01" -Force
Rename-Computer -NewName "JobCenter-mg-02" -Force
Rename-Computer -NewName "JobCenter-sv-01" -Force
Rename-Computer -NewName "JobCenter-sv-02" -Force
```





resource "aws_s3_bucket" "files" {
  bucket        = "jobcenter-test-files-${data.aws_caller_identity.current.account_id}"
  force_destroy = true
}

output "bucket_name" {
  value = aws_s3_bucket.files.id
}





locals {
  subnets = {
    "1a-1" = { az = "ap-northeast-1a", cidr = "10.0.0.0/24" }
    "1a-2" = { az = "ap-northeast-1a", cidr = "10.0.1.0/24" }
    #"1c-1" = { az = "ap-northeast-1c", cidr = "10.0.2.0/24" }
    #"1c-2" = { az = "ap-northeast-1c", cidr = "10.0.3.0/24" }
  }
}

resource "aws_vpc" "test" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "jobcenter-test-vpc"
  }
}

resource "aws_internet_gateway" "test" {
  vpc_id = aws_vpc.test.id

  tags = {
    Name = "jobcenter-test-igw"
  }
}

# Tag the main route table with a name for easier identification
resource "aws_ec2_tag" "main_route_table_name" {
  resource_id = aws_vpc.test.main_route_table_id
  key         = "Name"
  value       = "jobcenter-test-main-rt"
}

# All four subnets inherit the VPC's main route table and its local route.
resource "aws_route" "internet" {
  route_table_id         = aws_vpc.test.main_route_table_id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.test.id
}

resource "aws_subnet" "test" {
  for_each = local.subnets

  vpc_id            = aws_vpc.test.id
  availability_zone = each.value.az
  cidr_block        = each.value.cidr

  tags = {
    Name = "jobcenter-test-subnet-${each.key}"
  }
}

resource "aws_security_group" "test" {
  name   = "jobcenter-test-sg"
  vpc_id = aws_vpc.test.id

  tags = {
    Name = "jobcenter-test-sg"
  }
}

resource "aws_vpc_security_group_ingress_rule" "rdp" {
  security_group_id = aws_security_group.test.id
  cidr_ipv4         = "1.1.1.1/32"
  ip_protocol       = "tcp"
  from_port         = 3389
  to_port           = 3389

  tags = {
    Name = "jobcenter-test-rdp-in"
  }
}

resource "aws_vpc_security_group_ingress_rule" "self" {
  security_group_id            = aws_security_group.test.id
  referenced_security_group_id = aws_security_group.test.id
  ip_protocol                  = "-1"

  tags = {
    Name = "jobcenter-test-self-in"
  }
}

resource "aws_vpc_security_group_egress_rule" "self" {
  security_group_id            = aws_security_group.test.id
  referenced_security_group_id = aws_security_group.test.id
  ip_protocol                  = "-1"

  tags = {
    Name = "jobcenter-test-self-out"
  }
}

# Endpoints share the EC2 security group and are reachable from all four subnets.
resource "aws_vpc_endpoint" "services" {
  for_each = toset(["ssm", "ssmmessages", "s3"])

  vpc_id              = aws_vpc.test.id
  service_name        = "com.amazonaws.ap-northeast-1.${each.key}"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = [aws_subnet.test["1a-1"].id]
  security_group_ids  = [aws_security_group.test.id]
  private_dns_enabled = true

  tags = {
    Name = "jobcenter-test-${each.key}-vpce"
  }

  dynamic "dns_options" {
    for_each = each.key == "s3" ? [true] : []
    content {
      private_dns_only_for_inbound_resolver_endpoint = false
    }
  }
}

```
