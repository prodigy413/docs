### README.md

````
# apigw-cf-alb-test

[構成図](apigateway.webp) に沿って、すべての GET と HEAD を同じ経路で Lambda に転送します。

CloudFront → WAF 付き API Gateway（REST API、test ステージ）→ VPC Link V2 → HTTPS（443）→ 内部 ALB → Lambda

## 経路と流量制限

CloudFront は日本（JP）からの HTTPS のみ許可し、`PriceClass_200` を使用します。キャッシュを無効にし、全パスを HTTPS で API Gateway に転送します。

| パス | 毎秒の目安（各メソッド） | バースト（各メソッド） |
|---|---:|---:|
| `/test/{id}/{version}/{os}/dst` | 1 | 1 |
| `/text/{id}/{version}/src/{proxy+}` | 2 | 2 |
| その他（ルートを含む） | 個別設定なし | 個別設定なし |

- `api.tf` は中間パスも明示し、可変長の `{proxy+}` で下位のパスを受け取ります。`/text/a/v1/src/x/y` は流量制限の対象です。`/text/a/v1/src`、`/test/a/b/c/d/dst`、`/test/a/b/c/dst/extra` も Lambda に届きますが、個別の制限はありません。AWS の共通クォータは適用されます。
- `api.tf` で 2 パス × 2 メソッドの計 4 件に個別の制限を設定します。例えば dst の GET と HEAD はそれぞれ毎秒 1 件です。同じパス定義・メソッド内では異なる ID 間で枠を共有します。制限はベストエフォートで、超過時には 429 が返る場合があります。
- `providers.tf` で X-Origin-Verify の値を自動生成し、`cloudfront.tf` の API オリジンに設定します。`waf.tf` は REST API の test ステージで完全一致だけを許可し、欠落・不一致は 403 にします。値が残る Terraform state は公開しないでください。

## ネットワークと転送先

- `vpc.tf` は新規 VPC（10.0.0.0/16）に 10.0.0.0/24 と 10.0.1.0/24 を別々の AZ に作成します。外向きのルート、IGW、NAT は作りません。
- `security.tf` は VPC Link 専用 SG から内部 ALB への TCP 443 だけを許可します。既存の許可ルールは moved ブロックで引き継ぎます。
- `alb.tf` は HTTPS リスナーで受け付けたリクエストを Lambda に転送します。共有ヘッダーの検証は API Gateway の WAF で行います。
- `lambda.tf` と `lambda_function.py` は Lambda をローカルで ZIP 化し、ALB から受け取った method と path を JSON で返します。ヘッダーは返しません。ログ管理や S3 バケットは作成しないため、S3 の強制削除設定は不要です。

## 内部 ALB の自己署名証明書

Terraform 1.11 以上を使用し、実行前にこのディレクトリに `alb.crt` と対応する `alb.key` を用意します。秘密鍵は Git に登録しないでください。証明書の作成例は [commands.md](commands.md) にあります。

- `alb.tf` は apply 時に証明書を ACM にインポートし、ALB の HTTPS リスナーに設定します。秘密鍵は書き込み専用の `private_key_wo` で渡します。更新時は証明書と鍵を一緒に差し替えて apply してください。証明書のハッシュから鍵のバージョンを決めています。
- `api.tf` は ALB の ARN を接続先に指定し、統合 URI には証明書の SAN と一致する `https://apigw.test.com:443` を使用します。検証用の自己署名証明書を使うため `insecureSkipVerification = true` で発行元の信頼性の確認を省略します。ホスト名と有効期限の検証は残ります。

## EC2 から内部 ALB へ直接接続するテスト

`ec2.tf` に EC2、IAM、SG、SSM 用 VPC エンドポイントと出力をまとめています。Amazon Linux 2023（x86_64）の t3.nano を既存のプライベートサブネットに 1 台配置します。パブリック IP、SSH 鍵、EC2 への受信許可はありません。

SSM Agent は同じ AZ の `ssm` と `ssmmessages` に HTTPS で接続します。プライベート DNS のため `vpc.tf` で DNS ホスト名を有効化します。EC2 と EBS のほか、2 つのインターフェイスエンドポイントにも料金がかかります。EC2 停止中もエンドポイントの時間料金は続きます。

1. 初回 apply 後、手元で `terraform output -raw ssm_command` の表示内容を実行します。AWS CLI と Session Manager プラグインが必要です。EC2 コンソールの「接続」→「セッションマネージャー」からも接続できます。
2. 手元で `terraform output -raw curl_command` を表示し、その curl コマンドを EC2 内で実行します。直接接続用の curl は `-k` で証明書検証を省略するため、疎通確認専用です。初期状態は ALB の SG が通信を遮断するため、約 5 秒で接続タイムアウトになる想定です。
3. `ec2.tf` の `alb_from_curl` を囲む `/*` と `*/` の 2 行だけを外し、手元で `terraform apply` を実行します。テスト EC2 の SG から ALB の TCP 443 だけを許可します。同じ curl をヘッダーなしで再実行し、HTTP 200 と Lambda の JSON 応答を確認します。
4. `alb_from_curl` の前後にコメント記号を戻し、再度 `terraform apply` を実行します。EC2 からの新しい接続がタイムアウトすることを確認します。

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

# 個別制限のある 2 パスと、制限のないルート・途中の階層・下位パスを確認
curl -i "$CF/test/123/v1/linux/dst"
curl -i "$CF/text/123/v1/src/a/b"
curl -i "$CF/"
curl -i "$CF/other"
curl -i "$CF/test"
curl -i "$CF/test/a/b/c/d/dst"
curl -i "$CF/test/a/b/c/dst/extra"
curl -i "$CF/text/a/v1/other"
curl -I "$CF/other"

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

