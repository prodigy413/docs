```
###############################################################################
#
#  CloudFront → API Gateway (REST API) → VPC Link V2 → ALB / NLB
#
#  構成図との対応:
#
#    CloudFront ─┬─ /api/*  ─→ REST API #1 ─→ VPC Link V2 #1 ─→ Internal ALB #1
#                │
#                └─ /api2/* ─→ REST API #2 ─┬→ VPC Link V2 #2 ─→ Internal ALB #2   (/api2/internal/*)
#                                           ├→ ALB  (インターネット向け)          (/api2/alb/*)
#                                           └→ NLB  (インターネット向け)          (/api2/nlb/*)
#
#  前提:
#    - VPC / サブネットは既存のものを変数で渡す
#    - REST API + VPC Link V2 + ALB の直接統合 (2025/11 GA) を使用
#      → aws_api_gateway_integration の integration_target が必要なため
#        AWS Provider v6.25.0 以上が必須
#    - 図で VPC Link を経由していない「ALB」「NLB」はインターネット向けと解釈し、
#      HTTP_PROXY (connection_type = INTERNET) で接続
#    - バックエンドはサンプルとして HTTP:80
#
#  セクション一覧:
#    [0] Terraform / Provider / 変数
#    [1] セキュリティグループ
#    [2] ロードバランサー (Internal ALB x2 / ALB / NLB)
#    [3] VPC Link V2 x2
#    [4] REST API #1  (/api/*)
#    [5] REST API #2  (/api2/*)
#    [6] CloudFront
#    [7] Outputs
#
###############################################################################


###############################################################################
# [0] Terraform / Provider / 変数
###############################################################################

terraform {
  required_version = ">= 1.10.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.25" # integration_target (VPC Link V2 for REST API) は v6.25.0 で追加
    }
  }
}

provider "aws" {
  region = var.region
}

variable "region" {
  description = "デプロイ先リージョン"
  type        = string
  default     = "ap-northeast-1"
}

variable "name" {
  description = "リソース名のプレフィックス (ALB 名 32 文字制限に注意)"
  type        = string
  default     = "sample"
}

variable "vpc_id" {
  description = "既存 VPC の ID"
  type        = string
}

variable "private_subnet_ids" {
  description = "Internal ALB / VPC Link V2 を配置するプライベートサブネット (複数 AZ 推奨)"
  type        = list(string)
}

variable "public_subnet_ids" {
  description = "インターネット向け ALB / NLB を配置するパブリックサブネット (複数 AZ 推奨)"
  type        = list(string)
}

variable "stage_name" {
  description = "API Gateway のステージ名 (CloudFront の origin_path にも使用)"
  type        = string
  default     = "prod"
}

data "aws_vpc" "this" {
  id = var.vpc_id
}


###############################################################################
# [1] セキュリティグループ
#
#   VPC Link V2 SG ──(80)──→ Internal ALB SG
#   0.0.0.0/0      ──(80)──→ Public ALB SG / NLB SG
#   各 LB SG       ──(all)─→ VPC CIDR (ターゲット向け)
###############################################################################

# ---- VPC Link V2 用 (#1 / #2 共通) ------------------------------------------
resource "aws_security_group" "vpc_link" {
  name        = "${var.name}-vpclink-sg"
  description = "API Gateway VPC Link V2"
  vpc_id      = var.vpc_id
}

resource "aws_vpc_security_group_egress_rule" "vpc_link_to_internal_alb" {
  security_group_id            = aws_security_group.vpc_link.id
  referenced_security_group_id = aws_security_group.internal_alb.id
  ip_protocol                  = "tcp"
  from_port                    = 80
  to_port                      = 80
  description                  = "To Internal ALB"
}

# ---- Internal ALB 用 (#1 / #2 共通) -----------------------------------------
resource "aws_security_group" "internal_alb" {
  name        = "${var.name}-internal-alb-sg"
  description = "Internal ALB (VPC Link V2 only)"
  vpc_id      = var.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "internal_alb_from_vpc_link" {
  security_group_id            = aws_security_group.internal_alb.id
  referenced_security_group_id = aws_security_group.vpc_link.id
  ip_protocol                  = "tcp"
  from_port                    = 80
  to_port                      = 80
  description                  = "From VPC Link V2"
}

resource "aws_vpc_security_group_egress_rule" "internal_alb_to_vpc" {
  security_group_id = aws_security_group.internal_alb.id
  cidr_ipv4         = data.aws_vpc.this.cidr_block
  ip_protocol       = "-1"
  description       = "To targets in VPC"
}

# ---- インターネット向け ALB 用 ---------------------------------------------
resource "aws_security_group" "public_alb" {
  name        = "${var.name}-public-alb-sg"
  description = "Internet-facing ALB"
  vpc_id      = var.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "public_alb_http" {
  security_group_id = aws_security_group.public_alb.id
  cidr_ipv4         = "0.0.0.0/0" # API Gateway からの通信は固定 IP ではないため全開放
  ip_protocol       = "tcp"
  from_port         = 80
  to_port           = 80
  description       = "HTTP from API Gateway (internet)"
}

resource "aws_vpc_security_group_egress_rule" "public_alb_to_vpc" {
  security_group_id = aws_security_group.public_alb.id
  cidr_ipv4         = data.aws_vpc.this.cidr_block
  ip_protocol       = "-1"
  description       = "To targets in VPC"
}

# ---- インターネット向け NLB 用 ---------------------------------------------
resource "aws_security_group" "nlb" {
  name        = "${var.name}-nlb-sg"
  description = "Internet-facing NLB"
  vpc_id      = var.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "nlb_tcp80" {
  security_group_id = aws_security_group.nlb.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "tcp"
  from_port         = 80
  to_port           = 80
  description       = "TCP 80 from API Gateway (internet)"
}

resource "aws_vpc_security_group_egress_rule" "nlb_to_vpc" {
  security_group_id = aws_security_group.nlb.id
  cidr_ipv4         = data.aws_vpc.this.cidr_block
  ip_protocol       = "-1"
  description       = "To targets in VPC"
}


###############################################################################
# [2] ロードバランサー
#
#   ALB はサンプルとして固定レスポンスを返すリスナーにしてある。
#   実際のアプリに繋ぐときは default_action を forward (ターゲットグループ) に変更。
###############################################################################

# ---- Internal ALB #1  (← /api/*) -------------------------------------------
resource "aws_lb" "internal_alb_1" {
  name                       = "${var.name}-int-alb-1"
  internal                   = true
  load_balancer_type         = "application"
  security_groups            = [aws_security_group.internal_alb.id]
  subnets                    = var.private_subnet_ids
  drop_invalid_header_fields = true
}

resource "aws_lb_listener" "internal_alb_1_http" {
  load_balancer_arn = aws_lb.internal_alb_1.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type = "fixed-response"
    fixed_response {
      content_type = "text/plain"
      status_code  = "200"
      message_body = "internal-alb-1 OK"
    }
  }
}

# ---- Internal ALB #2  (← /api2/internal/*) ---------------------------------
resource "aws_lb" "internal_alb_2" {
  name                       = "${var.name}-int-alb-2"
  internal                   = true
  load_balancer_type         = "application"
  security_groups            = [aws_security_group.internal_alb.id]
  subnets                    = var.private_subnet_ids
  drop_invalid_header_fields = true
}

resource "aws_lb_listener" "internal_alb_2_http" {
  load_balancer_arn = aws_lb.internal_alb_2.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type = "fixed-response"
    fixed_response {
      content_type = "text/plain"
      status_code  = "200"
      message_body = "internal-alb-2 OK"
    }
  }
}

# ---- インターネット向け ALB  (← /api2/alb/*) -------------------------------
resource "aws_lb" "public_alb" {
  name                       = "${var.name}-public-alb"
  internal                   = false
  load_balancer_type         = "application"
  security_groups            = [aws_security_group.public_alb.id]
  subnets                    = var.public_subnet_ids
  drop_invalid_header_fields = true
}

resource "aws_lb_listener" "public_alb_http" {
  load_balancer_arn = aws_lb.public_alb.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type = "fixed-response"
    fixed_response {
      content_type = "text/plain"
      status_code  = "200"
      message_body = "public-alb OK"
    }
  }
}

# ---- インターネット向け NLB  (← /api2/nlb/*) -------------------------------
#   NLB は固定レスポンスを返せないため、ターゲットグループへ転送する。
#   ※ ターゲット未登録のままでは応答しない。aws_lb_target_group_attachment 等で
#      実際のバックエンド (IP) を登録すること。
resource "aws_lb" "nlb" {
  name               = "${var.name}-nlb"
  internal           = false
  load_balancer_type = "network"
  security_groups    = [aws_security_group.nlb.id]
  subnets            = var.public_subnet_ids
}

resource "aws_lb_target_group" "nlb_tcp80" {
  name        = "${var.name}-nlb-tg"
  port        = 80
  protocol    = "TCP"
  target_type = "ip"
  vpc_id      = var.vpc_id
}

resource "aws_lb_listener" "nlb_tcp80" {
  load_balancer_arn = aws_lb.nlb.arn
  port              = 80
  protocol          = "TCP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.nlb_tcp80.arn
  }
}


###############################################################################
# [3] VPC Link V2
#
#   REST API でも apigatewayv2 の VPC Link (V2) を使う。
#   V2 は 1 つの VPC Link で複数の ALB/NLB に接続できるため 1 本に集約も可能だが、
#   ここでは構成図どおり 2 本作成する。
#   ※ 60 日間トラフィックが無いと INACTIVE になり ENI が削除される点に注意。
###############################################################################

# ---- VPC Link V2 #1  (REST API #1 → Internal ALB #1) -----------------------
resource "aws_apigatewayv2_vpc_link" "vpc_link_1" {
  name               = "${var.name}-vpclink-1"
  subnet_ids         = var.private_subnet_ids
  security_group_ids = [aws_security_group.vpc_link.id]
}

# ---- VPC Link V2 #2  (REST API #2 → Internal ALB #2) -----------------------
resource "aws_apigatewayv2_vpc_link" "vpc_link_2" {
  name               = "${var.name}-vpclink-2"
  subnet_ids         = var.private_subnet_ids
  security_group_ids = [aws_security_group.vpc_link.id]
}


###############################################################################
# [4] REST API #1  (CloudFront /api/* → Internal ALB #1)
#
#   リソース: /api/{proxy+}  (ANY)
#   統合    : HTTP_PROXY + VPC_LINK (V2) + integration_target = Internal ALB #1
#   エンドポイント: REGIONAL (前段に自前の CloudFront を置くため EDGE は不要)
###############################################################################

resource "aws_api_gateway_rest_api" "api1" {
  name = "${var.name}-rest-api-1"

  endpoint_configuration {
    types = ["REGIONAL"]
  }
}

# /api
resource "aws_api_gateway_resource" "api1_api" {
  rest_api_id = aws_api_gateway_rest_api.api1.id
  parent_id   = aws_api_gateway_rest_api.api1.root_resource_id
  path_part   = "api"
}

# /api/{proxy+}
resource "aws_api_gateway_resource" "api1_proxy" {
  rest_api_id = aws_api_gateway_rest_api.api1.id
  parent_id   = aws_api_gateway_resource.api1_api.id
  path_part   = "{proxy+}"
}

resource "aws_api_gateway_method" "api1_proxy_any" {
  rest_api_id   = aws_api_gateway_rest_api.api1.id
  resource_id   = aws_api_gateway_resource.api1_proxy.id
  http_method   = "ANY"
  authorization = "NONE"

  request_parameters = {
    "method.request.path.proxy" = true
  }
}

resource "aws_api_gateway_integration" "api1_proxy_any" {
  rest_api_id             = aws_api_gateway_rest_api.api1.id
  resource_id             = aws_api_gateway_resource.api1_proxy.id
  http_method             = aws_api_gateway_method.api1_proxy_any.http_method
  type                    = "HTTP_PROXY"
  integration_http_method = "ANY"

  # ---- VPC Link V2 → Internal ALB #1 ----
  connection_type    = "VPC_LINK"
  connection_id      = aws_apigatewayv2_vpc_link.vpc_link_1.id
  integration_target = aws_lb.internal_alb_1.arn # 送信先 LB の ARN
  uri                = "http://${aws_lb.internal_alb_1.dns_name}/api/{proxy}" # Host ヘッダ / ポート / パスを決める

  request_parameters = {
    "integration.request.path.proxy" = "method.request.path.proxy"
  }
}

resource "aws_api_gateway_deployment" "api1" {
  rest_api_id = aws_api_gateway_rest_api.api1.id

  # 統合などが変わったら再デプロイ
  triggers = {
    redeployment = sha1(jsonencode([
      aws_api_gateway_resource.api1_api,
      aws_api_gateway_resource.api1_proxy,
      aws_api_gateway_method.api1_proxy_any,
      aws_api_gateway_integration.api1_proxy_any,
    ]))
  }

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_api_gateway_stage" "api1" {
  rest_api_id   = aws_api_gateway_rest_api.api1.id
  deployment_id = aws_api_gateway_deployment.api1.id
  stage_name    = var.stage_name
}


###############################################################################
# [5] REST API #2  (CloudFront /api2/* → Internal ALB #2 / ALB / NLB)
#
#   リソース                 統合先
#   /api2/internal/{proxy+}  VPC Link V2 #2 → Internal ALB #2
#   /api2/alb/{proxy+}       インターネット向け ALB
#   /api2/nlb/{proxy+}       インターネット向け NLB
#
#   3 ルートは下の locals.api2_routes で定義し、for_each で展開する。
###############################################################################

locals {
  api2_routes = {
    # ---- VPC Link V2 #2 → Internal ALB #2 ----
    internal = {
      connection_type    = "VPC_LINK"
      connection_id      = aws_apigatewayv2_vpc_link.vpc_link_2.id
      integration_target = aws_lb.internal_alb_2.arn
      backend_host       = aws_lb.internal_alb_2.dns_name
    }
    # ---- インターネット向け ALB ----
    alb = {
      connection_type    = "INTERNET"
      connection_id      = null
      integration_target = null
      backend_host       = aws_lb.public_alb.dns_name
    }
    # ---- インターネット向け NLB ----
    nlb = {
      connection_type    = "INTERNET"
      connection_id      = null
      integration_target = null
      backend_host       = aws_lb.nlb.dns_name
    }
  }
}

resource "aws_api_gateway_rest_api" "api2" {
  name = "${var.name}-rest-api-2"

  endpoint_configuration {
    types = ["REGIONAL"]
  }
}

# /api2
resource "aws_api_gateway_resource" "api2_api" {
  rest_api_id = aws_api_gateway_rest_api.api2.id
  parent_id   = aws_api_gateway_rest_api.api2.root_resource_id
  path_part   = "api2"
}

# /api2/{internal|alb|nlb}
resource "aws_api_gateway_resource" "api2_route" {
  for_each = local.api2_routes

  rest_api_id = aws_api_gateway_rest_api.api2.id
  parent_id   = aws_api_gateway_resource.api2_api.id
  path_part   = each.key
}

# /api2/{internal|alb|nlb}/{proxy+}
resource "aws_api_gateway_resource" "api2_proxy" {
  for_each = local.api2_routes

  rest_api_id = aws_api_gateway_rest_api.api2.id
  parent_id   = aws_api_gateway_resource.api2_route[each.key].id
  path_part   = "{proxy+}"
}

resource "aws_api_gateway_method" "api2_proxy_any" {
  for_each = local.api2_routes

  rest_api_id   = aws_api_gateway_rest_api.api2.id
  resource_id   = aws_api_gateway_resource.api2_proxy[each.key].id
  http_method   = "ANY"
  authorization = "NONE"

  request_parameters = {
    "method.request.path.proxy" = true
  }
}

resource "aws_api_gateway_integration" "api2_proxy_any" {
  for_each = local.api2_routes

  rest_api_id             = aws_api_gateway_rest_api.api2.id
  resource_id             = aws_api_gateway_resource.api2_proxy[each.key].id
  http_method             = aws_api_gateway_method.api2_proxy_any[each.key].http_method
  type                    = "HTTP_PROXY"
  integration_http_method = "ANY"

  connection_type    = each.value.connection_type
  connection_id      = each.value.connection_id      # VPC_LINK のときのみ
  integration_target = each.value.integration_target # VPC_LINK のときのみ
  uri                = "http://${each.value.backend_host}/api2/${each.key}/{proxy}"

  request_parameters = {
    "integration.request.path.proxy" = "method.request.path.proxy"
  }
}

resource "aws_api_gateway_deployment" "api2" {
  rest_api_id = aws_api_gateway_rest_api.api2.id

  triggers = {
    redeployment = sha1(jsonencode([
      aws_api_gateway_resource.api2_api,
      aws_api_gateway_resource.api2_route,
      aws_api_gateway_resource.api2_proxy,
      aws_api_gateway_method.api2_proxy_any,
      aws_api_gateway_integration.api2_proxy_any,
    ]))
  }

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_api_gateway_stage" "api2" {
  rest_api_id   = aws_api_gateway_rest_api.api2.id
  deployment_id = aws_api_gateway_deployment.api2.id
  stage_name    = var.stage_name
}


###############################################################################
# [6] CloudFront
#
#   Origin #1: REST API #1  (origin_path = /<stage>)
#   Origin #2: REST API #2  (origin_path = /<stage>)
#
#   /api/*   → Origin #1
#   /api2/*  → Origin #2
#   default  → Origin #1 (CloudFront の仕様上必須。該当リソースが無いので 403 になる)
#
#   キャッシュ    : Managed-CachingDisabled (API なのでキャッシュしない)
#   オリジンリクエスト: Managed-AllViewerExceptHostHeader
#                 (Host ヘッダを転送すると API Gateway が 403 を返すため除外)
###############################################################################

data "aws_cloudfront_cache_policy" "caching_disabled" {
  name = "Managed-CachingDisabled"
}

data "aws_cloudfront_origin_request_policy" "all_viewer_except_host" {
  name = "Managed-AllViewerExceptHostHeader"
}

locals {
  origin_id_api1 = "rest-api-1"
  origin_id_api2 = "rest-api-2"

  all_methods = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
}

resource "aws_cloudfront_distribution" "this" {
  enabled         = true
  comment         = "${var.name} CloudFront -> API Gateway"
  http_version    = "http2and3"
  is_ipv6_enabled = true
  price_class     = "PriceClass_200" # 日本を含む

  # ---- Origin #1: REST API #1 ----
  origin {
    origin_id   = local.origin_id_api1
    domain_name = "${aws_api_gateway_rest_api.api1.id}.execute-api.${var.region}.amazonaws.com"
    origin_path = "/${aws_api_gateway_stage.api1.stage_name}"

    custom_origin_config {
      http_port              = 80
      https_port             = 443
      origin_protocol_policy = "https-only"
      origin_ssl_protocols   = ["TLSv1.2"]
    }
  }

  # ---- Origin #2: REST API #2 ----
  origin {
    origin_id   = local.origin_id_api2
    domain_name = "${aws_api_gateway_rest_api.api2.id}.execute-api.${var.region}.amazonaws.com"
    origin_path = "/${aws_api_gateway_stage.api2.stage_name}"

    custom_origin_config {
      http_port              = 80
      https_port             = 443
      origin_protocol_policy = "https-only"
      origin_ssl_protocols   = ["TLSv1.2"]
    }
  }

  # ---- Behavior: /api/* → REST API #1 ----
  ordered_cache_behavior {
    path_pattern             = "/api/*"
    target_origin_id         = local.origin_id_api1
    viewer_protocol_policy   = "redirect-to-https"
    allowed_methods          = local.all_methods
    cached_methods           = ["GET", "HEAD"]
    cache_policy_id          = data.aws_cloudfront_cache_policy.caching_disabled.id
    origin_request_policy_id = data.aws_cloudfront_origin_request_policy.all_viewer_except_host.id
    compress                 = true
  }

  # ---- Behavior: /api2/* → REST API #2 ----
  ordered_cache_behavior {
    path_pattern             = "/api2/*"
    target_origin_id         = local.origin_id_api2
    viewer_protocol_policy   = "redirect-to-https"
    allowed_methods          = local.all_methods
    cached_methods           = ["GET", "HEAD"]
    cache_policy_id          = data.aws_cloudfront_cache_policy.caching_disabled.id
    origin_request_policy_id = data.aws_cloudfront_origin_request_policy.all_viewer_except_host.id
    compress                 = true
  }

  # ---- Default behavior (必須) ----
  default_cache_behavior {
    target_origin_id         = local.origin_id_api1
    viewer_protocol_policy   = "redirect-to-https"
    allowed_methods          = local.all_methods
    cached_methods           = ["GET", "HEAD"]
    cache_policy_id          = data.aws_cloudfront_cache_policy.caching_disabled.id
    origin_request_policy_id = data.aws_cloudfront_origin_request_policy.all_viewer_except_host.id
    compress                 = true
  }

  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  # 独自ドメインを使う場合は ACM (us-east-1) の証明書 + aliases に置き換える
  viewer_certificate {
    cloudfront_default_certificate = true
  }
}


###############################################################################
# [7] Outputs
###############################################################################

output "cloudfront_url" {
  description = "CloudFront の URL (/api/* と /api2/* で振り分け)"
  value       = "https://${aws_cloudfront_distribution.this.domain_name}"
}

output "rest_api_1_invoke_url" {
  description = "REST API #1 の直接 URL (動作確認用)"
  value       = aws_api_gateway_stage.api1.invoke_url
}

output "rest_api_2_invoke_url" {
  description = "REST API #2 の直接 URL (動作確認用)"
  value       = aws_api_gateway_stage.api2.invoke_url
}

output "test_paths" {
  description = "動作確認用パス"
  value = {
    internal_alb_1 = "https://${aws_cloudfront_distribution.this.domain_name}/api/hello"
    internal_alb_2 = "https://${aws_cloudfront_distribution.this.domain_name}/api2/internal/hello"
    public_alb     = "https://${aws_cloudfront_distribution.this.domain_name}/api2/alb/hello"
    nlb            = "https://${aws_cloudfront_distribution.this.domain_name}/api2/nlb/hello"
  }
}
```

