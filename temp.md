```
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
  iam_instance_profile   = aws_iam_instance_profile.windows_ssm.name

  root_block_device {
    volume_size           = 50
    delete_on_termination = true
  }

  tags = {
    Name = "test-windows-${each.key}"
  }

  depends_on = [aws_iam_role_policy_attachment.windows_ssm]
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





data "aws_region" "current" {}

resource "aws_iam_role" "windows_ssm" {
  name_prefix = "test-windows-ssm-"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "ec2.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "windows_ssm" {
  role       = aws_iam_role.windows_ssm.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "windows_ssm" {
  name_prefix = "test-windows-ssm-"
  role        = aws_iam_role.windows_ssm.name
}

resource "aws_security_group" "ssm_endpoints" {
  name        = "test-ssm-endpoints"
  description = "Systems Manager interface endpoints"
  vpc_id      = aws_vpc.test.id
}

resource "aws_vpc_security_group_ingress_rule" "ssm_endpoints_https" {
  security_group_id            = aws_security_group.ssm_endpoints.id
  referenced_security_group_id = aws_default_security_group.test.id
  ip_protocol                  = "tcp"
  from_port                    = 443
  to_port                      = 443
  description                  = "HTTPS from the Windows instance security group"
}

resource "aws_vpc_endpoint" "ssm" {
  for_each = toset(["ssm", "ssmmessages"])

  vpc_id              = aws_vpc.test.id
  service_name        = "com.amazonaws.${data.aws_region.current.region}.${each.key}"
  vpc_endpoint_type   = "Interface"
  private_dns_enabled = true
  subnet_ids          = [aws_subnet.test["1a-1"].id, aws_subnet.test["1c-1"].id]
  security_group_ids  = [aws_security_group.ssm_endpoints.id]

  tags = {
    Name = "test-${each.key}-endpoint"
  }
}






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
  cidr_block           = local.cidr_block
  enable_dns_support   = true
  enable_dns_hostnames = true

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

  egress {
    description     = "HTTPS to Systems Manager VPC endpoints"
    protocol        = "tcp"
    from_port       = 443
    to_port         = 443
    security_groups = [aws_security_group.ssm_endpoints.id]
  }
}
```