並列テストのパスを `/test/a/b/c/d/dst` に変更すると、API の流量制限を通らない場合と比較できます。
````

### alb.crt

```
-----BEGIN CERTIFICATE-----
MIIDPjCCAiagAwIBAgIUdy+tPh0WzNu/VPQC6CbzLBpweGMwDQYJKoZIhvcNAQEL
BQAwGTEXMBUGA1UEAwwOYXBpZ3cudGVzdC5jb20wHhcNMjYxMjIzMTMzMTUyWhcN
MjcxMjIzMTMzMTUyWjAZMRcwFQYDVQQDDA5hcGlndy50ZXN0LmNvbTCCASIwDQYJ
KoZIhvcNAQEBBQADggEPADCCAQoCggEBAKuCzFGnXCYw1lgT2hfb/93DavEDXXqE
9Ace5vCFNV7fcoGjM7Rp29PBydLYR0N1PnvrIWNAIx7OM2m6TZ5GOlhQL9a4CvF1
04LVMZOSqCGRi9O7eSxdbQUaCxF/grr42vdeAaHZFklJE1aG6QFUcAuz9CrlFHWm
9nFrURaVvAcp5JrA+gGeKpDuY79nws+PYP1sXsBe8QfgJ4Z8FzNo9pka4Wh8nkeN
3LabBnl+XrIfHYXkGoTsrpwJc7bLI8p6zDjHSDGswF9XJgUv/ssfacXlLpuqOoqi
I2RlA7tIJNQ6TT0K4zN5aDNjHdL0JtFm6Dft8pyEYH5so9XtGjK4ju8CAwEAAaN+
MHwwHQYDVR0OBBYEFKaJLS7XVtASNFuQwyAhCD2BgFBuMB8GA1UdIwQYMBaAFKaJ
LS7XVtASNFuQwyAhCD2BgFBuMBkGA1UdEQQSMBCCDmFwaWd3LnRlc3QuY29tMA8G
A1UdEwEB/wQFMAMBAf8wDgYDVR0PAQH/BAQDAgKkMA0GCSqGSIb3DQEBCwUAA4IB
AQCLNFCXlm0vJuptRLDdBOuD0I1H5SZZ1vxWttymSf68pKqQmWOuIexC5qYG+a2g
so5aV7zmQJDwF+Iv7cDqPaj6fhyoSheJqP4K8x2DpR5aLgzL3zMNJJKOMvMVvs5i
L5ANHuYqaRwZ+0wgtCpEJ5E09jekT61ScrLRrazDDwVjVzteONUcD1LZ2aMFPEQM
JPxnrsQQns3GdVQp8AkheLchgY9mEROflzyEa+Alb5ZnefKyhnIe9NxtdOGDo81+
S14VARF39jPGkrIY5MwJFHVbEE9OpEocvI+em8qScKGE0Aszhe8RE7YQNGSJmDAS
sKLqoPMk79JtE1Hz6SXt0DtT
-----END CERTIFICATE-----
```

### alb.key

```
-----BEGIN PRIVATE KEY-----
MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQCrgsxRp1wmMNZY
E9oX2//dw2rxA116hPQHHubwhTVe33KBozO0advTwcnS2EdDdT576yFjQCMezjNp
uk2eRjpYUC/WuArxddOC1TGTkqghkYvTu3ksXW0FGgsRf4K6+Nr3XgGh2RZJSRNW
hukBVHALs/Qq5RR1pvZxa1EWlbwHKeSawPoBniqQ7mO/Z8LPj2D9bF7AXvEH4CeG
fBczaPaZGuFofJ5Hjdy2mwZ5fl6yHx2F5BqE7K6cCXO2yyPKesw4x0gxrMBfVyYF
L/7LH2nF5S6bqjqKoiNkZQO7SCTUOk09CuMzeWgzYx3S9CbRZug37fKchGB+bKPV
7RoyuI7vAgMBAAECggEAB5HXy7jLv+HC7BNAOnJayiJgW2/PFeO9U30hKzdt4hiR
mLgnxYwwiBmS+0vRZWBM2DJKAHPpuOfX7BAtcdFerNwpKFxqGzsckTcwn3dHFWgz
mC47jGI5OBLsryKGFhN6spVDFC4dJjHj+RsuOIFOCq4wFh6TNxgd42adpxYHvPch
WnPwGfy3mXGWxy2ExE7Kws3qmTCiYwbkNc3hoBcXtuFuao5BsvASpPTw//oegK0r
+k5SglnxXMeJhb8zKtS8VcEy+4mzUKY7MnsPQuwsF2vW3K4x0SxYcToVPnAyKgYh
AiKKS72pWwrrgT8aI109U271VcPmxq/TE9g0Suh8cQKBgQDdDjI3bbgPEDMhKAdZ
9zMHaAYi4UpzqaZzRcqwXOV+UHR+mJhlS4tjLPavRzAtZLZnypRq1FZycmwVnLfR
/9yHEf5EcRvoH38denO+2qfwU2JjJnCUC6XM5GjQH/g1/425ZE6af/baJXwX70Rp
MDF42hWI/k0cjfamGo3Es+qyEQKBgQDGn5rKug95ylnL+KlMUVdujPnHp7500CaQ
7AezOFYVjyGO7s8Az5m43DWUq5c194tB4YTONWR59qUVxLFlhnppN9HBcPCICHrl
TFxsBCo1YP4723Fz7WGIaQQUwspqGTHziomIWwJNj35F/xG5yGIGS886g4LBm7Vs
96nXw64w/wKBgFhOB3lk9xXtXr9sAiPKQDRBNdJRNTCnILsDskhpk7O16BN6WcZ9
Ox1PJOw3/+LiTIuBvXA/ipkFZG/tvvDAyROb+HrWxFMh4eGgvQQMzPGQHcmF3YsG
bCFBTS121+yaPb9FdrD5VV8ngj79cdKjUd/5HokvLRavD0yjZuahCKxBAoGBALib
P1OM+zVHTY623yN/trOZc86NqgcIL9AikEWS5u/CyH4Al4U5brbSdTppAXG3Ukc5
RCYkme6Bv44r8nVaOAvzRZF1VxoYR6E3B++dL13NeH5Jx3jn+O7ALHrfUSKrqDGj
YZDKhalw5PxJxj/WbsVLUKAh+zXXcxiEV+eiiBQhAoGANKhnPqjTnd6Mahh9TNW4
f0lBrNnbczSOyZDcwqvwbA7+jY7VIkuuNEYMRogL25vSZQFzEuz4g0DGoXnbIwq7
uXxIK9YelG8I7i3j+h0KN6sEH3Qhrk70gMjZE/9QmmyXnfbIOHZt2VOQ93MtPhCC
eQjk075UZcvHdTt4hrxt3BM=
-----END PRIVATE KEY-----
```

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

