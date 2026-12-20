# clusterpro_5_3_install_01.md

````
# CLUSTERPRO X 5.3 for Windows VM — AWS VIP クラスタ構築手順書

対象: AWS EC2 Windows Server 4台 / JobCenter MG側2台・SV側2台 / CLUSTERPRO X 5.3

## 1. 目的・対象範囲

MG側とSV側に独立したActive/Standbyクラスタを1組ずつ構築し、各クラスタに1つのAWS仮想IPを割り当てる。CLUSTERPROのインストール、ライセンス登録、クラスタ作成、フェンシング、VIP設定、監視、切替試験までを対象とする。JobCenterのインストール、サービスリソース、共有データ、仮想ホスト名、JobCenter固有ポートは対象外。

本書は末尾のNEC X 5.3公式HTMLマニュアルを基に、提示構成へ適用した作業手順である。実機でのインストール・障害試験は未実施。IP、AZ、リソースIDは例であり実環境の値に置換すること。Windows Server 2025を使う場合は内部バージョン13.30以降が必要（資料B 4.2.1、変更履歴）。全ノードで同じ内部バージョンを使用する。

### 1.1 構成方針

```text
AWS VPC 10.0.0.0/16
  AZ-a                         AZ-c
  mg01 ─── MGクラスタ ──────── mg02
           VIP 10.1.0.20
                 ↕
           VIP 10.1.0.30
  sv01 ─── SVクラスタ ──────── sv02

  各クラスタ: 独立したフェイルオーバグループ
  Witness: クラスタ外の独立したサーバ（本書の推奨構成）
  AWS EC2 API: 各ノードからHTTPSでアクセス
```

- 使用するリソースは通常の「仮想 IP」や「フローティング IP」ではなく **AWS 仮想 IP リソース（awsvip）**。
- VIPはVPCに関連付けられた全CIDRの外側の未使用IPとし、ルートの宛先は /32。VPCやサブネットのCIDRとして追加しない。
- 各ノードの実IPはEC2のプライマリプライベートIPを用いる。VIPをEC2のセカンダリIPとして設定しない。Windowsに手作業で恒久的にVIPを登録しない。
- CLUSTERPROは活性ノードにVIPを付与し、AWSルートをそのENIに更新する。VIPはロードバランサーや独立した中継サーバではない。
- 共有ディスク、ミラーディスクはVIP単体検証には不要。ただしJobCenterのHA運用に必要なデータ引継ぎ方式は別設計とする。
- 公式AWSガイドのNP解決構成1（Witness＋HTTP NP）とAWS強制停止を採用。提示図にはないWitnessが必要となるため、既存の独立サーバを利用するか別途用意する。4台のみで構成する代替については3.4参照。

出典: 資料A 2.2.1、2.3〜2.5、4章、資料C 3.20。

## 2. パラメータシート

### 2.1 ノード情報（記入例）

| 項目 | mg01 | mg02 | sv01 | sv02 |
|---|---|---|---|---|
| クラスタ名 | mg-cluster | mg-cluster | sv-cluster | sv-cluster |
| 初期役割 | 現用 | 待機 | 現用 | 待機 |
| AZ | ap-northeast-1a | ap-northeast-1c | ap-northeast-1a | ap-northeast-1c |
| サブネット | 10.0.1.0/24 | 10.0.2.0/24 | 10.0.1.0/24 | 10.0.2.0/24 |
| 実IP | 10.0.1.11 | 10.0.2.11 | 10.0.1.21 | 10.0.2.21 |
| EC2 ID | i-<mg01> | i-<mg02> | i-<sv01> | i-<sv02> |
| ENI ID | eni-<mg01> | eni-<mg02> | eni-<sv01> | eni-<sv02> |
| VIP | 10.1.0.20 | 10.1.0.20 | 10.1.0.30 | 10.1.0.30 |
| ライセンス | VMノード用 | VMノード用 | VMノード用 | VMノード用 |

| 共通項目 | 値の例 |
|---|---|
| リージョン | ap-northeast-1 |
| VPC ID | vpc-<actual> |
| VPC CIDR | 10.0.0.0/16 |
| ルートテーブル | rtb-<private-a>, rtb-<private-c> |
| Witness | 10.0.3.10:80（独立サーバ、例） |
| WebUI | TCP 29003 |
| MGグループ / リソース | mg-failover / awsvip-mg |
| SVグループ / リソース | sv-failover / awsvip-sv |

実際のホスト名、IP、VPC ID、各ENI ID、各インスタンスID、AZ、ルートテーブルIDを記録する。以降、MGの手順を先に実施し、SVへ同手順を適用する。

## 3. インストール前提条件の確認（AWS側）

既存AWS環境への導入を想定し、CLUSTERPROに直接必要な項目だけ記載する。VPC/EC2自体の新規構築手順は省略する。

### 3.1 Source/Destination Checkを無効化する（4台）

1. AWSコンソールで EC2 → インスタンスを開く。
2. mg01を選び、ネットワークの詳細でプライマリENI IDを控える。
3. EC2 → ネットワークインターフェイスで該当ENIを選択し、アクションから送信元/送信先チェックの変更を開く。
4. チェックを無効化して保存する。
5. mg02、sv01、sv02でも繰り返す。

管理者端末からAWS CLIで実施する場合（1台の例）:

```bash
aws ec2 modify-network-interface-attribute --region ap-northeast-1 --network-interface-id eni-REPLACE --no-source-dest-check
aws ec2 describe-network-interfaces --region ap-northeast-1 --network-interface-ids eni-REPLACE --query 'NetworkInterfaces[].{ENI:NetworkInterfaceId,Check:SourceDestCheck}'
```

合格条件: 4つの対象ENIが `false`。

### 3.2 VIP用ルートを事前登録する

VPCコンソール → ルートテーブル → サブネットの関連付けを確認 → ルート → ルートを編集 → ルートを追加。

MG/SVの全ノードが属するサブネットのルートテーブル、およびVIPに接続する他のクライアントサブネットのルートテーブルに、次の2ルートを追加する。関連付けのないテーブルを編集しても通信は変わらない。

| 宛先 | ターゲット種別 | 初期ターゲット |
|---|---|---|
| 10.1.0.20/32 | ネットワークインターフェイス | mg01のENI |
| 10.1.0.30/32 | ネットワークインターフェイス | sv01のENI |

既存localルートやデフォルトルートは削除しない。既に同一宛先のルートがある場合は使用用途を確認するまで上書きしない。

AWS CLIによる新規登録例（対象ルートテーブルごとに実行）:

```bash
aws ec2 create-route --region ap-northeast-1 --route-table-id rtb-REPLACE --destination-cidr-block 10.1.0.20/32 --network-interface-id eni-MG01-REPLACE
aws ec2 create-route --region ap-northeast-1 --route-table-id rtb-REPLACE --destination-cidr-block 10.1.0.30/32 --network-interface-id eni-SV01-REPLACE
```

合格条件: 各対象テーブルに両VIPの /32 が存在する。CLUSTERPROが後で更新するのは既存ルートであり、ルート作成権限をノードへ与える必要はない。

**IaC運用上の注意:** Terraformで初期ルートを管理すると、フェイルオーバ後のapplyがENIを初期ノードへ戻す恐れがある。VIPルートのターゲットはCLUSTERPROの管理対象として扱い、Terraformで管理するなら対象ルートの `network_interface_id` を `ignore_changes` するなど、所有権を明確にする（インラインroutesの場合は別途設計）。

### 3.3 IAMロール（4台）

EC2のインスタンスプロファイルにIAMロールを割り当てる。アクセスキーは保存しない。以下はVIP・AWS AZ監視・AWS強制停止に対応する権限例。実アカウントID、ルートテーブルID、ノードIDに置換する。

信頼ポリシー:

```json
{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}
```

