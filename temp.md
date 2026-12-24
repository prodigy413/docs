### README.md

````
# apigw-cf-alb-test

[構成図](apigateway_02.webp) に沿って、東京リージョンに内部 ALB と Python Lambda を用意し、CloudFront のパスによって API Gateway を経由するか切り替えるテスト環境です。Agent Toolkit for AWS と Terraform MCP を使って構成を確認しました。

## 経路と流量制限

利用者は CloudFront 標準ドメインに HTTPS でアクセスします。キャッシュは無効で、現在は GET と HEAD を転送します。Geo 制限は日本（JP）のみを許可し、日本の配信拠点を含む最小の料金クラス `PriceClass_200` を使用します。日本国内からは第三者もアクセスできます。

| パス | CloudFront からの経路 | 毎秒の目安（各メソッド） | バースト（各メソッド） |
|---|---|---:|---:|
| `/test/{id}/{version}/{os}/dst` | HTTPS → WAF 付き REST API → VPC Link V2 → HTTP → 内部 ALB | 1 | 1 |
| `/text/{id}/{version}/src/*` | HTTPS → WAF 付き REST API → VPC Link V2 → HTTP → 内部 ALB | 2 | 2 |
| その他 | VPC Origin → HTTP → 内部 ALB | API 制限なし | — |

- `route.js` がリクエストごとに判定します。id、version、os はそれぞれ空でない 1 階層です。src の後ろは REST API の `{proxy+}` に合わせ、空でない 1 階層以上としました。例として `/text/a/v1/src/x/y` は API 経由、`/text/a/v1/src/` と `/test/a/b/c/d/dst` は VPC Origin 経由です。
- `api.tf` で 2 パス × 2 メソッドの計 4 件に個別の制限を設定します。例えば dst の GET と HEAD はそれぞれ毎秒 1 件です。同じパス定義・メソッド内では異なる ID 間で枠を共有します。制限はベストエフォートで、超過時には 429 が返る場合があります。
- `providers.tf` で X-Origin-Verify の値を自動生成し、`cloudfront.tf` の両オリジンに設定します。`waf.tf` は REST API の test ステージで完全一致だけを許可し、欠落・不一致は 403 にします。値が残る Terraform state は公開しないでください。

## ネットワークと転送先

- `vpc.tf` は新規 VPC（10.0.0.0/16）に 10.0.0.0/24 と 10.0.1.0/24 を別々の AZ に作成します。[VPC Origin の要件](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html) に従い IGW を接続します。外向きのルートや NAT は作りません。
- `security.tf` は CloudFront が VPC Origin 作成時に作る管理用 SG と VPC Link 専用 SG のみ、内部 ALB の TCP 80 に接続させます。VPC 全体の許可はありません。
- `alb.tf` は両経路で `X-Origin-Verify` を検証します。値が一致すると Lambda へ転送し、欠落・不一致の場合は ALB が 403 を返します。SG が許可した送信元なら、共有値を指定して直接アクセスできます。ALB までの内部区間は平文です。独自ドメイン、Route 53、証明書は使いません。
- `lambda.tf` と `lambda_function.py` は Lambda をローカルで ZIP 化し、ALB から受け取った method と path を JSON で返します。ヘッダーは返しません。ログ管理や S3 バケットは作成しないため、S3 の強制削除設定は不要です。

## EC2 から内部 ALB へ直接接続するテスト

`ec2.tf` に EC2、IAM、SG、SSM 用 VPC エンドポイントと出力をまとめています。Amazon Linux 2023（x86_64）の t3.nano を既存のプライベートサブネットに 1 台配置します。パブリック IP、SSH 鍵、EC2 への受信許可はありません。

SSM Agent は同じ AZ の `ssm` と `ssmmessages` に HTTPS で接続します。プライベート DNS のため `vpc.tf` で DNS ホスト名を有効化します。EC2 と EBS のほか、2 つのインターフェイスエンドポイントにも料金がかかります。EC2 停止中もエンドポイントの時間料金は続きます。

