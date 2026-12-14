# AWS EC2 / Windows Server 2025 — CLUSTERPRO X 6.0 for Windows VM 構築手順書

作成・公式資料確認日：2026-12-14

## 1. 目的と前提

Windows Server 2025 を稼働させる EC2 2 台で Active/Standby クラスタを構築し、同一 VPC 内のクライアントから固定の VIP に接続できるようにする。手動切替と EC2 停止時の自動切替を確認する。

本書は NEC の X 6.0 for Windows AWS 構築ガイド（2026-10-02 版）第 4 章、インストール&設定ガイド、スタートアップガイドを基準にした検証環境用の手順書。実際の AWS 環境・製品メディアでの実行検証は未実施。実際の ID、IP、ライセンスは利用者が置換する。各章の確認が成功してから次へ進むこと。

- 製品：CLUSTERPRO X 6.0 for Windows VM（仮想マシン向けの本体ライセンス）。2 ノード分、または 2 ノードをカバーする有効な試用ライセンスを準備する。
- OS：Windows Server 2025 Datacenter / Standard（NEC 対応表に掲載）。GUI 操作用に Desktop Experience を選ぶ。
- 対象：IPv4、同一 AWS アカウント・リージョン・VPC 内の Multi-AZ 構成。
- 検証対象は VIP のみ。ミラーディスク、JobCenter、AD、NLB、外部公開、アプリケーションデータ同期は対象外。Replicator ライセンスは本構成では使用しない。
- NEC の AWS ガイドに合わせ、Private Subnet と NAT Gateway を基本とする。NAT なしの場合の差分は付録に記載。
- AWS API と独立した生存確認のため、S3 ハートビートを追加する。HTTP NP 解決、AWS 強制停止、AWS AZ モニタも構成する。別途 Witness サーバは用意しない（S3 を第 2 経路とする検証設計）。本番の障害設計は別途必要。

### 1.1 スペック

| 項目 | 今回の設定例 | 根拠・補足 |
|---|---|---|
| インスタンスタイプ | m7i.large（2 vCPU / 8 GiB）×2 | 検証用の選定値で NEC 最低 CPU 要件ではない |
| OS | Windows Server 2025 x64 Desktop Experience | 2 台で同じ OS・更新レベル |
| OS ディスク | gp3 50 GiB 以上 | 本書の選定値、追加データディスクなし |
| CLUSTERPRO のメモリ | ユーザーモード 384 MB + カーネルモード 32 MB | NEC 公開値、オプション類除外 |
| CLUSTERPRO のディスク | インストール直後 100 MB、運用時 5 GB | NEC 公開値、ミラー等の追加分除外 |
| AWS CLI | v2（2.0.0 以上） | NEC AWS VIP 動作環境 |

参照：[NEC Windows 動作環境][spec]、[仮想マシン専用ライセンス][vm]、[クラウド動作環境][cloud]、[スタートアップガイド][sg] 4.2.8。

## 2. 構成・設定値

```text
VPC 10.0.0.0/16
  Public subnet A/C: NAT Gateway A/C, IGW
  Private subnet A (10.0.10.0/24)
    CLP-NODE1  10.0.10.10  [ENI-1]  初期 Active
  Private subnet C (10.0.20.0/24)
    CLP-NODE2  10.0.20.10  [ENI-2]  初期 Standby
  Client subnet (10.0.30.0/24)
    検証クライアント 10.0.30.10

Client ---> VIP 10.1.0.20 ---> VPC route 10.1.0.20/32 ---> ENI-1
                                                切替後 ---> ENI-2
CLP-NODE1 <---- LAN heartbeat ----> CLP-NODE2
CLP-NODE1 <---- S3 heartbeat -----> CLP-NODE2 (S3 経由)
```

**AWS VIP は VPC の全 CIDR の外側に設定する。** `10.1.0.20` を Windows に手動登録したり、EC2 のセカンダリ IP として登録したりしない。CLUSTERPRO が稼働ノードの OS に付与し、既存の `/32` ルートの ENI を更新する。通常のフローティング IP リソース、仮想 IP リソース、AWS セカンダリ IP リソースは今回選択しない。

| 項目 | 値 |
|---|---|
| リージョン | ap-northeast-1 |
| VPC CIDR | 10.0.0.0/16 |
| Public subnet A / C | 10.0.100.0/24 / 10.0.101.0/24 |
| Private subnet A / C | 10.0.10.0/24 / 10.0.20.0/24 |
| Client subnet | 10.0.30.0/24（例：ap-northeast-1a） |
| Windows ホスト名 | CLP-NODE1 / CLP-NODE2 |
| VIP | 10.1.0.20 |
| VIP route | 10.1.0.20/32 |
| クラスタ名 | clpcluster |
| フェイルオーバグループ | failover1 |
| AWS 仮想 IP リソース | awsvip1 |
| AWS AZ モニタ | awsazw1 |
| WebUI | TCP 29003 |
| IAM ロール | clp-ec2-role |
| S3 bucket | clp-hb-<account-id>-<unique-suffix>（実名に置換） |

既存環境を利用する場合、CIDR の重複、他の接続先との VIP 重複がないことを先に確認する。既存の VPC やルートテーブルを無断で変更しない。

### 2.1 記録欄（実環境の値）

| 項目 | 実際の値 |
|---|---|
| AWS アカウント ID | |
| VPC ID | vpc-... |
| Node1 Instance ID | i-... |
| Node2 Instance ID | i-... |
| Node1 primary ENI ID | eni-... |
| Node2 primary ENI ID | eni-... |
| ルートテーブル ID（すべての VIP 利用サブネット） | rtb-... |
| S3 バケット名 | |
| Node1 / Node2 AZ | |
| 管理クライアントの CIDR / SG | |
| インストーラの内部バージョン / ライセンス期限 | |

## 3. AWS 側の準備

AWS 管理コンソールで東京リージョンを選択する。既存 EC2 2 台が要件を満たしているなら作成を省略して構わない。

### 3.1 VPC / Subnet / NAT

1. VPC → VPC を作成。IPv4 CIDR を `10.0.0.0/16` とし、DNS 解決と DNS ホスト名を有効にする。
2. VPC → サブネット → サブネットを作成。第 2 章の 5 サブネットを作成。Node1 と Node2 のサブネットは異なる AZ に置く。
3. インターネットゲートウェイを作成し、対象 VPC にアタッチ。
4. 各 Public Subnet に Public NAT Gateway と EIP を作成（検証コスト削減で 1 台にまとめる場合は NAT が単一障害点になる）。NAT が Available になるまで確認。
5. ルートテーブルを作成し、サブネットを明示的に関連付ける。

| ルートテーブル | 関連サブネット | Destination | Target |
|---|---|---|---|
| Public A/C | Public A/C | 10.0.0.0/16 | local（既存） |
| Public A/C | Public A/C | 0.0.0.0/0 | IGW |
| Private A | Node1 subnet | 0.0.0.0/0 | NAT A |
| Private C | Node2 subnet | 0.0.0.0/0 | NAT C |
| Client | Client subnet | 0.0.0.0/0 | NAT A |

Private / Client の local ルートは既存のまま残す。VIP 用ルートは EC2 作成後に追加する。

### 3.2 Security Group

検証用 `clp-node-sg` を作成し、両ノードに同じ SG を付与する。以下は X 6.0 の既定ポートに基づく設定。共有ディスク・ミラーを使用しないが、初期構築のためノード間用ポートをまとめて許可している。運用時は使わないものを削減する。

| 方向 | プロトコル | ポート | 相手 |
|---|---|---|---|
| Inbound | TCP | 29001-29005 | clp-node-sg 自身 |
| Inbound | TCP | 29008-29010 | clp-node-sg 自身 |
| Inbound | UDP | 29003 | clp-node-sg 自身 |
| Inbound | UDP | 29106 | clp-node-sg 自身 |
| Inbound | ICMP IPv4 | Echo Request | clp-node-sg 自身 |
| Inbound | TCP | 29003 | 管理・検証クライアントの SG または 10.0.30.0/24 |
| Inbound | TCP | 3389 | 管理クライアントの SG または限定 CIDR |
| Inbound | ICMP IPv4 | Echo Request | 検証クライアントの SG または 10.0.30.0/24 |
| Outbound | All | All | 0.0.0.0/0（検証用） |

- ノード間の既定通信は TCP 29001, 29002, 29004, 29005, 29008, 29010、UDP 29003, 29106。WebUI は TCP 29003、REST API は TCP 29009。TCP と UDP を混同しない。
- AWS API / S3 への TCP 443、HTTP NP 解決先への設定ポート、DNS、時刻同期が必要。Outbound を絞る場合は個別に許可する。
- NACL は検証時は既定の許可ルールを使用する。独自 NACL なら戻りのエフェメラルポートも許可する。
- RDP、WebUI をインターネット全体に公開しない。VPN、既存踏み台、SSM 等の管理経路を準備する。本書の試験クライアントは同一 VPC に置く。

参照：[スタートアップガイド][sg] 6.2 の通信ポート一覧。

### 3.3 S3 ハートビート用バケット

S3 → バケットを作成。実際の AWS アカウント ID と固有接尾辞を含む名前を設定する。

- リージョン：東京
- パブリックアクセスをすべてブロック：有効
- デフォルト暗号化：SSE-S3
- バージョニング：検証では無効（ハートビート用の専用バケット）
- バケット名を控える。

### 3.4 IAM ポリシーと EC2 ロール

IAM → ポリシー → ポリシーの作成 → JSON。以下の例で `YOUR-BUCKET-NAME` を実際のバケット名に置換して `clp-aws-ha-policy` として保存する。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeNetworkInterfaces",
        "ec2:DescribeVpcs",
        "ec2:DescribeRouteTables",
        "ec2:DescribeAvailabilityZones",
        "ec2:DescribeInstances",
        "ec2:DescribeInstanceAttribute"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": ["ec2:ReplaceRoute", "ec2:StopInstances", "ec2:RebootInstances"],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

上記は NEC 6.2.17 に列挙された機能別権限を組み合わせた検証用例。VIP だけなら `DescribeNetworkInterfaces`、`DescribeVpcs`、`DescribeRouteTables`、`ReplaceRoute` が該当する。強制停止、AZ モニタ、S3 用の権限は追加機能のためのもの。`Resource: "*"` の書き込み権限は検証専用アカウントでのみ使用し、本番では対象ルートテーブル ARN、対象インスタンス ARN 等へ限定して IAM 評価を再確認する。

1. IAM → ロール → ロールを作成。
2. 信頼されたエンティティ：AWS のサービス、ユースケース：EC2。
3. `clp-aws-ha-policy` をアタッチ。
4. ロール名 `clp-ec2-role` で作成。
5. 既存 EC2 の場合：EC2 → インスタンス → 対象 → アクション → セキュリティ → IAM ロールを変更 → `clp-ec2-role`。両ノードで実施。

