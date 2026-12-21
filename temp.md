# ファイル一覧とソースコード

## README.md

````markdown
# CloudFront / API Gateway / ALB / Lambda 接続テスト

Agent Toolkit for AWS と Terraform MCP を利用して作成した、ヘッダー検証と流量制限のための最小構成です。

## 1. 構成

```mermaid
flowchart TD
    Client[クライアント] -->|HTTPS| CF[CloudFront]
    CF -->|指定パス・ヘッダー付与・HTTPS| WAF{AWS WAF}
    WAF -->|ヘッダー不一致| B403[403 Forbidden]
    WAF -->|許可| API[API Gateway REST API]
    API -->|流量制限超過| B429[429 Too Many Requests]
    API -->|HTTP| ALB{Public ALB A}
    CF -->|その他のパス・ヘッダー付与・HTTP| ALB
    ALB -->|ヘッダー不一致| B403
    ALB -->|ヘッダー一致| Lambda[Lambda]
    Lambda --> OK[200 OK]
```

## 2. ファイル一覧

| ファイル | 内容 |
| --- | --- |
| [providers.tf](providers.tf) | プロバイダー、リージョン、共有ヘッダー値の自動生成 |
| [cloudfront.tf](cloudfront.tf) | CloudFront、パス振り分け、ヘッダー付与 |
| [api.tf](api.tf) | REST API、流量制限、ALBへのHTTPプロキシ統合 |
| [waf.tf](waf.tf) | 共有ヘッダーの検証 |
| [alb.tf](alb.tf) | Public ALB、セキュリティグループ、ヘッダー検証 |
| [lambda.tf](lambda.tf) | Lambda、IAMロール、ALBからの呼び出し許可 |
| [lambda_function.py](lambda_function.py) | レスポンス処理 |
| [verify.tftest.hcl](verify.tftest.hcl) | Terraformのモックテスト |
| [.terraform.lock.hcl](.terraform.lock.hcl) | プロバイダーのバージョン固定 |
| [.gitignore](.gitignore) | state、LambdaのZIPなどのGit管理対象外設定 |

## 3. 各サービスの設定

### CloudFront

- API GatewayとALBの2つのオリジンを設定する。
- 両方のオリジンに `x-origin-token` ヘッダーを付与する。クライアントから同名のヘッダーが送られた場合は上書きする。
- ヘッダー値はTerraformの `random_id` で生成する32バイトのランダム値を16進数で表現したものとする。
- キャッシュを無効化し、毎回オリジンへリクエストを転送する。
- クライアントからのHTTPSアクセスのみ許可する。
- API Gatewayへの転送時は `/dev` ステージをオリジンパスとして付与する。

CloudFrontの通常のパスパターンではワイルドカードが `/` にも一致するため、CloudFront Function（JavaScript 2.0）を使用し、`*` を空でない1階層として判定する。

| リクエストパス | 転送先 |
| --- | --- |
| `/test/a/b/c/test` | API Gateway |
| `/test/1/2/3/test` | API Gateway |
| `/test/a/b/test` | ALB |
| `/test/a/b/c/d/test` | ALB |
| `/test/a//c/test` | ALB |
| `/test/a/b/c/test/` | ALB |
| `/` | ALB |

参考：[AWS公式ドキュメント - CloudFrontのオリジン変更用ヘルパーメソッド](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/helper-functions-origin-modification.html)

### API Gateway

- リージョナルREST APIを使用する。
- ステージ名は `dev` とする。
- `/{proxy+}` と `ANY` メソッドにより、HTTPプロキシ統合でPublic ALB Aへリクエストを転送する。
- パス、クエリ、共有ヘッダーをALBへ引き継ぐ。
- ステージにAWS WAFのWeb ACLを関連付ける。

WAFが許可したリクエストに対し、API Gatewayの `dev` ステージで全メソッド（`*/*`）のスロットリングを設定する。テスト用の目標値は毎秒1リクエスト、バーストは1件。トークンバケット方式で処理し、制限を超えるとAPI Gatewayが `429 Too Many Requests` を返す。制限はベストエフォートで、CloudFrontからALBに直接転送される経路は対象外となる。

### AWS WAF

REST APIの `dev` ステージに関連付けるため、東京リージョンのWeb ACL（`REGIONAL`）を使用する。

| 条件 | アクション |
| --- | --- |
| `x-origin-token` が共有値と完全一致 | API Gatewayへ通す |
| ヘッダーなし・不一致 | WAFが既定で403を返す |

### Public ALB A

- インターネット向けApplication Load Balancerを使用する。
- HTTPポート80で受信する。
- CloudFrontと同じ共有ヘッダーの値をリスナールールで検証する。
- 一致した場合はLambdaのターゲットグループへ転送する。
- ヘッダーが欠落または不一致の場合は403を固定応答する。

### Lambda