1. 初回 apply 後、手元で `terraform output -raw ssm_command` の表示内容を実行します。AWS CLI と Session Manager プラグインが必要です。EC2 コンソールの「接続」→「セッションマネージャー」からも接続できます。
2. 手元で `terraform output -raw curl_command` を表示し、その curl コマンドを EC2 内で実行します。初期状態は ALB の SG が通信を遮断するため、約 5 秒で接続タイムアウトになる想定です。
3. `ec2.tf` の `alb_from_curl` を囲む `/*` と `*/` の 2 行だけを外し、手元で `terraform apply` を実行します。テスト EC2 の SG から ALB の TCP 80 だけを許可します。同じ curl を再実行すると、今度はヘッダーがないため ALB が 403 を返します。
4. 手元の端末で次のコマンドを実行し、ALB の URL と共有値を確認します。共有値は画面に表示されるため、取り扱いに注意してください。

```bash
terraform output -raw curl_command
terraform console <<< 'nonsensitive(local.token)'
```

5. EC2 の Bash で次を実行します。最初の入力には curl コマンド末尾の URL（http:// から /other まで）、次の入力には引用符を除いた共有値を貼り付けます。

```bash
read -r -p 'ALB URL > ' URL
# 不正な値なら 403
curl -i --connect-timeout 5 -H 'X-Origin-Verify: invalid' "$URL"

# 正しい値なら 200 と Lambda の JSON 応答
read -rs -p 'X-Origin-Verify > ' TOKEN
echo
printf 'X-Origin-Verify: %s\n' "$TOKEN" | curl -i --connect-timeout 5 -H @- "$URL"
unset TOKEN
```

6. `alb_from_curl` の前後にコメント記号を戻し、再度 `terraform apply` を実行します。EC2 からの新しい接続がタイムアウトすることを確認します。

## 確認手順

Terraform 1.17.1 で検証しました。`verify.tftest.hcl` は AWS をモックした plan テストです。

```bash
terraform init
terraform fmt -check
terraform validate
terraform test
```

以下は実際に AWS で試す場合の手順です。対象アカウントを確認してください。apply 後は ALB、WAF などに料金が発生します。

```bash
aws sts get-caller-identity
terraform plan
terraform apply
CF=$(terraform output -raw cloudfront_url)
API=$(terraform output -raw api_url)

# 両方の API パスと通常経路で Lambda の応答を確認
curl -i "$CF/test/123/v1/linux/dst"
curl -i "$CF/text/123/v1/src/a/b"
curl -i "$CF/other"

# 共有ヘッダーなしの直接呼び出しは WAF が 403 で拒否
curl -i "$API/test/123/v1/linux/dst"

# 同じパスを並列に呼び出し 429 の発生を確認
for i in {1..10}; do
  curl -sS -o /dev/null -w '%{http_code}\n' "$CF/test/123/v1/linux/dst" &
done
wait

# テスト後は作成したリソースを削除
terraform destroy
```

通常の 200 応答だけでは経路は判別できません。並列テストのパスを `/test/a/b/c/d/dst` に変更すると、API の流量制限を通らない場合と比較できます。
````

### alb.tf

```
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

# 両経路で同じ内部 ALB を使う。削除保護とアクセスログは既定の無効のまま。
resource "aws_lb" "internal" {
  name            = local.name
  internal        = true
  subnets         = local.subnet_ids
  security_groups = [aws_security_group.alb.id]
}

# SG を通過しても、下の許可ルールに一致しなければ ALB 自身が 403 を返す。
resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.internal.arn
  port              = local.alb_port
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

# VPC Origin と VPC Link の両経路で、共有ヘッダーが一致した場合だけ転送する。
resource "aws_lb_listener_rule" "allow_origin" {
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
```

### api.tf