信頼関係は `ec2.amazonaws.com` に `sts:AssumeRole` を許可するもの。アクセスキーは作成しない。SCP、権限境界、VPC Endpoint policy、バケットポリシーに拒否がないことも確認。

参照：[スタートアップガイド][sg] 6.2.17。

### 3.5 EC2 2 台を作成

EC2 → インスタンスを起動。2 台は別々に作成し、以下の値を指定する。

| 設定 | Node1 | Node2 |
|---|---|---|
| Name タグ | clp-node1 | clp-node2 |
| AMI | Windows Server 2025 Base x86_64（GUI） | 同左 |
| Instance type | m7i.large | m7i.large |
| VPC / subnet | 対象 VPC / Private A | 対象 VPC / Private C |
| Primary private IP | 10.0.10.10 | 10.0.20.10 |
| Auto-assign public IP | Disable | Disable |
| SG | clp-node-sg | clp-node-sg |
| IAM instance profile | clp-ec2-role | clp-ec2-role |
| Root EBS | gp3 50 GiB | gp3 50 GiB |
| IMDS | IMDSv2 required | IMDSv2 required |

キーペアを指定し、RDP/SSM 等で管理できるようにする。既存 Windows 管理者パスワードまたは EC2 の「Windows パスワードを取得」で接続する。必要なら管理用の既存インスタンスを Client subnet から使用する。

両ノードの EC2 ステータスチェックが正常になったら、Instance ID とネットワークインターフェイスの ID（Device index 0 の ENI）を 2.1 に記録する。AZ は EC2 の詳細に表示される実際の AZ を使用する。

### 3.6 Source/Destination Check の無効化（必須）

1. EC2 → ネットワークインターフェイス。
2. Node1 の primary ENI を選択 → アクション → 送信元/送信先チェックを変更。
3. チェックを無効にして保存。
4. Node2 の primary ENI でも繰り返す。

AWS CloudShell など AWS 管理者の CLI で実施する場合（Bash）：

```bash
ENI1=eni-REPLACE_NODE1
ENI2=eni-REPLACE_NODE2
aws ec2 modify-network-interface-attribute --region ap-northeast-1 --network-interface-id "$ENI1" --no-source-dest-check
aws ec2 modify-network-interface-attribute --region ap-northeast-1 --network-interface-id "$ENI2" --no-source-dest-check
aws ec2 describe-network-interfaces --region ap-northeast-1 --network-interface-ids "$ENI1" "$ENI2" --query 'NetworkInterfaces[].{ENI:NetworkInterfaceId,Check:SourceDestCheck,IP:PrivateIpAddress}' --output table
```

合格：両方の `Check` が `False`。この設定は VIP のパケットを ENI が扱えるようにするためのもの。

### 3.7 VIP 用の /32 ルートを事前作成（必須）

VPC → ルートテーブル → 各対象ルートテーブル → ルート → ルートを編集 → ルートを追加。

- 送信先：`10.1.0.20/32`
- ターゲット種別：ネットワークインターフェイス
- ターゲット：Node1 の primary ENI

Private A、Private C、Client、VIP にアクセスさせる Public のルートテーブルすべてで実施する（共通テーブルは 1 回だけ）。ルートの状態が active であることを確認する。

CloudShell での確認例：

```bash
VPC_ID=vpc-REPLACE
aws ec2 describe-route-tables --region ap-northeast-1 --filters "Name=vpc-id,Values=$VPC_ID" --query 'RouteTables[].{Table:RouteTableId,VIP:Routes[?DestinationCidrBlock==`10.1.0.20/32`].{ENI:NetworkInterfaceId,State:State}}' --output json
```

合格：対象テーブルの VIP route が Node1 ENI を指している。

注意：CLUSTERPRO は既存 VIP エントリを置き換える仕組みであり、未作成のルートを自動追加しない。NEC は対象エントリが 0 件でもリソース起動が正常扱いになり得ることを明記している。WebUI が緑色でも、ルートを別途確認する。

参照：[NEC AWS 構築ガイド][awsnec] 4.1、[スタートアップガイド][sg] 6.3.14、[AWS ルートテーブル][routes]。

## 4. Windows Server の事前設定（両ノード）

以降の PowerShell は管理者として実行する。OS 再起動が発生するので RDP の切断に注意。

### 4.1 ホスト名、ネットワーク、時刻

Node1 で実行：

```powershell
Rename-Computer -NewName 'CLP-NODE1' -Restart
```

Node2 で実行：

```powershell
Rename-Computer -NewName 'CLP-NODE2' -Restart
```

再接続して確認する。

```powershell
hostname
ipconfig /all
Get-NetIPConfiguration
Get-NetAdapter
w32tm /query /status
Get-Service W32Time
powercfg /getactivescheme
```

- EC2 で割り当てた Primary IP と OS の IP が一致すること。Windows 側の DHCP を本構成のためだけに手動で静的 IP に変える必要はない。
- NIC は 1 枚を前提とする。VIP を Windows の IPv4 設定に追加しない。
- 両ノードで時刻同期が正常か確認し、ずれがあれば既存の時刻同期ポリシー（ドメイン参加時はドメイン階層）に従い修正。
- 省電力の影響を避ける。検証環境で高パフォーマンス設定を使用する場合は `powercfg /setactive SCHEME_MIN`。スリープ等が無効であることを確認。
- OS 起動から CLUSTERPRO サービス起動までがハートビートタイムアウト（既定 30 秒）より長くなるよう、第 6 章でサービス起動遅延を調整する。

ホスト名が引けない場合、検証環境では DNS または hosts に物理名と実 IP を登録する。hosts は `C:\Windows\System32\drivers\etc\hosts`。既存設定をバックアップし、以下を追記（既存の重複行は整理）。

```text
10.0.10.10 CLP-NODE1
10.0.20.10 CLP-NODE2
```

VIP の名前をノード物理名に割り当てない。AD/DNS 環境で NIC の動的 DNS 登録を使用している場合、VIP が物理名のレコードに登録されることがあるため、NEC 6.3.14 に従い DNS 登録方法を別途調整する。安易に AD の DNS 登録を無効化しない。

### 4.2 AWS CLI v2 をインストール

公式 [AWS CLI インストール手順][cli] に従う。インターネット接続可能な場合の例：

```powershell
$msi = Join-Path $env:TEMP 'AWSCLIV2.msi'
Invoke-WebRequest -Uri 'https://awscli.amazonaws.com/AWSCLIV2.msi' -OutFile $msi
Start-Process msiexec.exe -ArgumentList "/i `"$msi`" /qn /norestart" -Wait
```

新しい管理者 PowerShell を起動して確認する。

```powershell
aws --version
(Get-Command aws).Source
```

`aws-cli/2.x` が出力されること。システム PATH に `C:\Program Files\Amazon\AWSCLIV2` が含まれることを確認。すでに CLUSTERPRO がインストール済みなら、AWS CLI インストール後に OS を再起動する。

### 4.3 IAM ロール利用の AWS CLI 設定

Administrator で以下を実行。

```powershell
aws configure
```

入力内容：

```text
AWS Access Key ID [None]:       (Enter)
AWS Secret Access Key [None]:   (Enter)
Default region name [None]:    ap-northeast-1
Default output format [None]:   text
```

既存キーが表示される場合は、新規の検証環境であることを確認してから不要な資格情報を整理する。IAM ロールが使われているか確認する。サービス実行環境でもリージョンと CLI が利用できるよう、補助として検証用のシステム環境変数を設定する（既存 AWS 設定に影響する場合は事前調整）。

```powershell
[Environment]::SetEnvironmentVariable('AWS_DEFAULT_REGION','ap-northeast-1','Machine')
$env:AWS_DEFAULT_REGION = 'ap-northeast-1'
aws configure list
aws sts get-caller-identity
aws ec2 describe-vpcs --region ap-northeast-1 --vpc-ids vpc-REPLACE
aws ec2 describe-route-tables --region ap-northeast-1 --filters Name=vpc-id,Values=vpc-REPLACE
aws ec2 describe-network-interfaces --region ap-northeast-1 --network-interface-ids eni-REPLACE_NODE1 eni-REPLACE_NODE2
aws ec2 describe-availability-zones --region ap-northeast-1
```

実際の ID に置換。`get-caller-identity` は NAT を使用する基本構成での確認（NAT なしでは STS Endpoint がなければ省略可能）。ARN が `assumed-role/clp-ec2-role/...` で、各 Describe コマンドが成功すること。出力に日本語など非 ASCII のタグ値が含まれないようにする（NEC AWS 仮想 IP の制約）。VPC、ルートテーブル、ENI の Name タグ等は英数字を使う。

次に S3 の読み取り・書き込みを両ノードで確認する。検証キーのみ作成・削除する。

```powershell
$bucket = 'YOUR-BUCKET-NAME'
$key = "precheck/$env:COMPUTERNAME.txt"
$file = Join-Path $env:TEMP 'clp-hb-precheck.txt'
$env:COMPUTERNAME | Set-Content $file
aws s3api list-objects-v2 --bucket $bucket --max-keys 5
aws s3api put-object --bucket $bucket --key $key --body $file
aws s3api delete-object --bucket $bucket --key $key
Remove-Item $file
```

Route 更新権限の非変更テスト（両ノード、実 ID に置換）：

```powershell
aws ec2 replace-route --region ap-northeast-1 --route-table-id rtb-REPLACE --destination-cidr-block 10.1.0.20/32 --network-interface-id eni-REPLACE_NODE1 --dry-run
```

期待結果：`DryRunOperation`（CLI はエラー終了するが認可成功を意味する）。`UnauthorizedOperation` は IAM/SCP 等の問題。すべての対象ルートテーブルで確認する。実際のルートは変更しない。

### 4.4 通信確認

両ノード：

```powershell
Test-NetConnection ec2.ap-northeast-1.amazonaws.com -Port 443
Test-NetConnection s3.ap-northeast-1.amazonaws.com -Port 443
curl.exe -I https://aws.amazon.com/
```

TCP の成功、HTTP HEAD の応答を確認。HTTP NP 用の監視先は今回 `aws.amazon.com` を使用する（NEC 5.2 AWS 構築例のターゲット）。6.0 の UI で HTTPS/443 を選択する場合はその接続条件を確認し、HTTP/80 を使う場合は `curl.exe -I http://aws.amazon.com/` でも確認する。リダイレクトの扱い等は NP リソースの実際の設定・監視状態を確認する。外部 Web サイトの可用性が本番要件に合わない場合は管理された常時稼働 Web サーバへ変更する。

必要なら検証用 ICMP を Windows Firewall で許可する（両ノード）。

```powershell
New-NetFirewallRule -DisplayName 'CLP-Lab-ICMPv4' -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -RemoteAddress 10.0.0.0/16 -Action Allow -Profile Any
```

Node1 から `ping 10.0.20.10`、Node2 から `ping 10.0.10.10` が成功すること。ICMP を禁止する組織では後続の TCP 確認を使用する。