Python 3.13を使用する。ALBのリクエストを受け取り、HTTP 200とJSONを返す。

```json
{
  "message": "OK",
  "path": "/test/a/b/c/test"
}
```

共有ヘッダーの値はレスポンスに含めない。LambdaのソースはローカルでZIP化し、直接デプロイする。

## 4. 最小構成と前提条件

| 項目 | 設定 |
| --- | --- |
| リージョン | 東京（ap-northeast-1） |
| VPC | 既存のデフォルトVPCを利用 |
| サブネット | 既存のデフォルトサブネットを利用 |
| S3 | 作成なし |
| CloudWatch Logs | ログ管理設定なし |
| ALBアクセスログ | 無効 |
| CloudFrontアクセスログ | 無効 |
| WAFログ・メトリクス・サンプリング | 無効 |
| NAT Gateway | 作成なし |
| ACM証明書 | 作成なし |
| Route 53 | 作成なし |
| ALB削除保護 | 無効 |

東京リージョンにデフォルトVPCと、異なる2つ以上のAZにインターネット接続可能なデフォルトサブネットが存在することを前提とする。

テスト用の設定として、CloudFrontからALBおよびAPI GatewayからALBへの通信はHTTPを使用する。共有ヘッダー値はTerraformのstateに保存されるため、stateの取り扱いに注意する。ヘッダーの値が漏れると直接アクセスが可能になる。

## 5. 検証結果

コード作成時の検証結果は以下のとおり。

| チェック | 結果 |
| --- | --- |
| `terraform init` | 成功 |
| `terraform fmt -check` | 成功 |
| `terraform validate` | 成功 |
| `terraform test` | 成功（AWSプロバイダーのモック） |
| パス振り分けテスト7件 | 成功（ローカル実行） |
| Lambdaローカル実行 | 成功 |
| `terraform plan` | AWS認証情報の更新エラー |

AWS認証情報の更新エラーにより、実環境のplanの完了および疎通確認は未実施。AWSリソースの作成も未実施。

## 6. デプロイ

AWS認証情報が有効であることを確認してから実行する。

```bash
terraform init
terraform plan
terraform apply
```

以下のコマンドで確認用URLを取得できる。

```bash
terraform output
```

## 7. 動作確認

### API Gateway経由

```bash
curl -i "$(terraform output -raw cloudfront_url)/test/a/b/c/test"
```

期待結果は `200 OK`。

### ALB直行経路

```bash
curl -i "$(terraform output -raw cloudfront_url)/other"
```

期待結果は `200 OK`。

### API Gatewayへの直接アクセス

```bash
curl -i "$(terraform output -raw api_url)/test/a/b/c/test"
```

期待結果は `403 Forbidden`。

### ALBへの直接アクセス

```bash
curl -i "$(terraform output -raw alb_url)/other"
```

期待結果は `403 Forbidden`。

### 不正なヘッダーによる直接アクセス

```bash
curl -i -H 'x-origin-token: invalid' "$(terraform output -raw api_url)/test/a/b/c/test"
curl -i -H 'x-origin-token: invalid' "$(terraform output -raw alb_url)/other"
```

どちらも期待結果は `403 Forbidden`。

### 流量制限

```bash
URL="$(terraform output -raw cloudfront_url)"

for i in {1..10}; do
  curl -s -o /dev/null -w "%{http_code}\n" \
    "$URL/test/a/b/c/test"
  sleep 0.1
done
```

制限適用後に `429` が返ることを確認する。

### 流量制限中のALB直行経路

```bash
curl -i "$(terraform output -raw cloudfront_url)/other"
```

期待結果は `200 OK`。

## 8. テスト終了後の削除

```bash
terraform destroy
```

既存のデフォルトVPCとサブネットはデータソースとして参照しているため、削除対象には含まれない。
````

## alb.tf