許可ポリシー（MG用の例。SV用は停止対象をsv01/sv02に置換）:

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
        "ec2:DescribeInstances"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "ec2:ReplaceRoute",
      "Resource": [
        "arn:aws:ec2:ap-northeast-1:ACCOUNT_ID:route-table/rtb-PRIVATE-A",
        "arn:aws:ec2:ap-northeast-1:ACCOUNT_ID:route-table/rtb-PRIVATE-C"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "ec2:StopInstances",
      "Resource": [
        "arn:aws:ec2:ap-northeast-1:ACCOUNT_ID:instance/i-MG01",
        "arn:aws:ec2:ap-northeast-1:ACCOUNT_ID:instance/i-MG02"
      ]
    }
  ]
}
```

1. IAM → ポリシー → ポリシー作成 → JSONを入力し保存。
2. IAM → ロール → ロール作成 → AWSサービス / EC2を選択 → ポリシーを付与。
3. EC2 → 対象インスタンス → アクション → セキュリティ → IAMロールを変更 → 対応ロールを設定。
4. MGとSVでロールを分け、誤って相手クラスタを強制停止させないようにする。

複数のルートテーブルがある環境では、VIPが存在する全対象テーブルをReplaceRoute許可対象へ追加。共有ルートテーブルに対するReplaceRouteは他ルートにも作用し得るため、同一テーブル内のVIP単位の完全な権限分離にはならない。権限の実行可否は4.3で確認する。

出典: 資料B 6.2.17。リソースARN制限は本書の設計例でありNECの掲載ポリシーそのものではない。

### 3.4 API接続とWitness

全ノードからEC2 APIのHTTPS通信を可能にする。NAT経由、またはインターネット接続禁止環境ではEC2用Interface VPC Endpoint `com.amazonaws.ap-northeast-1.ec2` を利用する。Private DNSを有効にして、エンドポイントSGでノードからTCP 443を許可する。VPCのDNS設定も確認。エンドポイントポリシーに必要なEC2 API操作を許可する。STSを使った疎通確認をする場合はSTS APIへの接続も別途必要だが、VIP処理そのもののためにSTSエンドポイントを必須とはしない。

Witnessサーバサービスをクラスタ外に設置する（詳細は5章）。MG/SV双方から到達できる、両クラスタの停止に依存しないサーバを用意する。本書では共通の独立サーバを例示するが、可用性・障害分離と共有利用条件を確認してから本番採用する。

4台以外のサーバを増やせない場合、NECはS3静的サイトをHTTP NPの応答先とする構成も記載している。ただしWitness方式と同等ではなく、S3ウェブサイトエンドポイントへの到達性や公開範囲を別途設計する必要がある。本書のWitness手順をそのまま省略して本番運用しないこと。

### 3.5 Security Group / NACL

CLUSTERPRO標準ポートを使用する。SGはステートフルのため戻り通信専用ルールは不要。クラスタ間のポートを不用意に開放しない。

| 接続元 | 接続先 | プロトコル・宛先ポート | 用途 |
|---|---|---|---|
| 同一クラスタの相手ノード | 各ノード | TCP 29001,29002,29004,29005,29008,29010 | NECの標準ノード間ポート（ディスク/ミラー用も含む保守的な許可例） |
| 同一クラスタの相手ノード | 各ノード | UDP 29003,29106 | アラート同期、ハートビート |
| 管理端末 | 各ノード | TCP 29003 | Cluster WebUI |
| 管理端末 | 各ノード | TCP 3389 | RDP（利用する場合） |
| 各ノード | EC2 API | TCP 443 | AWS CLI |
| 各ノード | Witness | TCP 80（本書例） | Witness/HTTP NP |
| MG/SVノード | 対向VIP/受信ノード | ICMPv4 Echo | VIP疎通試験（任意） |

SGはMG用とSV用を分け、同一クラスタ用ルールは自SGを送信元とする。VIP通信の試験ルールは相手ノードの実IP CIDRおよび相手VIPなど実際の送信元に応じて設定する。送信元IPがVIPとなる通信ではSG参照だけに依存せず、パケットの実送信元と必要な許可を確認する。JobCenterポートは本書の対象外。REST APIを外部利用するならTCP 29009も必要に応じて許可する。

NACLを制限している場合、往復方向、エフェメラルポートおよびハートビートを確認する。Windows Firewallも別途設定する（6.3）。

出典: 資料B 6.2.2、資料A 4.1。

## 4. Windows Server事前準備（4台）

### 4.1 OS・ネットワーク

Administratorでログインする。次のコマンドはPowerShellで実行。

```powershell
hostname
Get-ComputerInfo | Select-Object WindowsProductName, OsArchitecture
Get-NetIPConfiguration
Get-NetConnectionProfile
Get-NetAdapter
w32tm /query /status
powercfg /getactivescheme
```

- 全ノードのホスト名が異なり、記録した実IP/AZと一致すること。
- 同じクラスタの相手ノードに到達できること。ホスト名変更が必要ならCLUSTERPRO導入前に実施し再起動する。
- 時刻を同期する。ドメイン参加時は既存のドメイン時刻同期設計を優先。
- スリープ・休止によってノードが停止しないようにする。
- CLUSTERPROサービス起動までにネットワーク初期化が完了するように、資料D「ハードウェア構成後の設定」のサービス起動時間調整を確認する。
- EC2のプライマリIPはAWS側で予約された値を使用する。AWS VIP方式のためだけにDHCPを無条件で静的設定へ変更しない。
- AD/DNS環境ではVIPの動的DNS登録が実ホスト名の名前解決を汚染しないことを確認する。資料BのAWS仮想IPの注意事項に従い、必要に応じてNICのDNS登録設定と物理ホスト名の静的DNS登録を調整する。

### 4.2 AWS CLI v2インストール

公式: https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/getting-started-install.html

各ノードにAWS CLI v2のWindows x64 MSIを配置する。インターネットに出られない場合は管理端末で取得して承認済み経路（S3等）で転送する。例: `C:\Temp\AWSCLIV2.msi`。

```powershell
Start-Process msiexec.exe -ArgumentList '/i C:\Temp\AWSCLIV2.msi /qn /norestart' -Wait
```

新しくPowerShellを開き `aws --version` と `where.exe aws` が成功することを確認する。システムPATHにAWS CLIが存在すること。CLUSTERPRO導入後にAWS CLIを入れた場合はOSを再起動してから操作する。

### 4.3 CLI設定とAPI確認

Administratorで実行:

```powershell
aws configure
```

新規設定時の入力値:

| 項目 | 入力 |
|---|---|
| Access Key ID | 空欄のままEnter |
| Secret Access Key | 空欄のままEnter |
| Default region | ap-northeast-1 |
| Default output | text |

既に別のアクセスキーが設定されている場合、Enterだけでは既存値が残る。既存の認証情報を確認し、意図しない認証元を使用しないこと。

```powershell
$Region = 'ap-northeast-1'
$VpcId = 'vpc-REPLACE'
aws configure list
Resolve-DnsName "ec2.$Region.amazonaws.com"
Test-NetConnection "ec2.$Region.amazonaws.com" -Port 443
aws ec2 describe-vpcs --vpc-ids $VpcId --region $Region
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VpcId" --region $Region
aws ec2 describe-network-interfaces --filters "Name=vpc-id,Values=$VpcId" --region $Region
aws ec2 describe-availability-zones --region $Region
aws ec2 describe-instances --instance-ids i-REPLACE --region $Region
```

全て成功すること。`aws configure list` で認証元がインスタンスロールであることを確認する。さらにReplaceRouteのDryRunを行う（実環境値に置換、MG側例）:

```powershell
aws ec2 replace-route --route-table-id rtb-REPLACE --destination-cidr-block 10.1.0.20/32 --network-interface-id eni-MG01-REPLACE --region $Region --dry-run
```

`DryRunOperation` は権限確認成功、`UnauthorizedOperation` は権限不足。DryRunOperationでもCLI終了コードは非ゼロとなる。全ノードで所属クラスタのVIPルートに対して確認する。停止権限は相手ノードIDを指定し `aws ec2 stop-instances --instance-ids i-PEER-REPLACE --region $Region --dry-run` で確認する（--dry-runを外さない）。

Administratorで成功してもサービス実行時の環境変数・PATH・認証元が異なる場合がある。最終判定はクラスタのリソース活性結果で行う。

出典: 資料A 4.2、資料B 4.2.7〜4.2.11、6.2.17、6.3.12〜6.3.13。

## 5. Witnessサーバサービス準備（独立サーバ）

公式AWSガイドの構成1を採用する場合に実行。クラスタ4台自身にはWitnessを設置しない。以下は独立Windowsサーバを使用した例。

1. 資料B「Witness サーバの動作環境」に適合するNode.jsをインストールする。`node --version` と `npm --version` を確認する。
2. CLUSTERPROインストール媒体内の `Common\<バージョン>\common\tools\witnessd\clpwitnessd-<バージョン>.tgz` をWitnessサーバへ転送する。
3. Administratorの端末でtgzの配置先へ移動し、実ファイル名を指定して実行。

```powershell
npm install --global .\clpwitnessd-REPLACE.tgz
npm list --global clpwitnessd
```

4. `npm list` に表示されるディレクトリ配下 `node_modules\clpwitnessd\clpwitnessd.conf.js` を確認する。HTTPの既定値は有効、ポート80。閉域内でHTTPを使う本書例では既定値を用いる。HTTPSを採用する場合は証明書とUIのSSL設定を一致させる。
5. 動作確認として `clpwitnessd` を実行するとフォアグラウンドで起動する。4台から `Test-NetConnection 10.0.3.10 -Port 80` を実行し、成功すること。確認後はCtrl+Cで停止する。
6. 自動起動のためWindowsサービス化する。NEC資料C 8.4.6ではwinserを使う例が示されている。npmへの通信または依存パッケージの事前搬入が必要。

```powershell
npm install --global winser
New-Item -ItemType Directory -Force C:\clpwitnessd-service
Set-Location C:\clpwitnessd-service
```

7. `package.json` を次の構造で作成する。`Get-Command clpwitnessd.cmd` で実際のパスを確認し、JSONのバックスラッシュはエスケープする。

```json
{
  "name": "clpwitnessd-service",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "C:\\Users\\Administrator\\AppData\\Roaming\\npm\\clpwitnessd.cmd"
  }
}
```

```powershell
winser -i -a
Get-Service clpwitnessd-service
```

8. サービス管理画面で起動状態とスタートアップ種別を確認し、必要なら自動にする。サービスの実行アカウントでNode.jsおよびモジュールにアクセスできること、再起動後も待ち受けが復旧することを確認する。
9. WitnessのTCP 80はクラスタノードからのみ許可。`Test-NetConnection` はTCP接続確認に過ぎないため、後段でWitness HBとHTTP NPの状態も確認する。

出典: 資料C 8.4.1〜8.4.6。winserは公式マニュアルの例示であり、組織のソフトウェア利用基準に適合することを確認する。

## 6. CLUSTERPROインストール（4台共通）

### 6.1 GUIインストール

各EC2でAdministratorとして操作する。媒体のバージョンがX 5.3であることを確認する。

| 順番 | 画面・操作 | 本構成の設定 |
|---|---|---|
| 1 | インストール媒体をマウントまたは展開 | DVD/ISOの内容 |
| 2 | `menu.exe` を起動 | 自動起動しない場合 |
| 3 | CLUSTERPRO for Windows | 選択 |
| 4 | CLUSTERPRO X 5.3 for Windows | 選択 |
| 5 | Setupの開始画面 | 次へ |
| 6 | インストール先 | 既定値、必要なら組織指定パス |
| 7 | インストール準備完了 | インストール |
| 8 | 通信ポート番号 | 既定値を維持して次へ |
| 9 | 共有ディスクのフィルタリング | **何もフィルタリング対象に指定せず次へ** |
| 10 | フィルタリング設定の確認 | 選択対象がないことを確認し、公式手順の確認ダイアログでは「はい」 |
| 11 | ライセンスマネージャ | VMノードライセンスを登録（6.2） |
| 12 | 完了画面 | OS再起動を選択して完了 |

共有ディスクを持たない本構成ではSCSIコントローラやHBAを選んでフィルタリングしない。OSディスクを誤って対象にしないこと。媒体や言語によって英語表記となる場合がある。

### 6.2 ライセンス登録

本書は製品版 `CLUSTERPRO X 5.3 for Windows VM` のノードライセンスを前提とする。各ノードに対応する正規ライセンスをそれぞれ登録する（計4ノード）。CPUライセンスや期限付きライセンスは登録先・数量のルールが異なるため混同しない。

1. インストーラ内のライセンスマネージャで登録を選択する。後から登録する場合はスタートメニュー → CLUSTERPRO Server → ライセンスマネージャ。
2. ライセンスファイルを使う場合はファイル指定による登録方法を選び、支給されたファイルを選択して登録する。ライセンスシートの場合は製品名と発行情報に従って入力する。
3. 登録された製品・ライセンス内容を参照し、対象製品が正しいことを確認する。
4. 終了し、インストーラの指示どおり再起動する。

ライセンス未登録のままインストール画面を進められる場合でも正常なクラスタ運用の条件を満たさない。公式インストールガイド第5章冒頭に、クラスタ稼働にはライセンス登録が必要である旨が明記されている。既存EC2で使用したライセンスの再利用可否は契約条件を確認し、自動解放されると仮定しない。

出典: 資料D 4.2.1、5.1.2、5.1.4、5.1.5。

### 6.3 Windows Firewallとサービス確認

再起動後、管理者のコマンドプロンプトまたはPowerShellで実行する。

```powershell
clpfwctrl.bat --add
Get-NetFirewallRule -Group CLUSTERPRO | Select-Object DisplayName, Enabled, Profile
Get-Service | Where-Object { $_.DisplayName -like '*CLUSTERPRO*' }
Get-NetTCPConnection -LocalPort 29003 -State Listen
```

`clpfwctrl.bat` がPATH上にない場合はCLUSTERPROインストールディレクトリ内の実ファイルを検索し実行する。公式コマンドで受信ルールが追加される。組織のFirewallポリシーに沿って接続元を絞り、SGでも制限する。公式ガイドはインストール直後と構成情報反映直後の実行を指定している。

WebUI待受が存在すること。クラスタ構成前は全クラスタ関連サービスが稼働中である必要はない。

出典: 資料C 9.29、資料B 6.2.2。

## 7. MGクラスタの作成（mg01から操作）

### 7.1 WebUI起動

mg01にRDP接続しブラウザで `http://10.0.1.11:29003/` を開く。初回はVIPではなく実IPを指定する。接続できない場合は6.3、SG、WebUIのポートを確認する。