## 5. CLUSTERPRO Server をインストール（両ノード）

### 5.1 メディアとライセンスの入手

- 製品版：CLUSTERPRO X Media 6.0 と、Windows VM 本体ライセンスを調達する。
- 試用版：[NEC 試用版][trial] から申請し、X 6.0 Windows のインストールメディアおよび試用ライセンスを入手する。提供バージョン・利用期限・台数は申請時に確認する。
- 2 台の OS に同じバージョン（同一アップデートレベル）のメディアを配置し、必要なら展開する。製品版 / 試用版の配布形態によってディレクトリ構成が異なる場合は、同梱の案内に従う。

### 5.2 インストールウィザード

NEC X 6.0 インストール&設定ガイド 4.2.1 を使用する。Node1 と Node2 のそれぞれで次を行う。

| 順序 | 操作 | 設定 |
|---|---|---|
| 1 | メディア内 `Windows\<バージョン>\common\server\x64\setup.exe` を管理者として実行 | 6.0 の実際のディレクトリを使用 |
| 2 | InstallShield Wizard | 次へ |
| 3 | インストール先 | 既定値 |
| 4 | インストール準備 | インストール |
| 5 | 通信ポート番号設定 | 既定値を維持 |
| 6 | 共有ディスクのフィルタリング設定 | 対象ディスクなし。どの HBA / SCSI コントローラにもフィルタを追加しない |
| 7 | フィルタリング設定の確認 | フィルタ対象がないことを確認し、ウィザードを続行 |
| 8 | ライセンスマネージャ | 登録 |
| 9 | ライセンス種別 | 入手した本体ライセンスの形式に従って選択。ファイル形式ならファイルから登録 |
| 10 | 登録完了 | 本体ライセンスが登録されたことを確認し終了 |
| 11 | Wizard 完了 | OS 再起動を選択して完了 |

ライセンス登録の細部は [インストール&設定ガイド][ig] 第 5 章を参照。試用版は期限付きライセンスの登録手順（5.3）を参照する。製品の本体ライセンス（BASE）を対象にし、今回使用しない Replicator ライセンスは不要。ライセンスが不明・登録失敗の状態で次へ進まない。

### 5.3 Windows Firewall の設定

再起動してから管理者 PowerShell で実行する。

```powershell
clpfwctrl --add
```

期待結果：`Command succeeded.` または成功を示すローカライズされた表示。コマンドが見つからない場合は、CLUSTERPRO の実際のインストール先 `bin` を確認し、フルパスで実行する。OS の Firewall 自体を無効にしない。

```powershell
Get-Service | Where-Object { $_.DisplayName -match 'CLUSTERPRO' -or $_.Name -match '^clp' } | Format-Table Name,DisplayName,Status
Get-NetTCPConnection -LocalPort 29003 -State Listen
```

WebUI リスナーが起動していることを確認。構成未作成時はクラスタ本体が通常運用状態になっていなくてもよい。サービス一覧とライセンス登録結果、製品バージョンを記録する。

Node1 から：

```powershell
Test-NetConnection 10.0.20.10 -Port 29003
```

Node2 から：

```powershell
Test-NetConnection 10.0.10.10 -Port 29003
```

期待結果：`TcpTestSucceeded : True`。SG、Windows Firewall、サービス状態を確認してから次へ。

## 6. Cluster WebUI でクラスタを作成

この章の操作は 1 台から実施すればよい。各ノードで別々にクラスタを作成しない。

### 6.1 接続・ウィザード起動

管理クライアントの Edge/Chrome で `http://10.0.10.10:29003/` を開く。初期設定時は実 IP を使う。接続できない場合は Node1 自身から `http://localhost:29003/` でも確認する。

1. Cluster WebUI のツールバーから設定モードを選択。
2. クラスタ生成ウィザードを開始する。
3. クラスタ名：`clpcluster`。言語：環境に合わせ日本語または英語（2 台で統一）。管理 IP 欄が表示される場合は空欄とする（AWS で通常の FIP は使わない）。
4. 次へ進み、Node1 がマスタサーバとして登録済みであることを確認。
5. 追加をクリックし `10.0.20.10` を入力。Node2 が登録されることを確認して次へ。

### 6.2 インタコネクト

LAN ハートビート用として各サーバの実 IP を設定する。行がなければ追加する。

| 種別 | CLP-NODE1 | CLP-NODE2 |
|---|---|---|
| LAN（カーネルモード LAN 等、標準の LAN 経路） | 10.0.10.10 | 10.0.20.10 |

ミラーディスクを使用しないため MDC は設定不要。LAN 経路を同じ NIC 上に重複して作らない。

X 6.0 で利用可能な S3 ハートビートを追加する。

1. インタコネクト画面で追加 → 種別：オブジェクトストレージ。
2. プロパティ → プラットフォーム：Amazon S3。
3. バケット名：3.3 で作成した実際のバケット名を入力。
4. 両ノードを使用対象とし、その他の項目は既定値を使用して OK。
5. LAN とオブジェクトストレージの 2 経路が登録されていることを確認して次へ。

Witness は今回は追加しない。別途 Witness サーバを使用する場合は専用構成・ポート・ライセンス等を NEC の対応マニュアルで確認する。

### 6.3 フェンシング（NP 解決・AWS 強制停止）

AWS 構築ガイド 4.3.1 とインストール&設定ガイド 3.8 を参照する。

**HTTP NP 解決リソース**

1. フェンシング画面で HTTP NP 解決リソースを確認する。自動追加されていなければ NP 解決リソースの追加から HTTP 方式を選ぶ。
2. ターゲットホストを `aws.amazon.com` に設定し、両サーバを使用対象にする。ポート／SSL 設定は 4.4 の成功した接続方式に合わせる。ホスト名欄に URL 全体を入力しない。
3. 両ノードから監視先にアクセスできることを確認。

**AWS 強制停止リソース**

1. 同じフェンシング画面で強制停止タイプを `AWS` に設定し、プロパティを開く。
2. 利用可能サーバから CLP-NODE1 を選択して追加。
3. インスタンス ID の入力欄へ Node1 の `i-...` を設定。
4. CLP-NODE2 も追加し、Node2 の `i-...` を設定。
5. ノード名と Instance ID の対応を AWS コンソールと再照合。誤ると意図しないインスタンスの停止につながる。
6. OK → 次へ。

HTTP NP 解決先が利用不能のまま試験しない。S3、NP 解決、強制停止は別の役割であり、単なる VIP 移動の確認と障害時の排他制御の確認を区別する。

### 6.4 フェイルオーバグループの作成

1. グループ一覧で追加。
2. 名前 `failover1`、タイプはフェイルオーバグループ。
3. 起動可能サーバの順序：Node1、Node2。両ノードが候補になっていることを確認。
4. グループ属性：既定の自動起動を使用。意図しない自動フェイルバックを避けるためフェイルバック関連の設定は画面で確認し、必要に応じて手動運用とする。
5. 次へ進み、グループリソース一覧を開く。

### 6.5 AWS 仮想 IP リソースの追加（重要）

1. グループリソース一覧 → 追加。
2. タイプ：**AWS 仮想 IP リソース**（awsvip）、名前 `awsvip1` → 次へ。
3. 依存関係：指定なし → 次へ。
4. 復旧動作：既定値 → 次へ。
5. 詳細画面の共通タブで以下を設定。

| 項目 | 値 |
|---|---|
| IP アドレス | 10.1.0.20（/32 は入力しない） |
| VPC ID | 対象 VPC の vpc-... |
| ENI ID | Node1 の primary eni-... |

6. CLP-NODE1 のタブを選択し、個別に設定するを有効化。VPC ID は共通と同一、ENI ID は Node1 の ID。
7. CLP-NODE2 のタブも同様に個別設定を有効化。VPC ID は共通と同一、ENI ID は **Node2 の ID**。
8. 完了。

ENI ID はサーバ別設定が必須。両方を同じ ID にしない。ルートテーブル ID を入力する欄はこの標準設定にはない。VPC 内で事前登録された VIP のルートが更新対象となる。

NEC X 6.0 AWS ガイド 4.3 の AWS 仮想 IP リソース手順、および [リファレンスガイド][rg] 3.20 を参照。

### 6.6 モニタリソース

次へ進み、AWS 仮想 IP モニタリソース（awsvipw）が自動追加されていることを確認する。監視対象は `awsvip1`。初期検証では既定の監視・回復設定を使用する。

Multi-AZ なので AWS AZ モニタも追加する。

1. モニタリソース一覧 → 追加。
2. タイプ：AWS AZ モニタ、名前 `awsazw1`。
3. 監視（共通）：既定値 → 次へ。
4. 監視（固有）：共通のアベイラビリティーゾーンは Node1 の実際の AZ。
5. 各ノードのタブで個別に設定するを有効化し、それぞれの EC2 が属する実際の AZ を入力。
6. 回復動作：回復対象を `LocalServer` として設定。
7. 完了。ユーザ空間など既定で生成されたモニタは削除しない。

### 6.7 設定の反映・起動前確認

1. ウィザードを完了。
2. クラスタのプロパティ → タイムアウト タブでハートビートタイムアウトを確認し、サービス起動遅延時間を調整する。今回の検証では既定の 30 秒に対し 60 秒の遅延を例とする。実際の起動時間と強制停止の注意事項に合わせる。
3. 設定モードのツールバーで設定の反映を選択 → 確認ダイアログで OK。
4. 反映成功のメッセージが出たことを確認。反映エラーがあればクラスタを開始しない。
5. 両ノードで `clpfwctrl --add` を再実行して、新しい設定に必要な Windows Firewall 規則を追加する。
6. WebUI を操作モードに切り替え、ステータスタブ → クラスタ開始 → 開始。
7. 両サーバ、LAN/S3 ハートビート、NP 解決、モニタの状態を確認する。`failover1` が未起動で両ノードが正常な場合は Node1 でグループ起動を行う。

合格条件：Node1 の failover1 と awsvip1 が活性、Node2 側の同グループは非活性、監視に異常がないこと。WebUI で表示されたノード名と実際のホスト名を照合する。

## 7. VIP の動作確認

VIP の合格判定は WebUI の色だけでなく、Windows の IP、AWS のルート、クライアントからの通信という 3 点で行う。

### 7.1 初期状態：Node1 が Active