```
# OpenAPI の定義が変わったら、新しいデプロイを作ってからステージを切り替える。
resource "aws_api_gateway_deployment" "test" {
  rest_api_id = aws_api_gateway_rest_api.test.id
  triggers = {
    redeploy = sha1(aws_api_gateway_rest_api.test.body)
  }
  lifecycle {
    create_before_destroy = true
  }
}

# WAF とメソッド別の流量制限を関連付けるテスト用ステージ。
resource "aws_api_gateway_stage" "test" {
  rest_api_id   = aws_api_gateway_rest_api.test.id
  deployment_id = aws_api_gateway_deployment.test.id
  stage_name    = "test"
}

# 共有ヘッダーなしで API に直接アクセスし、WAF の拒否を確認するための URL。
output "api_url" {
  value = aws_api_gateway_stage.test.invoke_url
}

# REST API のプライベート統合で ALB に直接接続するために VPC Link V2 を使う。
resource "aws_apigatewayv2_vpc_link" "api" {
  name               = local.name
  subnet_ids         = local.subnet_ids
  security_group_ids = [aws_security_group.link.id]
}

locals {
  # CloudFront の許可リストと API 定義・流量制限で共用する。
  http_methods = ["GET", "HEAD"]
  #http_methods = ["GET", "HEAD", "OPTIONS", "PUT", "POST", "PATCH", "DELETE"]

  # 各パスに対して毎秒の許容量とバーストの上限を同じ値にする。
  routes = {
    "/test/{id}/{version}/{os}/dst"     = { params = ["id", "version", "os"], limit = 1 }
    "/text/{id}/{version}/src/{proxy+}" = { params = ["id", "version", "proxy"], limit = 2 }
  }
}

# CloudFront から HTTPS で呼び出すリージョナル REST API。
# OpenAPI でパス・メソッド・統合をまとめ、同じ定義から流量制限を作る。
resource "aws_api_gateway_rest_api" "test" {
  name = local.name
  # 再インポート時に旧 ANY が残らないよう、定義全体を置き換える。
  put_rest_api_mode = "overwrite"
  endpoint_configuration {
    types = ["REGIONAL"]
  }

  body = jsonencode({
    openapi = "3.0.1"
    info    = { title = local.name, version = "1" }
    paths = {
      for path, route in local.routes : path => {
        # OpenAPI のキーは小文字、ALB への転送メソッドは大文字。
        for method in local.http_methods : lower(method) => {
          parameters = [
            for param in route.params : {
              name = param, in = "path", required = true, schema = { type = "string" }
            }
          ]
          responses = { default = { description = "ALB response" } }

          # 接続先は ALB の ARN。URI にはホスト名と転送するパスを指定。
          # 可変長の {proxy+} は統合先 URI では {proxy} と書く。
          "x-amazon-apigateway-integration" = {
            type              = "http_proxy"
            httpMethod        = method
            connectionType    = "VPC_LINK"
            connectionId      = aws_apigatewayv2_vpc_link.api.id
            integrationTarget = aws_lb.internal.arn
            uri               = "http://${aws_lb.internal.dns_name}${replace(path, "{proxy+}", "{proxy}")}"
            requestParameters = {
              for param in route.params : "integration.request.path.${param}" => "method.request.path.${param}"
            }
          }
        }
      }
    }
  })
}

# 2 パス × 7 メソッド。各組み合わせが独立した流量制限を持つ。
resource "aws_api_gateway_method_settings" "throttle" {
  for_each = {
    for pair in setproduct(keys(local.routes), local.http_methods) :
    "${pair[0]}/${pair[1]}" => {
      path   = pair[0]
      method = pair[1]
      limit  = local.routes[pair[0]].limit
    }
  }
  rest_api_id = aws_api_gateway_rest_api.test.id
  stage_name  = aws_api_gateway_stage.test.stage_name
  # UpdateStage はリソースパス全体を 1 要素として扱う。
  # 先頭を含む / を ~1 に変換し、メソッドとの区切りだけ / を残す。
  method_path = "${replace(each.value.path, "/", "~1")}/${each.value.method}"

  settings {
    throttling_rate_limit  = each.value.limit
    throttling_burst_limit = each.value.limit
  }
}
```

### cloudfront.tf