ツールバーを設定モードに切り替え、クラスタ生成ウィザードを起動する。

### 7.2 クラスタとサーバ定義

1. クラスタ画面でクラスタ名 `mg-cluster`、言語 日本語を指定して次へ。
2. サーバ一覧でmg01がマスタサーバとして登録されていることを確認する。
3. 追加からmg02の実IP `10.0.2.11` を指定する。サーバ一覧がmg01/mg02の2台のみであることを確認して次へ。
4. インタコネクトでLANハートビートに各ノードの実IPを指定する（mg01=10.0.1.11、mg02=10.0.2.11）。最優先は全ノード間で通信できるカーネルモードLAN HB。ミラーディスクを使わないためMDCの通信経路追加は不要。
5. 追加で種別 Witness を選び、プロパティを開く。ターゲットホスト `10.0.3.10`、サービスポート `80`、SSLなし（5章の構成と一致）を設定してOK、次へ。
6. フェンシング画面でHTTP NP解決リソースが自動追加されていることを確認する。Witness HBと同じターゲットを使用することをプロパティで確認する。

### 7.3 AWS強制停止（フェンシング）

1. フェンシング画面の強制停止タイプを AWS に変更。
2. プロパティを開く。
3. 利用可能なサーバでmg01を選択し追加。
4. インスタンスID入力画面で **mg01自身のEC2 ID** を指定してOK。
5. mg02を同様に追加し、mg02自身のEC2 IDを指定。
6. ノード名とEC2 IDの対応を再確認してOK、次へ。

**警告:** 強制停止対象を取り違えると意図しないEC2停止が起きる。実際の障害試験は検証環境か停止承認済み環境でのみ行う。SVノードのIDはMGに登録しない。

出典: 資料A 4.3 手順1、資料C 2章、5章、6章。

### 7.4 フェイルオーバグループ

| 画面 | 操作 |
|---|---|
| グループ一覧 | 追加 |
| グループの定義 | フェイルオーバグループ、名前 `mg-failover` |
| 起動可能サーバ | mg01 / mg02の両方を対象とし、mg01を優先する順序を確認 |
| グループ属性 | 初期値を基本とする。自動起動を有効、復帰時の自動切戻しは初期検証では不要 |
| グループリソース一覧 | 追加 |