両ノードで実行する。

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Format-Table InterfaceAlias,IPAddress,PrefixLength,SkipAsSource
Get-NetIPAddress -AddressFamily IPv4 | Where-Object IPAddress -eq '10.1.0.20'
```

期待結果：Node1 のみ `10.1.0.20` が表示される。Node2 には表示されない。OS の実 IP は引き続き存在する。AWS コンソールの ENI の Private IP 一覧には VIP が表示されないことが正常（この方式は OS 上の IP とルートの制御）。

CloudShell（3.7 の `VPC_ID` を再設定して実行）：

```bash
VPC_ID=vpc-REPLACE
aws ec2 describe-route-tables --region ap-northeast-1 --filters "Name=vpc-id,Values=$VPC_ID" --query 'RouteTables[].{Table:RouteTableId,VIP:Routes[?DestinationCidrBlock==`10.1.0.20/32`].{ENI:NetworkInterfaceId,State:State}}' --output json
```

期待結果：すべての対象 VIP route が Node1 ENI、State が active。

同一 VPC 内の別クライアントで実施する。

```powershell
Test-NetConnection 10.1.0.20 -Port 29003
ping 10.1.0.20
```

期待結果：TCP 成功。ICMP は許可時のみ成功。ブラウザで `http://10.1.0.20:29003/` を開いて WebUI が表示されること。NEC の Windows 構築例も WebUI を VIP 経由の確認に利用している。WebUI 表示だけでは接続先ノードを識別できないことがあるため OS とルートの確認を省略しない。

### 7.2 手動フェイルオーバー：Node1 → Node2

1. 操作用 WebUI は VIP ではなく実 IP の URL を利用する。
2. 操作モード → ステータス → Node2 側のグループ移動を選択。
3. `failover1` を対象として確認画面で実行。
4. Node1 で非活性、Node2 で活性化するまで監視する。
5. 7.1 の PowerShell と AWS CLI を繰り返す。
6. クライアントから VIP TCP 接続を再試行する。

期待結果：Node1 に VIP なし、Node2 に VIP あり、対象ルートのターゲットは Node2 ENI、クライアントから同じ VIP に再接続可能。

必要なら Node1 にグループ移動して逆方向も確認する。AWS コンソールでルートを手動変更してはならない。CLUSTERPRO が自動更新したことを確認する試験である。

### 7.3 自動フェイルオーバー：Active EC2 停止

**隔離された検証環境でのみ実施する。** 作業前に両ノード正常、S3/LAN ハートビート、NP 解決、AWS 強制停止の設定が正しいことを確認する。Node1 を Active に戻してから開始する。

クライアントから簡単な TCP 連続確認を行う（Ctrl+C で終了）。

```powershell
while ($true) {
    $ok = Test-NetConnection 10.1.0.20 -Port 29003 -InformationLevel Quiet -WarningAction SilentlyContinue
    '{0:yyyy-MM-dd HH:mm:ss} TCP={1}' -f (Get-Date), $ok
    Start-Sleep -Seconds 2
}
```

`Test-NetConnection` 自体のタイムアウトがあるため、これは厳密な 2 秒間隔の RTO 計測ではない。必要なら別途高速な試験ツールを用いる。

1. AWS コンソールで Node1 の実 Instance ID を確認。
2. インスタンス状態 → インスタンスを停止。終了（Terminate）は選択しない。
3. Node2 の実 IP で WebUI を開き、障害検知と failover1 の起動を確認する。
4. Node2 の Windows に VIP が存在し、ルートが Node2 ENI に変わったことを確認する。
5. クライアントの TCP が再び成功することを確認し、切替開始・復旧時刻を記録する。
6. Node1 の EC2 を起動し、OS/クラスタ参加・監視の正常化を確認する。
7. 自動フェイルバック設定に応じた現在の Active を確認する。必要であればグループ移動により Node1 に戻す。

通常の EC2 停止は OS の正常終了を伴う場合があり、突然の電源断、AZ 障害、通信分断と同等の試験ではない。これらはフェンシング設計を含めた個別試験として計画する。既存 TCP セッションは切断され得るためアプリケーション再接続が必要。

### 7.4 合否表

| 確認 | 初期 | 手動切替後 | Node1 停止後 |
|---|---|---|---|
| Active | Node1 | Node2 | Node2 |
| Node1 の VIP | あり | なし | 停止 |
| Node2 の VIP | なし | あり | あり |
| VIP route のターゲット | Node1 ENI | Node2 ENI | Node2 ENI |
| クライアント TCP 29003 | 成功 | 再接続成功 | 再接続成功 |
| AWS VIP モニタ | 正常 | 正常 | 稼働側で正常 |

試験実績（時刻、WebUI スクリーンショット、Get-NetIPAddress、DescribeRouteTables 出力）を添付して完了とする。

## 8. トラブルシューティング

| 症状 | 確認点・対応 |
|---|---|
| インストール不可 | Windows 2025 対応バージョン、管理者権限、メディアのアーキテクチャ、ライセンスと更新レベルを確認 |
| WebUI 接続不可 | 実 IP の TCP 29003、EC2 SG、Windows Firewall、WebUI リスナー、管理経路を確認 |
| Node2 を追加できない | 物理 IP/名前解決、ノード間 SG、clpfwctrl、両ノード同一製品バージョン |
| AWS CLI コマンドが見つからない | システム PATH、CLI v2、再起動、サービス環境を確認 |
| Unable to locate credentials | IAM ロールのアタッチ、IMDSv2、資格情報の優先順位、サービスの実行環境を確認 |
| You must specify a region | Administrator の AWS CLI 設定、システム環境変数、サービス環境を確認 |
| AccessDenied / UnauthorizedOperation | Describe/ReplaceRoute 等の IAM、SCP、権限境界、Endpoint policy を確認 |
| AWS CLI タイムアウト | NAT/EC2 Endpoint、DNS、TCP 443、NACL、プロキシを確認 |
| VIP リソース正常だが通信不可 | クライアントサブネットの /32 ルート有無、ターゲット ENI、Source/Dest Check、Windows VIP、SG/FW を順に確認 |
| VIP が付与されない | 正しい awsvip 種別か、VPC 外アドレスか、ENI と VPC の設定、AWS CLI 結果に非 ASCII 文字がないか確認 |
| Node2 へ移動しても ENI が変わらない | 個別 ENI 設定、ルートが事前作成されているか、ReplaceRoute 権限と CloudTrail を確認 |
| S3 ハートビート異常 | バケット名、リージョン、ListBucket/PutObject/DeleteObject、SSE-S3、ネットワーク、時刻を確認 |
| 障害時に両ノード停止 | NP 解決先の可用性、全ハートビート途絶、フェンシング設定を調査。原因不明のまま強制起動しない |
| フェイルオーバー後に物理名の DNS が VIP を返す | NEC 6.3.14 の DNS 登録制御・静的物理 A レコードの注意を確認 |

AWS CloudTrail → イベント履歴で `ReplaceRoute`（必要に応じ `StopInstances` / `RebootInstances`）を検索すると、実行主体、対象ルート、エラーを調査できる。イベント反映には遅延があり得る。WebUI のアラート表示および NEC のログ収集手順で CLUSTERPRO の詳細ログを収集する。

本番環境では Terraform 等の IaC が VIP route のターゲットを初期 ENI に戻さないように、動的更新を運用設計に反映する。例：専用 `aws_route` リソースの `network_interface_id` の変更を lifecycle.ignore_changes の対象とする方針を検討する。ルートの削除・再作成や ENI 交換もクラスタ運用と調整する。

## 9. 撤去（検証環境が不要になった場合）

1. WebUI でフェイルオーバグループを停止し、クラスタを停止する。
2. 両ノードの VIP が非活性であることを確認。
3. 追加した VIP /32 ルートを対象テーブルから削除する（クラスタ使用中には削除しない）。
4. 必要なら NEC メンテナンスガイドの手順で CLUSTERPRO をアンインストール、OS 再起動。
5. 検証専用 EC2、IAM ロール、S3 バケット、NAT Gateway、EIP、SG 等を依存順に撤去。共用リソースは残す。
6. 課金が残る NAT Gateway、EIP、EBS、Endpoint を確認する。

## 付録 A. IGW/NAT がない Private Subnet の場合

NEC AWS ガイド 2.2.1 は AWS API 接続手段として VPC エンドポイントも挙げている。本書の主手順は NAT 方式であり、以下は閉域構成への変更点。

- EC2 API 用 Interface Endpoint：`com.amazonaws.ap-northeast-1.ec2`。両 AZ に配置、Private DNS を有効にし、Endpoint SG の TCP 443 をノード SG から許可する。
- S3 用 Gateway Endpoint：`com.amazonaws.ap-northeast-1.s3`。両ノードのルートテーブルに関連付け、バケットへの必要なアクションを Endpoint policy で許可する。
- STS の CLI 確認が必要なら `com.amazonaws.ap-northeast-1.sts` Interface Endpoint も追加し、リージョナル STS を使用する。VIP 制御に STS Endpoint が必須という意味ではない。
- `aws.amazon.com` は EC2 API Endpoint ではない。閉域構成では HTTP NP 解決用の常時稼働の Web サーバ（両ノードから到達可能で、クラスタノードとは独立した障害領域）を別途用意し、監視先を変更する。ここを解決できない場合は障害試験へ進まない。
- AWS CLI MSI と NEC インストーラは管理端末などで取得し、許可された経路で転送。OS 更新・管理経路・DNS・時刻同期も別途確保する。
- Route 53、NLB、TGW は今回必須ではない。VPC Peering 経由では VPC 外 CIDR の VIP を直接利用できないという NEC の制限がある。

参照：[AWS EC2 Interface Endpoint][vpce]、[NEC AWS 構築ガイド][awsnec] 2.2.1。

## 10. 参照した公式資料

| ID | 資料 | 参照箇所 |
|---|---|---|
| NEC-1 | [CLUSTERPRO X 6.0 for Windows ドキュメント一覧][index] | 2026-10-02 更新の各ガイド |
| NEC-2 | [AWS 向け HA クラスタ構築ガイド（Windows）][awsnec] | 2.2.1、4.1〜4.3（VIP 方式） |
| NEC-3 | [インストール&設定ガイド][ig] | 2.6、3.8、4.2.1、第 5 章、第 6 章 |
| NEC-4 | [スタートアップガイド][sg] | 4.2.6〜4.2.11、6.2（通信ポート、IAM）、6.3.14（VIP 制約） |
| NEC-5 | [リファレンスガイド：グループリソース][rg] | 3.20 AWS 仮想 IP リソース |
| NEC-6 | [Windows 動作環境][spec] | 対応 OS、必要メモリ・ディスク |
| NEC-7 | [仮想マシン専用ライセンス][vm] | AWS での VM ライセンス利用 |
| NEC-8 | [クラウド動作環境][cloud] | AWS 動作確認製品 |
| NEC-9 | [NEC 公式ブログ：AWS 設定編][blogaws] / [Windows 編][blogwin] | 画面付きの X 5.2 構築例。6.0 では NEC-2/3 を優先する |
| NEC-10 | [NEC 公式ブログ：X 6.0 S3 ハートビート][bloghb] | S3 の設定例、推奨事項 |
| AWS-1 | [AWS CLI インストール][cli] | Windows MSI |
| AWS-2 | [AWS ルートテーブル管理][routes] | ルート追加・更新 |
| AWS-3 | [EC2 Interface Endpoint][vpce] | 閉域 API 接続 |
| NEC-11 | [試用版][trial] | 試用メディア・ライセンスの入手 |