```
# 毎回オリジンに到達させる。Host は選択された転送先に合わせて生成する。
data "aws_cloudfront_cache_policy" "disabled" {
  name = "Managed-CachingDisabled"
}
data "aws_cloudfront_origin_request_policy" "forward" {
  name = "Managed-AllViewerExceptHostHeader"
}


# プライベート ALB に到達するための CloudFront 管理の接続。
resource "aws_cloudfront_vpc_origin" "alb" {
  depends_on = [aws_internet_gateway.test, aws_lb_listener.http]

  vpc_origin_endpoint_config {
    name                   = local.name
    arn                    = aws_lb.internal.arn
    http_port              = local.alb_port
    origin_protocol_policy = "http-only"

    # HTTP のみでもプロバイダーが要求する HTTPS 側の設定。
    https_port = 443
    origin_ssl_protocols {
      items    = ["TLSv1.2"]
      quantity = 1
    }
  }
}

# CloudFront の * は / も含むため、関数で階層数を判定する。
resource "aws_cloudfront_function" "route" {
  name    = local.name
  runtime = "cloudfront-js-2.0"
  publish = true
  code    = file("${path.module}/route.js")
}

resource "aws_cloudfront_distribution" "test" {
  enabled = true
  # 日本のエッジを含む最小の料金クラス。アクセス元は下の Geo 制限で指定する。
  price_class = "PriceClass_200"
  depends_on = [
    aws_wafv2_web_acl_association.api,
    aws_api_gateway_method_settings.throttle,
    aws_vpc_security_group_ingress_rule.alb,
    aws_vpc_security_group_egress_rule.link,
  ]

  # VPC Origin 経由では内部 ALB が直接このヘッダーを検証する。
  origin {
    origin_id   = "alb"
    domain_name = aws_lb.internal.dns_name
    custom_header {
      name  = local.header
      value = local.token
    }
    vpc_origin_config {
      vpc_origin_id = aws_cloudfront_vpc_origin.alb.id
    }
  }

  # API 経由ではステージ名を追加し、WAF と内部 ALB で同じ値を検証する。
  origin {
    origin_id   = "api"
    domain_name = split("/", aws_api_gateway_stage.test.invoke_url)[2]
    origin_path = "/${aws_api_gateway_stage.test.stage_name}"
    custom_header {
      name  = local.header
      value = local.token
    }
    custom_origin_config {
      http_port              = 80
      https_port             = 443
      origin_protocol_policy = "https-only"
      origin_ssl_protocols   = ["TLSv1.2"]
    }
  }

  default_cache_behavior {
    target_origin_id         = "alb"
    viewer_protocol_policy   = "https-only"
    allowed_methods          = local.http_methods
    cached_methods           = ["GET", "HEAD"]
    cache_policy_id          = data.aws_cloudfront_cache_policy.disabled.id
    origin_request_policy_id = data.aws_cloudfront_origin_request_policy.forward.id
    function_association {
      event_type   = "viewer-request"
      function_arn = aws_cloudfront_function.route.arn
    }
  }

  # 標準ドメインの証明書を使い、日本からのアクセスだけを許可する。
  viewer_certificate {
    cloudfront_default_certificate = true
  }
  restrictions {
    geo_restriction {
      restriction_type = "whitelist"
      locations        = ["JP"]
    }
  }
}

output "cloudfront_url" {
  value = "https://${aws_cloudfront_distribution.test.domain_name}"
}
```

### commands.md

````
```
curl https://d2v9w0uaps17h5.cloudfront.net
curl -sI https://d2v9w0uaps17h5.cloudfront.net

curl https://d2v9w0uaps17h5.cloudfront.net/test
curl -sI https://d2v9w0uaps17h5.cloudfront.net/test

curl https://d2v9w0uaps17h5.cloudfront.net/test/1/2/3/dst
curl -sI https://d2v9w0uaps17h5.cloudfront.net/test/1/2/3/dst

curl https://d2v9w0uaps17h5.cloudfront.net/text/1/2/src/haha
curl -sI https://d2v9w0uaps17h5.cloudfront.net/text/1/2/src/haha
```

```
curl https://w0s05jmrkc.execute-api.ap-northeast-1.amazonaws.com/test/test/1/2/3/dst

curl -H 'x-origin-verify: 571b06d0e9ac7f106fd9f5c710e8268c61ee303ab623b8a0c00da49ea673b629' \
https://w0s05jmrkc.execute-api.ap-northeast-1.amazonaws.com/test/test/1/2/3/dst
```

# 検証

### 流量制限

- 対象パス