自動起動・フェイルバックの設定は実際の画面の設定値を確認し、要件に合わせる。マスタサーバと現在の業務グループ起動サーバは別概念である。

### 7.5 AWS仮想IPリソース

1. グループリソース一覧の追加からタイプ `AWS 仮想 IP リソース` を選択し、名前 `awsvip-mg` を入力して次へ。
2. 依存関係画面は既定値（依存なし）で次へ。
3. 復旧動作画面は初期値で次へ。後で設定値を記録する。
4. 詳細画面の共通タブで以下を入力する。

| 項目 | 共通タブ |
|---|---|
| IPアドレス | 10.1.0.20（/32を付けない） |
| VPC ID | vpc-実環境のID |
| ENI ID | mg01のENI ID |

5. mg01タブで「個別に設定する」を選択し、同じVPC ID、mg01自身のENI IDを指定する。
6. mg02タブで「個別に設定する」を選択し、同じVPC ID、mg02自身のENI IDを指定する。
7. VIPが両ノードで同一、ENIだけがノードごとに異なることを確認して完了。
8. グループリソース一覧に `awsvip-mg` があることを確認し、グループ作成を完了してモニタリソース一覧へ進む。

ルートテーブルIDの入力欄がないのは異常ではない。NECのAWS仮想IPのパラメータはIP、VPC ID、ENI IDを基本とし、事前に設定された対象VIPルートをAWS CLIで更新する。

出典: 資料A 4.3 手順2、資料C 3.20。

### 7.6 モニタリソース

1. AWS仮想IP監視リソースが自動生成されていることを確認する。監視対象・回復対象がMGのAWS仮想IPリソース／対応グループであることを確認する。初期値から無条件に監視間隔やタイムアウトを短くしない。
2. Multi-AZの場合はモニタ一覧の追加から `AWS AZ 監視` を選択し、名前 `awsazw-mg` を入力。
3. 監視（共通）は既定値を基本に次へ。
4. 監視（固有）の共通タブで `ap-northeast-1a` を設定。
5. mg01、mg02のタブで個別設定を選び、それぞれ実AZ（例: 1a、1c）を設定。
6. 回復動作の回復対象を `LocalServer` に設定し完了。
7. その他の自動生成モニタを確認する。公式AWSガイドではディスク、ネットワーク、ユーザ空間に対応するモニタも推奨。VIP単体検証で追加の業務監視は作成しないが、本番前に各監視の要否と異常時動作を決定する。
8. ウィザードを終了する。

出典: 資料A 4.3 手順3、資料B 4.2.7〜4.2.8。

### 7.7 設定保存・反映・クラスタ起動

1. 設定モードでノード、インタコネクト、フェンシング、グループ、監視リソースを再確認する。
2. 設定のエクスポート機能で構成情報を保管する（構成バックアップとして管理）。
3. 「設定の反映」→ 確認OK → 反映成功を確認する。エラーが出た場合は解消してから進む。HBAフィルタリング情報について確認が出る版では、共有ディスク設定が空であることを確かめる。
4. mg01/mg02それぞれで `clpfwctrl.bat --add` を再実行する。
5. WebUIを操作モードに変更 → ステータス → クラスタ開始 → 開始。
6. 両ノードが起動状態であり、mg-failoverが一方のノードでのみ起動していることを確認する。初期予定と異なるノードで起動していれば異常を確認した上で手動移動を行う。
7. VIPリソース、監視、Witness HB/HTTP NPが正常なことを確認する。エラーや警告が残ったまま障害試験へ進まない。

出典: 資料A 4.3 手順4、資料D 6章。

## 8. SVクラスタの作成

7章をsv01のWebUI `http://10.0.1.21:29003/` で繰り返す。以下のみ置換する。

| 項目 | SV用 |
|---|---|
| クラスタ名 | sv-cluster |
| マスタサーバ | sv01 / 10.0.1.21 |
| 追加するサーバ | sv02 / 10.0.2.21 |
| AWS強制停止ID | sv01/sv02のEC2 IDのみ |
| グループ名 | sv-failover |
| AWS VIPリソース名 | awsvip-sv |
| IPアドレス | 10.1.0.30 |
| VPC ID | MGと同じ |
| 共通ENI | sv01のENI |
| sv01個別ENI | sv01のENI |
| sv02個別ENI | sv02のENI |
| AWS AZ監視名 | awsazw-sv |
| Witness | 独立Witnessサーバ |

両クラスタの設定に相手側のサーバが混入していないことを確認する。MGのVIPルートとSVのVIPルートが別々に維持されることを確認する。

## 9. 正常性・フェイルオーバ検証

### 9.1 起動状態とVIP所有ノード

4台で管理者PowerShellを開き以下を実行する。

```powershell
clpstat
Get-NetIPAddress -AddressFamily IPv4 | Format-Table InterfaceAlias,IPAddress,PrefixLength
```

期待結果: MGのVIPはmg01/mg02のいずれか1台のみに存在し、SVのVIPもsv01/sv02のどちらか1台だけに存在する。各クラスタの両ノードが起動し、グループ・リソースが正常。

### 9.2 AWSルート確認

```powershell
$VpcId = 'vpc-REPLACE'
aws ec2 describe-route-tables --region ap-northeast-1 --filters "Name=vpc-id,Values=$VpcId" --query 'RouteTables[].{Table:RouteTableId,MG:Routes[?DestinationCidrBlock==`10.1.0.20/32`],SV:Routes[?DestinationCidrBlock==`10.1.0.30/32`]}' --output json
```

期待結果: VIPを使用する各テーブルの宛先/32がそれぞれの現在の活性ノードのENIを指す。ルート状態はactive。意図しない他のルートが変更されていない。

### 9.3 双方向疎通（JobCenter未導入状態）

ICMPを許可した環境で以下を実行する。送信元はまず通常のOS選択IPを使用し、実際の接続先VIPへの到達性を調べる。

MG両ノードから:

```powershell
ping.exe -n 4 10.1.0.30
```

SV両ノードから:

```powershell
ping.exe -n 4 10.1.0.20
```

必要に応じて対向VIPへ連続ping `ping.exe -t 10.1.0.30` 等を実行する。ICMPに応答がない場合はルート、Source/Dest Check、SG、Windows Firewallを確認する。

VIPを送信元にした通信を試す場合は活性ノードで `ping.exe -S 10.1.0.20 10.1.0.30`（MG側）と逆方向も確認する。ただしこれはICMPでの試験であり、JobCenterの実際の送信元バインドやTCPセッション動作を保証しない。JobCenterを導入した後に業務ポートで再検証すること。

### 9.4 手動グループ移動試験（計画切替）

1. MG/SVとも初期状態を記録する。
2. MGの操作モードでmg-failoverを選択し、グループの移動操作を選ぶ。移動先にmg02を指定する。
3. 移動が完了するまで待ち、ステータスを確認する。
4. mg01からMG VIPが消え、mg02にVIPが付与されたことを確認する（9.1）。
5. 全対象ルートテーブルのMG VIPのターゲットがmg02のENIになっていることを確認する（9.2）。
6. SVからMG VIPへの通信が復旧することを確認する。SVのVIP所有者とルートは変化しないこと。
7. mg01へ手動で戻し、同じ確認を実施する。
8. SVでもsv01→sv02→sv01の手順を実施する。MGに影響がないことを確認する。

移動中に一時的なパケットロスが生じ得る。無停止や既存セッション維持は合格条件としない。実測した中断時間を記録する。

### 9.5 障害時の自動切替試験

事前条件: 9.4合格、Witness/HTTP NP/強制停止設定正常、待機ノード健全、停止承認済みの検証環境。EC2 IDを再確認する。

1. MGグループをmg01で起動させる。
2. SVからMG VIPへ連続pingを実行する。
3. AWSコンソールでmg01のインスタンスを停止する（終了・削除ではない）。OSの通常停止により切替が発生することを確認する。これは突然のクラッシュや通信断の試験とは区別する。
4. mg02でグループ起動、VIP付与、ルート更新が発生することを確認する。
5. SVからMGへの通信が復旧すること、SVグループが影響を受けないことを確認する。
6. mg01を再起動しクラスタへ復帰させる。両ノードで同一VIPが同時に活性化しないことを確認する。
7. SV側でも同様に実施する。