[index]: https://docs.nec.co.jp/software/clustering/clusterpro_x/x60/clp_x60_windows/index.html
[awsnec]: https://docs.nec.co.jp/sites/default/files/minisite/static/4b31276e-83af-4fdb-a117-f79f5a6f8276/clp_x60_windows/HOWTO_AWS_X60_Windows_JP/HOWTO_AWS_Windows.html
[ig]: https://docs.nec.co.jp/software/clustering/clusterpro_x/x60/clp_x60_windows/W60_IG_JP/W_IG.html
[sg]: https://docs.nec.co.jp/sites/default/files/minisite/static/ac1161c9-b6b9-4522-931a-222bcd55ce60/clp_x60_windows/W60_SG_JP/W_SG.html
[rg]: https://docs.nec.co.jp/software/clustering/clusterpro_x/x60/clp_x60_windows/W60_RG_JP/W_RG_03.html
[spec]: https://jpn.nec.com/clusterpro/clpx/sysrep_w.html
[vm]: https://jpn.nec.com/clusterpro/clpx/vm.html
[cloud]: https://jpn.nec.com/clusterpro/clpx/sysrep_cloud.html
[trial]: https://jpn.nec.com/clusterpro/clpx/trial.html
[blogaws]: https://jpn.nec.com/clusterpro/blog/20251015.html
[blogwin]: https://jpn.nec.com/clusterpro/blog/20251016.html
[bloghb]: https://jpn.nec.com/clusterpro/blog/20261009.html
[cli]: https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/cli-chap-install.html
[routes]: https://docs.aws.amazon.com/vpc/latest/userguide/WorkWithRouteTables.html
[vpce]: https://docs.aws.amazon.com/jp_ja/AWSEC2/latest/UserGuide/interface-vpc-endpoints.html

```
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "ap-northeast-1"
}

# RDP接続元のグローバルIPv4アドレス。例: 203.0.113.10/32
variable "admin_cidr" {
  type = string
  validation {
    condition     = can(cidrnetmask(var.admin_cidr)) && endswith(var.admin_cidr, "/32")
    error_message = "RDP接続元のIPv4アドレスを /32 で指定してください。"
  }
}

locals {
  name     = "clusterpro-test"
  vpc_cidr = "10.0.0.0/16"
  subnets = {
    a = { az = "ap-northeast-1a", cidr = "10.0.1.0/24" }
    c = { az = "ap-northeast-1c", cidr = "10.0.2.0/24" }
  }
  nodes = {
    a1 = { cluster = "a", subnet = "a", ip = "10.0.1.10" }
    a2 = { cluster = "a", subnet = "c", ip = "10.0.2.10" }
    b1 = { cluster = "b", subnet = "a", ip = "10.0.1.20" }
    b2 = { cluster = "b", subnet = "c", ip = "10.0.2.20" }
  }
  clusters = {
    a = { vip = "10.1.0.10", initial_node = "a1" }
    b = { vip = "10.1.0.20", initial_node = "b1" }
  }
}

resource "aws_vpc" "test" {
  cidr_block           = local.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags = { Name = local.name }
}

resource "aws_subnet" "test" {
  for_each          = local.subnets
  vpc_id            = aws_vpc.test.id
  cidr_block        = each.value.cidr
  availability_zone = each.value.az
  tags = { Name = "${local.name}-${each.key}" }
}

# テスト用: Public IP + IGW でRDPとAWS API通信を実現。NAT/VPCE不要。
resource "aws_internet_gateway" "test" {
  vpc_id = aws_vpc.test.id
  tags = { Name = local.name }
}

resource "aws_route_table" "test" {
  vpc_id = aws_vpc.test.id
  tags = { Name = local.name }
}

resource "aws_route_table_association" "test" {
  for_each       = aws_subnet.test
  subnet_id      = each.value.id
  route_table_id = aws_route_table.test.id
}

resource "aws_route" "internet" {
  route_table_id         = aws_route_table.test.id
  destination_cidr_block = "0.0.0.0/0"
  gateway_id             = aws_internet_gateway.test.id
}

# 4台のみの専用VPC内とVIPからの通信を許可。外部からは管理端末のRDPのみ。
resource "aws_security_group" "test" {
  name   = local.name
  vpc_id = aws_vpc.test.id

  ingress {
    description = "Lab internal traffic and VIP sources"
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = concat([local.vpc_cidr], [for c in values(local.clusters) : "${c.vip}/32"])
  }

  ingress {
    description = "RDP from administrator only"
    from_port   = 3389
    to_port     = 3389
    protocol    = "tcp"
    cidr_blocks = [var.admin_cidr]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# Windows Administratorパスワードの復号用。秘密鍵はTerraform stateに保存しない。
resource "aws_key_pair" "test" {
  key_name   = local.name
  public_key = file("${path.module}/clusterpro-test.pub")
}

data "aws_ssm_parameter" "windows" {
  name = "/aws/service/ami-windows-latest/Windows_Server-2025-English-Full-Base"
}

# 推奨のS3ハートビート用。クラスタごとに分離する。
resource "aws_s3_bucket" "heartbeat" {
  for_each      = local.clusters
  bucket_prefix = "${local.name}-${each.key}-hb-"
  force_destroy = true
}

resource "aws_iam_role" "cluster" {
  for_each = local.clusters
  name     = "${local.name}-${each.key}"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_instance_profile" "cluster" {
  for_each = local.clusters
  name     = "${local.name}-${each.key}"
  role     = aws_iam_role.cluster[each.key].name
}

# Windows Server 2025 x 4。OSディスクのみ（AMI既定の容量/設定）。
resource "aws_instance" "node" {
  for_each                    = local.nodes
  ami                         = data.aws_ssm_parameter.windows.value
  instance_type               = "m7i.large"
  subnet_id                   = aws_subnet.test[each.value.subnet].id
  private_ip                  = each.value.ip
  associate_public_ip_address = true
  vpc_security_group_ids      = [aws_security_group.test.id]
  key_name                    = aws_key_pair.test.key_name
  iam_instance_profile        = aws_iam_instance_profile.cluster[each.value.cluster].name

  # AWS仮想IPリソースで必須。VIPはENIの通常のPrivate IPではない。
  source_dest_check = false

  metadata_options {
    http_endpoint = "enabled"
    http_tokens   = "required"
  }

  # 最新AMIの更新だけで構築済みクラスタが再作成されないようにする。
  lifecycle {
    ignore_changes = [ami]
  }
  tags = { Name = "${local.name}-${each.key}" }
}

# NEC X 6.0 スタートアップガイド 6.2.17 の対象機能の権限のみ。
resource "aws_iam_role_policy" "cluster" {
  for_each = local.clusters
  name     = "clusterpro-aws-vip"
  role     = aws_iam_role.cluster[each.key].id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "ec2:DescribeNetworkInterfaces",
          "ec2:DescribeVpcs",
          "ec2:DescribeRouteTables",
          "ec2:DescribeAvailabilityZones",
          "ec2:DescribeInstances",
          "ec2:DescribeInstanceAttribute"
        ]
        Resource = "*"
      },
      {
        Effect   = "Allow"
        Action   = "ec2:ReplaceRoute"
        Resource = aws_route_table.test.arn
      },
      {
        Effect = "Allow"
        Action = ["ec2:StopInstances", "ec2:RebootInstances"]
        Resource = [for k, n in local.nodes : aws_instance.node[k].arn if n.cluster == each.key]
      },
      {
        Effect   = "Allow"
        Action   = "s3:ListBucket"
        Resource = aws_s3_bucket.heartbeat[each.key].arn
      },
      {
        Effect   = "Allow"
        Action   = ["s3:PutObject", "s3:DeleteObject"]
        Resource = "${aws_s3_bucket.heartbeat[each.key].arn}/*"
      }
    ]
  })
}

# VIP用 /32 ルートを事前に作る。初期ターゲットはA1/B1。
resource "aws_route" "vip" {
  for_each               = local.clusters
  route_table_id         = aws_route_table.test.id
  destination_cidr_block = "${each.value.vip}/32"
  network_interface_id   = aws_instance.node[each.value.initial_node].primary_network_interface_id

  # フェイルオーバー後にTerraformがENIを旧Activeへ戻さないようにする。
  lifecycle {
    ignore_changes = [network_interface_id]
  }
}

# Cluster WebUIで設定するID、RDP接続先、検証用の情報。
output "vpc_id" {
  value = aws_vpc.test.id
}

output "route_table_id" {
  value = aws_route_table.test.id
}

output "nodes" {
  value = { for k, n in aws_instance.node : k => {
    instance_id = n.id
    eni_id      = n.primary_network_interface_id
    private_ip  = n.private_ip
    public_ip   = n.public_ip
    az          = n.availability_zone
  } }
}

output "clusters" {
  value = { for k, c in local.clusters : k => {
    vip              = c.vip
    heartbeat_bucket = aws_s3_bucket.heartbeat[k].bucket
    initial_node     = c.initial_node
  } }
}

```

```
# WebSAM JobCenter R17.2 Classic Mode クラスタ構築手順書

AWS EC2 / Windows Server 2025 / CLUSTERPRO X 6.0 for Windows VM  
作成日：2026-12-14

## 1. 目的と前提

既存のAWS仮想IP（awsvip）構成にJobCenterを追加し、運用系から待機系への切替時に、同じサイト名・VIP・ジョブ定義を利用できることを確認する。

JobCenter R17.2（2026年7月28日出荷）のクラシックモードを対象とする。R17.2 Classicのリリースメモ3.1.2ではWindows Server 2025 x64が対応対象。Server Coreは対象外である。[1][2]

**重要：前回のVIPのみの環境ではJobCenterのHA構築は完了しない。** サイトDB用の共有またはミラーディスクが必要である。本書ではMulti-AZを維持するため、各EC2にEBSを1本追加しCLUSTERPROでミラーリングする。[3][5][6]

本書はNEC公式資料を組み合わせた検証環境向け手順案であり、AWS上で実機検証済みではない。PPガイド第8版は一般的なFIP・仮想コンピュータ名構成を例示するが、CLUSTERPRO X 6.0のAWSではこれらのリソースが使用できない。[4][7] 本書ではAWS仮想IPと静的な名前解決に読み替える。この組み合わせのJobCenter固有の動作保証は確認できていないため、後述の起動・接続試験を必須とし、正式採用前にはNECへ確認すること。

## 2. 構成・パラメータ

前回の4台構成を流用する。クラスタAをMG、クラスタBをSVと仮定する。MGのみのHA検証であればAの2台だけで実施できる。MG/SVのインストール資材は共通だが、使用する製品権利・ライセンスは役割に合わせる。[4]

```mermaid
flowchart LR
    subgraph VPC[10.0.0.0/16]
        A[MG site: jc-mg / 10.1.0.10] <-->|JobCenter通信| B[SV site: jc-sv / 10.1.0.20]
        A --> A1[MG01 / AZ-a]
        A -.切替.-> A2[MG02 / AZ-c]
        B --> B1[SV01 / AZ-a]
        B -.切替.-> B2[SV02 / AZ-c]
        A1 <-->|EBSミラー| A2
        B1 <-->|EBSミラー| B2
    end