```
lambda_function.py

import time


def handler(event, context):
    time.sleep(0.1)
    return {"statusCode": 200, "body": "OK"}





restapi_with_for.tf
data "archive_file" "lambda" {
  type        = "zip"
  source_file = "${path.module}/lambda_function.py"
  output_path = "${path.module}/.lambda.zip"
}

resource "aws_iam_role" "lambda" {
  name_prefix = "apigateway-throttle-test-"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "lambda.amazonaws.com" }
    }]
  })
}

resource "aws_lambda_function" "test" {
  function_name = aws_iam_role.lambda.name
  role          = aws_iam_role.lambda.arn
  filename      = data.archive_file.lambda.output_path
  code_sha256   = data.archive_file.lambda.output_base64sha256
  runtime       = "python3.13"
  handler       = "lambda_function.handler"
  timeout       = 20
}

resource "aws_api_gateway_rest_api" "test" {
  name = "apigateway-throttle-test"

  endpoint_configuration {
    types = ["REGIONAL"]
  }

  body = jsonencode({
    openapi = "3.0.1"

    info = {
      title   = "apigateway-throttle-test"
      version = "1.0"
    }

    paths = {
      for path in ["limited", "unlimited"] :
      "/{id}/{path1}/{path2}/${path}" => {
        "x-amazon-apigateway-any-method" = {
          parameters = [
            for param in ["id", "path1", "path2"] : {
              name     = param
              in       = "path"
              required = true
              schema   = { type = "string" }
            }
          ]

          responses = {
            "200" = {
              description = "OK"
            }
          }

          "x-amazon-apigateway-integration" = {
            type       = "aws_proxy"
            httpMethod = "POST"
            uri        = aws_lambda_function.test.invoke_arn
          }
        }
      }
    }

    "x-amazon-apigateway-gateway-responses" = {
      THROTTLED = {
        statusCode = "200"

        responseParameters = {
          "gatewayresponse.header.Content-Type" = "'application/json'"
        }

        responseTemplates = {
          "application/json" = jsonencode({
            resultCode = "1234"
          })
        }
      }
    }
  })
}

resource "aws_lambda_permission" "api_gateway" {
  statement_id  = "AllowRestApiInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.test.function_name
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_api_gateway_rest_api.test.execution_arn}/*/*/*"
}

resource "aws_api_gateway_deployment" "test" {
  rest_api_id = aws_api_gateway_rest_api.test.id

  triggers = {
    redeployment = sha1(aws_api_gateway_rest_api.test.body)
  }

  lifecycle {
    create_before_destroy = true
  }

  depends_on = [aws_lambda_permission.api_gateway]
}

resource "aws_api_gateway_stage" "test" {
  rest_api_id   = aws_api_gateway_rest_api.test.id
  deployment_id = aws_api_gateway_deployment.test.id
  stage_name    = "test"
}

resource "aws_api_gateway_method_settings" "limited" {
  rest_api_id = aws_api_gateway_rest_api.test.id
  stage_name  = aws_api_gateway_stage.test.stage_name
  method_path = "{id}/{path1}/{path2}/limited/ANY"

  settings {
    throttling_burst_limit = 4
    throttling_rate_limit  = 0.4
  }
}

output "api_url" {
  value = aws_api_gateway_stage.test.invoke_url
}






restapi_without_for.tf
data "archive_file" "lambda" {
  type        = "zip"
  source_file = "${path.module}/lambda_function.py"
  output_path = "${path.module}/.lambda.zip"
}

resource "aws_iam_role" "lambda" {
  name_prefix = "apigateway-throttle-test-"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "lambda.amazonaws.com" }
    }]
  })
}

resource "aws_lambda_function" "test" {
  function_name = aws_iam_role.lambda.name
  role          = aws_iam_role.lambda.arn
  filename      = data.archive_file.lambda.output_path
  code_sha256   = data.archive_file.lambda.output_base64sha256
  runtime       = "python3.13"
  handler       = "lambda_function.handler"
  timeout       = 20
}

resource "aws_api_gateway_rest_api" "test" {
  name = "apigateway-throttle-test"

  endpoint_configuration {
    types = ["REGIONAL"]
  }

  body = jsonencode({
    openapi = "3.0.1"

    info = {
      title   = "apigateway-throttle-test"
      version = "1.0"
    }

    paths = {
      "/{id}/{path1}/{path2}/limited" = {
        "x-amazon-apigateway-any-method" = {
          parameters = [
            {
              name     = "id"
              in       = "path"
              required = true
              schema   = { type = "string" }
            },
            {
              name     = "path1"
              in       = "path"
              required = true
              schema   = { type = "string" }
            },
            {
              name     = "path2"
              in       = "path"
              required = true
              schema   = { type = "string" }
            }
          ]

          responses = {
            "200" = {
              description = "OK"
            }
          }

          "x-amazon-apigateway-integration" = {
            type       = "aws_proxy"
            httpMethod = "POST"
            uri        = aws_lambda_function.test.invoke_arn
          }
        }
      }

      "/{id}/{path1}/{path2}/unlimited" = {
        "x-amazon-apigateway-any-method" = {
          parameters = [
            {
              name     = "id"
              in       = "path"
              required = true
              schema   = { type = "string" }
            },
            {
              name     = "path1"
              in       = "path"
              required = true
              schema   = { type = "string" }
            },
            {
              name     = "path2"
              in       = "path"
              required = true
              schema   = { type = "string" }
            }
          ]

          responses = {
            "200" = {
              description = "OK"
            }
          }

          "x-amazon-apigateway-integration" = {
            type       = "aws_proxy"
            httpMethod = "POST"
            uri        = aws_lambda_function.test.invoke_arn
          }
        }
      }
    }

    "x-amazon-apigateway-gateway-responses" = {
      THROTTLED = {
        statusCode = "200"

        responseParameters = {
          "gatewayresponse.header.Content-Type" = "'application/json'"
        }

        responseTemplates = {
          "application/json" = jsonencode({
            resultCode = "1234"
          })
        }
      }
    }
  })
}

resource "aws_lambda_permission" "api_gateway" {
  statement_id  = "AllowRestApiInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.test.function_name
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_api_gateway_rest_api.test.execution_arn}/*/*/*"
}

resource "aws_api_gateway_deployment" "test" {
  rest_api_id = aws_api_gateway_rest_api.test.id

  triggers = {
    redeployment = sha1(aws_api_gateway_rest_api.test.body)
  }

  lifecycle {
    create_before_destroy = true
  }

  depends_on = [aws_lambda_permission.api_gateway]
}

resource "aws_api_gateway_stage" "test" {
  rest_api_id   = aws_api_gateway_rest_api.test.id
  deployment_id = aws_api_gateway_deployment.test.id
  stage_name    = "test"
}

resource "aws_api_gateway_method_settings" "limited" {
  rest_api_id = aws_api_gateway_rest_api.test.id
  stage_name  = aws_api_gateway_stage.test.stage_name
  method_path = "{id}/{path1}/{path2}/limited/ANY"

  settings {
    throttling_burst_limit = 4
    throttling_rate_limit  = 0.4
  }
}

output "api_url" {
  value = aws_api_gateway_stage.test.invoke_url
}





```
#!/bin/bash