```
lambda_function.py
import json
import time


def handler(event, context):
    time.sleep(0.1)
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"resultCode": 0}),
    }





variable "integration_timeout_milliseconds" {
  type    = number
  default = 29000 # 30000 error
}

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

locals {
  endpoint_methods = {
    "unlimited/ANY" = { endpoint = "unlimited", method = "ANY" }
    "limited/GET"   = { endpoint = "limited", method = "GET" }
    "limited/POST"  = { endpoint = "limited", method = "POST" }
  }
}

resource "aws_api_gateway_rest_api" "test" {
  name = "apigateway-throttle-test"

  endpoint_configuration {
    types = ["REGIONAL"]
  }
}

resource "aws_api_gateway_resource" "id" {
  rest_api_id = aws_api_gateway_rest_api.test.id
  parent_id   = aws_api_gateway_rest_api.test.root_resource_id
  path_part   = "{id}"
}

resource "aws_api_gateway_resource" "path1" {
  rest_api_id = aws_api_gateway_rest_api.test.id
  parent_id   = aws_api_gateway_resource.id.id
  path_part   = "{path1}"
}

resource "aws_api_gateway_resource" "path2" {
  rest_api_id = aws_api_gateway_rest_api.test.id
  parent_id   = aws_api_gateway_resource.path1.id
  path_part   = "{path2}"
}

resource "aws_api_gateway_resource" "endpoint" {
  for_each = toset(["limited", "unlimited"])

  rest_api_id = aws_api_gateway_rest_api.test.id
  parent_id   = aws_api_gateway_resource.path2.id
  path_part   = each.key
}

resource "aws_api_gateway_method" "endpoint" {
  for_each = local.endpoint_methods

  rest_api_id   = aws_api_gateway_rest_api.test.id
  resource_id   = aws_api_gateway_resource.endpoint[each.value.endpoint].id
  http_method   = each.value.method
  authorization = "NONE"
}

resource "aws_api_gateway_integration" "lambda" {
  for_each = aws_api_gateway_method.endpoint

  rest_api_id             = aws_api_gateway_rest_api.test.id
  resource_id             = each.value.resource_id
  http_method             = each.value.http_method
  integration_http_method = "POST"
  type                    = "AWS_PROXY"
  uri                     = aws_lambda_function.test.invoke_arn
  timeout_milliseconds    = var.integration_timeout_milliseconds
}

resource "aws_api_gateway_gateway_response" "throttled" {
  rest_api_id   = aws_api_gateway_rest_api.test.id
  response_type = "THROTTLED"
  status_code   = "200"

  response_parameters = {
    "gatewayresponse.header.Content-Type" = "'application/json'"
  }

  response_templates = {
    "application/json" = jsonencode({ resultCode = 3300 })
  }
}

resource "aws_api_gateway_deployment" "test" {
  rest_api_id = aws_api_gateway_rest_api.test.id

  triggers = {
    redeployment = sha1(jsonencode([
      aws_api_gateway_resource.endpoint,
      aws_api_gateway_method.endpoint,
      aws_api_gateway_integration.lambda,
      aws_api_gateway_gateway_response.throttled,
    ]))
  }

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_api_gateway_stage" "test" {
  rest_api_id   = aws_api_gateway_rest_api.test.id
  deployment_id = aws_api_gateway_deployment.test.id
  stage_name    = "test"
}

resource "aws_api_gateway_method_settings" "limited" {
  for_each = { for k, v in local.endpoint_methods : k => v if v.endpoint == "limited" }

  rest_api_id = aws_api_gateway_rest_api.test.id
  stage_name  = aws_api_gateway_stage.test.stage_name
  method_path = "${replace(aws_api_gateway_resource.endpoint["limited"].path, "/", "~1")}/${each.value.method}"

  settings {
    throttling_burst_limit = 4
    throttling_rate_limit  = 0.4
  }
}

resource "aws_lambda_permission" "api_gateway" {
  statement_id  = "AllowRestApiInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.test.function_name
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_api_gateway_rest_api.test.execution_arn}/${aws_api_gateway_stage.test.stage_name}/*/*"
}

output "api_url" {
  value = aws_api_gateway_stage.test.invoke_url
}





# API Gateway 流量制限テスト

Regional REST API（東京リージョン）とLambdaを使用する構成です。

| パス | バースト上限 | レート上限 |
| --- | ---: | ---: |
| `/{id}/{path1}/{path2}/limited` | 4 | 0.4 RPS |
| `/{id}/{path1}/{path2}/unlimited` | AWS標準 | AWS標準 |

どちらのパスも `ANY` メソッドに対応します。Lambdaは10秒待機した後、HTTP 200と `{"resultCode":0}` を返します。API Gatewayの流量制限に達した場合は `THROTTLED` の Gateway Response により、HTTP 200と `{"resultCode":3300}` を返します。

API Gatewayの制限はトークンバケット方式です。バースト上限4のトークンは1秒に0.4個の割合で補充されるため、厳密な同時処理上限4とは異なります。`THROTTLED` の Gateway Response はREST API全体に適用されます。

## 作成

```bash
terraform init
terraform plan
terraform apply
```

統合タイムアウトは30秒です。REST APIの標準クォータは29秒のため、対象AWSアカウントとリージョンで30秒以上のクォータが必要です。29秒で検証する場合は以下のコマンドを使用できます。

```bash
terraform apply -var='integration_timeout_milliseconds=29000'
```

## 検証

API URLにはステージ名 `test` が含まれます。

```bash
BASE=$(terraform output -raw api_url)

for i in {1..6}; do
  curl -sS -w " HTTP %{http_code} (${i}: %{time_total}s)\n" \
    "${BASE%/}/${i}/test/test/limited" &
done
wait

for i in {1..6}; do
  curl -sS -w " HTTP %{http_code} (${i}: %{time_total}s)\n" \
    "${BASE%/}/${i}/test/test/unlimited" &
done
wait
```

`limited` では流量制限時に `resultCode: 3300` がすぐに返り、受け付けたリクエストは約10秒後に `resultCode: 0` が返ります。`unlimited` では通常すべてのリクエストが約10秒後に `resultCode: 0` を返します。

## 削除

```bash
terraform destroy
```

```