```

| 項目 | MG01 | MG02 | SV01 | SV02 |
|---|---|---|---|---|
| クラスタ | A | A | B | B |
| Windows名（例） | MG01 | MG02 | SV01 | SV02 |
| Private IP | 10.0.1.10 | 10.0.2.10 | 10.0.1.20 | 10.0.2.20 |
| AZ | 1a | 1c | 1a | 1c |
| ローカルサイトのマシンID | 101 | 102 | 201 | 202 |
| JobCenterローカルインストール先 | C:\JobCenter\SV | 同左 | 同左 | 同左 |
| ミラー用EBS（検証例） | gp3 20 GiB | 同左 | 同左 | 同左 |

| 項目 | Cluster A（MG） | Cluster B（SV） |
|---|---|---|
| サイト名（例） | jc-mg | jc-sv |
| サイトFQDN（例） | jc-mg.lab.test | jc-sv.lab.test |
| VIP | 10.1.0.10 | 10.1.0.20 |
| クラスタサイトのマシンID | 1001 | 2001 |
| DBパス | X:\Jobdb | X:\Jobdb |
| フェイルオーバグループ | 既存のVIP用グループ | 同左 |
| クラスタパーティション | R:（RAW） | R:（RAW） |
| データパーティション | X:（NTFS） | X:（NTFS） |
| 起動方式 | Windowsサービス | Windowsサービス |
| ワークスペース（例） | mgws | svws |
| JCログインユーザ（例） | jcadmin | jcadmin |

マシンID、サイト名、ドライブ文字は例。既存の値との重複がないことを確認する。クラスタサイトのIDはノード切替後も不変。ワークスペース・JCログインユーザはOSユーザとは別に管理する。[3]

## 3. 必要な資材

- [ ] JobCenter R17.2の製品メディア（または利用可能な試用版）、必要なMG/SVライセンス、CL/Win
- [ ] LicenseManager（JobCenterメディアに収録）
- [ ] CLUSTERPRO X 6.0 for Windows VMのインストール・VIP構築完了
- [ ] CLUSTERPROミラーディスク機能の利用権（契約・製品構成を確認）
- [ ] 4台のWindows Server 2025 Desktop Experience、x64。同一クラスタ内のJobCenter版・パッチ・設定を一致させる
- [ ] 各EC2に専用データEBS（初期化可能な空ディスク）
- [ ] 管理者権限、RDP接続、既存クラスタの構成バックアップ

試用版の有無・申請：[NEC JobCenterダウンロードページ](https://jpn.nec.com/websam/jobcenter/download.html) の「試用版」を参照。利用期間・ノード数・ライセンスの条件は入手した資材で確認する。

今回はAD、NLB、RDS、FSx、追加DNSサーバー、Web機能を構築しない。JobCenterのサイトDBは外部RDBの意味ではない。

## 4. AWS側の追加設定

### 4.1 EBS

EC2コンソール → Elastic Block Store → ボリューム → ボリュームの作成。タイプgp3、20 GiB（検証用の選定値）、接続先EC2と同じAZを選択する。各ノードに別のボリュームを1個ずつ作成し、アタッチする。Multi-AZの2台間で同じEBSを共有しない。

既存Terraformに追加する場合は、実際のEC2リソース定義を確認してから各 `aws_instance` に次のブロックを追加する方法、または `aws_ebs_volume` と `aws_volume_attachment` で追加する方法がある。既存ノードの再作成・既存EBS削除を避けるため、後者を優先し、planを確認する。以下は前回と同じ `aws_instance.node` がfor_eachで4台を管理している場合の追加例（既存コードと照合の上で使用、未実行）。

```hcl
resource "aws_ebs_volume" "jobcenter" {
  for_each          = aws_instance.node
  availability_zone = each.value.availability_zone
  type              = "gp3"
  size              = 20
  encrypted         = true

  tags = { Name = "jobcenter-${each.key}" }
}

resource "aws_volume_attachment" "jobcenter" {
  for_each    = aws_instance.node
  device_name = "/dev/sdf"
  volume_id   = aws_ebs_volume.jobcenter[each.key].id
  instance_id = each.value.id
}
```

`terraform plan` でEBSと接続のみの追加であることを確認する。すでに別手段で接続済みなら重複作成しない。Windows上のディスク番号はデバイス名から推測しない。

### 4.2 ルート・SG・IAM

前回のVIPルートとSource/Destination Check無効、IAMロールを維持する。VIPのルート変更をTerraformで上書きしない。JobCenterそのもののために追加のAWS API権限は本構成では不要（EBSミラーリングはCLUSTERPROで行う）。

既存のSGがVPC CIDRと2つのVIPを送信元として全内部通信を許可している場合、SG追加は不要。RDPの外部許可を管理者IPに限定する。JobCenterのポートをインターネットへ公開しない。

JobCenter R17.2 インストーラの既定TCPポート（[2] 3.4、[1] 2.5.2）：

| TCP | 機能 | 今回の扱い |
|---:|---|---|
| 607 | NQS | MG/SV双方向の新規接続に必要 |
| 609 | JNWENGINE | 製品既定設定を維持 |
| 611 | JCCOMBASE | CL/Win・MG/SV通信 |
| 23116 | JCCOMBASE OVER SSL | TLS利用時 |
| 10012 | JNWEVENT | イベント連携等を利用する場合 |
| 23141 | JCNATS | 製品既定設定を維持。外部公開不要 |
| 23180 | JCWEBSERVER | Web機能を利用する場合 |

Windows Firewallの例外はインストーラで登録し、アクティブなプロファイルに適用されたことを確認する。CLUSTERPROのミラー通信も必要なので、既存のCLUSTERPROルールを維持し、CLUSTERPROのファイアウォール設定手順を再実施する。[7] SGはステートフルだが、SVからMGへの新規コネクションは応答通信とは異なる。

## 5. Windowsの事前確認と名前解決

対象：全ノード。管理者PowerShellで実施。

```powershell
hostname
Get-NetIPAddress -AddressFamily IPv4
Get-Disk | Format-Table Number,FriendlyName,SerialNumber,Size,PartitionStyle,IsBoot,IsSystem
Get-NetConnectionProfile
Get-NetAdapterBinding -ComponentID ms_server
Test-Path $env:TEMP
Test-Path $env:TMP
```

- ホスト名を固定する。既にCLUSTERPRO構築済みの場合、上表と実名が違っても安易にリネームせず、本書のホスト名・設定例を実名に読み替える。
- Microsoftネットワーク用ファイルとプリンタ共有のバインドを確認する。
- 英語版AMIには英語のJobCenterインストール言語を選択する。日本語言語パックを使用する場合はリリースメモ3.1.2.1のシステムロケール・表示言語・システムアカウントへの適用を行う。[2]
- クラスタ内で同じ名前のJobCenter特権OSユーザを用いる。今回は各ノードにローカル `jcadminos` を用意し、Administrators所属とする。クラスタ内で認証条件を揃える（検証用の強いパスワードを用いる）。

```powershell
# 未作成の場合のみ。パスワードを入力するため平文をファイルに残さない。
$pw = Read-Host 'JobCenter OS account password' -AsSecureString
New-LocalUser -Name 'jcadminos' -Password $pw
Add-LocalGroupMember -SID 'S-1-5-32-544' -Member 'jcadminos'
```

インストールガイド2.5.2のユーザー権限を照合する。特にサービスログオン、トークン置換、グローバルオブジェクト作成を確認し、セットアップが付与する権限を勝手に削除しない。必要な権限を `secpol.msc` → ローカルポリシー → ユーザー権利の割り当てで確認する。[1]

### 5.1 AWSで使用できないリソース

CLUSTERPRO X 6.0はAWS上で通常のFIPおよび仮想コンピュータ名リソースを使用できない。[7] 既存のawsvipを維持し、JobCenterの論理サイト名がそのVIPを指すようにする。以下は検証用の代替案であり、NECがAWSとJobCenterの組み合わせとして保証した手順ではない。

### 5.2 OS側のhosts（簡易検証）

各Windowsノードで `C:\Windows\System32\drivers\etc\hosts` を管理者で開く。既存設定は保存し、重複する古いエントリを除いて、次を追加する。CL/Winを別端末に入れる場合はその端末にも必要。

```text
10.0.1.10 MG01 MG01.lab.test
10.0.2.10 MG02 MG02.lab.test
10.0.1.20 SV01 SV01.lab.test
10.0.2.20 SV02 SV02.lab.test
10.1.0.10 jc-mg jc-mg.lab.test
10.1.0.20 jc-sv jc-sv.lab.test
```

物理FQDNは実環境で正しく解決される名前に置換する。VIPは切替前後で同じなのでhostsの変更は不要。

```powershell
ipconfig /flushdns
[System.Net.Dns]::GetHostAddresses('jc-mg')
[System.Net.Dns]::GetHostEntry('10.1.0.10')
[System.Net.Dns]::GetHostAddresses('jc-sv')
[System.Net.Dns]::GetHostEntry('10.1.0.20')
```

**正引きだけでは不十分。** OSの逆引きがhostsで期待どおりにならない場合は次の作業へ進まず、Route 53 Private Hosted Zone等にA/PTRレコードを設定する（固定VIPを指す静的レコードであり、AWS DNSリソースによる切替は不要）。JobCenterのresolv.defも別途設定する。`nslookup` はDNSへの直接問い合わせでありhostsの動作確認とは異なる。[3][4]

## 6. CLUSTERPROミラーディスクの追加

参照：[5] 4.2、4.3、[6] 2.6.2。

### 6.1 ディスク準備（両ノード）

1. Cluster WebUIの操作モードで既存VIPグループを停止する。構成をエクスポートする。
2. Windowsの `diskmgmt.msc` を開く。追加した空EBSを容量・識別情報で特定し、OSディスクでないことを確認する。
3. 必要なら対象ディスクをオンライン、GPTで初期化し、ベーシックディスクとして使用する。
4. 最初のシンプルボリュームを2048 MBで作成し、R:を割り当てる。フォーマットしない（RAW）。NEC指定の最小は1024 MB。
5. 残りの領域にシンプルボリュームを作成し、X:を割り当て、NTFSでフォーマットする。
6. 相手側でも同一ドライブ文字・同一パーティションサイズにする。データパーティションはバイト単位で一致させる。

```powershell
Get-Partition -DriveLetter R,X | Select-Object DriveLetter,Size
Get-Volume -DriveLetter R,X | Select-Object DriveLetter,FileSystem,Size
```

CLUSTERPROの `clpvolsz` コマンドで正確なサイズを照合する（調整が必要な場合は[6] 2.6.2およびコマンドリファレンス）。既存データのあるディスクを再初期化しない。R:は通常のデータ保存先ではない。

### 6.2 ミラーリソース登録

Cluster WebUIの設定モードで既存のVIPグループを編集する。

| 項目 | 設定 |
|---|---|
| タイプ | ミラーディスクリソース |
| 名前 | md-jobcenter（例） |
| データパーティション | X: |
| クラスタパーティション | R: |
| ミラー通信 | 既存のノード間プライベート通信経路 |

設定を反映し、要求されたクラスタ操作・再起動を実施する。最初のミラー構築が完了し正常状態になるまでJobCenterサイトを作成しない。既存のデータがある場合は初期ミラー方向を誤らないこと。追加EBSが空の場合のみ本手順をそのまま適用する。

### 6.3 ミラーとVIPの事前動作試験

運用系でグループを起動し、VIPとX:が利用可能であることを確認する。

```powershell
Get-NetIPAddress -AddressFamily IPv4
Test-Path X:\
Set-Content -Path X:\mirror-test.txt -Value 'mirror check'
```

Cluster WebUIでグループを待機系へ移動する。旧運用系でディスクが非活性、新運用系で同一ファイルが読めること、VIPルートが新運用系ENIへ切り替わることを確認する。

```powershell
Get-Content X:\mirror-test.txt
```

ミラーが正常になったことを確認して運用系へ戻す。両ノードから同時にX:へ書き込めるような設定にしない。

## 7. LicenseManagerのインストール（全ノード）

[1] 2.3.2、2.4参照。メディアをQ:と仮定する。

1. 「プログラムと機能」でWebSAM LicenseManagerの有無を確認する。既存の対応版があれば重複インストールしない。
2. `Q:\PACKAGE\LM\WINDOWS\x64` の `setup.exe` と `lmsetup-x64.msi` を同じローカルフォルダへコピーし、setup.exeを管理者として実行する。
3. ウィザードで既定のインストール先を選び完了する。
4. 正式ライセンスの場合は、購入資材に記載された型番とコードワードを `C:\Program Files\wsnlesd\etc\opt\wsnlesd\lockinfo` に登録する（拡張子なし）。実際のインストール先に読み替える。

```text
<購入した型番> <交付されたコードワード>
```

コードワードを共有ログやGitへ保存しない。試用期間は[1] 2.4.1および実際のライセンス条件で確認する。コードワード確認・試用残日数は同章のwsnlcheckを使用する。

## 8. JobCenter MG/SVのインストール（全ノード）

[1] 2.5.2（本文27～43ページ）を参照。全ノードで同じ版を使用する。

### 8.1 インストーラ起動

```powershell
Start-Process 'Q:\PACKAGE\JB\WINDOWS\MGSV\x64\jcsetup.exe' -Verb RunAs -Wait
```

### 8.2 設定値

ウィザードの画面を順に進める。画面上の入力欄名が異なる場合は該当バージョンの公式画面を優先する。

| 画面 | 設定例 |
|---|---|
| インストールタイプ | 新規、既存設定ファイルを読み込まない |
| インストール言語 | OS言語と合わせる（英語AMIでは英語） |
| インストールフォルダ | C:\JobCenter\SV（全ノード共通） |
| 実行基盤 | クラシックモード |
| プログラムフォルダ | JobCenter\SV |
| 特権ユーザ | ローカル / jcadminos / 実際のOSパスワード |
| JobCenterグループ | JobCenter |
| 認証認可 | ローカルサイト用ワークスペース、JCログインユーザ、専用パスワード |
| IP設定 | ノード自身のPrivate IP（VIPやPublic IPではない） |
| ホスト名、FQDN | ノード自身の実際の名前 |
| TCPポート | 既定値、Windows Firewall例外を有効化 |
| NQSマシンID | MG01=101、MG02=102、SV01=201、SV02=202 |
| 文字コード | UNICODE（全ノード統一、後から変更不可） |

設定確認画面で値を確認してインストールを開始する。Visual C++再頒布パッケージのインストールで3010が出た場合はOS再起動後に再実行する。[1]

### 8.3 インストール確認

```powershell
Test-Path 'C:\JobCenter\SV'
Get-Service | Where-Object DisplayName -like '*JobCenter*' |
    Format-Table Name,DisplayName,Status,StartType