強制停止・NP解決の検証は、ノード間通信だけを遮断する障害などを別途管理された試験計画で行うこと。Witness/API通信も一緒に遮断すると別の障害条件となる。AWS強制停止の実動作はCloudTrailのStopInstances記録とCLUSTERPROログを照合する。手動停止試験だけでフェンシングの有効性を証明したと扱わない。

### 9.6 試験記録表

| 試験 | 期待結果 | 実績 |
|---|---|---|
| 初回起動 | 両クラスタ正常、VIP各1台 | 未実施 |
| MG→SV、SV→MG | 双方向疎通 | 未実施 |
| MG手動切替・切戻し | MGのみVIP/ルート更新 | 未実施 |
| SV手動切替・切戻し | SVのみVIP/ルート更新 | 未実施 |
| MGノード停止・復帰 | MG自動切替、重複VIPなし | 未実施 |
| SVノード停止・復帰 | SV自動切替、重複VIPなし | 未実施 |
| NP・フェンシング | 独立試験で安全な片系活性 | 未実施 |

## 10. トラブルシューティング

| 症状 | 確認ポイント |
|---|---|
| インストーラの共有ディスク画面 | VIPのみならフィルタリング対象なしで進む |
| WebUIに接続できない | 実IP、TCP 29003、サービス、SG、Firewall |
| 相手ノード追加失敗 | 実IP、ノード間ポート、両ノードのバージョン、名前解決 |
| ライセンス異常 | VMノードライセンスの登録先、製品名、数量 |
| Witness異常 | 独立サーバのサービス状態、HTTPポート、SSL設定、経路 |
| AWS CLIが見つからない | システムPATH、CLI導入後の再起動 |
| AWS CLI AccessDenied | EC2 IAMロール、SCP、エンドポイントポリシー、対象ARN |
| CLIタイムアウト | EC2 API DNS、TCP443、NAT/VPCE、プロキシ、監視タイムアウト |
| VIPリソース活性失敗 | VIPがVPC CIDR外、/32ルート事前登録済、VPC ID/ENI ID、AWS CLI |
| VIPは活性なのに通信不可 | 接続元サブネットのルート、Source/Dest Check、SG/Firewall、NACL |
| フェイルオーバ後に通信不可 | 全対象テーブルのENI更新、誤ったENI個別設定、IaCによる巻戻し |
| DNSが不安定 | WindowsのVIP動的登録、物理ホスト名のレコード |
| 強制停止失敗 | ノード別EC2 ID、StopInstances権限、EC2 API到達性 |

WebUIのアラート・ステータスを保存し、`clpstat`、Windowsイベントログ、AWS CLIの結果、CloudTrailのReplaceRoute/StopInstances履歴と照合する。公式の詳細エラー対処は資料Aのトラブルシューティング章を参照する。

## 11. 構築完了条件と引継ぎ

- [ ] 4台に同一内部バージョンのCLUSTERPRO X 5.3を導入しライセンス登録済み。
- [ ] 独立したMG/SVクラスタ各2ノードが正常。
- [ ] 各VIPは片系のみ活性、対応する全ルートが正しい。
- [ ] AWS VIP監視、Witness、NP解決、AWS強制停止の設定を確認済み。
- [ ] 手動切替、復帰、自動切替を両クラスタで検証済み。
- [ ] 構成情報・パラメータ表・ログ・試験結果を保管済み。
- [ ] 本番投入前にNP/フェンシング試験、監視と障害時動作を検証済み。

本書の完成範囲はCLUSTERPROによるVIPのHA制御。JobCenterのClassic modeの業務継続性、データ整合性、仮想ホスト名、MG/SV登録情報、サービス起動停止順序は別の公式JobCenterクラスタ構築手順で対応する。VIPのみでJobCenterの完全なHAが成立するとは判断しない。

## 12. 公式ドキュメント（CLUSTERPRO X 5.3 for Windows）

### 資料A: AWS向けHAクラスタ構築ガイド

https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/HOWTO_AWS_X53_Windows_JP/HOWTO_AWS_Windows.html

参照: 2.2.1 VIP制御、2.3 Multi-AZ、2.4 NP解決、2.5 強制停止、4.1 VPC環境の設定、4.2 インスタンスの設定、4.3 CLUSTERPROの設定、トラブルシューティング。

### 資料B: スタートアップガイド

https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_SG_JP/W_SG.html

参照: 4.2.1 対応OS、4.2.7〜4.2.11 AWS関連動作環境、Witnessサーバの動作環境、6.2.2 通信ポート番号、6.2.17 AWS IAM、6.3 AWS仮想IPの設定・CLIオプション・環境変数、内部バージョン変更履歴。

### 資料C: リファレンスガイド

https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_RG_JP/index.html

- パラメータ: https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_RG_JP/W_RG_02.html
- グループリソース（3.20 AWS仮想IP）: https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_RG_JP/W_RG_03.html
- ハートビート: https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_RG_JP/W_RG_05.html
- Witness（8.4）: https://docs.nec.co.jp/sites/default/files/minisite/static/90102bd3-2960-42d6-959c-510bb25bf0fc/clp_x53_windows/W53_RG_JP/W_RG_08.html
- コマンド（9.29 clpfwctrl、clpstat等）: https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_RG_JP/W_RG_09.html

### 資料D: インストール&設定ガイド

https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_IG_JP/W_IG.html

参照: ハードウェア構成後の設定、4.2.1 新規インストール、5章 ライセンス（5.1.2 VMノードライセンス）、6.2.3 Cluster WebUI、6章 クラスタ構成情報作成、基本運用。

### AWS CLI / IAM参考

- AWS CLIインストール: https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/getting-started-install.html
- EC2 API IAMアクションとリソース: https://docs.aws.amazon.com/service-authorization/latest/reference/list_amazonec2.html
- EC2 Interface VPC Endpoint: https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/interface-vpc-endpoints.html
````

# clusterpro_5_3_install_02.md

````
# CLUSTERPRO X 5.3 for Windows VM クラスタ設定手順書

- 対象：AWS EC2 上の Windows Server 2台に CLUSTERPRO 本体をインストール済みの環境
- 構成：同一 VPC・異なる AZ、Active/Standby、AWS 仮想 IP（VIP）制御
- 作成日：2026-12-17
- 基準：NEC「Amazon Web Services向け HAクラスタ構築ガイド (Windows)」第3版（2026-10-02）、5.3 のインストール＆設定ガイド、スタートアップガイド、リファレンスガイド
- 本書は新規クラスタ用。既存稼働クラスタにはそのまま適用しない。

> **使い方**：各画面の操作表に従う。画面が異なる場合は直下の「公式画面」を開く（PDF の該当ページへ直接移動）。本書の角括弧内は公式の日本語 UI の項目名。実機操作による検証は未実施のため、画面差異がある場合はインストールした製品の内部バージョンと言語を確認する。

## クイックスタート

事前設定が済んでいれば、第3章の STEP 1 から開始する。

| 順番 | WebUI の画面／操作 | やること |
|---|---|---|
| 1 | 設定モード | クラスタ生成ウィザード開始 |
| 2 | クラスタ | クラスタ名、言語 |
| 3 | 基本設定 | 待機系のPrivate IPで追加 |
| 4 | インタコネクト | 各ノードIP、Witness、必要時MDC |
| 5 | フェンシング | HTTP NP確認、AWS強制停止、各インスタンスID |
| 6 | グループ一覧 | failover1 作成 |
| 6-A | グループリソース一覧 | ミラーを使う場合のみ md 追加 |
| 7 | グループリソース一覧 | awsvip1 追加、VIP・VPC ID・ノード別ENI ID |
| 8 | モニタリソース一覧 | AWS VIP監視確認、AWS AZ監視追加 |
| 9 | ウィザード終了 | 構成情報チェック・エクスポート |
| 10 | 設定の反映 → 操作モード | クラスタ開始・グループ起動 |

画面を見ながら進めるときの公式の中心資料：[AWSガイド 第4章4.3（p.41–52）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=45)。

## 1. 入力値の準備

下記は例。AWS の実際の値に置換する。