```hcl
# 既存のデフォルト VPC と各 AZ のデフォルトサブネットを再利用。
# インターネットに接続できるサブネットが異なる AZ に 2 つ以上必要。
data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "public" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
  filter {
    name   = "default-for-az"
    values = ["true"]
  }
}

# API Gateway と CloudFront から HTTP を受信。Lambda 呼び出しは
# ELB サービスが行うため、ターゲット向けの送信ルールは不要。
resource "aws_security_group" "alb" {
  name   = local.name
  vpc_id = data.aws_vpc.default.id
  ingress {
    protocol    = "tcp"
    from_port   = 80
    to_port     = 80
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_lb" "a" {
  name               = local.name
  internal           = false
  load_balancer_type = "application"
  subnets            = data.aws_subnets.public.ids
  security_groups    = [aws_security_group.alb.id]
}

# テスト用に証明書を用意しないため、ALB までの区間は平文 HTTP。
# ヘッダーが欠落・不一致なら Lambda を呼ばずに拒否する。
resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.a.arn
  port              = 80
  protocol          = "HTTP"
  default_action {
    type = "fixed-response"
    fixed_response {
      content_type = "text/plain"
      status_code  = "403"
      message_body = "Forbidden"
    }
  }
}

resource "aws_lb_listener_rule" "allow" {
  listener_arn = aws_lb_listener.http.arn
  priority     = 1
  condition {
    http_header {
      http_header_name = local.header
      values           = [local.token]
    }
  }
  action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.lambda.arn
  }
  depends_on = [aws_lb_target_group_attachment.lambda]
}

resource "aws_lb_target_group" "lambda" {
  name        = local.name
  target_type = "lambda"
}

# 登録時に ALB が呼び出し権限を確認するので、許可を先に作成する。
resource "aws_lb_target_group_attachment" "lambda" {
  target_group_arn = aws_lb_target_group.lambda.arn
  target_id        = aws_lambda_function.test.arn
  depends_on       = [aws_lambda_permission.alb]
}

output "alb_url" {
  value = "http://${aws_lb.a.dns_name}"
}
```

## api.tf

```hcl
# CloudFront の背後に置くリージョナル REST API。
resource "aws_api_gateway_rest_api" "test" {
  name = local.name
  endpoint_configuration {
    types = ["REGIONAL"]
  }

  # HTTP プロキシでパス、クエリ、ヘッダーを ALB に引き継ぐ。
  # CloudFront で振り分け済みのため API 側は単一の貪欲パスで受ける。
  body = jsonencode({
    openapi = "3.0.1"
    info    = { title = local.name, version = "1" }
    paths = {
      "/{proxy+}" = {
        "x-amazon-apigateway-any-method" = {
          parameters = [
            { name = "proxy", in = "path", required = true, schema = { type = "string" } }
          ]
          responses = { default = { description = "ALB response" } }
          "x-amazon-apigateway-integration" = {
            type       = "http_proxy"
            httpMethod = "ANY"
            uri        = "http://${aws_lb.a.dns_name}/{proxy}"
            requestParameters = {
              "integration.request.path.proxy" = "method.request.path.proxy"
            }
          }
        }
      }
    }
  })
}

# API 定義が変わったときに再デプロイし、新しい版に切り替えてから旧版を削除。
resource "aws_api_gateway_deployment" "test" {
  rest_api_id = aws_api_gateway_rest_api.test.id
  triggers = {
    redeploy = sha1(aws_api_gateway_rest_api.test.body)
  }
  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_api_gateway_stage" "test" {
  rest_api_id   = aws_api_gateway_rest_api.test.id
  deployment_id = aws_api_gateway_deployment.test.id
  stage_name    = "dev"
}

# WAF のヘッダー検証を通過したリクエストに適用する。
# dev ステージの全メソッドに共通の既定値を設定。ALB 直行経路は対象外。
resource "aws_api_gateway_method_settings" "throttle" {
  rest_api_id = aws_api_gateway_rest_api.test.id
  stage_name  = aws_api_gateway_stage.test.stage_name
  method_path = "*/*"

  # テスト用に毎秒 1 トークンを補充し、最大 1 トークンを保持する。
  # トークンが足りない場合は API Gateway が 429 を返す。
  settings {
    throttling_rate_limit  = 1
    throttling_burst_limit = 1
  }
}

# ヘッダーなしの直接アクセスが拒否されることを確認するための URL。
output "api_url" {
  value = aws_api_gateway_stage.test.invoke_url
}
```

## cloudfront.tf