BASE="https://8z1zv7fx9k.execute-api.ap-northeast-1.amazonaws.com/"

for i in {1..20}; do
  URL="${BASE}${i}/test${i}/test${i}${i}/limited"
  echo "Requesting: $URL"
  curl -s -o /dev/null -w "Status [$i]: %{http_code}\n" "$URL" &
  sleep 0.1
done

wait
echo "All requests completed."
```

```
#!/bin/bash

BASE="https://8z1zv7fx9k.execute-api.ap-northeast-1.amazonaws.com/"

for i in {1..20}; do
  URL="${BASE}${i}/test${i}/test${i}${i}/unlimited"
  echo "Requesting: $URL"
  curl -s -o /dev/null -w "Status [$i]: %{http_code}\n" "$URL" &
  sleep 0.1
done

wait
echo "All requests completed."
```

```tf
# ============================================================
# 共通設定
# ============================================================

locals {
  # URL内の動的パスパラメーターを定義
  # 例：/001/aaa/bbb/limited
  path_parameters = [
    {
      name     = "id"
      in       = "path"
      required = true
      schema   = { type = "string" }
    },
    {
      name     = "path1"
      in       = "path"
      required = true
      schema   = { type = "string" }
    },
    {
      name     = "path2"
      in       = "path"
      required = true
      schema   = { type = "string" }
    }
  ]

  # 正常時に返却するHTTPステータスを定義
  method_responses = {
    "200" = {
      description = "OK"
    }
  }

  # Mock Integrationの設定
  # Lambdaなどのバックエンドを呼び出さず、
  # API Gateway自身がレスポンスを生成する
  mock_integration = {
    type = "mock"

    # リクエストをMock Integration用のデータに変換
    requestTemplates = {
      "application/json" = jsonencode({
        statusCode = 200
      })
    }

    # マッピングテンプレートに一致しないリクエストを拒否
    passthroughBehavior = "never"

    # クライアントへ返却するレスポンスを設定
    responses = {
      default = {
        # HTTPステータスコード
        statusCode = "200"

        # 正常時のResponse Body
        responseTemplates = {
          "application/json" = jsonencode({
            resultCode = "0000"
          })
        }
      }
    }
  }
}

# ============================================================
# API Gateway（REST API）
# ============================================================