```
for i in {1..10}; do
  curl -sS -w " HTTP %{http_code} (${i}: %{time_total}s)\n" \
    "https://d2v9w0uaps17h5.cloudfront.net/test/1/2/3/dst" &
done
wait

for i in {1..10}; do
  sleep 0.1
  curl -sS -w " HTTP %{http_code} (${i}: %{time_total}s)\n" \
    "https://d2v9w0uaps17h5.cloudfront.net/test/1/2/3/dst" &
done
wait
```

- 非対称パス

```
for i in {1..10}; do
  curl -sS -w " HTTP %{http_code} (${i}: %{time_total}s)\n" \
    "https://d2v9w0uaps17h5.cloudfront.net/test/1/2/3/4/dst" &
done
wait

for i in {1..10}; do
  sleep 0.1
  curl -sS -w " HTTP %{http_code} (${i}: %{time_total}s)\n" \
    "https://d2v9w0uaps17h5.cloudfront.net/test/1/2/3/4/dst" &
done
wait
```

### CloudFrontからアクセス

- CloudFront > ALB

```
curl https://d2v9w0uaps17h5.cloudfront.net
curl -sI https://d2v9w0uaps17h5.cloudfront.net

curl https://d2v9w0uaps17h5.cloudfront.net/test
curl -sI https://d2v9w0uaps17h5.cloudfront.net/test
```

- CloudFront > API Gateway > ALB

```
curl https://d2v9w0uaps17h5.cloudfront.net/test/1/2/3/dst
curl -sI https://d2v9w0uaps17h5.cloudfront.net/test/1/2/3/dst

curl https://d2v9w0uaps17h5.cloudfront.net/text/1/2/src/haha
curl -sI https://d2v9w0uaps17h5.cloudfront.net/text/1/2/src/haha
```

### API Gatewayからアクセス

- Without header

```
curl -sI https://w0s05jmrkc.execute-api.ap-northeast-1.amazonaws.com/test/test/1/2/3/dst
```

- With header

```
curl -sI -H 'x-origin-verify: 571b06d0e9ac7f106fd9f5c710e8268c61ee303ab623b8a0c00da49ea673b629' \
https://w0s05jmrkc.execute-api.ap-northeast-1.amazonaws.com/test/test/1/2/3/dst
```

### ALBへアクセス

- 端末：EC2

```
aws ssm start-session --region ap-northeast-1 --target i-0d34c0e42dfa486c3
```

- Without header

```
curl http://internal-apigw-cf-alb-test-1512498107.ap-northeast-1.elb.amazonaws.com/test
```

- With header

```
curl -sI -H 'x-origin-verify: 571b06d0e9ac7f106fd9f5c710e8268c61ee303ab623b8a0c00da49ea673b629' \
http://internal-apigw-cf-alb-test-1512498107.ap-northeast-1.elb.amazonaws.com/test
```
````

### ec2.tf