# VPC Link の接続先となる内部 ALB。削除保護とアクセスログは既定の無効のまま。
resource "aws_lb" "internal" {
  name            = local.name
  internal        = true
  subnets         = local.subnet_ids
  security_groups = [aws_security_group.alb.id]
}

# 自己署名証明書を ACM にインポート。秘密鍵は state に保存しない。
# 証明書の差し替え時に対応する鍵も再送する。
resource "aws_acm_certificate" "alb" {
  certificate_body       = file("${path.module}/alb.crt")
  private_key_wo         = file("${path.module}/alb.key")
  private_key_wo_version = parseint(substr(filesha256("${path.module}/alb.crt"), 0, 12), 16)

  lifecycle {
    create_before_destroy = true
  }
}

# 送信元を SG で制限し、受け付けたリクエストは Lambda に転送する。
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.internal.arn
  port              = local.alb_port
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-2021-06"
  certificate_arn   = aws_acm_certificate.alb.arn

  default_action {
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

  # 個別制限はこの 2 パスだけ。値は毎秒のレートとバーストに共用する。
  limits = {
    "/test/{id}/{version}/{os}/dst"     = 1
    "/text/{id}/{version}/src/{proxy+}" = 2
  }

  # 明示した子リソースは親の {proxy+} より優先される。
  # 中間パスにもメソッドを定義し、固定名の子と並ぶ位置で残りを受け付ける。
  paths = setunion(keys(local.limits), [
    "/",
    "/{proxy+}",
    "/test",
    "/test/{id}",
    "/test/{id}/{version}",
    "/test/{id}/{version}/{os}",
    "/test/{id}/{version}/{os}/{proxy+}",
    "/test/{id}/{version}/{os}/dst/{proxy+}",
    "/text",
    "/text/{id}",
    "/text/{id}/{version}",
    "/text/{id}/{version}/{proxy+}",
    "/text/{id}/{version}/src",
  ])

  # {id} や {proxy+} からパラメーター名を取り出して ALB へのパスを復元する。
  route_params = {
    for path in local.paths : path => flatten(regexall("[{]([a-z]+)[+]?[}]", path))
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
      for path, params in local.route_params : path => {
        # OpenAPI のキーは小文字、ALB への転送メソッドは大文字。
        for method in local.http_methods : lower(method) => {
          parameters = [
            for param in params : {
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
            uri               = "https://${local.alb_hostname}:${local.alb_port}${replace(path, "{proxy+}", "{proxy}")}"
            # 自己署名証明書用。URI のホスト名は証明書の SAN に合わせる。
            tlsConfig = { insecureSkipVerification = true }
            requestParameters = {
              for param in params : "integration.request.path.${param}" => "method.request.path.${param}"
            }
          }
        }
      }
    }
  })
}