| 項目 | 現用系（初期） | 待機系（初期） |
|---|---|---|
| Windows ホスト名 | CP01 | CP02 |
| AZ | ap-northeast-1a | ap-northeast-1c |
| Private IP | 10.0.1.10 | 10.0.2.10 |
| EC2 インスタンス ID | i-（CP01のID） | i-（CP02のID） |
| ENI ID | eni-（CP01のID） | eni-（CP02のID） |
| データパーティション ※ | M: | M: |
| クラスタパーティション ※ | R: | R: |

| 共通項目 | 設定例 |
|---|---|
| クラスタ名 | jc-cluster |
| VPC CIDR | 10.0.0.0/16 |
| VPC ID | vpc-（実際のID） |
| 業務 VIP | 10.1.0.20 |
| VIP 宛ルート | 10.1.0.20/32 |
| Witness サーバ IP | 10.0.3.10（クラスタ外の第三のサーバ） |
| Witness ポート | TCP 80（HTTP の既定値。変更した場合は実際の値） |
| グループ名 | failover1 |
| AWS 仮想 IP リソース名 | awsvip1 |
| ミラーディスクリソース名 ※ | md |
| AZ 監視リソース名 | awsazw1 |
| WebUI | http://10.0.1.10:29003/ |

※ ミラーリングを利用する場合。VIPの切替だけを試す場合は不要。JobCenter の本番クラスタ化ではデータ、サービス、依存関係を別途設計する。

## 2. ウィザード開始前のチェック

### 2.1 ライセンス・OS

- [ ] 2台とも同じ CLUSTERPRO X 5.3 の内部バージョンを導入済み・再起動済み。
- [ ] 各サーバに Windows VM 用ノードライセンスを登録済み。
- [ ] ミラーを使う場合、各サーバに Replicator 5.3 のライセンスも登録済み（契約内容を確認）。
- [ ] サーバ名が重複しない。時刻同期、サービス起動時間、電源設定を確認済み。
- [ ] 管理端末から WebUI、サーバ相互間、両サーバから Witness と EC2 API に通信可能。

ライセンス確認・登録（両サーバで実施）：

1. Windows のスタートメニュー → [CLUSTERPRO Server] → [ライセンスマネージャ]。
2. [参照/削除] で既存ライセンスを確認。削除は不要。
3. 未登録の場合：[登録] → [ライセンスファイルから登録] → ファイル指定 → [開く] → [OK]。
4. ライセンスシートの場合は [ライセンス項目を入力して登録] を選び、シートの内容に従う。

**VM版は各ノードへの登録が必要。** ミラーディスクの選択肢が見つからない場合は Replicator ライセンスを確認する。

公式：[インストール＆設定ガイド 第5章（5.1.2、5.1.4～5.1.5、5.2）](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_IG_JP/index.html) ／ [スタートアップガイド 6.1（ライセンス）](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_SG_JP/index.html)

### 2.2 AWS 側（作成済みリソースを確認）

| 確認項目 | 必要な状態 |
|---|---|
| ENI の Source/Destination Check | 2台とも無効 |
| VIP | VPC CIDR の範囲外かつ他ネットワークと重複しない IP |
| ルートテーブル | VIP /32 → 初期現用系の ENI。VIPを使用するサブネットのルートテーブル、公式例のクラスタ用ルートテーブルに追加 |
| IAM ロール | 2台とも下記必要アクションを実行可能 |
| API への通信 | 2台とも TCP 443 でリージョンの EC2 API に到達 |
| Witness | 両サーバから独立した Witness サーバに接続可能 |
| VPC DNS | API エンドポイント名の解決が可能 |

**NAT を使わない構成の場合**：EC2 Interface VPC Endpoint（東京リージョン：`com.amazonaws.ap-northeast-1.ec2`）を用意し、Private DNS を有効にする。Endpoint の SG はクラスタノードから TCP 443 を許可。2 AZ 配置を推奨。公式は NAT を例示するが、API 到達手段として VPC Endpoint も挙げている（第2章 p.13）。EC2 API 経由の処理に利用し、VIPそのものの通信は VPC のルートテーブルで行う。

同じルートが必要な複数サブネットは同一ルートテーブルを共用できる。異なる NAT 経路等を使用する場合は分ける。
Terraform 管理の場合、CLUSTERPRO による /32 の宛先 ENI 変更を定常的な IaC Apply で巻き戻さないようにする。

IAM ロールに必要なアクション（採用した機能のみ）：

| 機能 | アクション |
|---|---|
| AWS VIP・VIP監視 | ec2:DescribeNetworkInterfaces, ec2:DescribeVpcs, ec2:DescribeRouteTables, ec2:ReplaceRoute |
| AWS AZ監視 | ec2:DescribeAvailabilityZones |
| AWS 強制停止 | ec2:DescribeInstances, ec2:DescribeInstanceAttribute, ec2:StopInstances, ec2:RebootInstances |

変更系は利用対象のルートテーブル、EC2に制限する。Describe系は各 API のリソースレベル権限対応に従う。Endpoint Policy も同じ処理を妨げないようにする。IAMユーザのアクセスキーの保存は不要。

SG・Windows Firewall の確認（既定ポート。変更済みなら実際の値に読み替える）：

| 通信方向 | プロトコル／宛先ポート |
|---|---|
| CP01 ⇔ CP02 | TCP 29001, 29002, 29004, 29005, 29008, 29010 |
| CP01 ⇔ CP02 | UDP 29003, 29106 |
| CP01 ⇔ CP02 | ICMP（疎通・IP重複確認等） |
| 管理端末 → 各ノード | TCP 29003（WebUI） |
| CP01・CP02 → Witness | TCP 80（この例） |
| CP01・CP02 → EC2 API | TCP 443 |
| 業務クライアント → VIP | 実際のアプリケーション用ポート |

必要な通信元に限定し、WebUI をインターネットに公開しない。REST API を別途利用する場合は TCP 29009 等も確認。NACL を制限している場合は戻り通信も許可する。

公式：[AWSガイド §4.1 p.35–38](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=39) ／ [接続方法の選択 p.13](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=17) ／ [スタートアップガイド §6.2（通信ポート・§6.2.17 IAM）](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_SG_JP/W_SG.html)

### 2.3 AWS CLI（両方の Windows Server）

AWS CLI v2 を導入する（オフライン環境の場合は MSI を事前に搬入）。CLUSTERPRO インストール後に AWS CLI を入れる場合は **Windows を再起動してから** 操作する。

Administrator のコマンドプロンプトまたは PowerShell で実施。

```powershell
aws --version
aws configure
```

| 質問 | IAMロール使用時の入力 |
|---|---|
| AWS Access Key ID | 未設定なら Enter |
| AWS Secret Access Key | 未設定なら Enter |
| Default region name | ap-northeast-1 |
| Default output format | text |

既存の静的認証情報が指定されている場合は、その設定が認証に使われないように確認する。

```powershell
aws ec2 describe-availability-zones --region ap-northeast-1
aws ec2 describe-route-tables --region ap-northeast-1
Test-NetConnection ec2.ap-northeast-1.amazonaws.com -Port 443
```

API の成功を確認する。NAT なしの構成では DNS が Interface Endpoint のプライベート IP を返すことも確認する。
この確認は管理者としての読み取りテストであり、CLUSTERPRO 内部処理が成功することまで保証しない。

公式：[AWSガイド §4.2 p.39–40](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=43) ／ [スタートアップガイド §4.2.8、§4.2.11、§6.2.17](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_SG_JP/W_SG.html)

### 2.4 Witness サーバの準備

公式AWSガイド第2章2.4で採用している構成は、Witness ハートビート＋HTTP NP 解決。**クラスタノード2台とは別のサーバ**を利用する。両ノードの通信断で二重起動を防ぐための構成であり、単に IP を入力するだけでは使えない。

1. 第三のサーバに対応する Node.js をインストール（公式動作確認版はスタートアップガイド §4.4.1。例 22.12.0）。
2. CLUSTERPRO のインストール媒体から `Common/<バージョン>/common/tools/witnessd/clpwitnessd-<バージョン>.tgz` を取得して搬入。
3. 実ファイル名に置換してインストール・起動する。

```powershell
npm install --global .\clpwitnessd-<version>.tgz
clpwitnessd
```