```
# curl 用 EC2 と SSM の接続先を同じ既存サブネットに置く。
# テストは 1 台だけなので、各エンドポイントの配置も 1 AZ に限定する。
locals {
  curl_subnet_id = aws_subnet.private["apne1-az1"].id
}

# 標準版 Amazon Linux 2023。SSM Agent と curl を使い、起動時のダウンロードを避ける。
data "aws_ssm_parameter" "curl_ami" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}

# EC2 に Session Manager の接続権限を渡す。SSH 鍵や固定の認証情報は使わない。
resource "aws_iam_role" "curl" {
  name = "${local.name}-curl"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "curl" {
  role       = aws_iam_role.curl.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "curl" {
  name = "${local.name}-curl"
  role = aws_iam_role.curl.name
}

# SSM Agent が接続を開始するので、EC2 側には受信ルールを作らない。
resource "aws_security_group" "curl" {
  name   = "${local.name}-curl"
  vpc_id = local.vpc_id
}

# エンドポイント側はテスト EC2 からの HTTPS だけを受け付ける。
resource "aws_security_group" "ssm" {
  name   = "${local.name}-ssm"
  vpc_id = local.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "ssm" {
  security_group_id            = aws_security_group.ssm.id
  referenced_security_group_id = aws_security_group.curl.id
  ip_protocol                  = "tcp"
  from_port                    = 443
  to_port                      = 443
}

# EC2 の送信先は SSM 用エンドポイントと内部 ALB に限定する。
resource "aws_vpc_security_group_egress_rule" "curl_ssm" {
  security_group_id            = aws_security_group.curl.id
  referenced_security_group_id = aws_security_group.ssm.id
  ip_protocol                  = "tcp"
  from_port                    = 443
  to_port                      = 443
}

resource "aws_vpc_security_group_egress_rule" "curl_alb" {
  security_group_id            = aws_security_group.curl.id
  referenced_security_group_id = aws_security_group.alb.id
  ip_protocol                  = "tcp"
  from_port                    = local.alb_port
  to_port                      = local.alb_port
}

# ssm は管理ノードの登録用、ssmmessages はセッションの通信用。
# 標準のサービス名を VPC 内のプライベート IP に解決する。
resource "aws_vpc_endpoint" "ssm" {
  for_each            = toset(["ssm", "ssmmessages"])
  vpc_id              = local.vpc_id
  service_name        = "com.amazonaws.ap-northeast-1.${each.key}"
  vpc_endpoint_type   = "Interface"
  private_dns_enabled = true
  subnet_ids          = [local.curl_subnet_id]
  security_group_ids  = [aws_security_group.ssm.id]
}

resource "aws_instance" "curl" {
  ami                         = data.aws_ssm_parameter.curl_ami.value
  instance_type               = "t3.nano"
  subnet_id                   = local.curl_subnet_id
  associate_public_ip_address = false
  vpc_security_group_ids      = [aws_security_group.curl.id]
  iam_instance_profile        = aws_iam_instance_profile.curl.name
  tags                        = { Name = "${local.name}-curl" }

  # CPU クレジット超過料金を避け、メタデータ取得は IMDSv2 に限定する。
  credit_specification {
    cpu_credits = "standard"
  }
  metadata_options {
    http_tokens = "required"
  }

  # 初回起動時に SSM Agent が登録できるよう、接続経路と権限を先に用意する。
  depends_on = [
    aws_iam_role_policy_attachment.curl,
    aws_vpc_endpoint.ssm,
    aws_vpc_security_group_ingress_rule.ssm,
    aws_vpc_security_group_egress_rule.curl_ssm,
  ]
}

# ALB への接続を許可する間だけ、下の /* と */ の 2 行を外して apply する。
# テスト終了後は再びコメントアウトして apply し、この許可だけを削除する。

resource "aws_vpc_security_group_ingress_rule" "alb_from_curl" {
  security_group_id            = aws_security_group.alb.id
  referenced_security_group_id = aws_security_group.curl.id
  ip_protocol                  = "tcp"
  from_port                    = local.alb_port
  to_port                      = local.alb_port
}


# ssm_command は手元の端末で、curl_command は Session Manager 内で実行する。
output "ssm_command" {
  value = "aws ssm start-session --region ap-northeast-1 --target ${aws_instance.curl.id}"
}

output "curl_command" {
  value = "curl -i --connect-timeout 5 --max-time 10 http://${aws_lb.internal.dns_name}/other"
}
```

### lambda.tf

```
# このターゲットグループからの呼び出しだけを許可する。
resource "aws_lambda_permission" "alb" {
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.test.function_name
  principal     = "elasticloadbalancing.amazonaws.com"
  source_arn    = aws_lb_target_group.lambda.arn
}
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

```

### lambda_function.py

```
import json


def handler(event, context):
    # ALB が受け取ったメソッドとパスだけを返し、検証用ヘッダーは公開しない。
    body = {"method": event["httpMethod"], "path": event["path"]}
    return {
        "statusCode": 200,
        "isBase64Encoded": False,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps(body),
    }
```

### providers.tf

```
# Terraform Registry の公式プロバイダー。archive はローカルで ZIP を作る。
terraform {
  required_providers {
    random = {
      source  = "hashicorp/random"
      version = "~> 3.9"
    }
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.75"
    }
    archive = {
      source  = "hashicorp/archive"
      version = "~> 2.8"
    }
  }
}

# CloudFront の両オリジン、WAF、内部 ALB で同じ値を使う。
resource "random_id" "origin" {
  byte_length = 32
}

locals {
  # WAF の単一ヘッダー指定は小文字。HTTP のヘッダー名は大小文字を区別しない。
  header = "x-origin-verify"
  token  = sensitive(random_id.origin.hex)
}

provider "aws" {
  region = "ap-northeast-1"
}

locals {
  name       = "apigw-cf-alb-test"
  alb_port   = 80
  vpc_id     = aws_vpc.test.id
  subnet_ids = [for subnet in aws_subnet.private : subnet.id]
}
```