```hcl
# * は空でない 1 階層とする。CloudFront の通常の * は / も含むため、
# viewer-request で URI を判定し、一致したときだけ API に切り替える。
resource "aws_cloudfront_function" "route" {
  name    = local.name
  runtime = "cloudfront-js-2.0"
  publish = true
  code    = <<-JS
    import cf from 'cloudfront';

    function handler(event) {
      var request = event.request;
      if (/^\/test\/[^/]+\/[^/]+\/[^/]+\/test$/.test(request.uri)) {
        cf.selectRequestOriginById('api');
      }
      return request;
    }
  JS
}

# 毎回オリジンに到達させる。Host は選択された転送先に合わせて生成する。
data "aws_cloudfront_cache_policy" "disabled" {
  name = "Managed-CachingDisabled"
}
data "aws_cloudfront_origin_request_policy" "forward" {
  name = "Managed-AllViewerExceptHostHeader"
}

resource "aws_cloudfront_distribution" "test" {
  enabled = true
  # WAF、API の流量制限、ALB の転送ルールが利用可能になってから配信する。
  depends_on = [
    aws_wafv2_web_acl_association.api,
    aws_api_gateway_method_settings.throttle,
    aws_lb_listener_rule.allow,
  ]

  # 両経路とも同じヘッダーで上書きする。API 側のみステージ名を付加。
  dynamic "origin" {
    for_each = {
      alb = { host = aws_lb.a.dns_name, path = "", protocol = "http-only" }
      api = { host = "${aws_api_gateway_rest_api.test.id}.execute-api.ap-northeast-1.amazonaws.com", path = "/${aws_api_gateway_stage.test.stage_name}", protocol = "https-only" }
    }
    content {
      origin_id   = origin.key
      domain_name = origin.value.host
      origin_path = origin.value.path
      custom_header {
        name  = local.header
        value = local.token
      }
      custom_origin_config {
        http_port              = 80
        https_port             = 443
        origin_protocol_policy = origin.value.protocol
        origin_ssl_protocols   = ["TLSv1.2"]
      }
    }
  }

  default_cache_behavior {
    target_origin_id         = "alb"
    viewer_protocol_policy   = "https-only"
    allowed_methods          = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]
    cached_methods           = ["GET", "HEAD"]
    cache_policy_id          = data.aws_cloudfront_cache_policy.disabled.id
    origin_request_policy_id = data.aws_cloudfront_origin_request_policy.forward.id
    function_association {
      event_type   = "viewer-request"
      function_arn = aws_cloudfront_function.route.arn
    }
  }

  # 独自ドメインや地域制限は使用しない。
  viewer_certificate {
    cloudfront_default_certificate = true
  }
  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }
}

output "cloudfront_url" {
  value = "https://${aws_cloudfront_distribution.test.domain_name}"
}
```

## lambda.tf

```hcl
# Lambda が引き受ける実行ロール。AWS API を使用せず、ログ出力権限も付けない。
resource "aws_iam_role" "lambda" {
  name = local.name
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "lambda.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

# S3 を介さずローカルで ZIP 化して直接デプロイ。
data "archive_file" "lambda" {
  type        = "zip"
  source_file = "${path.module}/lambda_function.py"
  output_path = "${path.module}/lambda.zip"
}

resource "aws_lambda_function" "test" {
  function_name    = local.name
  role             = aws_iam_role.lambda.arn
  runtime          = "python3.13"
  handler          = "lambda_function.handler"
  filename         = data.archive_file.lambda.output_path
  source_code_hash = data.archive_file.lambda.output_base64sha256
}

# このターゲットグループからの呼び出しだけを許可する。
resource "aws_lambda_permission" "alb" {
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.test.function_name
  principal     = "elasticloadbalancing.amazonaws.com"
  source_arn    = aws_lb_target_group.lambda.arn
}
```

## lambda_function.py

```python
import json


def handler(event, context):
    # ALB のレスポンス形式で返す。共有トークンを含むヘッダーは返さない。
    return {
        "statusCode": 200,
        "isBase64Encoded": False,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"message": "OK", "path": event["path"]}),
    }
```

## providers.tf

```hcl
# Terraform Registry の公式プロバイダーを使用。archive と random はローカル処理のみ。
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    archive = {
      source  = "hashicorp/archive"
      version = "~> 2.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.0"
    }
  }
}

provider "aws" {
  region = "ap-northeast-1"
}

# ALB のヘッダー比較は大文字小文字を区別しないため、16進数を使用する。
resource "random_id" "origin" {
  byte_length = 32
}

locals {
  name   = "apigw-test"
  header = "x-origin-token"
  # CLI での表示を抑制する。state 自体には値が残るため取り扱いに注意。
  token = sensitive(random_id.origin.hex)
}
```

## waf.tf

```hcl
# REST API と同じ東京リージョンで、dev ステージの共有ヘッダーを検証する。
resource "aws_wafv2_web_acl" "api" {
  name  = local.name
  scope = "REGIONAL"

  # ヘッダーがない場合や値が異なる場合は許可ルールに一致せず 403。
  default_action {
    block {}
  }

  # 完全一致したリクエストを許可し、流量制限は API Gateway で行う。
  rule {
    name     = "AllowCloudFront"
    priority = 0
    action {
      allow {}
    }
    statement {
      byte_match_statement {
        field_to_match {
          single_header {
            name = local.header
          }
        }
        positional_constraint = "EXACTLY"
        search_string         = local.token
        text_transformation {
          priority = 0
          type     = "NONE"
        }
      }
    }
    visibility_config {
      metric_name                = "AllowCloudFront"
      cloudwatch_metrics_enabled = false
      sampled_requests_enabled   = false
    }
  }

  # 必須ブロック。メトリクス送信とリクエストのサンプリングを無効化。
  visibility_config {
    metric_name                = "ApiTest"
    cloudwatch_metrics_enabled = false
    sampled_requests_enabled   = false
  }
}

resource "aws_wafv2_web_acl_association" "api" {
  resource_arn = aws_api_gateway_stage.test.arn
  web_acl_arn  = aws_wafv2_web_acl.api.arn
}
```