Get-NetTCPConnection -State Listen -ErrorAction SilentlyContinue |
    Where-Object LocalPort -in 607,609,611,23116,10012,23141,23180
```

「プログラムと機能」およびインストールガイド7章で版を確認する。インストール完了時の権限確認手順も実施する。ローカルサイトの稼働確認が終わったら、スタートメニュー → JobCenter → サーバの環境設定 → サイト → `(local)` を右クリック → 停止。サービスの自動起動設定も確認し、今回使用しないローカルサイトがOS再起動で起動しないようにする。クラスタ用サービスはまだ作成しない。

## 9. JobCenter専用の名前解決（全ノード）

PPガイド第1章(3)と[1] 2.5.2に従い、`C:\JobCenter\SV\etc\resolv.def` を設定する。既存ファイルをバックアップし、4台に同じ対応表を配置する。下記はPPガイドの短縮名→FQDNの並びを用いた検証例。R17.2インストーラがFQDN→短縮名で生成する場合もあるため、使用版の環境構築ガイド2.4.2に従い、正規名として扱われる名前とサイト名の一致を確認する。

```text
10.0.1.10 MG01 MG01.lab.test
10.0.2.10 MG02 MG02.lab.test
10.0.1.20 SV01 SV01.lab.test
10.0.2.20 SV02 SV02.lab.test
10.1.0.10 jc-mg jc-mg.lab.test
10.1.0.20 jc-sv jc-sv.lab.test
```

```powershell
Get-Content 'C:\JobCenter\SV\etc\resolv.def'
```

ファイル名に `.txt` を付けない。物理名・サイト名の大文字小文字を実際の設定と揃える。OS側のhostsとJobCenterのresolv.defは別物であり、片方だけで必ず動作するとは限らない。[4]

## 10. JobCenterクラスタサイトの作成（運用系のみ）

[3] 2.4.3～2.4.7、[4] 第1章(3)(4)。ここからはクラスタAで実施し、完了後にクラスタBで同じ作業を行う。

### 10.1 前提確認

- 両ノードのローカルサイト停止済み。
- 運用系で既存フェイルオーバグループを起動、awsvipとmd-jobcenterが正常。
- サイト名とVIPが正逆引き可能で、当該VIPが実際に運用系で有効。
- X:が利用可能で、ミラー同期が正常。
- 新規DBパス `X:\Jobdb` が他サイトのDBと重複しない。

```powershell
# MG01（SV01ではIPを10.1.0.20に変更）
Get-NetIPAddress -IPAddress 10.1.0.10
Test-Path X:\
[System.Net.Dns]::GetHostAddresses('jc-mg')
```

### 10.2 新規サイトの登録

1. スタートメニュー → JobCenter → サーバの環境設定を管理者で起動する。
2. 左ペイン「サイト」を選び、右ペインの空白を右クリック → サイトの追加 → 新規サイト。
3. 下表の値を指定する。R17.2で認証情報の入力が表示される場合はクラスタサイト用のワークスペース・JCログインユーザ・パスワードを指定する。

| 項目 | MG01 | SV01 |
|---|---|---|
| サイト名 | jc-mg | jc-sv |
| マシンID | 1001 | 2001 |
| DBパス | X:\Jobdb | X:\Jobdb |
| ワークスペース | mgws | svws |
| JCログインユーザ | jcadmin | jcadmin |

4. OKを押してサイトの追加完了を確認する。X:\Jobdbに製品が生成したデータが存在することを確認する。
5. 待機系では新規サイトを作成しない。同じDBを後で登録する。

### 10.3 VIP待受設定

クラスタサイトの `X:\Jobdb\etc\daemon.conf` を確認する。設定済みの場合は重複行を作らず、次の値にする（MG側例）。SV側は10.1.0.20にする。

```ini
ipaddress=10.1.0.10
```

クラスタサイトとローカルサイトを同時稼働する場合に待受IPの分離が必要となる。本書はクラスタサイトのみの運用だが、VIP待受の明確化を目的として設定する。ローカルサイトを将来有効にするときはローカルの `etc\daemon.conf` に物理Private IPを設定する。[3] 2.4.6。

### 10.4 起動・停止確認とWindowsサービス作成

[3] 2.4.7に従い、サーバの環境設定で対象クラスタサイトを右クリックして `起動（cjcpw）` を実行し、正常起動を確認して停止する。起動したままログオフしない。

次に `起動（サービス）` を選択する。初回のサービス登録確認では「はい」を選択する。サービスとしての起動を確認して停止する。

```powershell
Get-Service | Where-Object DisplayName -like '*JobCenter*' |
    Format-Table Name,DisplayName,Status,StartType
```

表示名 `JobCenter Service(jc-mg)`（SV側はjc-sv）が登録されていることを確認する。サービスの実名はこの出力から確認する。サイト停止後にサービス起動が自動になっていないことを確認する。

## 11. 待機系への登録（MG02 / SV02）

1. 運用系のJobCenterクラスタサイトを停止する。両サイトが停止した状態で既存CLUSTERPROグループを待機系へ移動する。
2. 待機系でawsvipとX:が正常であることを確認する。
3. サーバの環境設定 → サイトの追加 → 既存サイト → `X:\Jobdb` を選択する。すでに登録済みなら重複登録不要。
4. 同じサイト名・マシンIDが表示されることを確認する。
5. cjcpw起動→停止、サービス起動（初回サービス登録）→停止をそれぞれ確認する。
6. 旧運用系のサイトが停止したままであることを確認する。CLUSTERPROグループを元の運用系へ戻す。

待機系でDBを新規作成したり、運用系・待機系を同時起動したりしない。[3][4]

## 12. CLUSTERPROへのJobCenterサービス登録

[4] 第1章(5)のサービス起動方式（本文17～20ページ）。cjcpw用スクリプト方式も公式に存在するが、今回はWindowsサービス方式に統一する。

### 12.1 サービスリソース

1. 両ノードでJobCenterを停止済みであることを確認する。Cluster WebUI操作モードで対象のフェイルオーバグループを停止する。
2. 設定モード → 対象グループ → リソース追加 → サービスリソース。
3. 以下を設定する。

| 項目 | MG側 | SV側 |
|---|---|---|
| リソース名 | JCService | JCService |
| サービス名 | JobCenter Service(jc-mg) | JobCenter Service(jc-sv) |
| 依存関係 | awsvipおよびmd-jobcenter | 同左 |

サービス名は詳細画面の「接続」から実在するサービスを選択する。旧版と実名が異なる場合は表示された名称を優先する。

**依存関係は必ず確認する。** JobCenterを起動する時点でVIPとミラーディスクが両方活性でなければならない。既定の依存関係で保証されなければ明示的に指定する。サービス起動失敗時の無制限再試行は設定しない。

```mermaid
flowchart TD
    VIP[awsvip] --> JC[JCService]
    MD[md-jobcenter] --> JC
    JC --> MON[サービスモニタ]