# 対象の 2 パス × GET・HEAD。各組み合わせが独立した流量制限を持つ。
resource "aws_api_gateway_method_settings" "throttle" {
  for_each = {
    for pair in setproduct(keys(local.limits), local.http_methods) :
    "${pair[0]}/${pair[1]}" => {
      path   = pair[0]
      method = pair[1]
      limit  = local.limits[pair[0]]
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

resource "aws_cloudfront_distribution" "test" {
  enabled = true
  # 日本のエッジを含む最小の料金クラス。アクセス元は下の Geo 制限で指定する。
  price_class = "PriceClass_200"
  depends_on = [
    aws_wafv2_web_acl_association.api,
    aws_api_gateway_method_settings.throttle,
    aws_vpc_security_group_ingress_rule.from_link,
    aws_vpc_security_group_egress_rule.link,
  ]

  # 全パスにステージ名と WAF 検証用ヘッダーを付けて REST API に送る。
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
    target_origin_id         = "api"
    viewer_protocol_policy   = "https-only"
    allowed_methods          = local.http_methods
    cached_methods           = ["GET", "HEAD"]
    cache_policy_id          = data.aws_cloudfront_cache_policy.disabled.id
    origin_request_policy_id = data.aws_cloudfront_origin_request_policy.forward.id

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
curl https://dd5m4nu2lbyar.cloudfront.net
curl -sI https://dd5m4nu2lbyar.cloudfront.net

curl https://dd5m4nu2lbyar.cloudfront.net/test
curl -sI https://dd5m4nu2lbyar.cloudfront.net/test

curl https://dd5m4nu2lbyar.cloudfront.net/test/1/2/3/dst
curl -sI https://dd5m4nu2lbyar.cloudfront.net/test/1/2/3/dst

curl https://dd5m4nu2lbyar.cloudfront.net/text/1/2/src/haha
curl -sI https://dd5m4nu2lbyar.cloudfront.net/text/1/2/src/haha
```

```
curl https://fz47g5z15i.execute-api.ap-northeast-1.amazonaws.com/test/test/test/1/2/3/dst

curl -H 'x-origin-verify: 9416d662a7aecb50fb99c9fdc74e5e3828d69bb95e08bc4494e2def2056e555f' \
https://fz47g5z15i.execute-api.ap-northeast-1.amazonaws.com/test/test/test/1/2/3/dst
```

# 検証

### 流量制限

- 対象パス

```
for i in {1..10}; do
  curl -sS -w " HTTP %{http_code} (${i}: %{time_total}s)\n" \
    "https://dd5m4nu2lbyar.cloudfront.net/test/1/2/3/dst" &
done
wait

for i in {1..10}; do
  sleep 0.1
  curl -sS -w " HTTP %{http_code} (${i}: %{time_total}s)\n" \
    "https://dd5m4nu2lbyar.cloudfront.net/test/1/2/3/dst" &
done
wait
```

- 非対称パス

```
for i in {1..10}; do
  curl -sS -w " HTTP %{http_code} (${i}: %{time_total}s)\n" \
    "https://dd5m4nu2lbyar.cloudfront.net/test/1/2/3/4/dst" &
done
wait

for i in {1..10}; do
  sleep 0.1
  curl -sS -w " HTTP %{http_code} (${i}: %{time_total}s)\n" \
    "https://dd5m4nu2lbyar.cloudfront.net/test/1/2/3/4/dst" &
done
wait
```

### CloudFrontからアクセス

- CloudFront > ALB

```
curl https://dd5m4nu2lbyar.cloudfront.net
curl -sI https://dd5m4nu2lbyar.cloudfront.net

curl https://dd5m4nu2lbyar.cloudfront.net/test
curl -sI https://dd5m4nu2lbyar.cloudfront.net/test
```

- CloudFront > API Gateway > ALB

```
curl https://dd5m4nu2lbyar.cloudfront.net/test/1/2/3/dst
curl -sI https://dd5m4nu2lbyar.cloudfront.net/test/1/2/3/dst

curl https://dd5m4nu2lbyar.cloudfront.net/text/1/2/src/haha
curl -sI https://dd5m4nu2lbyar.cloudfront.net/text/1/2/src/haha
```

### API Gatewayからアクセス

- Without header

```
curl -sI https://fz47g5z15i.execute-api.ap-northeast-1.amazonaws.com/test/test/test/1/2/3/dst
```

- With header

```
curl -sI -H 'x-origin-verify: 9416d662a7aecb50fb99c9fdc74e5e3828d69bb95e08bc4494e2def2056e555f' \
https://fz47g5z15i.execute-api.ap-northeast-1.amazonaws.com/test/test/test/1/2/3/dst
```

### ALBへアクセス

- EC2 からの疎通確認に限り、`-k` で証明書検証を省略します。接続先は今回の apply 後の `terraform output -raw curl_command` に合わせてください。

```
aws ssm start-session --region ap-northeast-1 --target i-0d34c0e42dfa486c3
```

- Without header

```
curl -ki https://internal-apigw-cf-alb-test-1512498107.ap-northeast-1.elb.amazonaws.com/test
```

- With header

```
curl -ksI -H 'x-origin-verify: 9416d662a7aecb50fb99c9fdc74e5e3828d69bb95e08bc4494e2def2056e555f' \
https://internal-apigw-cf-alb-test-1512498107.ap-northeast-1.elb.amazonaws.com/test
```

### 証明書作成

既存の証明書と秘密鍵を上書きするため、新規作成や更新時だけ実行します。

```
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout alb.key \
  -out alb.crt \
  -days 365 \
  -subj "/CN=apigw.test.com" \
  -addext "subjectAltName=DNS:apigw.test.com" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,digitalSignature,keyEncipherment,keyCertSign"
```



api_url = "https://fz47g5z15i.execute-api.ap-northeast-1.amazonaws.com/test"
cloudfront_url = "https://dd5m4nu2lbyar.cloudfront.net"
curl_command = "curl -ki --connect-timeout 5 --max-time 10 https://internal-apigw-cf-alb-test-1807433157.ap-northeast-1.elb.amazonaws.com/other"
ssm_command = "aws ssm start-session --region ap-northeast-1 --target i-0aa34bfa56c564c08"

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
  value = "curl -ki --connect-timeout 5 --max-time 10 https://${aws_lb.internal.dns_name}/other"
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
  required_version = ">= 1.11.0"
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

# CloudFront の API オリジンと WAF で同じ値を使う。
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
  name         = "apigw-cf-alb-test"
  alb_port     = 443
  alb_hostname = "apigw.test.com"
  vpc_id       = aws_vpc.test.id
  subnet_ids   = [for subnet in aws_subnet.private : subnet.id]
}
```

### security.tf

```
# ALB の受信許可はVPC Link の SG だけ。Lambda ターゲット用の送信ルールは不要。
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
  from_port                    = aws_lb_listener.https.port
  to_port                      = aws_lb_listener.https.port
}

# 既存の VPC Link 用ルールを単一リソースに移し、再作成を避ける。
moved {
  from = aws_vpc_security_group_ingress_rule.alb["link"]
  to   = aws_vpc_security_group_ingress_rule.from_link
}

resource "aws_vpc_security_group_ingress_rule" "from_link" {
  security_group_id            = aws_security_group.alb.id
  referenced_security_group_id = aws_security_group.link.id
  ip_protocol                  = "tcp"
  from_port                    = aws_lb_listener.https.port
  to_port                      = aws_lb_listener.https.port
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




















### README.md

````
# apigw-cf-alb-test

[構成図](apigateway.webp) に沿って、すべての GET と HEAD を同じ経路で Lambda に転送します。

CloudFront → API Gateway（REST API、test ステージ）→ VPC Link V2 → HTTPS（443）→ 内部 ALB → Lambda

## 経路と流量制限

CloudFront は日本（JP）からの HTTPS のみ許可し、`PriceClass_200` を使用します。キャッシュを無効にし、全パスを HTTPS で API Gateway に転送します。

| パス | 毎秒の目安（各メソッド） | バースト（各メソッド） |
|---|---:|---:|
| `/test/{id}/{version}/{os}/dst` | 1 | 1 |
| `/text/{id}/{version}/src/{proxy+}` | 2 | 2 |
| その他（ルートを含む） | 個別設定なし | 個別設定なし |

- `api.tf` は中間パスも明示し、可変長の `{proxy+}` で下位のパスを受け取ります。`/text/a/v1/src/x/y` は流量制限の対象です。`/text/a/v1/src`、`/test/a/b/c/d/dst`、`/test/a/b/c/dst/extra` も Lambda に届きますが、個別の制限はありません。AWS の共通クォータは適用されます。
- `api.tf` で 2 パス × 2 メソッドの計 4 件に個別の制限を設定します。例えば dst の GET と HEAD はそれぞれ毎秒 1 件です。同じパス定義・メソッド内では異なる ID 間で枠を共有します。制限はベストエフォートで、超過時には 429 が返る場合があります。
- CloudFront はオリジンへのリクエストに `Referer` を設定します。`api.tf` の OpenAPI 定義に含めたリソースポリシーは、`aws:Referer` が共有値と完全一致する場合だけ呼び出しを許可します。欠落・不一致は 403 になります。
- 共有値は `providers.tf` でランダムに生成します。値を知っている人は API を直接呼び出せるため、テスト専用です。Terraform state、API 定義、CloudFront 設定の取り扱いに注意してください。

## ネットワークと転送先

- `vpc.tf` は新規 VPC（10.0.0.0/16）に 10.0.0.0/24 と 10.0.1.0/24 を別々の AZ に作成します。外向きのルート、IGW、NAT は作りません。
- `security.tf` は VPC Link 専用 SG から内部 ALB への TCP 443 を許可します。テスト用 EC2 からの直接接続も `ec2.tf` で許可しています。既存の許可ルールは moved ブロックで引き継ぎます。
- `alb.tf` は HTTPS リスナーで受け付けたリクエストを Lambda に転送します。共有ヘッダーの検証は API Gateway のリソースポリシー で行います。
- `lambda.tf` と `lambda_function.py` は Lambda をローカルで ZIP 化し、ALB から受け取った method と path を JSON で返します。ヘッダーは返しません。ログ管理や S3 バケットは作成しないため、S3 の強制削除設定は不要です。

## 内部 ALB の自己署名証明書

Terraform 1.11 以上を使用し、実行前にこのディレクトリに `alb.crt` と対応する `alb.key` を用意します。秘密鍵は Git に登録しないでください。証明書の作成例は [commands.md](commands.md) にあります。

- `alb.tf` は apply 時に証明書を ACM にインポートし、ALB の HTTPS リスナーに設定します。秘密鍵は書き込み専用の `private_key_wo` で渡します。更新時は証明書と鍵を一緒に差し替えて apply してください。証明書のハッシュから鍵のバージョンを決めています。
- `api.tf` は ALB の ARN を接続先に指定し、統合 URI には証明書の SAN と一致する `https://apigw.test.com:443` を使用します。検証用の自己署名証明書を使うため `insecureSkipVerification = true` で発行元の信頼性の確認を省略します。ホスト名と有効期限の検証は残ります。

## EC2 から内部 ALB へ直接接続するテスト

`ec2.tf` に EC2、IAM、SG、SSM 用 VPC エンドポイントと出力をまとめています。Amazon Linux 2023（x86_64）の t3.nano を既存のプライベートサブネットに 1 台配置します。パブリック IP、SSH 鍵、EC2 への受信許可はありません。

SSM Agent は同じ AZ の `ssm` と `ssmmessages` に HTTPS で接続します。プライベート DNS のため `vpc.tf` で DNS ホスト名を有効化します。EC2 と EBS のほか、2 つのインターフェイスエンドポイントにも料金がかかります。EC2 停止中もエンドポイントの時間料金は続きます。

1. 初回 apply 後、手元で `terraform output -raw ssm_command` の表示内容を実行します。AWS CLI と Session Manager プラグインが必要です。EC2 コンソールの「接続」→「セッションマネージャー」からも接続できます。
2. 手元で `terraform output -raw curl_command` を表示し、その curl コマンドを EC2 内で実行します。直接接続用の curl は `-k` で証明書検証を省略するため、疎通確認専用です。テスト用 EC2 の SG から ALB の TCP 443 への接続を許可しているため、ヘッダーなしで HTTP 200 と Lambda の JSON 応答を確認できます。

## 確認手順

Terraform 1.17.1 で検証しました。`verify.tftest.hcl` は AWS をモックした plan テストです。

```bash
terraform init
terraform fmt -check
terraform validate
terraform test
```

以下は実際に AWS で試す場合の手順です。対象アカウントを確認してください。apply 後は ALB、EC2 などに料金が発生します。

```bash
aws sts get-caller-identity
terraform plan
terraform apply
CF=$(terraform output -raw cloudfront_url)
API=$(terraform output -raw api_url)

# 個別制限のある 2 パスと、制限のないルート・途中の階層・下位パスを確認
curl -i "$CF/test/123/v1/linux/dst"
curl -i "$CF/text/123/v1/src/a/b"
curl -i "$CF/"
curl -i "$CF/other"
curl -i "$CF/test"
curl -i "$CF/test/a/b/c/d/dst"
curl -i "$CF/test/a/b/c/dst/extra"
curl -i "$CF/text/a/v1/other"
curl -I "$CF/other"

# API への直接アクセスは Referer の欠落・不一致ともに 403
curl -i "$API/test/123/v1/linux/dst"
curl -i -e https://invalid.example/ "$API/other"

# 同じパスを並列に呼び出し 429 の発生を確認
for i in {1..10}; do
  curl -sS -o /dev/null -w '%{http_code}\n' "$CF/test/123/v1/linux/dst" &
done
wait

# テスト後は作成したリソースを削除
terraform destroy
```

並列テストのパスを `/test/a/b/c/d/dst` に変更すると、API の流量制限を通らない場合と比較できます。
````

### alb.crt

```
-----BEGIN CERTIFICATE-----
MIIDPjCCAiagAwIBAgIUdy+tPh0WzNu/VPQC6CbzLBpweGMwDQYJKoZIhvcNAQEL
BQAwGTEXMBUGA1UEAwwOYXBpZ3cudGVzdC5jb20wHhcNMjYxMjIzMTMzMTUyWhcN
MjcxMjIzMTMzMTUyWjAZMRcwFQYDVQQDDA5hcGlndy50ZXN0LmNvbTCCASIwDQYJ
KoZIhvcNAQEBBQADggEPADCCAQoCggEBAKuCzFGnXCYw1lgT2hfb/93DavEDXXqE
9Ace5vCFNV7fcoGjM7Rp29PBydLYR0N1PnvrIWNAIx7OM2m6TZ5GOlhQL9a4CvF1
04LVMZOSqCGRi9O7eSxdbQUaCxF/grr42vdeAaHZFklJE1aG6QFUcAuz9CrlFHWm
9nFrURaVvAcp5JrA+gGeKpDuY79nws+PYP1sXsBe8QfgJ4Z8FzNo9pka4Wh8nkeN
3LabBnl+XrIfHYXkGoTsrpwJc7bLI8p6zDjHSDGswF9XJgUv/ssfacXlLpuqOoqi
I2RlA7tIJNQ6TT0K4zN5aDNjHdL0JtFm6Dft8pyEYH5so9XtGjK4ju8CAwEAAaN+
MHwwHQYDVR0OBBYEFKaJLS7XVtASNFuQwyAhCD2BgFBuMB8GA1UdIwQYMBaAFKaJ
LS7XVtASNFuQwyAhCD2BgFBuMBkGA1UdEQQSMBCCDmFwaWd3LnRlc3QuY29tMA8G
A1UdEwEB/wQFMAMBAf8wDgYDVR0PAQH/BAQDAgKkMA0GCSqGSIb3DQEBCwUAA4IB
AQCLNFCXlm0vJuptRLDdBOuD0I1H5SZZ1vxWttymSf68pKqQmWOuIexC5qYG+a2g
so5aV7zmQJDwF+Iv7cDqPaj6fhyoSheJqP4K8x2DpR5aLgzL3zMNJJKOMvMVvs5i
L5ANHuYqaRwZ+0wgtCpEJ5E09jekT61ScrLRrazDDwVjVzteONUcD1LZ2aMFPEQM
JPxnrsQQns3GdVQp8AkheLchgY9mEROflzyEa+Alb5ZnefKyhnIe9NxtdOGDo81+
S14VARF39jPGkrIY5MwJFHVbEE9OpEocvI+em8qScKGE0Aszhe8RE7YQNGSJmDAS
sKLqoPMk79JtE1Hz6SXt0DtT
-----END CERTIFICATE-----
```

### alb.key

```
-----BEGIN PRIVATE KEY-----
MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQCrgsxRp1wmMNZY
E9oX2//dw2rxA116hPQHHubwhTVe33KBozO0advTwcnS2EdDdT576yFjQCMezjNp
uk2eRjpYUC/WuArxddOC1TGTkqghkYvTu3ksXW0FGgsRf4K6+Nr3XgGh2RZJSRNW
hukBVHALs/Qq5RR1pvZxa1EWlbwHKeSawPoBniqQ7mO/Z8LPj2D9bF7AXvEH4CeG
fBczaPaZGuFofJ5Hjdy2mwZ5fl6yHx2F5BqE7K6cCXO2yyPKesw4x0gxrMBfVyYF
L/7LH2nF5S6bqjqKoiNkZQO7SCTUOk09CuMzeWgzYx3S9CbRZug37fKchGB+bKPV
7RoyuI7vAgMBAAECggEAB5HXy7jLv+HC7BNAOnJayiJgW2/PFeO9U30hKzdt4hiR
mLgnxYwwiBmS+0vRZWBM2DJKAHPpuOfX7BAtcdFerNwpKFxqGzsckTcwn3dHFWgz
mC47jGI5OBLsryKGFhN6spVDFC4dJjHj+RsuOIFOCq4wFh6TNxgd42adpxYHvPch
WnPwGfy3mXGWxy2ExE7Kws3qmTCiYwbkNc3hoBcXtuFuao5BsvASpPTw//oegK0r
+k5SglnxXMeJhb8zKtS8VcEy+4mzUKY7MnsPQuwsF2vW3K4x0SxYcToVPnAyKgYh
AiKKS72pWwrrgT8aI109U271VcPmxq/TE9g0Suh8cQKBgQDdDjI3bbgPEDMhKAdZ
9zMHaAYi4UpzqaZzRcqwXOV+UHR+mJhlS4tjLPavRzAtZLZnypRq1FZycmwVnLfR
/9yHEf5EcRvoH38denO+2qfwU2JjJnCUC6XM5GjQH/g1/425ZE6af/baJXwX70Rp
MDF42hWI/k0cjfamGo3Es+qyEQKBgQDGn5rKug95ylnL+KlMUVdujPnHp7500CaQ
7AezOFYVjyGO7s8Az5m43DWUq5c194tB4YTONWR59qUVxLFlhnppN9HBcPCICHrl
TFxsBCo1YP4723Fz7WGIaQQUwspqGTHziomIWwJNj35F/xG5yGIGS886g4LBm7Vs
96nXw64w/wKBgFhOB3lk9xXtXr9sAiPKQDRBNdJRNTCnILsDskhpk7O16BN6WcZ9
Ox1PJOw3/+LiTIuBvXA/ipkFZG/tvvDAyROb+HrWxFMh4eGgvQQMzPGQHcmF3YsG
bCFBTS121+yaPb9FdrD5VV8ngj79cdKjUd/5HokvLRavD0yjZuahCKxBAoGBALib
P1OM+zVHTY623yN/trOZc86NqgcIL9AikEWS5u/CyH4Al4U5brbSdTppAXG3Ukc5
RCYkme6Bv44r8nVaOAvzRZF1VxoYR6E3B++dL13NeH5Jx3jn+O7ALHrfUSKrqDGj
YZDKhalw5PxJxj/WbsVLUKAh+zXXcxiEV+eiiBQhAoGANKhnPqjTnd6Mahh9TNW4
f0lBrNnbczSOyZDcwqvwbA7+jY7VIkuuNEYMRogL25vSZQFzEuz4g0DGoXnbIwq7
uXxIK9YelG8I7i3j+h0KN6sEH3Qhrk70gMjZE/9QmmyXnfbIOHZt2VOQ93MtPhCC
eQjk075UZcvHdTt4hrxt3BM=
-----END PRIVATE KEY-----
```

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

# VPC Link の接続先となる内部 ALB。削除保護とアクセスログは既定の無効のまま。
resource "aws_lb" "internal" {
  name            = local.name
  internal        = true
  subnets         = local.subnet_ids
  security_groups = [aws_security_group.alb.id]
}

# 自己署名証明書を ACM にインポート。秘密鍵は state に保存しない。
# 証明書の差し替え時に対応する鍵も再送する。
resource "aws_acm_certificate" "alb" {
  certificate_body       = file("${path.module}/alb.crt")
  private_key_wo         = file("${path.module}/alb.key")
  private_key_wo_version = parseint(substr(filesha256("${path.module}/alb.crt"), 0, 12), 16)

  lifecycle {
    create_before_destroy = true
  }
}

# 送信元を SG で制限し、受け付けたリクエストは Lambda に転送する。
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.internal.arn
  port              = local.alb_port
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-2021-06"
  certificate_arn   = aws_acm_certificate.alb.arn

  default_action {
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

# メソッド別の流量制限を関連付けるテスト用ステージ。
resource "aws_api_gateway_stage" "test" {
  rest_api_id   = aws_api_gateway_rest_api.test.id
  deployment_id = aws_api_gateway_deployment.test.id
  stage_name    = "test"
}

# 共有ヘッダーなしで API に直接アクセスし、リソースポリシーによる拒否を確認するための URL。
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

  # 個別制限はこの 2 パスだけ。値は毎秒のレートとバーストに共用する。
  limits = {
    "/test/{id}/{version}/{os}/dst"     = 1
    "/text/{id}/{version}/src/{proxy+}" = 2
  }

  # 明示した子リソースは親の {proxy+} より優先される。
  # 中間パスにもメソッドを定義し、固定名の子と並ぶ位置で残りを受け付ける。
  paths = setunion(keys(local.limits), [
    "/",
    "/{proxy+}",
    "/test",
    "/test/{id}",
    "/test/{id}/{version}",
    "/test/{id}/{version}/{os}",
    "/test/{id}/{version}/{os}/{proxy+}",
    "/test/{id}/{version}/{os}/dst/{proxy+}",
    "/text",
    "/text/{id}",
    "/text/{id}/{version}",
    "/text/{id}/{version}/{proxy+}",
    "/text/{id}/{version}/src",
  ])

  # {id} や {proxy+} からパラメーター名を取り出して ALB へのパスを復元する。
  route_params = {
    for path in local.paths : path => flatten(regexall("[{]([a-z]+)[+]?[}]", path))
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
    # 全パスで CloudFront の共有値と完全一致する場合だけ許可する。
    "x-amazon-apigateway-policy" = {
      Version = "2012-10-17"
      Statement = [{
        Effect    = "Allow"
        Principal = "*"
        Action    = "execute-api:Invoke"
        Resource  = "execute-api:/*"
        Condition = {
          StringEquals = { "aws:Referer" = local.token }
        }
      }]
    }
    paths = {
      for path, params in local.route_params : path => {
        # OpenAPI のキーは小文字、ALB への転送メソッドは大文字。
        for method in local.http_methods : lower(method) => {
          parameters = [
            for param in params : {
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
            uri               = "https://${local.alb_hostname}:${local.alb_port}${replace(path, "{proxy+}", "{proxy}")}"
            # 自己署名証明書用。URI のホスト名は証明書の SAN に合わせる。
            tlsConfig = { insecureSkipVerification = true }
            requestParameters = {
              for param in params : "integration.request.path.${param}" => "method.request.path.${param}"
            }
          }
        }
      }
    }
  })
}

# 対象の 2 パス × GET・HEAD。各組み合わせが独立した流量制限を持つ。
resource "aws_api_gateway_method_settings" "throttle" {
  for_each = {
    for pair in setproduct(keys(local.limits), local.http_methods) :
    "${pair[0]}/${pair[1]}" => {
      path   = pair[0]
      method = pair[1]
      limit  = local.limits[pair[0]]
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

resource "aws_cloudfront_distribution" "test" {
  enabled = true
  # 日本のエッジを含む最小の料金クラス。アクセス元は下の Geo 制限で指定する。
  price_class = "PriceClass_200"
  depends_on = [
    aws_api_gateway_method_settings.throttle,
    aws_vpc_security_group_ingress_rule.from_link,
    aws_vpc_security_group_egress_rule.link,
  ]

  # 全パスにステージ名と共有値入りの Referer を付けて REST API に送る。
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
    target_origin_id         = "api"
    viewer_protocol_policy   = "https-only"
    allowed_methods          = local.http_methods
    cached_methods           = ["GET", "HEAD"]
    cache_policy_id          = data.aws_cloudfront_cache_policy.disabled.id
    origin_request_policy_id = data.aws_cloudfront_origin_request_policy.forward.id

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
# 検証

apply 後に同じシェルで実行します。

```bash
CF=$(terraform output -raw cloudfront_url)
API=$(terraform output -raw api_url)
```

### CloudFront 経由

日本から GET と HEAD で 200 を確認します。利用者が指定した Referer も CloudFront が上書きします。

```bash
for path in / /test /test/1/2/3/dst /text/1/2/src/haha; do
  curl -i "$CF$path"
  curl -I "$CF$path"
done
curl -i -e https://invalid.example/ "$CF/other"
```

### API Gateway への直接アクセス

Referer がない場合と値が異なる場合に 403 を確認します。

```bash
curl -i "$API/other"
curl -I -e https://invalid.example/ "$API/other"
```

### 流量制限

- 対象パス

```
for i in {1..10}; do
  curl -sS -w " HTTP %{http_code} (${i}: %{time_total}s)\n" \
    "$CF/test/1/2/3/dst" &
done
wait

for i in {1..10}; do
  sleep 0.1
  curl -sS -w " HTTP %{http_code} (${i}: %{time_total}s)\n" \
    "$CF/test/1/2/3/dst" &
done
wait
```

- 対象外パス

```
for i in {1..10}; do
  curl -sS -w " HTTP %{http_code} (${i}: %{time_total}s)\n" \
    "$CF/test/1/2/3/4/dst" &
done
wait

for i in {1..10}; do
  sleep 0.1
  curl -sS -w " HTTP %{http_code} (${i}: %{time_total}s)\n" \
    "$CF/test/1/2/3/4/dst" &
done
wait
```

### EC2 から内部 ALB への直接アクセス

手元で次の出力を確認し、ssm_command の内容を実行します。接続後に curl_command の内容を実行し、ヘッダーなしで 200 を確認します。

```bash
terraform output -raw curl_command
terraform output -raw ssm_command
```

### 証明書作成

既存の証明書と秘密鍵を上書きするため、新規作成や更新時だけ実行します。

```
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout alb.key \
  -out alb.crt \
  -days 365 \
  -subj "/CN=apigw.test.com" \
  -addext "subjectAltName=DNS:apigw.test.com" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,digitalSignature,keyEncipherment,keyCertSign"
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
  value = "curl -ki --connect-timeout 5 --max-time 10 https://${aws_lb.internal.dns_name}/other"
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
  required_version = ">= 1.11.0"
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

# CloudFront の API オリジンと REST API のリソースポリシー で同じ値を使う。
resource "random_id" "origin" {
  byte_length = 32
  # ヘッダー移行時に旧共有値を更新する。
  keepers = { header = local.header }
}

locals {
  header = "Referer"
  token  = sensitive(random_id.origin.hex)
}

provider "aws" {
  region = "ap-northeast-1"
}

locals {
  name         = "apigw-cf-alb-test"
  alb_port     = 443
  alb_hostname = "apigw.test.com"
  vpc_id       = aws_vpc.test.id
  subnet_ids   = [for subnet in aws_subnet.private : subnet.id]
}
```

### security.tf

```
# ALB の受信許可はVPC Link の SG だけ。Lambda ターゲット用の送信ルールは不要。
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
  from_port                    = aws_lb_listener.https.port
  to_port                      = aws_lb_listener.https.port
}

# 既存の VPC Link 用ルールを単一リソースに移し、再作成を避ける。
moved {
  from = aws_vpc_security_group_ingress_rule.alb["link"]
  to   = aws_vpc_security_group_ingress_rule.from_link
}

resource "aws_vpc_security_group_ingress_rule" "from_link" {
  security_group_id            = aws_security_group.alb.id
  referenced_security_group_id = aws_security_group.link.id
  ip_protocol                  = "tcp"
  from_port                    = aws_lb_listener.https.port
  to_port                      = aws_lb_listener.https.port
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