このコマンドはフォアグラウンド起動。検証後、運用時は OS サービスとして常時起動させる（リファレンス §8.4.6）。サービス既定値は HTTP 80。2台から接続確認する。

```powershell
Test-NetConnection 10.0.3.10 -Port 80
```

第三サーバを用意しない場合、公式には別途 HTTP NP（S3静的サイト）や PING NP（応答サーバ）の構成例もある。ただし本手順の Witness 設定をそのまま省略すると同じ設計にならないため、先にフェンシング方式を決定する。

公式：[AWSガイド §2.4 p.23](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=27) ／ [リファレンスガイド §8.4（Witnessの実装）](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_RG_JP/W_RG_08.html)

### 2.5 ミラーディスク準備（ミラー利用時のみ）

各 EC2 に専用 EBS を追加する。各サーバで Windows の「ディスクの管理」（`diskmgmt.msc`）を開き、追加した空のディスクを対象に2パーティションを用意する。既存データのあるディスクは初期化・フォーマットしない。

| パーティション | 例 | サイズ・形式 |
|---|---|---|
| クラスタパーティション | R: | 1024 MiB 以上、フォーマットなし（RAW） |
| データパーティション | M: | 両サーバでバイト単位まで同サイズ、NTFS |

各パーティションのドライブ文字を2台で一致させる。データパーティションのサイズは `clpvolsz` で確認・調整できる。OSドライブ、ページファイル配置ドライブ、CLUSTERPROのインストールドライブを使用しない。

この作業は Windows 側で行う。JobCenter が自動生成することを前提にしない。

公式：[インストール＆設定ガイド §2.6.2](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_IG_JP/index.html) ／ [AWSガイド p.40](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=44)

---

## 3. Cluster WebUI：クラスタ生成ウィザード

以降は **CP01 に接続した WebUI で一度だけ** 実施する。CP02 で別のクラスタを作成しない。

### STEP 1：WebUIを開く

1. 管理経路からブラウザで `http://10.0.1.10:29003/` を開く。
2. ツールバーのモード選択 → [設定モード]。
3. [クラスタ生成ウィザード]。

初期状態では物理サーバの Private IP を使う。業務VIPはまだ使用できない。HTTPS設定済みなら HTTPS、インストール時にポートを変更した場合はそのポートを使用。

公式画面：[AWSガイド p.41–42（PDF 45–46ページ）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=45)

### STEP 2：[クラスタ] 画面

| 入力欄 | 値 |
|---|---|
| クラスタ名 | jc-cluster |
| 言語 | 日本語（OS・管理環境に合わせる） |
| 管理 IP アドレス（表示される場合） | 空欄。本例ではノード個別のIPで管理 |

[次へ]。業務用AWS VIPはここではなく、STEP 7 で設定する。

公式画面：[AWSガイド p.42](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=46)

### STEP 3：サーバの [基本設定] 画面

1. [サーバの定義一覧] に CP01 があることを確認。
2. [追加] → [サーバ追加] に CP02 の Private IP（例：10.0.2.10）を入力 → [OK]。
3. CP01、CP02 の2台が表示されていることを確認。
4. [次へ]。

サーバグループは今回の2台構成では追加しない。

公式画面：[AWSガイド p.42](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=46)

### STEP 4：[インタコネクト] 画面

| 列 | 設定 |
|---|---|
| 種別 | カーネルモード |
| CP01 | 10.0.1.10 |
| CP02 | 10.0.2.10 |
| MDC | ミラーあり：mdc1 ／ ミラーなし：使用しない |

1. [追加] で行を追加 → [種別] を Witness にする。
2. Witness の行を選択 → [プロパティ]。
3. [ターゲットホスト]：10.0.3.10、[サービスポート]：80（実設定に合わせる）。
4. 2台とも Witness を使用する設定になっていることを確認。
5. [OK] → [次へ]。

公式画面：[AWSガイド p.43（PDF 47ページ）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=47)

### STEP 5：[フェンシング] 画面

1. HTTP NP 解決リソースが自動追加されていることを確認する（Witnessの指定に対応）。
2. 強制停止のタイプとして AWS を選択 → [プロパティ]。
3. [利用可能なサーバ] の CP01 を選択 → [追加]。
4. [インスタンスの入力] の [インスタンス ID] に CP01 の i-… を入力 → [OK]。
5. CP02 についても同様に追加する。
6. 2台のホスト名とインスタンス ID の対応を再確認 → [OK] → [次へ]。

**ENI ID ではなく EC2 インスタンス ID を入力する。** 本機能は障害時に対象EC2を停止・再起動し得る。設定を誤ると別のサーバに影響するため、ID の照合と権限の制限は必須。

公式画面：[AWSガイド p.44–45（PDF 48–49ページ）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=48)

### STEP 6：[グループ一覧] 画面（failover1 を作る）

| 画面 | 選択・入力 | 操作 |
|---|---|---|
| グループ一覧 | - | [追加] |
| グループの定義 | 名前：failover1、フェイルオーバグループ | [次へ] |
| 起動可能サーバ | 既定設定。2台が対象となることを確認 | [次へ] |
| グループ属性 | 既定設定 | [次へ] |
| グループリソース一覧 | 次のSTEP 6-A または7へ | - |

公式画面：[AWSガイド p.45–46](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=49)

### STEP 6-A：ミラーディスクリソース（必要な場合のみ）

VIPだけの検証であれば飛ばして STEP 7 に進む。

[グループリソース一覧] → [追加]。

| 画面 | 設定 | 操作 |
|---|---|---|
| グループのリソース定義 | タイプ：ミラーディスクリソース、名前：md | [次へ] |
| 依存関係 | 既定 | [次へ] |
| 復旧動作 | 既定 | [次へ] |
| 詳細 | データパーティションのドライブ文字：M、クラスタパーティションのドライブ文字：R | サーバ別指定へ |

1. [起動可能サーバ] の CP01 を選択し [追加]。
2. [パーティションの選択] ダイアログ → [接続]。
3. CP01 のデータパーティション（M:）とクラスタパーティション（R:）を指定 → [OK]。
4. CP02 に対しても同じ手順を実施。
5. 詳細画面で割り当てを確認 → [完了]。

公式画面：[AWSガイド p.46–47（PDF 50–51ページ）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=50)

### STEP 7：AWS 仮想 IP リソース（必須）

同じ [グループリソース一覧] から [追加]。

| 画面 | 設定 | 操作 |
|---|---|---|
| グループのリソース定義 | タイプ：AWS 仮想 IP リソース、名前：awsvip1 | [次へ] |
| 依存関係 | 既定 | [次へ] |
| 復旧動作 | 既定 | [次へ] |
| 詳細 | 以下のタブごとの設定 | [完了]（全設定後） |

[詳細] → [共通] タブ：

| 項目 | 設定 |
|---|---|
| IP アドレス | 10.1.0.20 |
| VPC ID | vpc-（実際のVPC ID） |
| ENI ID | eni-（CP01 の ENI ID） |

[CP01] および [CP02] の各ノードタブ：

| 項目 | CP01 | CP02 |
|---|---|---|
| 個別に設定する | チェック | チェック |
| VPC ID | 共通のVPC ID | 共通のVPC ID |
| ENI ID | CP01 の ENI ID | CP02 の ENI ID |

[完了]。

**重要：**

- 通常の [仮想 IP リソース]、[フローティング IP リソース] ではなく、AWS 専用のリソースを選ぶ。
- [IP アドレス] にはIPのみ入力、AWSルートテーブルにのみ /32 を付ける。
- ENI はノードごとに異なる値を登録すること。VPC内のVIP向けルートの切替はCLUSTERPROがAWS CLIで行うため、この画面にはルートテーブルIDの入力はない。
- 業務VIPをあらかじめWindows NICへ手動追加しない。

グループリソース一覧に awsvip1（＋ミラー利用時は md）が表示されることを確認。グループ定義を完了し、[グループ一覧] へ戻ったら [次へ]。

公式画面：[AWSガイド p.47–48（PDF 51–52ページ）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=51) ／ [リファレンスガイド §3.20](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_RG_JP/W_RG_03.html)

### STEP 8：[モニタリソース一覧] 画面

#### 8-1. AWS 仮想 IP 監視

