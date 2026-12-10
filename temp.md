```
data "aws_ami" "windows" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["Windows_Server-2025-Japanese-Full-Base-*"]
  }
}





resource "tls_private_key" "rdp" {
  algorithm = "RSA"
}

resource "aws_key_pair" "rdp" {
  key_name   = "test-key"
  public_key = tls_private_key.rdp.public_key_openssh
}
/*
resource "aws_instance" "windows" {

  ami                         = data.aws_ami.windows.id
  instance_type               = "t3.small"
  subnet_id                   = aws_subnet.test["1a-1"].id
  associate_public_ip_address = true
  vpc_security_group_ids      = [aws_default_security_group.test.id]
  key_name                    = aws_key_pair.rdp.key_name

  root_block_device {
    volume_size           = 50
    delete_on_termination = true
  }

  tags = {
    Name = "test-windows-1a-1"
  }
}

output "public_ip" {
  value = aws_instance.windows.public_ip
}

output "instance_id" {
  value = aws_instance.windows.id
}
*/

resource "aws_instance" "windows" {
  for_each = aws_subnet.test

  ami                    = data.aws_ami.windows.id
  instance_type          = "t3.small"
  subnet_id              = each.value.id
  vpc_security_group_ids = [aws_default_security_group.test.id]
  key_name               = aws_key_pair.rdp.key_name

  root_block_device {
    volume_size           = 50
    delete_on_termination = true
  }

  tags = {
    Name = "test-windows-${each.key}"
  }
}

resource "aws_eip" "windows" {
  for_each = aws_instance.windows

  domain   = "vpc"
  instance = each.value.id

  tags = {
    Name = "${each.value.tags["Name"]}-eip"
  }

  depends_on = [aws_internet_gateway.test]
}





output "public_ips" {
  value = { for name, eip in aws_eip.windows : name => eip.public_ip }
}

output "instance_ids" {
  value = { for name, instance in aws_instance.windows : name => instance.id }
}

output "rdp_private_key_pem" {
  description = "RSA private key for decrypting the Windows administrator passwords."
  value       = tls_private_key.rdp.private_key_pem
  sensitive   = true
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
key_file=$(mktemp)
terraform output -raw rdp_private_key_pem > test.pem
```

```
aws ec2 get-password-data --region ap-northeast-1 --instance-id "$(terraform output -json instance_ids | jq -r '."1a-1"')" --priv-launch-key "$key_file" --query PasswordData --output text
aws ec2 get-password-data --region ap-northeast-1 --instance-id "$(terraform output -json instance_ids | jq -r '."1a-2"')" --priv-launch-key "$key_file" --query PasswordData --output text
aws ec2 get-password-data --region ap-northeast-1 --instance-id "$(terraform output -json instance_ids | jq -r '."1c-1"')" --priv-launch-key "$key_file" --query PasswordData --output text
aws ec2 get-password-data --region ap-northeast-1 --instance-id "$(terraform output -json instance_ids | jq -r '."1c-2"')" --priv-launch-key "$key_file" --query PasswordData --output text
```


aws ec2 get-password-data --region ap-northeast-1 --instance-id i-0c9793cd81518050c --priv-launch-key test.pem --query PasswordData --output text
aws ec2 get-password-data --region ap-northeast-1 --instance-id i-0df95c163acca6478 --priv-launch-key test.pem --query PasswordData --output text
aws ec2 get-password-data --region ap-northeast-1 --instance-id i-0cdddb2eda113b51c --priv-launch-key test.pem --query PasswordData --output text
aws ec2 get-password-data --region ap-northeast-1 --instance-id i-0d1e11721a4c91019 --priv-launch-key test.pem --query PasswordData --output text








locals {
  cidr_block = "10.0.0.0/16"
  subnets = {
    "1a-1" = { az = "ap-northeast-1a", cidr = "10.0.1.0/24" }
    "1a-2" = { az = "ap-northeast-1a", cidr = "10.0.2.0/24" }
    "1c-1" = { az = "ap-northeast-1c", cidr = "10.0.3.0/24" }
    "1c-2" = { az = "ap-northeast-1c", cidr = "10.0.4.0/24" }
  }
}

resource "aws_vpc" "test" {
  cidr_block = local.cidr_block

  tags = {
    Name = "test-vpc"
  }
}

resource "aws_internet_gateway" "test" {
  vpc_id = aws_vpc.test.id
}

resource "aws_default_route_table" "test" {
  default_route_table_id = aws_vpc.test.default_route_table_id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.test.id
  }

  tags = {
    Name = "test-rtb-public"
  }
}

resource "aws_subnet" "test" {
  for_each = local.subnets

  vpc_id            = aws_vpc.test.id
  availability_zone = each.value.az
  cidr_block        = each.value.cidr

  tags = {
    Name = "test-subnet-${each.key}"
  }
}

resource "aws_default_security_group" "test" {
  vpc_id = aws_vpc.test.id

  ingress {
    protocol  = "tcp"
    from_port = 3389
    to_port   = 3389
    #cidr_blocks = ["1.1.1.1/32"]
    cidr_blocks = ["126.227.65.91/32"]
  }

  ingress {
    protocol  = "-1"
    from_port = 0
    to_port   = 0
    self      = true
  }

  egress {
    protocol  = "-1"
    from_port = 0
    to_port   = 0
    self      = true
  }
}
```