```

起動はVIP・ミラーディスク → JobCenter。停止はJobCenter → VIP・ミラーディスク。サービスの停止完了前にディスクを切り離さない。

### 12.2 サービス監視

1. 自動追加されたサービスモニタを開く。
2. 監視対象がJCServiceであることを確認する。
3. 回復対象を該当フェイルオーバグループにする。
4. PPガイドの例に従い最大再活性回数を0に設定する。フェイルオーバ回数・復旧動作も実際の設定画面で確認し、意図しない停止・再起動を避ける。
5. 設定保存・反映を行い、必要なクラスタ操作を実施する。

### 12.3 起動確認

Cluster WebUI操作モードで運用系のグループを起動する。awsvip、ミラーディスク、サービス、監視が正常であることを確認する。JobCenterの通常起動・停止は以後CLUSTERPRO経由で行う。個別に `Start-Service` でクラスタサービスを起動しない。

## 13. CL/Win接続とジョブ実行試験

[1] 2.6.1、[4] 第1章(6)(7)。CL/WinをVPC内の既存Windows EC2の1台にインストールする（追加EC2不要）。利用メディアのCL/Winインストーラを実行し、同じR17.2版にする。CL/Winを試験対象の反対側クラスタのEC2から使うと、切替前後の接続を独立に確認できる。

```powershell
Test-NetConnection jc-mg -Port 611
Test-NetConnection jc-sv -Port 611
Test-NetConnection jc-mg -Port 607
Test-NetConnection jc-sv -Port 607
```

1. CL/Winを起動し接続先サーバに `jc-mg` を指定する。
2. クラスタサイト作成時のJCログインユーザ・パスワードで接続し、対象ワークスペースを選ぶ。OSのjcadminosとは区別する。
3. マネージャフレームのサイトを確認する。PPガイドの既定キュー例は `guibs_1`、`guitp_1`、`guilb_def`、`guinw`。利用版・初期設定による違いは現行マニュアルで確認する。
4. ユーザフレームのジョブネットワーク画面からテスト用JNW `HA_TEST` を新規作成し、単位ジョブを1個配置する。
5. 実行スクリプトとして、以下のようなWindowsバッチを設定する。実行ユーザは当該サイトで登録済みのユーザを選択する。

```bat
@echo off
hostname
whoami
echo HA_TEST_OK
exit /b 0
```

6. 保存して即時投入し、トラッカ上の正常終了、標準出力と実行ノード名を確認する。
7. `jc-sv` にも接続して、独立したサイトで同じローカル実行確認を行う。

注：JobCenter R17.2 基本操作ガイドは取得時に閲覧エラーとなったため、上記ジョブ定義操作は検証例であり、R17.2の厳密な画面遷移は未確認。実行ユーザの設定は現行の基本操作・環境構築ガイドを参照する。

## 14. MG/SV間の連携試験（4台構成の場合）

MGとSVのVIPがping/TCPで到達可能なだけでは、JobCenterのジョブ転送が構築できたことにはならない。NQSのマシン登録・ユーザマッピング・転送先キュー・投入先設定が必要となる。

- 両クラスタのサイト名、マシンIDを用いて、MG側とSV側の連携先マシンを登録する。物理ノード名をジョブ転送先にしない。
- MGでSVの実行キューを転送先とするキューを設定し、SV側で必要なユーザマッピング・実行ユーザ権限を設定する。
- MGのテスト用単位ジョブをその転送先キューへ投入し、SV側で実行されたホスト名とMG側への結果返却・トラッカ更新を確認する。
- 詳細設定は[8] 環境構築ガイドおよびNQS機能利用の手引きに従う。R17.2の環境構築ガイド本文を取得できなかったため、本項のGUI操作・マッピングの正確な手順は未確認であり、相互ジョブ転送の完全な構築手順とはしない。

試験範囲がMG/SVのVIP相互通信と各クラスタのHAだけなら、本節のジョブ転送設定は省略できる。

## 15. フェイルオーバー試験

### 15.1 計画切替（必須）

各クラスタで別々に実施する。

1. 切替前にジョブの実行が終了していること、ミラー同期正常を確認する。
2. CL/WinでテストJNWの定義とトラッカ履歴を確認する。
3. Cluster WebUIでグループをNode1からNode2へ移動する。
4. Node1のJobCenter停止、Node2のVIP・ミラー・JobCenter正常起動を確認する。
5. 管理端末からルートのターゲットENIを確認する。

```powershell
aws ec2 describe-route-tables `
  --region ap-northeast-1 `
  --route-table-ids <既存ルートテーブルID> `
  --query 'RouteTables[0].Routes' --output table
```

6. 反対側のクラスタから同じサイト名へCL/Winを再接続する。切替前の定義とトラッカが見えることを確認する。
7. 同じJNWを再投入し、切替後のホスト名と正常終了を確認する。
8. ミラーが正常状態になったことを確認し、必要なら元のノードへ戻す。

### 15.2 サービス障害試験（任意）

ジョブが実行されていないことを確認し、サービスモニタの監視・回復動作を試験する。製品のサービス停止操作を障害注入として使う場合は、回復対象と再活性・切替動作を事前確認する。障害試験中以外はWindowsサービスを直接停止しない。

### 15.3 EC2障害試験（任意）

AWS強制停止リソース、ハートビート、NP解決、フェンシングが正しく設計されていることを確認した場合に限り、運用系EC2を停止して自動切替を確認する。前回の簡易構成でWitness等を省略している場合、ネットワーク分断試験は対象外にする。停止したEC2を復帰させた後、ミラー同期が正常になるまで待つ。

ジョブ実行中の障害時にOSプロセスの実行位置がそのまま引き継がれるとは限らない。ジョブの終了状態・再実行・二重実行防止は[3] 2.1.3、2.6および実際のジョブ設計に基づいて別途試験する。

## 16. 合格基準

| No. | 試験 | 期待結果 |
|---|---|---|
| 1 | 名前解決 | 全ノードでサイト名↔VIPが一致 |
| 2 | ミラー | 片系だけがアクセス可能、切替後もDBが維持される |
| 3 | サービス | 運用系のみ起動、待機系停止 |
| 4 | CL/Win | VIPに対応するサイト名で接続可能 |
| 5 | JNW | 正常終了・ログ確認可能 |
| 6 | 計画切替 | VIPは不変、AWSルートENIのみ切替 |
| 7 | DB引継ぎ | 切替前のジョブ定義とトラッカを確認可能 |
| 8 | 切替後の実行 | 待機系だったノードでジョブ正常終了 |
| 9 | MG/SV連携（任意） | ジョブ転送・結果返却が両方向で正常 |

## 17. トラブルシューティング

| 事象 | 確認箇所 |
|---|---|
| サイト新規作成失敗 | VIPが当該ノードに存在するか、X:が活性か、ローカルサイト停止、名前解決、DB重複 |
| 待機系でサービスがない | 既存サイト登録後、一度サービス起動したか |
| サービス起動失敗 | イベントログ、JobCenter特権ユーザのパスワード・権限、ライセンス、DB ACL、ポート競合 |
| CL/Win接続失敗 | 611/TCP、サイト用JCログインユーザ、VIPの名前解決、daemon.conf、Windows Firewall |
| VIP切替後に通信不可 | ルートのENI、Source/Destination Check、SG、Windows側VIP、Terraformのドリフト修正 |
| MG/SV間転送失敗 | 607/TCPの両方向の新規接続、マシンID、キュー、ユーザマッピング、名前解決 |
| ミラー異常 | 追加EBS、R: RAW、X: NTFS、容量一致、ミラー通信経路、同期方向 |

公式の障害切り分け資料：[JobCenterが起動しないときの確認ポイント](https://jpn.nec.com/websam/jobcenter/blog/vol34.html)。

## 18. 公式資料（参照先）

- [1] [JobCenter R17.2 クラシックモード用インストールガイド 第2版](https://jpn.nec.com/websam/jobcenter/download/manual/17_2/JB_CLS_INST.pdf) — 2.1、2.3.2、2.4、2.5.2、2.6、7章。
- [2] [JobCenter R17.2 クラシックモード用リリースメモ 第2版](https://jpn.nec.com/websam/jobcenter/download/relmemo/JB_CLS_REL_17_2.pdf) — 3.1.2 対応OS、3.4 通信、[出荷日](https://jpn.nec.com/websam/jobcenter/version.html)。
- [3] [JobCenter R17.2 クラシックモード用クラスタ機能利用の手引き 第2版](https://jpn.nec.com/websam/jobcenter/download/manual/17_2/JB_CLS_CLSTR.pdf) — 2.1、2.4、4章。本文15～22ページがWindows手順。
- [4] [CLUSTERPRO X for Windows PPガイド WebSAM JobCenter 第8版](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_JobCenter_Windows_JP_08.pdf) — 第1章がClassic対象、(3) インストール、(4) 起動・停止、(5) リソースと監視、(6)(7) 動作確認。
- [5] [CLUSTERPRO X 6.0 AWS向けHAクラスタ構築ガイド Windows](https://docs.nec.co.jp/sites/default/files/minisite/static/4b31276e-83af-4fdb-a117-f79f5a6f8276/clp_x60_windows/HOWTO_AWS_X60_Windows_JP/HOWTO_AWS_Windows.html) — 第4章 VIP制御、4.2 ミラー準備、4.3 ミラーリソース。
- [6] [CLUSTERPRO X 6.0 Windows インストール＆設定ガイド](https://docs.nec.co.jp/software/clustering/clusterpro_x/x60/clp_x60_windows/W60_IG_JP/W_IG.html) — 2.6.2 ミラー用パーティション、6章 クラスタ構成。
- [7] [CLUSTERPRO X 6.0 Windows スタートアップガイド](https://docs.nec.co.jp/software/clustering/clusterpro_x/x60/clp_x60_windows/W60_SG_JP/W_SG.html) — 動作環境、通信ポート、AWSでの機能制限。
- [8] [JobCenter公式ダウンロード一覧](https://jpn.nec.com/websam/jobcenter/download.html) — R17.2 Classicの基本操作・環境構築・NQS・コマンドリファレンスを選択。基本操作・環境構築ガイド本文は今回取得できなかった。
- [CLUSTERPRO公式ソフトウェア構築ガイド一覧](https://jpn.nec.com/clusterpro/clpx/guide.html) — Windows版JobCenterのPPガイド第8版の掲載元。

公式資料を確認した部分とAWS上での読み替え・検証用の選定値を区別した。追加EBSコードを含め実環境での構築、製品の組み合わせの動作保証、MG/SV間の転送設定の完全性は未検証である。

```
