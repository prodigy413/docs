```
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

resource "aws_iam_role_policy" "vip_routing" {
  name = "jobcenter-test-vip-routing"
  role = aws_iam_role.windows.name
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "ec2:DescribeNetworkInterfaces",
          "ec2:DescribeVpcs",
          "ec2:DescribeRouteTables",
        ]
        Resource = "*"
      },
      {
        Effect   = "Allow"
        Action   = "ec2:ReplaceRoute"
        Resource = "arn:aws:ec2:${aws_vpc.test.region}:${data.aws_caller_identity.current.account_id}:route-table/${aws_vpc.test.main_route_table_id}"
      },
    ]
  })
}

resource "aws_iam_role_policy" "clusterpro_monitoring" {
  name = "jobcenter-test-clusterpro-monitoring"
  role = aws_iam_role.windows.name
  # CLUSTERPRO X 5.1: AWS AZ監視リソース、AWS 強制停止リソース
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "ec2:DescribeAvailabilityZones",
          "ec2:DescribeInstances",
        ]
        Resource = "*"
      },
      {
        Effect = "Allow"
        Action = [
          "ec2:StopInstances",
          "ec2:RebootInstances",
          "ec2:DescribeInstanceAttribute",
        ]
        Resource = [for instance in aws_instance.windows : instance.arn]
      },
    ]
  })
}

resource "aws_iam_instance_profile" "windows" {
  name = "jobcenter-test-windows-profile"
  role = aws_iam_role.windows.name
}

```
