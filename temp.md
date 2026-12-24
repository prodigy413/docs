### CloudFrontのパスパターン

- /xx/*/*/xxも可能だが、/xx/A/B/xxだけでなく/xx/A/B/C/xxなども一致してしまう。

### VPC Origin

- CloudFrontのリソース
- パブリックに公開していないプライベートサブネット内のリソースへ、CloudFrontから安全にアクセスするための仕組み。
- CloudFront-VPCOrigins-Service-SGという名前のSecurity Groupが自動作成され、AWSによって管理される。
- ENIが作成され、Internal ALB用SubnetのIPを利用

### VPC Link

- API Gatewayのリソース
- API GatewayからVPC内のプライベートなリソースへ、インターネットを経由せず安全に接続するための仕組み。
- API Gatewayごとに専用のVPC Linkを作成できるため、Internal ALB側で許可対象を絞り込める。
- Security GroupをSubnetを指定可能

### Internal ALBへのアクセス制限

- ALB側でVPC OriginとVPC LinkのSGのみ許可することが可能
- ヘッダーでアクセス制限も可能

### 証明書

- CloudFront
  - 独自ドメインを使用する場合は、パブリック証明書が必要
  - 検証ではDefault証明書を利用
- API Gateway
  - 独自ドメインを使用する場合は、パブリック証明書が必要
  - デフォルト証明書のままでも問題なさそう。
  - 検証ではDefault証明書を利用
- Internal ALB
  - パブリック証明書が必要
  - Default証明書がないため、検証では自己証明書を利用（←→VPC Link）

キャッシュ動作の設定
https://docs.aws.amazon.com/ja_jp/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html

VPC オリジンを使用したアクセス制限
https://docs.aws.amazon.com/ja_jp/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html

API Gateway で VPC リンク V2 を設定する
https://docs.aws.amazon.com/ja_jp/apigateway/latest/developerguide/apigateway-vpc-links-v2.html

リスナールールの条件の種類
https://docs.aws.amazon.com/ja_jp/elasticloadbalancing/latest/application/rule-condition-types.html

API Gateway が生成した SSL 証明書でのエラーをトラブルシューティングする方法を教えてください。
https://repost.aws/ja/knowledge-center/api-gateway-ssl-certificate-errors