resource "aws_api_gateway_rest_api" "test" {
  name = "apigateway-throttle-test"

  # リージョナルAPIとして作成
  endpoint_configuration {
    types = ["REGIONAL"]
  }

  # OpenAPI形式でAPIの構成を定義
  # Resource、Method、Integrationなどを一括設定する
  body = jsonencode({
    openapi = "3.0.1"

    # APIの基本情報
    info = {
      title   = "apigateway-throttle-test"
      version = "1.0"
    }

    # APIのパス定義
    paths = {

      # ------------------------------------------------------
      # 流量制限対象のAPI
      # ------------------------------------------------------
      "/{id}/{path1}/{path2}/limited" = {

        # すべてのHTTP Methodを許可
        # GET、POST、PUT、DELETEなど
        "x-amazon-apigateway-any-method" = {

          # 動的パスパラメーターの設定
          parameters = local.path_parameters

          # 正常時のHTTPレスポンス定義
          responses = local.method_responses

          # バックエンドの代わりにMock Integrationを使用
          "x-amazon-apigateway-integration" = local.mock_integration
        }
      }

      # ------------------------------------------------------
      # 個別の流量制限を設定しないAPI
      # ------------------------------------------------------
      "/{id}/{path1}/{path2}/unlimited" = {

        # すべてのHTTP Methodを許可
        "x-amazon-apigateway-any-method" = {

          # 動的パスパラメーターの設定
          parameters = local.path_parameters

          # 正常時のHTTPレスポンス定義
          responses = local.method_responses

          # バックエンドの代わりにMock Integrationを使用
          "x-amazon-apigateway-integration" = local.mock_integration
        }
      }
    }

    # --------------------------------------------------------
    # API Gateway自身が生成するエラーレスポンスの設定
    # --------------------------------------------------------
    "x-amazon-apigateway-gateway-responses" = {

      # スロットリングによる流量制限発生時の設定
      # デフォルトではHTTP 429が返却される
      THROTTLED = {

        # HTTP 429の代わりにHTTP 200を返却
        statusCode = "200"

        # レスポンスヘッダーの設定
        responseParameters = {
          "gatewayresponse.header.Content-Type" = "'application/json'"
        }

        # 流量制限時のResponse Body
        # アプリケーション独自の結果コードを設定
        responseTemplates = {
          "application/json" = jsonencode({
            resultCode = "1234"
          })
        }
      }
    }
  })
}

# ============================================================
# API Gateway Deployment
# ============================================================

resource "aws_api_gateway_deployment" "test" {
  rest_api_id = aws_api_gateway_rest_api.test.id

  # OpenAPIの設定内容が変更された場合に再デプロイする
  triggers = {
    redeployment = sha1(aws_api_gateway_rest_api.test.body)
  }

  # 新しいDeploymentを作成してから古いDeploymentを削除
  lifecycle {
    create_before_destroy = true
  }
}

# ============================================================
# API Gateway Stage
# ============================================================

resource "aws_api_gateway_stage" "test" {

  # 対象となるREST API
  rest_api_id = aws_api_gateway_rest_api.test.id

  # Stageに紐づけるDeployment
  deployment_id = aws_api_gateway_deployment.test.id

  # ステージ名
  # APIのURLに /test が追加される
  stage_name = "test"
}

# ============================================================
# スロットリング設定
# ============================================================

resource "aws_api_gateway_method_settings" "limited" {

  # 流量制限を設定するREST API
  rest_api_id = aws_api_gateway_rest_api.test.id

  # 流量制限を設定するStage
  stage_name = aws_api_gateway_stage.test.stage_name

  # 流量制限の対象となるパスとHTTP Method
  # unlimitedには個別の流量制限を設定しない
  method_path = "{id}/{path1}/{path2}/limited/ANY"

  settings {

    # トークンバケットの最大容量
    throttling_burst_limit = 4

    # 1秒あたりのトークン補充数
    # 0.4の場合、平均2.5秒に1トークン補充
    throttling_rate_limit = 0.4
  }
}

# ============================================================
# Output
# ============================================================

output "api_url" {
  # Stageを含むAPI GatewayのURLを出力
  value = aws_api_gateway_stage.test.invoke_url
}
```

```

```
terraform {
  required_version = ">= 1.11.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "6.73.0"
    }
  }

  backend "s3" {
    bucket       = "test"
    key          = "develop/test-x.tfstate"
    region       = "ap-northeast-1"
    use_lockfile = true
  }
}

locals {
  account_id = ""
}

provider "aws" {
  alias  = "osaka"
  region = "ap-northeast-3"

  assume_role {
    role_arn = "arn:aws:iam::${local.account_id}:role/terraform-exec-role"
  }
}

provider "aws" {
  region = "ap-northeast-1"

  assume_role {
    role_arn = "arn:aws:iam::${local.account_id}:role/terraform-exec-role"
  }
}

resource "aws_cloudwatch_log_group" "terraform_tokyo" {
  name              = "/aws/codebuild/test-tokyo_v"
  retention_in_days = 7
}

resource "aws_cloudwatch_log_group" "terraform_osaka" {
  provider          = aws.osaka
  name              = "/aws/codebuild/test-osaka_v"
  retention_in_days = 7
}

```