AWS 仮想 IP リソースの追加に連動して作成される。リストに存在することを確認し、重複して追加しない。

#### 8-2. AWS AZ 監視（Multi-AZで推奨）

[追加]。

| 画面 | 設定 | 操作 |
|---|---|---|
| 情報 | タイプ：AWS AZ 監視、名前：awsazw1 | [次へ] |
| 監視（共通） | 既定 | [次へ] |
| 監視（固有） | 下表のAZ | [次へ] |
| 回復動作 | 回復対象：LocalServer（参照ボタンで選択） | [完了] |

| タブ | アベイラビリティーゾーン |
|---|---|
| 共通 | ap-northeast-1a |
| CP01（個別に設定する） | ap-northeast-1a |
| CP02（個別に設定する） | ap-northeast-1c |

公式例の回復動作は p.51 の画面を確認する。障害時の停止などを無検討で変更しない。AWS AZ 監視はVIPの必須機能ではなく推奨機能。ディスク、ネットワーク、ユーザ空間等の監視は業務要件に応じて追加設計する。

公式画面：[AWSガイド p.49–51（PDF 53–55ページ）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=53)

### STEP 9：ウィザード終了・初回確認

1. [モニタリソース一覧] の [完了]。
2. クラスタ動作を有効にするか確認するポップアップが出た場合、初回は [いいえ] を選択し、異常時の自動動作を無効にした状態で設定確認する（インストール＆設定ガイド §6.4.4）。
3. 設定モードで [クラスタ構成情報チェック] を実行し、エラーを解消する。
4. [設定のエクスポート] で設定ZIPを保存する。

> 初回に [いいえ] を選んだ場合、自動グループ起動や自動フェイルオーバは無効。手動確認後、「クラスタのプロパティ」→「拡張」→「クラスタ動作の無効化」で設定内容を確認し、運用開始前に解除して反映・必要な再起動を実施する。解除前に自動フェイルオーバ試験を行わない。

公式：[インストール＆設定ガイド §6.4.4、§6.5、§6.6](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_IG_JP/index.html)

### STEP 10：設定反映・起動

1. [設定の反映] → 確認ダイアログで [OK]。
2. 反映成功のメッセージ → [OK]。失敗した場合は先へ進まず、原因を修正。
3. Windows Firewall 設定に clpfwctrl を使用した場合は、公式手順に従い反映後にも実行する。
4. ツールバーで [操作モード] に変更。
5. [ステータス] タブ → [クラスタ開始] → [開始]。
6. 2ノードの状態が正常か確認する。STEP 9で自動起動を無効化した場合、グループは手動起動する（CP01で管理者として実行）。

```powershell
clpstat
clpgrp -s failover1
clpstat
```

公式画面：[AWSガイド p.51–52（PDF 55–56ページ）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=55)

---

## 4. 正常性・切替テスト

### 4.1 初期起動

- [ ] WebUIで2台とも起動済み、ハートビート正常。
- [ ] failover1 は片側のみ起動中。
- [ ] awsvip1 起動中、AWS仮想IP監視が正常。
- [ ] AWSルートテーブルの 10.1.0.20/32 のターゲットが現用系のENI。
- [ ] AZ監視が正常（使用時）。
- [ ] md が正常・ミラー同期が完了（使用時）。
- [ ] アラートログに未解決の異常がない。

AWS ルートテーブルと Windows 上の IP を確認する（実値に読み替え）。

```powershell
aws ec2 describe-route-tables --region ap-northeast-1 --filters "Name=vpc-id,Values=vpc-xxxxxxxx" --query "RouteTables[].{RT:RouteTableId,VIP:Routes[?DestinationCidrBlock=='10.1.0.20/32']}" --output json
Get-NetIPAddress -IPAddress 10.1.0.20
clpstat
```

VIP通信を許可した VPC 内のクライアントで `ping 10.1.0.20`（ICMP許可時）、または業務ポートの接続テストを実施。WebUIを業務VIPで開けることは必須条件ではない。

### 4.2 手動グループ移動

1. ミラー使用時は同期完了を待つ。初期現用系が CP01 か確認する。
2. CP01 の管理者コマンドプロンプトで以下を実行する（2ノード構成で待機系が起動可能であることを事前確認）。

```powershell
clpgrp -m failover1
clpstat
```

3. CP02 でグループが起動し、CP01 で停止したことを確認。
4. VIP /32 → CP02 の ENI に切り替わったこと、VIP 経由で通信可能なことを確認。
5. ミラー使用時：CP01 の現用時に保存したテストファイルが CP02 の M: から読み出せることを確認。待機系側ではデータドライブを不用意に操作しない。
6. 必要に応じて CP02 から同様のコマンドで CP01 へ戻す。

### 4.3 自動フェイルオーバ（検証環境のみ）

自動動作の無効化が解除され、同期済みであり、Witness・強制停止設定が正しいことを再確認してから試験する。

現用系の停止試験で、待機系への自動移行、VIPルート切替、サービス復旧を確認する。検証中は対象インスタンスが停止・再起動されるため、本番では事前承認・バックアップ・復旧計画を用意する。
旧現用系を復帰させたら、クラスタ状態とミラー再同期を確認してから再度移動する。

公式：[インストール＆設定ガイド §7.1、§7.2、§8.1](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_IG_JP/index.html) ／ [リファレンスガイド §9.7（clpgrp）](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_RG_JP/W_RG_09.html)

## 5. 設定できない場合の確認

| 症状 | 確認項目 |
|---|---|
| WebUIを開けない | 実IP、TCP 29003、SG、Windows Firewall、インストール時のポート、サービスの起動状態 |
| CP02を追加できない | Private IP・ホスト名、両ノードのバージョン、サーバ間通信 |
| ミラーディスクのタイプがない | Replicatorライセンスの登録状況 |
| ミラー設定に失敗 | RAWの管理領域、1024 MiB以上、NTFSデータ領域、サイズ一致、ドライブ文字一致 |
| AWS VIPが活性化しない | AWS CLI導入・再起動、IAM、EC2 APIへの443、DNS、VIP範囲、VPC/ENI ID、既存 /32 ルート |
| 起動したがVIPに通信不可 | Source/Destination Check、クライアント側サブネットのRT、SG・NACL・Windows Firewall |
| Witness / NP異常 | 第三サーバのプロセス、IP/ポート、両ノードからの通信 |
| 自動で切り替わらない | クラスタ動作の無効化、監視・復旧設定、フェンシング、待機側の起動可否 |
| ルートが勝手に元へ戻る | Terraform等がVIPルートのターゲットENIを上書きしていないか |

エラー発生時は Cluster WebUI のアラートログと AWS CloudTrail で、CLUSTERPRO が呼び出した EC2 API の成否を確認する。

公式：[AWSガイド 第9章 トラブルシューティング（p.97～）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=101)

## 6. 参照資料（NEC公式）

| 資料 | 該当箇所 |
|---|---|
| [CLUSTERPRO X 5.3 Windows マニュアル一覧](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/index.html) | 5.3 向け資料 |
| [AWS向け HAクラスタ構築ガイド 第3版 PDF](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf) | 2.2.1、2.4、4.1～4.3、9章。主に冊子p.35–52（PDF39–56ページ） |
| [インストール＆設定ガイド](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_IG_JP/index.html) | 2.6、5章、6.2.3・6.4～6.7、7章 |
| [スタートアップガイド](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_SG_JP/index.html) | 4.2.7～4.2.11、4.4、6.1、6.2（ポート、IAM等） |
| [リファレンスガイド](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_RG_JP/index.html) | 3.8、3.20、4.43、4.45、5.3、6.4、7.4、8.4、9.7 |

AWS公式補足：
- [EC2 APIへのInterface VPC Endpoint接続](https://docs.aws.amazon.com/en_uk/AWSEC2/latest/UserGuide/interface-vpc-endpoints.html)
- [AWS PrivateLinkによるサービスアクセス・Private DNS](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html)

**本書の範囲**：CLUSTERPRO の基礎クラスタ、AWS VIP、必要に応じたディスクミラー、切替の確認まで。JobCenter MG/SV のインストールやクラスタ用のサービス登録・製品固有設定は本書に含めない。
````

# clusterpro_5_3_install_03_no_witness.md