### route.js

```
import cf from 'cloudfront';

function handler(event) {
    var request = event.request;
    // id、version、os は空でない 1 階層。dst の後ろに追加の階層は許可しない。
    var dst = /^\/test\/[^/]+\/[^/]+\/[^/]+\/dst$/;
    // src の後ろだけは REST API の {proxy+} に合わせて 1 階層以上を許可。
    var src = /^\/text\/[^/]+\/[^/]+\/src\/[^/]+(?:\/[^/]+)*$/;

    // エンコードされた区切り文字や相対パスで階層の判定が変わるのを避ける。
    var ambiguous = /%2f|%5c|\x5c|(?:^|\/)(?:\.|%2e){1,2}(?:\/|$)/i;
    if (!ambiguous.test(request.uri) && (dst.test(request.uri) || src.test(request.uri))) {
        cf.selectRequestOriginById('api');
    }
    // その他は既定の VPC Origin に送る。メソッドや URI は変更しない。
    return request;
}
```

### security.tf

```
# ALB の受信許可は下の 2 ルールだけ。Lambda ターゲット用の送信ルールは不要。
resource "aws_security_group" "alb" {
  name   = "${local.name}-alb"
  vpc_id = local.vpc_id
}

# VPC Link のネットワークインターフェイス専用。ALB にのみ接続できる。
resource "aws_security_group" "link" {
  name   = "${local.name}-link"
  vpc_id = local.vpc_id
}

resource "aws_vpc_security_group_egress_rule" "link" {
  security_group_id            = aws_security_group.link.id
  referenced_security_group_id = aws_security_group.alb.id
  ip_protocol                  = "tcp"
  from_port                    = aws_lb_listener.http.port
  to_port                      = aws_lb_listener.http.port
}

# VPC Origin の作成時に CloudFront が自動作成する SG を参照する。
# 作成前の検索を避けるため、VPC Origin への依存を明示する。
data "aws_security_group" "cloudfront" {
  vpc_id = local.vpc_id
  filter {
    name   = "group-name"
    values = ["CloudFront-VPCOrigins-Service-SG*"]
  }
  depends_on = [aws_cloudfront_vpc_origin.alb]
}

# キーは plan 時に確定させ、SG の ID は作成後に取得する。
resource "aws_vpc_security_group_ingress_rule" "alb" {
  for_each = {
    cloudfront = data.aws_security_group.cloudfront.id
    link       = aws_security_group.link.id
  }
  security_group_id            = aws_security_group.alb.id
  referenced_security_group_id = each.value
  ip_protocol                  = "tcp"
  from_port                    = aws_lb_listener.http.port
  to_port                      = aws_lb_listener.http.port
}
```

### vpc.tf

```
# ALB と VPC Link が共用するテスト専用の VPC。
resource "aws_vpc" "test" {
  cidr_block = "10.0.0.0/16"
  # SSM のインターフェイスエンドポイントでプライベート DNS を使うために必要。
  enable_dns_hostnames = true
  tags                 = { Name = local.name }
}

# VPC Origin の前提条件。サブネットから IGW へのルートは作成しない。
resource "aws_internet_gateway" "test" {
  vpc_id = local.vpc_id
}

# 東京で VPC Link V2 が利用できる 2 AZ に /24 を 1 つずつ割り当てる。
# VPC のメインルートテーブルをそのまま使い、外向き通信は設定しない。
resource "aws_subnet" "private" {
  for_each = { apne1-az1 = 0, apne1-az2 = 1 }

  vpc_id               = local.vpc_id
  availability_zone_id = each.key
  cidr_block           = cidrsubnet(aws_vpc.test.cidr_block, 8, each.value)
  tags                 = { Name = "${local.name}-${each.key}" }
}
```

### waf.tf

```
# CloudFront からのヘッダーを REST API ステージで検証する。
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
