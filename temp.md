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

````
# CLUSTERPRO X 5.3 for Windows VM ＋ JobCenter クラスタ設定手順書（Witness なし・EC2 4台）

- 対象：AWS EC2 上の Windows Server 4台に CLUSTERPRO X 5.3 for Windows VM をインストール済みの環境
- 目的：JobCenter MG 2台＋SV 2台の、独立した2つのクラスタで VIP・データ・JobCenter サイトのフェイルオーバを検証
- JobCenter：R17.2 クラシックモードを前提（別バージョンの場合は該当版の手引きを参照）
- 構成：同一 VPC・異なる AZ、Active/Standby、AWS 仮想 IP（VIP）＋ミラーディスク＋PING NP解決＋AWS強制停止
- Witness 専用サーバ、Witness サービス、S3 静的 Web サイト、NLB、EIP は本検証では作成しない。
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
| 4 | インタコネクト | 各ノードIP、MDC mdc1 |
| 5 | フェンシング | Ping NP追加、AWS強制停止、各インスタンスID |
| 6 | グループ一覧 | failover1 作成 |
| 6-A | グループリソース一覧 | md 追加（MG・SVとも必須） |
| 7 | グループリソース一覧 | awsvip1 追加、VIP・VPC ID・ノード別ENI ID |
| 8 | モニタリソース一覧 | AWS VIP監視確認、AWS AZ監視追加 |
| 9 | ウィザード終了 | 構成情報チェック・エクスポート |
| 10 | 設定の反映 → 操作モード | クラスタ開始・グループ起動 |
| 11 | 正常性・切替試験 | VIPとM:の引き継ぎを確認 |
| 12 | JobCenter導入後 | クラスタサイトの作成・サービス制御（第5章） |

初回は第2章の準備を全4台で完了する。最初のクラスタのテスト中も残る2台はPING応答可能にしておく。

画面を見ながら進めるときの公式の中心資料：[AWSガイド 第4章4.3（p.41–52）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=45)。

## 1. 入力値の準備

### 1.1 検証構成

```text
                 VPC 10.0.0.0/16
       AZ-a                           AZ-c
  MG01 10.0.1.10  <=== ミラー ===> MG02 10.0.2.10
        Active                         Standby
          MG VIP: 10.1.0.10 (mg-cluster)
                    ↕ JobCenter通信
          SV VIP: 10.1.0.20 (sv-cluster)
  SV01 10.0.1.20  <=== ミラー ===> SV02 10.0.2.20
        Active                         Standby
```

MG と SV はそれぞれ別クラスタ。MG の WebUI に SV を追加しない。各クラスタでフェイルオーバグループを1つ作る。

| 項目 | MG01 | MG02 | SV01 | SV02 |
|---|---|---|---|---|
| ホスト名（例） | mg01 | mg02 | sv01 | sv02 |
| AZ（例） | ap-northeast-1a | ap-northeast-1c | ap-northeast-1a | ap-northeast-1c |
| Private IP（例） | 10.0.1.10 | 10.0.2.10 | 10.0.1.20 | 10.0.2.20 |
| EC2 ID | i-（MG01） | i-（MG02） | i-（SV01） | i-（SV02） |
| ENI ID | eni-（MG01） | eni-（MG02） | eni-（SV01） | eni-（SV02） |
| 追加EBS | 1個 | 1個 | 1個 | 1個 |
| ミラー用ドライブ | R:、M: | R:、M: | R:、M: | R:、M: |

| 項目 | MGクラスタ | SVクラスタ |
|---|---|---|
| クラスタ名 | mg-ha | sv-ha |
| WebUI（初期） | http://10.0.1.10:29003/ | http://10.0.1.20:29003/ |
| 追加する待機系 | 10.0.2.10 | 10.0.2.20 |
| AWS VIP | 10.1.0.10 | 10.1.0.20 |
| VIP宛ルート | 10.1.0.10/32 | 10.1.0.20/32 |
| JobCenterサイト名 | mg-cluster | sv-cluster |
| グループ名 | failover1 | failover1 |
| AWS VIPリソース | awsvip1 | awsvip1 |
| ミラーディスクリソース | md | md |
| MDC | mdc1 | mdc1 |
| PING NPターゲット | 10.0.1.20,10.0.2.20 | 10.0.1.10,10.0.2.10 |
| AZ監視 | awsazw1 | awsazw1 |

以降のウィザードはMGを例に記述。SVは上表の値に置換して繰り返す。実IP、ID、ホスト名は自身のAWS環境の値に置換する。

### 1.2 なぜミラーが必須か

JobCenterのクラスタサイトにはサイトデータベースを保持する引継ぎ先ディスクが必要。個別のEBSを各ノードに用意し、CLUSTERPRO Replicatorで同期する。共有ディスク（1つのEBSを同時接続する方式）ではない。MGだけでなく、クラスタ化するSVも対象。VIPが移動するだけではジョブ管理データは引き継がれない。

NEC公式：[JobCenter R17.2 クラシックモード用クラスタ機能利用の手引き §2.2.3、§2.4.1](https://jpn.nec.com/websam/jobcenter/download/manual/17_2/JB_CLS_CLSTR.pdf#page=22)

### 1.3 Witnessを使わない方式

AWS向けガイド §2.4 はネットワークパーティション（NP）解決の方式としてWitnessのほか、PING応答サーバを利用する構成を記載している。本検証では追加EC2を作らず、各クラスタから見てクラスタ外にある**もう一方のクラスタの2台の物理IP**をPING先にする。ターゲットを2つ指定できることは5.3インストール＆設定ガイド §6.4.1.5 に記載されている。ハートビート途絶時に全ターゲットから応答がないと孤立判定され、緊急シャットダウンする可能性がある。逆に双方がPING応答を得られる部分分断ではPINGだけで二重起動を防げないため、AWS強制停止も併用する。

このターゲット選定は4台検証用の設計判断であり、NECがこの4台構成を個別に動作保証しているという意味ではない。独立した第三の障害ドメインを用意する方式ほどネットワーク分断耐性は高くない。相手側2台は起動状態とし、一度に片方のクラスタだけ検証する。自身のクラスタ相手ノードや移動するVIPはターゲットにしない。AWS強制停止も併用する。NP解決なしの構成は採用しない。

公式：[AWSガイド §2.4（冊子p.23）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=27) ／ [インストール＆設定ガイド §6.4.1.5・§6.7](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_IG_JP/W_IG.html)

## 2. ウィザード開始前のチェック

### 2.1 ライセンス・OS

- [ ] 4台とも同じ CLUSTERPRO X 5.3 の内部バージョンを導入済み・再起動済み。
- [ ] 各サーバに Windows VM 用ノードライセンスを登録済み。
- [ ] 各サーバに Replicator 5.3 のライセンスも登録済み（4ノード分、契約内容を確認）。
- [ ] サーバ名が重複しない。時刻同期、サービス起動時間、電源設定を確認済み。
- [ ] 管理端末から WebUI、各ペアのノード間、全4台から EC2 API、相手クラスタの固定IPへのICMPに通信可能。

ライセンス確認・登録（全4台で実施）：

1. Windows のスタートメニュー → [CLUSTERPRO Server] → [ライセンスマネージャ]。
2. [参照/削除] で既存ライセンスを確認。削除は不要。
3. 未登録の場合：[登録] → [ライセンスファイルから登録] → ファイル指定 → [開く] → [OK]。
4. ライセンスシートの場合は [ライセンス項目を入力して登録] を選び、シートの内容に従う。

**VM版は各ノードへの登録が必要。** ミラーディスクの選択肢が見つからない場合は Replicator ライセンスを確認する。ミラーが利用できない状態ではJobCenterクラスタ構築に進まない。

公式：[インストール＆設定ガイド 第5章（5.1.2、5.1.4～5.1.5、5.2）](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_IG_JP/index.html) ／ [スタートアップガイド 6.1（ライセンス）](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_SG_JP/index.html)

### 2.2 AWS 側（作成済みリソースを確認）

| 確認項目 | 必要な状態 |
|---|---|
| ENI の Source/Destination Check | 全4台とも無効 |
| VIP | VPC CIDR の範囲外かつ他ネットワークと重複しない IP |
| ルートテーブル | 10.1.0.10/32 → MG01 ENI、10.1.0.20/32 → SV01 ENI。VIPを利用する全サブネットのルートテーブルに追加 |
| IAM ロール | 全4台で下記必要アクションを実行可能 |
| API への通信 | 全4台とも TCP 443 でリージョンの EC2 API に到達 |
| PING NP | 各ノードから相手クラスタ2台の固定Private IPにICMP応答あり |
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

変更系は利用対象のルートテーブル、EC2に制限する。特に StopInstances/RebootInstances はMGロールならMG01・MG02のみ、SVロールならSV01・SV02のみ許可する。Describe系は各 API のリソースレベル権限対応に従う。Endpoint Policy も同じ処理を妨げないようにする。IAMユーザのアクセスキーの保存は不要。

SG・Windows Firewall の確認（既定ポート。変更済みなら実際の値に読み替える）：

| 通信方向 | プロトコル／宛先ポート |
|---|---|
| 各クラスタ内の2ノード間 | TCP 29001, 29002, 29004, 29005, 29008, 29010 |
| 各クラスタ内の2ノード間 | UDP 29003, 29106 |
| 各クラスタ内の2ノード間 | ICMP（疎通・IP重複確認等） |
| 管理端末 → 各ノード | TCP 29003（WebUI） |
| MG 2台 ⇔ SV 2台 | ICMP（PING NP解決用、両方向） |
| 全4台 → EC2 API | TCP 443 |
| 業務クライアント → VIP | 実際のアプリケーション用ポート |

必要な通信元に限定し、WebUI をインターネットに公開しない。REST API を別途利用する場合は TCP 29009 等も確認。NACL を制限している場合は戻り通信も許可する。

公式：[AWSガイド §4.1 p.35–38](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=39) ／ [接続方法の選択 p.13](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=17) ／ [スタートアップガイド §6.2（通信ポート・§6.2.17 IAM）](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_SG_JP/W_SG.html)

### 2.3 AWS CLI（全4台）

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

### 2.4 hosts・PING NP の事前確認（全4台）

Windowsのホスト名はクラスタ作成前に確定させる。管理者で `C:\Windows\System32\drivers\etc\hosts` を開き、4台すべてに同じ内容を追記する（既存の重複・矛盾するエントリは解消）。

```text
10.0.1.10  mg01
10.0.2.10  mg02
10.0.1.20  sv01
10.0.2.20  sv02
10.1.0.10  mg-cluster
10.1.0.20  sv-cluster
```

MG/SVの物理名には物理IP、JobCenterのサイト名にはVIPを割り当てる。切替時にhostsを変更する必要はない。サイト名を物理サーバのIPに紐づけない。

```powershell
ipconfig /flushdns
[System.Net.Dns]::GetHostAddresses('mg-cluster')
[System.Net.Dns]::GetHostAddresses('sv-cluster')
```

MGの両ノードから実行：

```powershell
Test-Connection 10.0.1.20 -Count 2
Test-Connection 10.0.2.20 -Count 2
```

SVの両ノードから実行：

```powershell
Test-Connection 10.0.1.10 -Count 2
Test-Connection 10.0.2.10 -Count 2
```

全応答を確認する。hostsは正引きの事前設定であり、JobCenterの逆引き要件も第5章で確認する。nslookupはDNSに問い合わせるためhostsの確認に用いない。AWS APIの名前解決にもhostsの固定登録は行わない。

### 2.5 ミラーディスク準備（MG/SVとも必須）

各EC2につき追加EBS（例：gp3 20 GiB）を1個、そのEC2と同じAZに作成してアタッチする。合計4個。20 GiBは検証用の例であり、JobCenterの必要容量を保証する値ではない。OSのC:とは別ディスクとする。

各Windows Serverで以下を実施する。

1. `diskmgmt.msc` 起動。追加した空のディスクをディスク番号・容量で確認。**既存データやOSのディスクを初期化しない。**
2. オフラインなら対象ディスクを右クリック → [オンライン]。未初期化なら [ディスクの初期化]。ベーシックディスクとして使用する。
3. 未割り当て領域を右クリック → [新しいシンプル ボリューム]。
4. 下表どおりクラスタパーティション（R:）を作成し、**フォーマットしない**を選択する。
5. 残りの未割り当て領域にデータパーティション（M:）を作成し、NTFSでフォーマットする。ペア内で完全に同じ容量を設定する。

| パーティション | ドライブ | 入力値 |
|---|---|---|
| クラスタパーティション（管理領域） | R: | 1024 MiB以上（例：1024 MB）、RAW |
| データパーティション（JobCenter用） | M: | 残り領域から両ノードで同じMB数（例：18000 MB）、NTFS |

```powershell
Get-Partition -DriveLetter R,M | Format-Table DiskNumber,PartitionNumber,DriveLetter,Size
Get-Volume -DriveLetter R,M | Format-Table DriveLetter,FileSystem,Size
```

各ペア内でパーティションのバイト単位のサイズが同一であること。R:は初期状態でRAW、M:はNTFS。ドライブ文字も一致させる（使用済みなら両ノード同じ別の空き文字を指定し、以降の手順にも反映）。OSドライブ、ページファイル配置ドライブ、CLUSTERPROインストールドライブは使用しない。サイズ確認・調整には公式のclpvolszも利用できる。

ミラーの設定・同期が進むと待機系のデータ領域はCLUSTERPRO管理下となる。待機系を手動でマウント・書き込みしない。JobCenterがこれらのEBSとパーティションを作ってくれるわけではない。

公式：[インストール＆設定ガイド §2.6.2](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_IG_JP/W_IG.html) ／ [AWSガイド p.38・40](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=42)

---

## 3. Cluster WebUI：クラスタ生成ウィザード

以降は **MG01 に接続した WebUI で一度だけ** 実施する。MG02で同じクラスタを別に作成しない。MG完了後、第1章の値に読み替えてSV01のWebUIでSVクラスタを作成する。どちらのクラスタも、もう一方のEC2は起動・ICMP応答可能な状態で作業する。

### STEP 1：WebUIを開く

1. 管理経路からブラウザで `http://10.0.1.10:29003/` を開く。
2. ツールバーのモード選択 → [設定モード]。
3. [クラスタ生成ウィザード]。

初期状態では物理サーバの Private IP を使う。業務VIPはまだ使用できない。HTTPS設定済みなら HTTPS、インストール時にポートを変更した場合はそのポートを使用。

公式画面：[AWSガイド p.41–42（PDF 45–46ページ）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=45)

### STEP 2：[クラスタ] 画面

| 入力欄 | 値 |
|---|---|
| クラスタ名 | mg-ha |
| 言語 | 日本語（OS・管理環境に合わせる） |
| 管理 IP アドレス（表示される場合） | 空欄。本例ではノード個別のIPで管理 |

[次へ]。業務用AWS VIPはここではなく、STEP 7 で設定する。

公式画面：[AWSガイド p.42](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=46)

### STEP 3：サーバの [基本設定] 画面

1. [サーバの定義一覧] に MG01 があることを確認。
2. [追加] → [サーバ追加] に MG02 の Private IP（例：10.0.2.10）を入力 → [OK]。
3. MG01、MG02 の2台が表示されていることを確認。
4. [次へ]。

サーバグループは今回の2台構成では追加しない。

公式画面：[AWSガイド p.42](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=46)

### STEP 4：[インタコネクト] 画面

| 列 | 設定 |
|---|---|
| 種別 | カーネルモード |
| MG01 | 10.0.1.10 |
| MG02 | 10.0.2.10 |
| MDC | mdc1 |

1. ノード間のPrivate IPで作成された行を確認する。
2. MDC列で `mdc1` を選択する（ミラー通信用）。
3. Witness 行は追加しない。既存のWitness行がある場合は選択して削除する。
4. [次へ]。

公式画面：[AWSガイド p.43（PDF 47ページ）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=47)（同画面のWitness追加部分のみ省略）

### STEP 5：[フェンシング] 画面

#### 5-1. PING NP解決を設定

1. [NP 解決一覧] → [追加]。
2. 追加した行の [タイプ] を `Ping` にする。
3. [ターゲット] に、MGの場合は `10.0.1.20,10.0.2.20` と入力（SVの場合は `10.0.1.10,10.0.2.10`）。
4. 両サーバ列を [使用する] に設定する。
5. 自動追加されたHTTP NPやWitness用のエントリがある場合、今回使わないものは削除する。

ターゲットはカンマ区切りで指定できる。同じクラスタ内の2台のIPではなく、もう一方のクラスタの物理IPを使用する。

公式画面：[インストール＆設定ガイド §6.4.1.5 フェンシングの設定](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_IG_JP/W_IG.html)（AWSガイドのHTTP NPではなく、このPING NP手順を使用）

#### 5-2. AWS強制停止を設定

1. 強制停止のタイプとして AWS を選択 → [プロパティ]。
2. [利用可能なサーバ] の MG01 を選択 → [追加]。
3. [インスタンスの入力] の [インスタンス ID] に MG01 の i-… を入力 → [OK]。
4. MG02 についても同様に追加する。
5. 2台のホスト名とインスタンス ID の対応を再確認 → [OK] → [次へ]。

**ENI IDではなくEC2インスタンスIDを入力する。** MGクラスタにはMG01・MG02のIDのみ、SVクラスタにはSV01・SV02のIDのみ登録する。AWS強制停止は対象EC2を停止・再起動し得るため、他クラスタのIDを誤登録しない。

公式画面：[AWSガイド p.44–45（PDF 48–49ページ）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=48)

### STEP 6：[グループ一覧] 画面（failover1 を作る）

| 画面 | 選択・入力 | 操作 |
|---|---|---|
| グループ一覧 | - | [追加] |
| グループの定義 | 名前：failover1、フェイルオーバグループ | [次へ] |
| 起動可能サーバ | 既定設定。2台が対象となることを確認 | [次へ] |
| グループ属性 | 既定設定 | [次へ] |
| グループリソース一覧 | 次のSTEP 6-Aへ | - |

公式画面：[AWSガイド p.45–46](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=49)

### STEP 6-A：ミラーディスクリソース（必須）

MG・SVの両方で実施する。

[グループリソース一覧] → [追加]。

| 画面 | 設定 | 操作 |
|---|---|---|
| グループのリソース定義 | タイプ：ミラーディスクリソース、名前：md | [次へ] |
| 依存関係 | 既定 | [次へ] |
| 復旧動作 | 既定 | [次へ] |
| 詳細 | データパーティションのドライブ文字：M、クラスタパーティションのドライブ文字：R | サーバ別指定へ |

1. [起動可能サーバ] の MG01 を選択し [追加]。
2. [パーティションの選択] ダイアログ → [接続]。
3. MG01 のデータパーティション（M:）とクラスタパーティション（R:）を指定 → [OK]。
4. MG02 に対しても同じ手順を実施。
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
| IP アドレス | 10.1.0.10 |
| VPC ID | vpc-（実際のVPC ID） |
| ENI ID | eni-（MG01 の ENI ID） |

[MG01] および [MG02] の各ノードタブ：

| 項目 | MG01 | MG02 |
|---|---|---|
| 個別に設定する | チェック | チェック |
| VPC ID | 共通のVPC ID | 共通のVPC ID |
| ENI ID | MG01 の ENI ID | MG02 の ENI ID |

[完了]。

**重要：**

- 通常の [仮想 IP リソース]、[フローティング IP リソース] ではなく、AWS 専用のリソースを選ぶ。
- [IP アドレス] にはIPのみ入力、AWSルートテーブルにのみ /32 を付ける。
- ENI はノードごとに異なる値を登録すること。VPC内のVIP向けルートの切替はCLUSTERPROがAWS CLIで行うため、この画面にはルートテーブルIDの入力はない。
- 業務VIPをあらかじめWindows NICへ手動追加しない。

グループリソース一覧に awsvip1 と mdが表示されることを確認。グループ定義を完了し、[グループ一覧] へ戻ったら [次へ]。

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
| MG01（個別に設定する） | ap-northeast-1a |
| MG02（個別に設定する） | ap-northeast-1c |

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
6. 2ノードの状態が正常か確認する。STEP 9で自動起動を無効化した場合、グループは手動起動する（MG01で管理者として実行）。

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
- [ ] AWSルートテーブルの 10.1.0.10/32 のターゲットが現用系のENI。
- [ ] AZ監視が正常（使用時）。
- [ ] md が正常・ミラー同期が完了。
- [ ] アラートログに未解決の異常がない。

AWS ルートテーブルと Windows 上の IP を確認する（実値に読み替え）。

```powershell
aws ec2 describe-route-tables --region ap-northeast-1 --filters "Name=vpc-id,Values=vpc-xxxxxxxx" --query "RouteTables[].{RT:RouteTableId,VIP:Routes[?DestinationCidrBlock=='10.1.0.10/32']}" --output json
Get-NetIPAddress -IPAddress 10.1.0.10
clpstat
```

VIP通信を許可した VPC 内のクライアントで `ping 10.1.0.10`（ICMP許可時）、または業務ポートの接続テストを実施。WebUIを業務VIPで開けることは必須条件ではない。

### 4.2 手動グループ移動

1. 同期完了を待つ。初期現用系が MG01 か確認する。
2. MG01 の管理者コマンドプロンプトで以下を実行する（2ノード構成で待機系が起動可能であることを事前確認）。

```powershell
clpgrp -m failover1
clpstat
```

3. MG02 でグループが起動し、MG01 で停止したことを確認。
4. VIP /32 → MG02 の ENI に切り替わったこと、VIP 経由で通信可能なことを確認。
5. MG01の現用時に保存したテストファイルが MG02 の M: から読み出せることを確認。待機系側ではデータドライブを不用意に操作しない。
6. 必要に応じて MG02 から同様のコマンドで MG01 へ戻す。

### 4.3 自動フェイルオーバ（検証環境のみ）

自動動作の無効化が解除され、同期済みであり、PING NPターゲット2台が応答し、AWS強制停止設定が正しいことを再確認してから試験する。

AWSコンソールで現用系EC2を停止する単一ノード障害試験で、待機系への自動移行、VIPルート切替、ディスク引継ぎを確認する。もう一方のクラスタは両ノード稼働させたままにする。2クラスタ同時停止、ネットワーク全断・強制二重起動はこの検証範囲に含めない。停止試験前に初期現用系のテストファイルと、同期完了を確認する。検証中は対象インスタンスが停止・再起動されるため、本番では事前承認・バックアップ・復旧計画を用意する。
旧現用系を復帰させたら、クラスタ状態とミラー再同期を確認してから再度移動する。MGで4.1～4.3を完了後、SVも同じ手順で実施する。

公式：[インストール＆設定ガイド §7.1、§7.2、§8.1](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_IG_JP/index.html) ／ [リファレンスガイド §9.7（clpgrp）](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_RG_JP/W_RG_09.html)

## 5. JobCenter導入後の連携設定（R17.2 クラシックモード）

CLUSTERPROのVIPとミラー切替が両クラスタで正常になってから実施する。JobCenterインストール本体のウィザードに進む前に、この章の入力値と前提を確認しておく。

**AWS環境での注意**：NECのJobCenter PPガイド第8版は通常のFIPと仮想コンピュータ名（VCOM）を使った例だが、5.3のAWSガイド §2.6（冊子p.25） はVCOMを利用できないリソースとして記載。本書ではFIP/VCOMを追加せずAWS VIPを使用し、クラスタサイト名とVIPの名前解決を設定する。この読み替えが対象JobCenterの要件を満たすか、実機でサイト起動・通信を必ず確認する。正式サポート可否はNECに確認する。

### 5.1 入力値

| 項目 | MGクラスタ | SVクラスタ |
|---|---|---|
| JobCenter構成 | MGをMG01・MG02へ | SVをSV01・SV02へ |
| クラスタサイト名 | mg-cluster | sv-cluster |
| クラスタサイトのマシンID（例） | 1000 | 2000 |
| ローカルサイトのマシンID（例） | MG01=101、MG02=102 | SV01=201、SV02=202 |
| サイトDBパス（例） | `M:\Jobdb` | `M:\Jobdb` |
| クラスタサイトの接続用IP | 10.1.0.10 | 10.1.0.20 |

同一のJobCenter連携環境でマシンIDを重複させない。M:\Jobdbは各クラスタのミラー領域内に存在し、MGとSVのデータは独立している。

### 5.2 JobCenter本体のインストール前・後

- [ ] MGの2台は同じMGのバージョン・パッチ・インストール先（ローカルディスクC:等）。SVの2台も同様。
- [ ] JobCenterライセンスと、クラスタサイトサービスを実行するユーザに必要な要件を確認する（R17.2手引き §2.2、§2.3。ユーザアカウント設定・権限も2ノードで整合）。
- [ ] R17.2のクラシックモードでセットアップする。
- [ ] ローカルサイトのIDは上表で相互に異なる値。クラスタサイトのIDはペアで同一。
- [ ] 各サイト名 → VIP、およびVIP → 各サイト名を、全4台と利用するJobCenterクライアントから検証する。

```powershell
[System.Net.Dns]::GetHostAddresses('mg-cluster')
[System.Net.Dns]::GetHostAddresses('sv-cluster')
[System.Net.Dns]::GetHostEntry('10.1.0.10').HostName
[System.Net.Dns]::GetHostEntry('10.1.0.20').HostName
```

hostsを設定してもDNSのPTRレコードが作られるわけではない。JobCenterの実際の正引き・逆引き結果が一致することが必要。hostsだけでは要件を満たさない場合は正引き・逆引きDNS（A/PTR）またはJobCenterの該当版で許容される名前解決設定（resolv.def等）を追加する。物理ホスト名に解決される状態を放置しない。

### 5.3 クラスタサイトの作成（MGから実施、SVも同様）

1. MG01を現用系としてfailover1を起動。VIPとM:の利用可能、ミラー同期完了を確認する。
2. MG01でJobCenterの [サーバの環境設定] を開き、ローカルサイトを停止する。本検証はクラスタサイトを利用するため、不要なローカルサイトと競合させない。
3. [サイトの追加] → [新規サイト]。サイト名：mg-cluster、マシンID：1000、サイトデータベースのパス：M:\Jobdb。
4. サイトを作成する。サイトDBは空のディレクトリに新規作成し、C:やR:には置かない。
5. 手引き §2.4 に従ってサイトDBの etc\daemon.conf の ipaddress にVIP（MGなら10.1.0.10、SVなら10.1.0.20）を設定。必要なユーザや通信設定も行う。
6. サイトの右クリックメニューから [起動（サービス）] を選び、サービス登録確認ダイアログに従って登録する。状態が [起動（サービス）] になったら [停止]。CLUSTERPROでfailover1をMG02へ移動する。
7. MG02の [サーバの環境設定] でもローカルサイトを停止し、[サイトの追加] → [既存サイト] を選択。既存のM:\Jobdbを指定して同一サイトのサービス登録を実施する。**待機系でDBを新規作成・初期化しない。**
8. MG02でも [起動（サービス）] を選んでサービス登録・起動を確認し、停止する。同様にSV01の新規サイト作成→SV02の既存サイト登録を実施する。

公式画面：[R17.2クラシックモード用クラスタ機能利用の手引き §2.4（サイト構築）](https://jpn.nec.com/websam/jobcenter/download/manual/17_2/JB_CLS_CLSTR.pdf#page=28) ／ [JobCenter PPガイド 第1章（サイト登録）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_JobCenter_Windows_JP_08.pdf#page=16)

### 5.4 Cluster WebUIでJobCenterサービスを管理

この章はサービス起動方式を採用（cjcpwスクリプト方式とは併用しない）。第5.3章で両ノードへのサービス登録ができていることを確認して作業する。

1. [操作モード] → failover1のグループ停止。両ノードでサイトが停止済みであることを確認。
2. [設定モード] → failover1の [リソースの追加]。
3. [タイプ]：サービスリソース、[名前]：JCservice → [次へ]。
4. [依存関係]：mdとawsvip1が起動済みとなってからJCserviceを起動できるようにする。既定の関係で満たさない場合は [既定の依存関係に従う] を外し、両リソースを依存先に追加する。
5. [復旧動作]：公式PPガイドのサービス起動方式に従う → [次へ]。
6. [詳細] → [接続] → サービス一覧から該当クラスタサイトの JobCenter Service(サイト名) を選択 → [完了]。ローカルサイトのサービスではないことを再確認。
7. 自動追加されたサービス監視リソースのプロパティで、[監視（共通）] の対象がJCserviceであることを確認。[回復動作] の回復対象はfailover1、最大再活性回数は0（PPガイドの例）。
8. [クラスタ構成情報チェック] → [設定の反映] → [操作モード] → [グループ起動]。
9. VIP、md、JCserviceが同じノード上で起動し、反対側では停止していることを確認する。サービスの起動はCLUSTERPROに任せ、Windowsの起動時に両ノードで自動起動する設定にしない。

目標とする依存関係：

```text
     awsvip1      md
         \       /
          JCservice
```

※ サービス名は実際に登録されたクラスタサイト用のものを一覧から選択する。

公式画面：[JobCenter PPガイド 第1章「グループリソース、監視モニタ設定」冊子p.17～20](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_JobCenter_Windows_JP_08.pdf#page=27)

### 5.5 MG ⇔ SV の接続・JobCenter試験

1. MGの連携先SVとして sv-cluster（SV VIP）を利用し、SV側もMGクラスタサイトの mg-cluster（MG VIP）を認識するよう、JobCenterのマシン連携・ユーザマッピング等を設定する。VIPを接続先とすることが目的で、物理ノード名への固定は避ける。
2. JobCenterの該当バージョンの通信ポート一覧を確認し、MG/SV間の双方向通信およびCL/WinからのアクセスをSGとWindows Firewallに許可する（名前解決、使用機能に応じたポート）。CLUSTERPROのポート許可だけでは不足する。
3. MGからSVに副作用のない簡単なテストジョブを登録・実行し、結果を確認する。
4. MGだけ手動切替 → VIP・M:・JCservice・ジョブ定義/履歴・SVへの再接続を確認。
5. SVだけ手動切替 → MGからテストジョブを再実行し、結果を確認。
6. 各クラスタの同期完了、NP解決正常を確認し、現用系1台停止の自動フェイルオーバ試験をクラスタごとに実施する。JobCenterサイトの起動、クライアント再接続、データ引き継ぎ、新しいテストジョブの実行を確認する。
7. 実行途中ジョブの継続・再実行はJobCenterのジョブ再実行設定に依存する。必要な試験は手引きのジョブ再実行設定（Restart、Enable等）を確認して別途実施する。既に外部へ書き込み済みの処理が重複しないよう設計する。

公式：[R17.2クラシックモード用クラスタ機能利用の手引き](https://jpn.nec.com/websam/jobcenter/download/manual/17_2/JB_CLS_CLSTR.pdf) ／ [JobCenter公式マニュアル一覧](https://jpn.nec.com/websam/jobcenter/download.html)

---

## 6. 設定できない場合の確認

| 症状 | 確認項目 |
|---|---|
| WebUIを開けない | 実IP、TCP 29003、SG、Windows Firewall、インストール時のポート、サービスの起動状態 |
| MG02を追加できない | Private IP・ホスト名、両ノードのバージョン、サーバ間通信 |
| ミラーディスクのタイプがない | Replicatorライセンスの登録状況 |
| ミラー設定に失敗 | RAWの管理領域、1024 MiB以上、NTFSデータ領域、サイズ一致、ドライブ文字一致 |
| AWS VIPが活性化しない | AWS CLI導入・再起動、IAM、EC2 APIへの443、DNS、VIP範囲、VPC/ENI ID、既存 /32 ルート |
| 起動したがVIPに通信不可 | Source/Destination Check、クライアント側サブネットのRT、SG・NACL・Windows Firewall |
| PING NP異常 | 相手クラスタ2台が起動中か、物理IPの指定、ICMPのSG・Windows Firewall（両方向） |
| 自動で切り替わらない | クラスタ動作の無効化、監視・復旧設定、フェンシング、待機側の起動可否 |
| ルートが勝手に元へ戻る | Terraform等がVIPルートのターゲットENIを上書きしていないか |

エラー発生時は Cluster WebUI のアラートログと AWS CloudTrail で、CLUSTERPRO が呼び出した EC2 API の成否を確認する。

公式：[AWSガイド 第9章 トラブルシューティング（p.97～）](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_03.pdf#page=101)

## 7. 参照資料（NEC公式）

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

- [JobCenter R17.2 クラシックモード用クラスタ機能利用の手引き](https://jpn.nec.com/websam/jobcenter/download/manual/17_2/JB_CLS_CLSTR.pdf)：§2.2～2.4、§3、§4。
- [CLUSTERPRO X for Windows PPガイド（JobCenter）第8版](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_JobCenter_Windows_JP_08.pdf)：クラシックモード 第1章、特にサイト登録・サービスリソース。AWS専用リソースの設定は5.3 AWSガイドを優先する。

**確認範囲と制約**：NEC公式マニュアルを照合して作成した検証用手順。実際のEC2・製品画面やJobCenterとの組み合わせで動作試験は実施していない。特にPPガイド第8版の掲載CLUSTERPRO版はX5.2までで、標準のFIP/VCOM構成を前提としている。本書のAWS VIP＋名称解決への読み替えおよび相手クラスタのノードをPING先にする設計は、本検証用の判断。5.3 for VMと使用予定のJobCenter・Windows Serverの正確な組み合わせ、サポート可否はNECへ確認すること。
````

# clusterpro_jobcenter.md

````
### AWS設定

- EC2のPrivate IPを固定（必須ではない）
- ミラー用EBS
- Source/Destinationチェック無効
- Route Table追加
- EC2 VPC Endpoint追加

### Windows設定

- 全ノード
  - AWS CLIインストール
  - CLUSTERPRO
  - JobCenter License Manager
  - JobCenter
- MG01のみ
  - CL/Win（管理ツール）

### CLUSTERPRO® X 5.3 Amazon Web Services向け HAクラスタ 構築ガイド （Windows版）

- [CLUSTERPRO® X 5.3 Amazon Web Services向け HAクラスタ 構築ガイド （Windows版）](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/HOWTO_AWS_X53_Windows_JP/index.html)
- VIPアドレスは、VPCのCIDRの範囲外のIPを選択。
  - 2.2.1. VIP 制御による HA クラスタ
    - VIP アドレスは、VPC の CIDR の範囲外である必要があります。
- VPC設定
  - 4. VIP 制御による HA クラスタの設定
    - 4.1. VPC 環境の設定
- インスタンス設定
  - 4. VIP 制御による HA クラスタの設定
    - 4.2. インスタンスの設定
- CLUSTERPRO設定
  - 4. VIP 制御による HA クラスタの設定
    - 4.3. CLUSTERPRO の設定
- Src/Dstチェック無効
  - 4. VIP 制御による HA クラスタの設定
    - 4.1. VPC 環境の設定
      - 4. HA クラスタ用のインスタンスを追加する<br>
        作成した各インスタンスに割り当てられている Elastic Network Interface (以下、ENI) の Source/Dest. Check を disabled に変更します。
- ルートテーブル設定
  - 4. VIP 制御による HA クラスタの設定
    - 4.1. VPC 環境の設定
      - 6. ルートテーブルを設定する。
- AWS CLIインストール時、注意
  - 4. VIP 制御による HA クラスタの設定
    - 4.2. インスタンスの設定
      - 2. AWS CLI のインストール<br>
        AWS CLI のインストールを行った時点ですでに CLUSTERPRO がインストール済の場合は、OS を再起動してから CLUSTERPRO の操作を行ってください。
- ミラーディスク
  - 4. VIP 制御による HA クラスタの設定
    - 4.2. インスタンスの設定
      - ミラーディスクの準備

### CLUSTERPRO® X 5.3 for Windows スタートアップガイド

- [CLUSTERPRO® X 5.3 for Windows スタートアップガイド](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_SG_JP/index.html)
- IAM設定
  - 6.2.17. AWS 環境における IAM の設定について
- ミラーディスク
6.1.2. ミラーディスク/ハイブリッドディスクの要件について
6.2.7. ミラーディスク用のパーティションについて

### CLUSTERPRO® X 5.3 for Windows インストール&設定ガイド

- [CLUSTERPRO® X 5.3 for Windows インストール&設定ガイド](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_IG_JP/index.html)
- ミラー用パーティション設定時、注意
  - 2.6.2. ミラー用パーティションを設定する (ミラーディスク使用時は必須)<br>
    システムドライブやページファイルのあるドライブ、CLUSTERPRO をインストールしたドライブはミラーリソース用パーティションとして使用できません。

### CLUSTERPRO® X 5.3 for Windows リファレンスガイド

- [CLUSTERPRO® X 5.3 for Windows リファレンスガイド](https://docs.nec.co.jp/software/clustering/clusterpro_x/x53/clp_x53_windows/W53_RG_JP/index.html)
- サービス起動遅延時間
  - 2.2.4. タイムアウトタブ
  - 7.8. 強制停止リソースの設定に関する注意事項
- ネットワークパーティション
  - 2.2.3. フェンシングタブ
    - 2.2.3.1. ネットワークパーティション解決
  - 6. ネットワークパーティション解決リソースの詳細

### JobCenter R17.2 クラシックモード用インストールガイド

- [JobCenter R17.2 クラシックモード用インストールガイド](https://jpn.nec.com/websam/jobcenter/download/manual/17_2/JB_CLS_INST.pdf)

### JobCenter R17.2 クラシックモード用クラスタ機能利用の手引

- [JobCenter R17.2 クラシックモード用クラスタ機能利用の手引](https://jpn.nec.com/websam/jobcenter/download/manual/17_2/JB_CLS_CLSTR.pdf)
- NATSポート
  - 2.5.2. Windows版 (通常インストール)
    - 12. JobCenterが使用するTCPポートとWindowsのファイアウォールの例外設定を指定して［次へ(N)＞］ボタンをクリックします。
- サイトデータベースのパス
  - 2.1.2. クラスタ用のサイト作成
    - ■サイトデータベースのパス

### JobCenter R17.2 クラシックモード用運用・構築ガイド

- [JobCenter R17.2 クラシックモード用運用・構築ガイド](https://jpn.nec.com/websam/jobcenter/download/manual/17_2/JB_CLS_OPE.pdf)
- ジョブ実行
  - 3.5. 補足：ジョブ実行時の動作について
- パイプキュー / バッチキュー
  - 2.2.3. キューの設定
- ユーザー関連
  - 1.3.1. ユーザの設計

### いろいろ

- クラスタパーティション、データパーティション
  - [HAクラスター入門 ～ミラーディスク型クラスター機能解説～](https://jpn.nec.com/clusterpro/blog/20220513.html)
    - 2. ミラーディスク型クラスターの基本的な用語・機能の解説
- resolv.def
  - [WebSAM JobCenter が起動しない！こんな時にまず確認すべきポイントは？](https://jpn.nec.com/websam/jobcenter/blog/vol34.html)
    - 名前解決に困ったらresolv.defを利用しよう
- ミラーディスクコネクト
  - [HAクラスター入門 ～ミラーディスク型クラスター機能解説～](https://jpn.nec.com/clusterpro/blog/20220513.html)
    - 2. ミラーディスク型クラスターの基本的な用語・機能の解説
      - ミラーディスクコネクト
- VPC Endpoint確認
```
# DNS名前解決の確認
Resolve-DnsName ec2.ap-northeast-1.amazonaws.com

# HTTPS通信の確認
Test-NetConnection ec2.ap-northeast-1.amazonaws.com -Port 443

# AWS CLIによるEC2 APIの実行確認
aws ec2 describe-route-tables --region ap-northeast-1

# AZ情報の取得確認
aws ec2 describe-availability-zones --region ap-northeast-1
```
````

# jobcenter_17_2_install.md

````
# AWS EC2 Windows Server：JobCenter R17.2 クラシックモード構築・MG／SV連携検証手順書

- 対象：NEC WebSAM JobCenter R17.2（Classic mode）／NEC CLUSTERPRO X 5.3 for Windows
- 構成：MG 2台（現用・待機）、SV 2台（現用・待機）、各クラスタにAWS仮想IP（VIP）とミラーディスク
- 作成日：2026年12月17日
- 対象OS：Windows Server 2025 x64 Desktop Experienceを例に記載（2022等も製品の対応条件を要確認）
- 前提：CLUSTERPRO Xはインストール済み。クラスタ設定が未完了の場合は第3章から確認する。
- 方針：操作は原則GUI。確認、キュー作成など一部でPowerShell／製品コマンドを使用する。

> **作業開始前の重要事項（試用版）**
>
> NECの公開試用版利用条件では、評価対象を1台のコンピュータに限定し、使用期間を同意日から60日間としています。本書の4台構成を試用版で実施するには、NECに4台のEC2でのMG/SVクラスタ評価およびCL/Win利用が許諾されることを確認してください。単に4台にインストールして起動できることと、契約上許されることは別です。許諾が得られるまでは4台へのJobCenter導入・連携試験を実行しないでください。1台での代替評価は第12章を参照。
>
> 根拠：[NEC 試用版申込み・使用許諾条件](https://jpn.nec.com/websam/jobcenter/trial_agreement.html)（第1条、第2条）。

## 1. 構成とゴール

### 1.1 構成図

提示された構成に、JobCenterのクラスタ化に必要なディスク、論理サイトと操作クライアントを補足したものです。

```mermaid
flowchart LR
    CL["JobCenter CL/Win<br/>操作端末"] --> MGV["MG VIP / jc-mg"]
    subgraph VPC["AWS VPC"]
        subgraph MGC["MGクラスタ：CLUSTERPRO X 5.3"]
            MGV --> MG1["mg01：MG 現用"]
            MGV -. 切替先 .-> MG2["mg02：MG 待機"]
            MG1 <-->|ミラーリング| MG2
            MG1 --- MD["X:\\Jobdb（MGサイトDB）"]
            MG2 -.- MD
        end
        subgraph SVC["SVクラスタ：CLUSTERPRO X 5.3"]
            SVV["SV VIP / jc-sv"] --> SV1["sv01：SV 現用"]
            SVV -. 切替先 .-> SV2["sv02：SV 待機"]
            SV1 <-->|ミラーリング| SV2
            SV1 --- SD["X:\\Jobdb（SVサイトDB）"]
            SV2 -.- SD
        end
        MGV -->|ジョブ要求| SVV
        SVV -->|結果・状態通知| MGV
    end
```

注：VIPは別々のCLUSTERPROグループの論理的な接続先です。VIP自体は通信を処理するサーバではありません。上図の点線は待機系への切替を示し、同時稼働を意味しません。X:は各クラスタ内で複製されたディスク領域であり、MGとSVで共用するディスクではありません。CL/Win端末はVPC内またはVIPへの到達経路を持つ、許諾されたWindows端末とします。

### 1.2 MG/SVの役割

| コンポーネント | 役割 |
|---|---|
| MG | ジョブネットワーク（JNW）定義、スケジュール、実行制御、結果監視 |
| SV | MGから送られたジョブをバッチキューで実行し、結果を返す |
| CL/Win | MG/SVの設定・操作を行うWindows GUI |
| CLUSTERPRO | VIPとミラーディスク、JobCenterサービスを現用ノードから待機ノードへ切替 |
| LicenseManager | JobCenterのライセンス確認（CLUSTERPRO自身のライセンス管理とは別） |

Classic modeでは、スタンダードモードのAG（エージェント）登録手順、AGインスタンスID、AGのグループキュー設定を使用しません。

MGとSVの連携は、MGでJNW/単位ジョブを定義して、SVで実行する形とします。本書ではSVに実際のバッチファイルも作成するため、「SVに置いた処理をMGから実行し結果を確認する」という検証になります。単にSV上でJNWを作成することとは区別してください。

### 1.3 検証完了の条件

- [ ] MGとSVのVIPが、各クラスタの現用ノードに付与される。
- [ ] MG/SVとも現用・待機の両側で同じクラスタサイトを起動できる。
- [ ] CL/WinでMG/SVのクラスタサイトにログインできる。
- [ ] MG/SV間の名前解決と通信が成立する。
- [ ] MGのパイプキューからSVのバッチキューへジョブが転送され、SV上で実行される。
- [ ] MGのトラッカで正常終了、終了コード0、SVのホスト名と実行ユーザを確認できる。
- [ ] SV切替後、MG切替後も同じ論理サイト名とジョブ定義で再実行できる。

## 2. 設定値の準備

以下は構築例です。既存のCLUSTERPRO設定や実際のIPに置き換えてください。VIPおよびマシンIDの重複がないことを事前確認します。

### 2.1 マシン情報・サイト情報

| 項目 | MG現用 | MG待機 | SV現用 | SV待機 |
|---|---|---|---|---|
| OSホスト名 | mg01 | mg02 | sv01 | sv02 |
| EC2物理プライベートIP | 10.0.1.11 | 10.0.2.11 | 10.0.1.21 | 10.0.2.21 |
| ローカルサイトのマシンID | 101 | 102 | 201 | 202 |
| JobCenterプログラム格納先 | C:\JobCenter\SV | C:\JobCenter\SV | C:\JobCenter\SV | C:\JobCenter\SV |
| ジョブ実行モード | Classic | Classic | Classic | Classic |

| 項目 | MGクラスタ | SVクラスタ |
|---|---|---|
| CLUSTERPROグループ名（例） | failover-mg | failover-sv |
| JobCenterクラスタサイト名 | jc-mg | jc-sv |
| VIP（例） | 172.16.100.10 | 172.16.100.20 |
| DNS名（例） | jc-mg.example.internal | jc-sv.example.internal |
| クラスタサイトのマシンID | 1000 | 2000 |
| ミラーディスクのデータ領域 | X: | X: |
| サイトDB | X:\Jobdb | X:\Jobdb |
| JCログイン管理者（例） | jcadmin | jcadmin |
| デフォルトワークスペース（例） | lab | lab |
| JobCenter特権OSユーザ（例） | jcpriv | jcpriv |
| テストジョブ実行OSユーザ（例） | jcexec | jcexec |
| JobCenterサービスのリソース名 | JCServiceMG | JCServiceSV |

- VPC CIDR例：10.0.0.0/16。AWS仮想IPリソース方式ではVIPはVPC CIDR外の未使用IPv4アドレスとする。例のVIPが他ネットワークと重複する場合は変更する。
- サイト名はJobCenterの正式名称とVIPの名前解決を揃える。FQDNを正式名称として登録した場合は、以降のマシン名、NQS_SITE、キュー転送先にもその正式名称を使用する。
- `C:\JobCenter\SV` はMG/SV共通インストーラの既定値。フォルダ名がSVでも、MGの構築に使用できる。
- ローカルサイト4個とクラスタサイト2個の計6個に、それぞれ異なるマシンIDを割り当てる。1つのクラスタサイトのIDはフェイルオーバーしても同一。

### 2.2 アカウント設計（R17.2の注意点）

R17.2では以下の3種類を区別する。

| 種類 | 用途 |
|---|---|
| JobCenter特権OSユーザ | デーモンなどJobCenter内部処理用のWindowsアカウント |
| JCログインユーザ | CL/Winなどへのログイン専用のJobCenter管理アカウント |
| ジョブ実行OSユーザ | 実際にバッチを実行するWindowsアカウント |

R17.1以前の説明ではOSユーザでCL/Winにログインする記載がありますが、R17.2はJCログインユーザを使います。ジョブを実行するOSユーザは引き続き必要です。

- クラスタ内2台で利用するOSユーザの名前、パスワードおよびJobCenterが管理するUIDを揃える。
- Active Directory利用時はドメインユーザを使用する方式がUID統一の観点から推奨される。今回はAD未構築でも理解できるようローカルユーザの例を示す。
- ドメイン参加済みの場合は、無理にローカルユーザ構成へ変更せず、正式なドメイン構成に合わせる。
- パスワードは各クラスタ内で整合させるが、平文で手順書やバッチに書かない。
- WindowsのSIDを編集する必要はない。JobCenterのUIDはJobCenterの管理画面から確認・調整する。

根拠：[S1] 2.1.3、2.5.2、[S2] 2.2.1、[S3] 2.1.1。

## 3. CLUSTERPROとAWSの事前確認

CLUSTERPROをインストールしただけでは、JobCenterクラスタを構築できる状態とは限らない。MGクラスタ、SVクラスタの両方で以下を完了する。

### 3.1 CLUSTERPROの構築済み確認

| 確認項目 | MG | SV |
|---|---|---|
| 2ノードがクラスタに参加済み | □ | □ |
| ライセンス認識済み（必要な本体・ミラーライセンス） | □ | □ |
| フェイルオーバーグループ作成済み | □ | □ |
| AWS仮想IPリソースおよび監視リソース構築済み | □ | □ |
| ミラーディスクリソースと監視設定済み | □ | □ |
| ミラー同期が正常／X:が現用側でアクセス可能 | □ | □ |
| グループの手動移動でVIPとX:が待機側へ移動 | □ | □ |

- CLUSTERPROの設定反映時にライセンス不足のエラーが出る場合は先に解消する。JobCenter LicenseManagerを入れてもCLUSTERPROのライセンスエラーは解消されない。
- EBSを追加しただけではミラーリングされない。各ノードに対応するデータ用ディスクを準備し、CLUSTERPROでミラーディスクを構成する。ディスク分割等はCLUSTERPROの手順に従う。両ノード同時にX:へ書き込んではならない。
- JobCenterプログラムは各ノードのローカルディスクへインストールし、クラスタサイトのDBのみミラー領域に作る。
- AWS上ではPPガイドのオンプレ向けフローティングIP・仮想コンピュータ名リソースをそのまま追加しない。AWS仮想IPリソースとVIPを解決する名前を利用する。

根拠：[S2] 2.2、2.4.1、[S4] 第1章、[S5] 2.2.1および第4章。

### 3.2 AWS側の到達性

AWS仮想IP方式ではCLUSTERPROが現用ノードにIPを付与し、VPCルートテーブルのVIP宛ルートを更新する。JobCenterがAWSルートテーブルを操作するわけではない。

- MG/SV各ノードが利用するサブネットのルートテーブルに、両VIP宛の有効な経路があることを確認する。例：172.16.100.10/32、172.16.100.20/32。
- VIP宛のターゲットがそれぞれの現用ノード側のENI等、実際のCLUSTERPRO構成に合っていることを確認する。切替時にCLUSTERPROが変更する対象をTerraform等で固定し上書きしない。
- CLUSTERPROの公式AWS構築ガイドに従って、該当ENIのSource/Destination Check、AWS CLI、EC2 API用IAM権限を設定済みか確認する。
- Private SubnetからEC2 APIに到達する構成では、EC2 Interface VPC Endpoint（TCP 443）等を使用できる。必要なのはCLUSTERPROのAWS API操作の経路。JobCenterのMG-SV通信自体はVIP経由のTCP通信なので、EC2エンドポイントを経由しない。
- NAT、IGW、ALB/NLBは同一VPCでの本テストに必須ではない。既存のAWS CLI/API到達経路、DNS、操作端末への管理経路は確保する。

### 3.3 Security Group / Windows Defender Firewall

初期検証では、相手クラスタのVIP /32および相手クラスタ2ノードの物理IP /32（または必要な範囲に限定したSG参照）を許可対象とする。実際の通信元IPを確認した上で本番用ルールを絞る。VIP方式の送信元がSG参照だけで一致するとは仮定しない。

| 用途 | 通信方向 | 宛先TCPポート | 今回 |
|---|---|---:|---|
| NQS ジョブ転送・結果返却・状態通知 | MG→SV、SV→MG | 607 | 必須 |
| jccombase 管理操作 | MG→SV、管理操作に必要な逆方向、CL/Win→MG/SV | 611 | 必須（通常接続時） |
| jcevent イベント・遠隔ファイル待ち合わせ | MG/SV間（双方向） | 10012 | jc_pingでの完全な疎通確認に含める |
| jccombase over SSL | CL/Win→MG/SV等 | 23116 | SSL設定時のみ |
| jnwengine | サイト内部のプロセス間 | 609 | MG-SV間の許可は不要 |
| jcwebserver | Web/API利用クライアント→MG/SV | 23180 | CL/Winのみなら外部開放不要 |
| jcnats | R17.2インストーラで設定されるポート | 23141 | 本手順のMG-SV最小通信として開放しない。利用機能と公式記載を確認 |

出典：[S3] 3.4.1～3.4.6、[S1] 2.5.2のポート設定。NQSは送信元にTCP 512～1023を使用し得るため、ステートレスなNACLを厳格化している場合は応答経路も考慮する。SGはステートフルだが、SV→MGの独立した接続のための許可は必要。

**AWS SG設定例（検証用）**

| SG | Inbound | Outbound |
|---|---|---|
| MGの2ノード用SG | SV側VIP・SV側実IPから607/611/10012、CL/Win端末から611 | SV側VIP/実IPの607/611/10012等。EC2 API等の既存通信も維持 |
| SVの2ノード用SG | MG側VIP・MG側実IPから607/611/10012、CL/Win端末から611 | MG側VIP/実IPの607/611/10012等。EC2 API等の既存通信も維持 |

既存のCLUSTERPROハートビート・ミラーリング・監視ポートは別途維持する。全ポートをインターネットに公開しない。

**Windows Firewall確認例**

以下は管理者PowerShellで実施。既にインストーラが作成したルールがある場合は、重複作成せず既存ルールを調整する。

```powershell
Get-NetConnectionProfile
Get-NetFirewallRule -Enabled True |
  Where-Object { $_.DisplayName -match 'JobCenter|NQS' } |
  Select-Object DisplayName, Direction, Action
```

例：MGの各ノードに、SV側からの通信を追加する場合のみ。

```powershell
New-NetFirewallRule -DisplayName 'JobCenter Classic from SV cluster' `
  -Direction Inbound -Action Allow -Protocol TCP `
  -LocalPort 607,611,10012 `
  -RemoteAddress 172.16.100.20,10.0.1.21,10.0.2.21
```

SVの2ノードはRemoteAddressをMG側のVIP・物理IPに置き換える。CL/Win端末からの611は別ルールで許可する。アウトバウンドを制限している場合は対応する通信を許可する。Windows Firewall全体を無効化しない。

### 3.4 名前解決

MG/SVの物理名・論理名すべてで正引き・逆引きを成立させる。Private DNS（例：AD DNSまたはRoute 53 Private Hosted Zoneと必要な逆引きゾーン）を利用する。AWSの自動設定でカスタムVIPのPTRが作られるとは限らない。

DNSレコード例：

| Aレコード | IP |
|---|---|
| mg01.example.internal | 10.0.1.11 |
| mg02.example.internal | 10.0.2.11 |
| sv01.example.internal | 10.0.1.21 |
| sv02.example.internal | 10.0.2.21 |
| jc-mg.example.internal | 172.16.100.10 |
| jc-sv.example.internal | 172.16.100.20 |

上記に対応するPTRも設定する。VIPのA/PTRは現用切替で変更する必要はない。

各ノードで以下を確認（DNSの実際のゾーン名に変更）。

```powershell
Resolve-DnsName jc-mg.example.internal -Type A
Resolve-DnsName jc-sv.example.internal -Type A
Resolve-DnsName 172.16.100.10 -Type PTR
Resolve-DnsName 172.16.100.20 -Type PTR
[System.Net.Dns]::GetHostAddresses('jc-mg')
[System.Net.Dns]::GetHostAddresses('jc-sv')
```

短縮名が解決できない場合はDNSサフィックス、または正式サイト名の運用を統一する。hostsだけでJobCenterの独自の名前解決を代替できるとは限らないため、第5章でresolv.defも整備する。

### 3.5 VIPとディスクの切替確認

1. Cluster WebUIの操作モードを開く。
2. MGグループをmg01で起動し、mg01上でMG VIPを確認。
3. SVグループをsv01で起動し、sv01上でSV VIPを確認。
4. 各現用ノードで以下を実行。

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Select-Object InterfaceAlias,IPAddress
Get-Volume -DriveLetter X
Test-Path 'X:\'
```

5. ミラー同期が正常であり、業務が動作していない状態で、各グループを1回ずつ待機ノードへ手動移動する。
6. VIPとディスクが移動し、VIP宛ルートが切替先へ更新されることを確認する。
7. 各グループを元の現用に戻す。

失敗する場合はJobCenterのインストールより先にCLUSTERPRO/AWSの問題を解消する。

## 4. JobCenterのインストール（許諾された4ノード）

**この章以降の4台複製作業は、複数台評価の許諾取得後に実施。**

### 4.1 メディアの準備

試用版ダウンロードの案内に従って取得したR17.2 Windows用メディアを展開・マウントする。LicenseManager、MG/SV共通のインストーラ、CL/Winがあることを確認する。標準版/Classicはセットアップ時の選択に注意する。

正式メディアの例では以下のファイルが使われる。

```text
Q:\PACKAGE\JB\WINDOWS\MGSV\x64\jcsetup.exe
Q:\PACKAGE\JB\WINDOWS\CLWIN\clsetup.exe
```

Q:は例。試用版がZIP等で提供される場合は展開先から該当ファイルを探す。

```powershell
# 展開先を実際のパスに置換
Get-ChildItem 'C:\Install\JobCenter' -Recurse -File |
  Where-Object { $_.Name -in @('jcsetup.exe','clsetup.exe','lmsetup-x64.msi','setup.exe') } |
  Select-Object FullName
```

管理者としてサインインし、ファイル名だけで別製品のsetup.exeを実行しないようメディア内のLicenseManagerの格納場所を確認する。

### 4.2 LicenseManager（試用版でも必要）

JobCenterのコードワードを登録しない評価利用と、LicenseManagerの導入要否は別。本手順のWindows版MG/SVはLicenseManagerを先に導入する。R17.2ではR1.11以上が必要条件、R1.13以上が推奨されているため、付属の新しい対応版を利用する。

1. Windowsのコントロールパネル→プログラムと機能でWebSAM LicenseManagerの有無とバージョンを確認。
2. 未導入の場合、付属のLicenseManager用 `setup.exe` と `lmsetup-x64.msi` を同一のローカルフォルダに置く（例：C:\Install\LicenseManager）。
3. LicenseManager用setup.exeを管理者で起動する。
4. Next → インストールフォルダ（既定値で可）→ Next → インストール → Close。
5. 再起動を求められたら、JobCenterをインストールする前にそのノードを再起動する。稼働中のクラスタがある場合は別ノードへ業務を移動し、両ノード同時再起動を避ける。
6. プログラムと機能でWebSAM LicenseManagerの登録を確認する。
7. 試用版では通常、製品版コードワードを入力せず評価期間を利用する。NECから評価用コードワード等が交付されている場合は、その指示を優先する。

ライセンス状態確認（JobCenter導入後。型番はNECの配布資料・評価許諾の対象型番に置換）。

```powershell
$check = 'C:\Program Files\wsnlesd\bin\wsnlcheck.exe'
& $check '<対象製品の型番>'
```

- TRIALと期限が表示される場合：技術上は評価期間中。契約上の台数・期間を別途遵守する。
- LICENSED：入力した対象型番のライセンスが認識された状態。
- NO LICENSE(TRIAL)、期限切れ等：NECへ問い合わせる。評価期限回避を目的とした再インストール等は行わない。
- コードワード登録なしで利用できる60日間は技術的なお試し期間。規約の使用許諾期限とは別に確認する。

根拠：[S1] 2.3.2（本文p.15～17）、2.4（p.20～21）。

### 4.3 MG/SV共通パッケージのインストール

4ノードで以下を1台ずつ実施する。インストーラはMG/SV共通であり、異なるMG専用のexeを探す必要はない。実際に利用できる製品機能はライセンス条件に従う。

1. 管理者として `Q:\PACKAGE\JB\WINDOWS\MGSV\x64\jcsetup.exe` を実行する。
2. セットアップの開始→次へ。
3. 設定ファイルの読込：新規構築では未選択。
4. インストール言語：OSの言語環境に適合するもの（日本語OSの場合は日本語、英語OSでは英語）。
5. インストール先：`C:\JobCenter\SV`（ローカルディスク。4ノードで統一）。
6. **実行基盤の選択：クラシックモード。** スタンダードモードを選択しない。
7. プログラムフォルダ：既定値 `JobCenter\SV`。
8. 特権ユーザ設定：jcpriv、パスワード、製品画面に示されるJobCenterグループ、ドメイン/ローカル区分を指定。
9. 認証認可設定：ワークスペース lab、JCログインユーザ jcadminとパスワード。これらはOSユーザとは別。R17.2固有の設定。
10. IPアドレス設定：ローカルサイトの実IPを使用する。複数NICや既にVIPが付いている場合は自動選択を避けて、各ノードの物理プライベートIPを明示指定する。
11. ホスト名とFQDN：各ノード固有の物理名にする。例：mg01 / mg01.example.internal。登録名の設定を設計と統一する。
12. ポート設定：既定値を使用しWindows Firewall例外を適切に設定。別アプリとの競合を確認。
13. NQSマシンID：mg01=101、mg02=102、sv01=201、sv02=202。文字コードは全サイト統一（例：UNICODE。後から変更できないので事前に確定）。
14. 確認画面で設定を確認してインストール開始、完了。
15. Visual C++ランタイムのインストール後にエラー3010が出た場合は、該当ノードを再起動して再実行。
16. JobCenter サーバの環境設定を開き、ローカルサイトが存在し、マシンIDが設計通りか確認する。
17. インストール後の情報採取（[S1] 2.5.2の最後、環境構築ガイド28.3）で right.Info の必要権限にNGがないことを確認する。

英語Windowsに日本語モードを入れる場合は[S3] 3.1.2.1の表示言語およびシステムロケール要件を確認する。EC2の標準英語AMIでは英語インストールが簡単な場合がある。

根拠：[S1] 2.5.2（本文p.27～43、図2.7～2.21）。

### 4.4 CL/Winのインストール

使用許諾を得たWindows端末（例：管理PC、または評価用MGノードのうち1台）で実施。接続先のVIP両方に到達できること。

1. `Q:\PACKAGE\JB\WINDOWS\CLWIN\clsetup.exe` を管理者として実行する。
2. Next → 使用言語 → インストールフォルダ（既定値 C:\JobCenter\CL17.2相当。画面の表示に従う）→ プログラムフォルダ等 → 確認 → インストール。
3. CL/Winのショートカット起動を確認する。
4. CL/Win用にはLicenseManagerを別途インストールする必要はないが、CL/Winの利用許諾は必要。
5. R17.2のMG/SVへ接続するのでCL/WinもR17.2を用いる。

この段階ではまだクラスタサイトが存在しないため、MG VIPに接続できなくても正常。接続テストは第8章で行う。

根拠：[S1] 2.6.1（本文p.54以降）。

## 5. クラスタサイト作成前のJobCenter設定

### 5.1 resolv.def（全ノード）

クラスタ構築ガイドはWindows Server 2012以降でresolv.defの設定を求めている。インストール時に生成されるファイルを含め、以下のパスで物理ノード名およびVIP論理名を4台で整合させる。

```text
C:\JobCenter\SV\etc\resolv.def
```

例：既存の自ノードレコードをバックアップし、重複・矛盾が発生しないよう編集する。下記は短縮名を正式サイト名として運用する場合の例。PPガイドの形式に沿って短縮名とFQDNを記載し、登録済みの正式名と大文字小文字を揃える。

```text
10.0.1.11 mg01 mg01.example.internal
10.0.2.11 mg02 mg02.example.internal
10.0.1.21 sv01 sv01.example.internal
10.0.2.21 sv02 sv02.example.internal
172.16.100.10 jc-mg jc-mg.example.internal
172.16.100.20 jc-sv jc-sv.example.internal
```

- 拡張子が .txt にならないようにする。
- インストーラが生成した現行のresolv.defとR17.2環境構築ガイド2.4.2の形式に合わせる。名前の順序・正式名称に注意する。
- FQDNを正式名とする設計なら、それに合わせて設定する。名前の別名を登録しただけでは通信経路は作られない。
- JobCenterの起動前に設定する。動作中に変更した場合は必要な再起動を計画して行う。
- 正引き/逆引きはOS側とJobCenter側の双方を確認する。

根拠：[S4] 第1章(3)の2（本文p.6）、[S1] 2.5.2、[S9] 2.4.2。

### 5.2 ジョブ実行ユーザの登録・UID統一

管理者で各Windows Serverにログインし、実行用OSユーザを特権ユーザとは分ける（例：jcexec）。

1. Windowsにjcexecを作成、または既存の適切なドメインユーザを利用する。クラスタ内のローカルユーザであれば同名・同一パスワードにする。
2. Windowsスタート→JobCenter→サーバの環境設定を開く。
3. 左側のユーザ一覧でjcexecを登録する。未登録の場合はユーザ追加画面から、ユーザ名、パスワード、ローカル/ドメイン区分等を登録する。
4. jcexecのプロパティ（一般）で、JobCenterのUIDを確認する。
5. MGの2台のjcexec UIDを揃え、SVの2台のjcexec UIDも揃える。たとえばMG側1001、SV側2001（未使用の値を選ぶ）。MGとSV間は同じUIDでなくても後述のマッピングで関連付けられる。
6. 特権ユーザについても各ペアで必要なUID統一と権限チェックを行う。
7. パスワードチェックが正常であることを確認する。OSのパスワード変更時にはJobCenter側に保持された資格情報も更新する。
8. ジョブ実行ユーザには[S3] 3.3.5で求められる権限、および実行ファイルに対する適切なアクセス権を設定する。検証スクリプトのためだけにローカル管理者に追加する必要はない。

ユーザ登録画面の詳細は[S9] 16.4.1、ユーザの追加に関する節を参照。R17.2のクラスタ手引き2.2.1にもUID変更箇所が明記されている。

### 5.3 ローカルサイトを停止

本検証ではクラスタサイトのみを運用する。

1. 4台すべてで「サーバの環境設定」を開く。
2. 左の「サイト」を選択。
3. 右側の「(local)」の行を右クリック→停止。
4. 停止状態を確認。Windowsのサービス管理画面も確認し、ローカルサイトがOS再起動時に意図せず動作する場合は、公式手順に沿って自動起動設定を無効化する。
5. CLUSTERPROのVIP・ミラーディスクは停止しない（サイト作成時に必要）。

根拠：[S2] 2.4.4。

## 6. MG/SVクラスタサイトの作成

### 6.1 MGの現用系mg01で新規サイト作成

1. Cluster WebUIでfailover-mgをmg01に起動した状態にする。
2. mg01上にMG VIPが付いていること、およびX:が利用可能・ミラーが正常なことを確認。
3. ローカルサイトが停止していることを確認。
4. mg01で「サーバの環境設定」→サイト→右側空白部分を右クリック→サイトの追加→新規サイト。
5. R17.2の新規サイト画面に下表を入力。

| 項目 | 入力例 |
|---|---|
| サイト名 | jc-mg |
| マシンID | 1000 |
| DBパス | X:\Jobdb |
| ワークスペース名 | lab |
| ログインユーザ名 | jcadmin |
| パスワード／再入力 | 新規サイト用のパスワード |

6. OKで作成する。
7. サイト一覧にjc-mg、マシンID1000、DBパスX:\Jobdbが表示されることを確認。
8. X:\Jobdb配下にJobCenterのデータが生成されたことを確認。

R17.2ではクラスタサイト新規作成時にもワークスペース／ログインユーザ設定がある。ローカルサイトの認証情報と同じであると仮定しない。

### 6.2 クラスタサイトのIPバインド（MG）

次のファイルを設定する。既存ファイルがある場合は上書きせず、同名パラメータの重複を避ける。

```text
X:\Jobdb\etc\daemon.conf
```

設定例：

```ini
ipaddress=172.16.100.10
```

ローカルサイト側の設定ファイルは `C:\JobCenter\SV\etc\daemon.conf`。ローカルサイトを利用する設計では物理IPを設定し、クラスタサイトにはVIPを設定する（本検証ではローカルサイト停止）。

これによりMGクラスタサイトを物理IPではなくVIPに対応させる。サイトDBのdaemon.confはミラーディスク領域にあるので待機系でも引き継がれる。site.confは起動・停止条件の変更が必要なときのみ検討し、今回の基本検証ではデフォルトとする。

### 6.3 MGの現用側でサイト起動を確認・サービス登録

1. サーバの環境設定でjc-mgを右クリック→「起動（cjcpw）」。
2. 起動状態を確認。その後、同じ行を右クリックして「停止」。
3. jc-mgを右クリック→「起動（サービス）」。
4. 初回のサービス登録確認が出たら「はい」。
5. jc-mgの状態が「起動（サービス）」になることを確認。
6. Windowsのサービスに `JobCenter Service(jc-mg)` が登録されたことを確認（実際のサービス表示名に従う）。
7. サイトを「停止」し、サービス登録は残す。

```powershell
Get-CimInstance Win32_Service |
  Where-Object { $_.DisplayName -like '*JobCenter*' } |
  Select-Object Name,DisplayName,State,StartMode
```

CLUSTERPRO管理下にするので、両ノードで同時にクラスタサイトサービスが自動起動する状態を作らない。

### 6.4 MG待機系mg02へ既存サイトを登録

1. mg01のjc-mgサイトが停止していることを確認。
2. Cluster WebUIでfailover-mgをmg02に手動移動する。
3. mg02上にVIPが移動し、X:\Jobdbを参照できることを確認。
4. mg02の「サーバの環境設定」→サイト→右側空白を右クリック→サイトの追加→**既存サイト**。
5. DBパスとして `X:\Jobdb` を指定。
6. jc-mg・ID1000が一覧に表示されることを確認。
7. 既にサイト登録済みなら重複登録しない。
8. 第6.3節と同様に起動（cjcpw）→停止→起動（サービス）の確認を行い、初回のサービス登録をする。
9. 停止する。
10. ミラー同期を確認し、必要ならグループをmg01に戻す。

**待機ノードで新規サイトを作らない。** データベースは現用で作成したものをミラーで引き継ぐ。

### 6.5 SVクラスタのサイトを作成

sv01/sv02で第6.1～6.4節と同じ手順を繰り返す。変更値だけを次に示す。

| 項目 | SVの指定値 |
|---|---|
| 現用/待機 | sv01 / sv02 |
| グループ | failover-sv |
| サイト名 | jc-sv |
| マシンID | 2000 |
| DBパス | X:\Jobdb |
| ワークスペース | lab |
| JCログインユーザ | jcadmin（SVサイト専用の認証情報を設定） |
| daemon.conf | ipaddress=172.16.100.20 |
| サービス表示名 | JobCenter Service(jc-sv)（実際の値を確認） |

注意：MGとSVはそれぞれ別のミラーディスクDBであり、MGのDBをコピーしてSVのDBを作るのではない。

根拠：[S2] 2.4.3～2.4.7（本文p.16～21、特に図2.8のR17.2新規サイト画面）、[S4] 第1章(3)～(4)。

## 7. CLUSTERPROへのJobCenterサービス登録

本書はスクリプトでcjcpwを起動する方式ではなく、Windowsサービスとしてクラスタ管理する方式を採用する。R14.1以降で利用可能であり、単純なサービスリソース構成で検証しやすいため。

### 7.1 グループリソースと起動順

```text
MG：failover-mg
  AWS仮想IPリソース（MG VIP）
  ミラーディスクリソース（MG X:）
    ↓ VIP とディスクが両方活性
  サービスリソース JCServiceMG (JobCenter Service(jc-mg))

SV：failover-sv
  AWS仮想IPリソース（SV VIP）
  ミラーディスクリソース（SV X:）
    ↓ VIP とディスクが両方活性
  サービスリソース JCServiceSV (JobCenter Service(jc-sv))
```

重要：サービス起動はVIP/ミラーディスクの両方に依存させ、停止時は逆順にする。VIPのみ移動してJobCenterをOSの自動起動に任せる構成は避ける。

### 7.2 MGのサービスリソース追加

1. mg01/mg02両側にサービスが登録されていることを確認。JobCenterサイトは停止状態。
2. Cluster WebUI → 操作モード → ステータス → failover-mg のグループ停止。
3. 設定モード → グループ → failover-mg のリソース追加。
4. リソースタイプ：サービスリソース。
5. 名前：JCServiceMG。
6. 依存関係：AWS仮想IPとミラーディスクの双方が活性化した後にJobCenterが起動するよう確認・設定する。既定の依存関係で満たしている場合は追加不要。
7. 復旧動作：構築時のポリシーに従う。起動失敗時の挙動を確認する。
8. 詳細で接続ボタンを押し、サービス一覧から `JobCenter Service(jc-mg)` を指定。Windowsの表示名と照合し、ローカルサイトのサービスを選ばない。
9. 完了。

### 7.3 MGのサービスモニタ

1. 自動生成されたサービス監視リソースを設定モードのモニタ一覧で開く。
2. 監視（共通）タブの対象リソース：JCServiceMG。
3. 回復動作タブ→回復対象の参照ボタン→failover-mg（フェイルオーバーグループ）。
4. PPガイドのサービス監視設定例では最大再活性回数は0。設定意味を確認して適用し、再活性を経ずにグループ切替する方針とする。既存復旧ポリシーと異なる場合は設計者と調整する。
5. 既存のAWS VIP監視、ミラー監視、ハートビート監視を残す。
6. 保存→設定の反映。WebUIで再起動/サスペンド等の指示が出た場合は一方ずつ、安全に実施する。
7. 操作モードに戻り、mg01でグループを起動する。
8. VIP、X:、JCServiceMG、各監視が正常であることを確認する。
9. サーバの環境設定でもjc-mgが起動（サービス）と表示されていることを確認する。

### 7.4 SVのリソース・モニタ

SVクラスタで同じ作業を行う。グループ名failover-sv、サービスJCServiceSV、サービス表示名JobCenter Service(jc-sv)とし、モニタの回復対象をfailover-svとする。

設定反映失敗、ライセンス不足、サービス一覧にない場合：
- 4ノードそれぞれのJobCenter LicenseManager状態・CLUSTERPROライセンスを確認。
- 第6章の「起動（サービス）」で初回のサービス登録を現用・待機両方で実施したか確認。
- サイトDBとVIPの依存関係を確認。
- JobCenterの手動起動のままでクラスタへ登録していないことを確認。

根拠：[S2] 2.4.8および第4章、[S4] 第1章(5)のサービス起動方式（本文p.17～20）。[S4]は2024年の第8版で改版履歴上X5.2までの適用追記であるため、X5.3のAWS固有設定とUIは[S5]を優先し、実際のリソース設定項目を確認する。最新版の個別サポート可否はNECへ確認する。

## 8. CL/WinログインとJobCenter通信チェック

### 8.1 MGのCL/Win接続

1. CL/Winを起動。
2. 接続先サーバ名：jc-mg（DNS登録したMGクラスタサイト名、FQDNを正式名とした場合はFQDN）。
3. JCログインユーザ：第6.1節でクラスタサイトに設定したjcadmin。
4. クラスタサイト用のパスワードを入力して接続。
5. ワークスペースlabを選択（デフォルトならそのまま）。
6. メニュー→ウィンドウ→マネージャフレームを表示してマシン一覧でjc-mg、ID1000を確認。
7. jc-mgのマシンアイコンを開き、既定キュー（guibs_1、guitp_1、guilb_def、guinw等）の存在・状態を確認。
8. 物理サーバmg01ではなく、クラスタサイトjc-mgに接続できていることを必ず確認する。

SV側も同様にjc-svへ別セッションでログインし、ID2000を確認する。

根拠：[S2] 2.5.1（本文p.23、R17.2の認証方式）、[S4] 第1章(6)。

### 8.2 JobCenterの待ち受け確認

MG現用ノードおよびSV現用ノードで管理者PowerShellを起動し実行。

```powershell
Get-NetTCPConnection -State Listen |
  Where-Object { $_.LocalPort -in 607,611,10012,609,23116 } |
  Select-Object LocalAddress,LocalPort,State,OwningProcess |
  Sort-Object LocalAddress,LocalPort
```

必要ポートがVIPに対応して待ち受けていることを確認する。設定・機能によって待受け表示は異なり得る。後続の実通信も確認する。

### 8.3 OSレベルのTCP接続

MG現用ノードからSV VIPへ：

```powershell
$dest = 'jc-sv'
607,611,10012 | ForEach-Object {
    Test-NetConnection -ComputerName $dest -Port $_ |
      Select-Object ComputerName,RemoteAddress,RemotePort,SourceAddress,TcpTestSucceeded
}
```

SV現用ノードからMG VIPへ：

```powershell
$dest = 'jc-mg'
607,611,10012 | ForEach-Object {
    Test-NetConnection -ComputerName $dest -Port $_ |
      Select-Object ComputerName,RemoteAddress,RemotePort,SourceAddress,TcpTestSucceeded
}
```

すべて True を期待する。Test-NetConnectionではOSが選んだ物理IPが送信元になる場合があり、JobCenterそのもののVIP間通信を保証しないため、次の検証を必ず行う。

### 8.4 JobCenter独自の設定・通信チェック

MG現用ノードで、JobCenterの必要権限を持つWindowsユーザとしてPowerShellを開く。

```powershell
$env:NQS_SITE = 'jc-mg'
& 'C:\JobCenter\SV\bin\check\jc_check\jc_check'
& 'C:\JobCenter\SV\bin\check\jc_ping.exe' -p ipv4 jc-sv
Remove-Item Env:NQS_SITE
```

SV現用ノード：

```powershell
$env:NQS_SITE = 'jc-sv'
& 'C:\JobCenter\SV\bin\check\jc_check\jc_check'
& 'C:\JobCenter\SV\bin\check\jc_ping.exe' -p ipv4 jc-mg
Remove-Item Env:NQS_SITE
```

コマンドが見つからない場合はインストールパスを確認し、メディア同梱版の実ファイル名に読み替える。

確認項目：
- jc_check：resolv.defの形式、名前解決の結果を確認し、関連するNGがないことを確認。
- jc_ping：送信元と宛先のホスト名/IPが設計したサイトに対応しているか確認する。
- nqs、jccombase、jceventそれぞれの通信成功（OK）。
- 双方向で実施し、正常結果を保存する。

NQS_SITE はコマンドが対象とするクラスタサイトの指定。指定しないとローカルサイトを操作することがある。物理ノードのホスト名を設定しない。

根拠：[S2] 2.5.2、[S7] 7.2・7.3、[S10] NEC公式ブログの導通確認例。

## 9. MGとSVの連携設定

Classic modeのMG→SV連携に必要なのは、マシン登録、実行ユーザのマッピング、キュー設定の3つ。本書では標準リモートマシン構成を採用する（負荷分散や複数MGでの一元監視を目的としたマシングループは作らない）。

### 9.1 マシン登録（MGクラスタ）

1. CL/Winを起動しjc-mgへJC管理者でログイン。
2. マネージャフレームのマシン一覧を表示。
3. 空白部分を右クリック→新規作成（またはファイルメニューの新規作成）。
4. 追加する名前にjc-svを入力（サイトの正式名称）。
5. OK。
6. マシン一覧にjc-sv、マシンID2000、Windowsタイプ necnt が表示されることを確認する。
7. SV側のマシン一覧でもMGクラスタのマシンID1000が正しく認識されることを確認する。存在しない場合は、SVサイトに管理者接続してjc-mgを登録する。
8. mg01、mg02、sv01、sv02の物理ホスト名をジョブ転送先として登録しない。

補足：上記マシン追加GUIの詳細は旧版[S11] 3.1.2で確認し、R17.2では管理権限・ワークスペースの変更に注意する。現行版[S9] 3.1に従う。R17.2で画面メニューが異なる場合は、以下の現行コマンドで確認・補完する。

**CLIによる登録状態確認（両現用ノード）**

PowerShellで対象サイトを指定してnmapmgrを起動。

```powershell
# MGの場合。SV側ではjc-svに変更。
$env:NQS_SITE = 'jc-mg'
& 'C:\JobCenter\SV\bin\qcmd\nmapmgr.exe'
```

NMAPMGRプロンプトで以下を入力。

```text
show state
exit
```

両サイトIDが正しいことを確認する。相手が未登録の場合のみ、管理者により必要な登録を行う。例：

MGのNMAPMGRプロンプト：

```text
add mid 2000 jc-sv
set type 2000 necnt
show state
exit
```

SVのNMAPMGRプロンプト（NQS_SITE=jc-sv）：

```text
add mid 1000 jc-mg
set type 1000 necnt
show state
exit
```

既に登録されている場合、これらを重複実行しない。既存IDとの競合は先に解消し、nmapmgrのcreate等でDBを初期化しない。登録名は環境の正式名称と一致させる。

### 9.2 OSユーザと実行ユーザマッピング

MGからSVに転送する際のOS実行ユーザを次のように設定する。

| 転送元 | 転送先 |
|---|---|
| jc-mg / jcexec（MG側JobCenter UID例1001） | jc-sv / jcexec（SV側JobCenter UID例2001） |

管理操作で必要になる管理者/特権OSユーザのマッピングも、標準リモート構成に合わせて確認する。JCログインユーザ名をOSユーザマッピングの代わりに使用しない。不要な管理者権限へのマッピングは設定しない。

**CL/Winから設定する場合（MGクラスタに接続）**

1. マネージャフレーム→マシン一覧。
2. 一覧の右クリックメニューまたはファイルメニューからユーザIDのマッピング。
3. 管理操作に必要な管理者マッピングを設定する場合は、管理者のマッピングを選ぶ（許可された管理対象のみ）。
4. ジョブ実行用のユーザマッピングでは、転送元マシン jc-mg、転送元OSユーザ jcexecを選ぶ。
5. 転送先マシン jc-sv、転送先OSユーザ jcexecを選ぶ。
6. マッピングを登録し、一覧で対応を確認する。
7. ユーザが表示されない場合は第5.2節でJobCenterに登録済みか、対象OSユーザのUIDとパスワードを確認する。

**CLIで転送先マッピングを確認・設定する場合**

GUIの登録ができない場合のみ使用する。以下は例のUIDが実際に一致する場合のコマンド。必ず**SV現用ノード**上で実行する。

```powershell
$env:NQS_SITE = 'jc-sv'
& 'C:\JobCenter\SV\bin\qcmd\nmapmgr.exe'
```

NMAPMGRプロンプト：

```text
show state
add uid 1000 1001 2001
show state
exit
```

引数：1000は転送元MGクラスタのマシンID、1001はMG側実行ユーザのUID、2001はSV側実行ユーザのUID。既存の正しいマッピングがある場合は再追加不要。CLIでこのマッピングをMG側に設定してもジョブ転送先のユーザ解決には使われない。

特権/管理者マッピングについても、必要な方向・実際のUIDを確認して適用する。

### 9.3 SV側のバッチキューを作成

**SV現用ノード**で管理権限を持つWindowsユーザとしてPowerShellを起動し、qmgrを起動する。

```powershell
$env:NQS_SITE = 'jc-sv'
& 'C:\JobCenter\SV\bin\qcmd\qmgr.exe'
```

Mgr: プロンプトに次のコマンドを1行ずつ入力（先頭のプロンプト文字列は入力しない）。

```text
create batch_queue sv_batch priority=20
enable queue sv_batch
start queue sv_batch
show long q
exit
```

- sv_batchはSVでジョブを実行するキュー。
- 初回作成用のコマンド。既存の同名キューがある場合は設定内容を確認し、重複作成しない。
- デフォルトで作成される既存キューは変更しない。
- SVサイトのキュー一覧でsv_batchが存在し、受付可能かつ開始済み（アイドル時はINACTIVE表示も正常）であることを確認。

### 9.4 MG側のパイプキューを作成

**MG現用ノード**のPowerShell：

```powershell
$env:NQS_SITE = 'jc-mg'
& 'C:\JobCenter\SV\bin\qcmd\qmgr.exe'
```

Mgr: プロンプト：

```text
create pipe_queue to_sv priority=20
set destination=(sv_batch@jc-sv) to_sv
enable queue to_sv
start queue to_sv
show long q
exit
```

R17.2 Windows版では通常のパイプキュー作成時にUNIX用server=(/usr/lib/nqs/pipeclient)を指定しない。

確認：
- MGのキュー to_sv が PIPE であり有効・開始済み。
- 転送先が sv_batch@jc-sv（SVクラスタの正式名）。
- SVの sv_batch が BATCH であり有効・開始済み。
- 両キューがクラスタサイトの一覧にある。ローカルサイトに作成していない。

MGのパイプキューを使うと、将来SVの接続先変更時にも各JNW定義を書き換えず、転送先キューの変更で済む。今回は別のSV物理ノードへの負荷分散を設定しない。フェイルオーバーはCLUSTERPRO側で行う。

根拠：[S6] 2.2.1～2.2.3、[S7] 4.12、4.13、[S8] 5.2、6.1.5.8、7.4.2。

## 10. SVに実際のテスト処理を用意しMGから実行

### 10.1 SV上で実行するバッチの用意

sv01・sv02の両ノードに同じパス、同じ内容のバッチファイルを作成する。JobCenterがジョブ定義を転送しても、外部スクリプトそのものを自動配布するわけではないためである。

**sv01とsv02の両方の管理者PowerShell：**

```powershell
$dir = 'C:\JobCenterScripts'
New-Item -Path $dir -ItemType Directory -Force | Out-Null

@'
@echo off
echo === JOBCENTER SV TEST ===
echo COMPUTERNAME=%COMPUTERNAME%
echo USERNAME=%USERNAME%
hostname
whoami
echo EXECUTION_OK
exit /b 0
'@ | Set-Content -Path "$dir\hello_sv.bat" -Encoding ASCII
```

権限：jcexecがフォルダを参照・ファイルを読み取り・実行できることを確認する。管理者以外にスクリプト変更権限を不用意に付与しない。バッチは読み取り専用相当とし、共有パスや機密情報を利用しない。

```powershell
Test-Path 'C:\JobCenterScripts\hello_sv.bat'
Get-FileHash 'C:\JobCenterScripts\hello_sv.bat' -Algorithm SHA256
```

両ノードで同じSHA256になることを確認。必要なら実際のjcexec権限でバッチを単体実行する。

### 10.2 MGでJNW（ジョブネットワーク）を作成

1. CL/Winでjc-mgのクラスタサイトにJCログイン管理者として接続。
2. ワークスペース lab を選択し、そのワークスペースでジョブ定義を扱える権限を確認。
3. ジョブネットワーク一覧を表示。必要に応じてグループを新規作成（例：LAB）。
4. 一覧の新規作成からジョブネットワーク名 `TEST_SV_REMOTE` を作成。
5. フロー編集画面でSTARTとENDの間に単位ジョブ部品を1つ配置し、名前を `RUN_ON_SV` とする。
6. 単位ジョブの編集画面でスクリプトを設定する。

```bat
@echo off
call C:\JobCenterScripts\hello_sv.bat
exit /b %ERRORLEVEL%
```

7. JNWまたは単位ジョブのパラメータを編集する。

| 項目 | 設定 |
|---|---|
| デフォルト投入キュー（JNW設定） | to_sv@jc-mg（GUI上はto_svを選択） |
| 単位ジョブの投入キュー | JNWのデフォルトを継承、または明示的にto_svを指定 |
| ジョブ実行ユーザ | MG側OSユーザ jcexec |
| 正常終了判定 | 終了コード0 |
| スケジュール | 設定しない（まず即時投入） |

必要に応じワークスペースのデフォルトジョブ実行ユーザをjcexecに設定する。単位ジョブのデフォルト設定が別のキュー・実行ユーザを指定していないことを確認。

8. 保存してフローを閉じる。

```text
JNW: TEST_SV_REMOTE

START
  |
  v
RUN_ON_SV (MG: to_sv → SV: sv_batch)
  |
  v
END
```

R17.2の基本操作・クイックスタートの現行PDF本文は調査時に直接取得できなかったため、この部分の細かな画面名はNEC公式ブログ（[S12]）および運用・構築ガイドの情報を使った操作案内であり、実際のR17.2画面で読み替える。R17.2のワークスペースとJCログインユーザは[S1][S2][S3]で確認済み。

### 10.3 即時投入

1. MGのジョブネットワーク一覧でTEST_SV_REMOTEを選択。
2. 右クリック→即時投入（画面上で「即時実行」と表示される場合は該当操作）。
3. 内容を確認しOK。
4. トラッカ一覧から今回のJNWを選択し、フローを表示。
5. RUN_ON_SVが実行され、正常終了（JOB DONE相当）になることを確認する。
6. 単位ジョブの詳細をダブルクリックし、出力結果を確認する。
7. 終了コード0であることを確認する。

### 10.4 期待結果

出力例（sv01が現用の場合）。

```text
=== JOBCENTER SV TEST ===
COMPUTERNAME=SV01
USERNAME=jcexec
SV01
sv01\jcexec
EXECUTION_OK
```

実行ユーザがドメインアカウントの場合など、実際のwhoamiの表示は異なる。

**判定基準：**
- ホスト名が SV01（現用SV）である。
- 実行ユーザが期待したjcexecである。
- EXECUTION_OK が標準出力に存在し、終了コード0。
- MGで出力結果と正常終了のトラッカを参照できる。

この4点により、TCP疎通だけでなく、MG→SVへのジョブ転送、SVでのOSユーザによる実行、SV→MGへの結果返却を検証できる。MGの物理ホスト名が出たら、投入キューの設定が誤っている。

### 10.5 テスト結果記録

| 試験ID | MG現用 | SV現用 | MGからの投入 | SVホスト名 | 終了コード | 判定 |
|---|---|---|---|---|---:|---|
| T01 | mg01 | sv01 | TEST_SV_REMOTE | SV01（期待） | 0（期待） | 未実施 |
| T02 | mg01 | sv02 | TEST_SV_REMOTE | SV02（期待） | 0（期待） | 未実施 |
| T03 | mg02 | sv02 | TEST_SV_REMOTE | SV02（期待） | 0（期待） | 未実施 |
| T04 | mg02 | sv01 | TEST_SV_REMOTE | SV01（期待） | 0（期待） | 未実施 |

根拠：[S6] 2.2、[S12] 動作確認の例（hostname、デフォルト投入キュー、出力結果確認）。

## 11. フェイルオーバー検証と障害切り分け

### 11.1 SV側を先に切替

1. T01の実行が正常終了し、ジョブが実行中でないことを確認。
2. CL/Winの画面自動更新を停止するか、SV側のセッションを切断する。
3. Cluster WebUI（SV）→操作モード→failover-sv のグループ移動でsv02へ切替。
4. sv01でサービスとVIP/ディスクが停止、sv02でVIP/ディスク→サービスの順で起動したことを確認。
5. 両VIP宛のルートテーブルを確認（SV VIPの宛先がsv02へ更新されていること）。
6. SV VIP、ミラー、サービス、監視の状態が正常であることを確認。
7. CL/Winでjc-svへ再接続し、ID2000、sv_batchが維持されていることを確認。
8. 第8章のjc_pingを両方向で再度実施。
9. MGの既存設定を変更せず、TEST_SV_REMOTEを再投入。
10. MGトラッカでSV02の表示・正常終了を確認（T02）。

### 11.2 MG側を切替

1. 実行中のテストジョブがないことを確認。
2. MGのCL/Winセッションを切断して自動更新を止める。
3. Cluster WebUI（MG）→操作モード→failover-mgをmg02へ移動。
4. MG VIP、ミラーディスク、JobCenterサービス、監視が正常になるまで待つ。
5. CL/Winで**同じjc-mg**に再接続。接続先をmg02に変更しない。
6. 同じワークスペースlab、既存JNW TEST_SV_REMOTE、パイプキューto_svが引き継がれていることを確認。
7. jc_pingを両方向で再実施。
8. 既存JNWを即時投入しSV02/終了コード0を確認（T03）。
9. SVをsv01へ戻し、T04も実行する。

フェイルオーバーでCL/Winとの既存TCP接続が切れることは異常ではない。接続を切断し、同じクラスタサイト名で再接続する。

### 11.3 実行中ジョブの異常時の試験（別試験）

上の試験は「切替が完了した後に新規ジョブを実行できること」の検証であり、実行中ジョブの全処理が中断なく続くことを保証しない。

追加試験を行う場合は、外部への副作用がない長時間のテスト処理を利用し、実行中にSVまたはMGの片側のみを切り替え、トラッカの状態や再実行有無・重複実行を確認する。正式な障害復旧方針に従って行い、OS強制停止や障害模擬はライセンス・復旧方式・データ保護を確認してから実施する。

- スケジュール／定義／実行状態の引継ぎと、実行中のWindowsプロセスのメモリ状態の継続は異なる。
- 途中で停止したバッチが勝手に途中から再開すると仮定しない。
- 実際の業務ジョブは再実行可能性、冪等性、重複防止を別途設計する。

### 11.4 エラー切り分け表

| 症状 | 最初に確認すること |
|---|---|
| Cluster WebUI設定反映でライセンスを要求される | CLUSTERPRO本体/ミラー用の認識、評価許諾。JobCenterライセンスとは別 |
| JobCenterが起動できない・期限エラー | LicenseManager、wsnlcheck、NEC評価許諾期限 |
| X:が見つからない | ミラーリソース、グループの稼働ノード、同期状態 |
| サイト作成エラー | VIP有効性、ローカルサイト停止、DBパス重複、文字種、名前解決 |
| サービスが選択肢にない | 両ノードで「起動（サービス）」の初回登録を行ったか |
| 607等に接続できない | サービス状態、daemon.conf VIP、SG、Firewall、VIP経路、Source/Destination Check |
| jc_check NG | OS名前解決のA/PTR、resolv.def、名前順序・重複、NQS_SITE |
| jc_pingのNQSだけNG | 607/tcp、名前解決、VIP送信元、マシンID一致 |
| jc_pingのjccombaseだけNG | 611/tcp、待受けサービス、Firewall |
| jc_pingのjceventだけNG | 10012/tcpと待受け、イベント機能の設定 |
| マシン一覧にSVが追加できない | jc-svの正式名、通信611/607、サイト状態とマシンID |
| ジョブが転送待ち | パイプキューが受付可・開始済みか、転送先のバッチキュー状態、名前解決 |
| ユーザマッピングエラー | SV側の転送元マシンID・MG UID→SV UIDマッピング、アカウント整合 |
| SVのジョブ認証エラー | 実行OSユーザ登録・パスワードチェック、必要権限 |
| ジョブがMGで実行された | JNW/単位ジョブ投入キューがto_svであるか |
| ジョブでファイルが見つからない | 現用SV上のバッチパス、両ノードの同一内容、実行権限 |
| SV切替後だけ失敗 | X: DB引継ぎ、UID統一、SV待機側のサービス、VIP経路、Firewall、バッチ配置 |
| MG切替後だけ失敗 | MG待機のサービス、MGのVIP、DB/キュー引継ぎ、CL/Win再接続 |

推奨する障害切り分け順：**CLUSTERPRO → VIPルーティング → OS名解決 → JobCenter名解決／プロトコル → マシンID → UIDマッピング → キュー → 実処理**。一度に複数設定を変えない。

### 11.5 ログと証跡

- Cluster WebUI：グループ、リソース、監視の状態および履歴。
- AWS VPC Route Table：VIPの切替前後のターゲット。
- Windows Event Viewer：Application/System、サービスエラー。
- JobCenter CL/Win：マシン一覧、キュー一覧、トラッカ、ジョブ標準出力・終了コード。
- JobCenter情報採取：環境構築ガイド28.3に従ってjc_getinfo等の採取を行い、権限や設定情報を確認。機密ログ・資格情報の取り扱いに注意。
- 追加で障害原因を確認する場合は、対象時刻、サイト名、現用ノード名、マシンID、トラッカ名を添えてNECへ問い合わせる。

## 12. 試用版が1台のみ許諾されている場合の代替検証

4台の検証が許可されない場合でも、許諾範囲内の1台のWindows Serverで以下を確認できる。

1. NECの試用条件に従い、1台にLicenseManagerとJobCenter R17.2 MG/SV共通パッケージをClassic modeでインストールする。
2. ローカルサイトを対象とする。クラスタサイト、VIP切替、別ノードへの登録は行わない。
3. CL/Winも使用条件を確認し、許諾された端末で利用する。必要ならNECからクライアントの評価条件を確認する。
4. ローカルサイトのCL/WinにJCログインユーザで接続し、テスト用JNWを定義する。
5. ローカルキューでhostnameを出力する単位ジョブを実行し、トラッカを確認する。
6. MG-SVの遠隔転送、2クラスタの切替は複数台評価の正式許諾後に実施する。

## 13. 公式ドキュメント一覧

以下はNECの公式資料。ページはPDF内の印刷ページ番号（本文p.）を記載し、PDFビューアのページ番号とは表紙等の差分がある。ドキュメントの新旧と本作業で使った箇所を明記する。

| ID | 公式資料 | 確認項目 |
|---|---|---|
| S0 | [JobCenter R17.2 マニュアル一覧](https://jpn.nec.com/websam/jobcenter/download.html#anc-manual) | Classic modeの各PDFをダウンロードする入口 |
| S1 | [R17.2 クラシックモード用インストールガイド 第2版](https://jpn.nec.com/websam/jobcenter/download/manual/17_2/JB_CLS_INST.pdf) | 2.1.3 Windows注意事項、2.3.2 LicenseManager、2.4 コードワード、2.5.2 MG/SV Windows GUI、2.6.1 CL/Win |
| S2 | [R17.2 クラシックモード用クラスタ機能利用の手引 第2版](https://jpn.nec.com/websam/jobcenter/download/manual/17_2/JB_CLS_CLSTR.pdf) | 2.2 UID/VIP/ミラー、2.4 Windowsサイト作成（p.16～22）、2.5 CL/Win・NQS_SITE、第4章CLUSTERPRO |
| S3 | [R17.2 クラシックモード用リリースメモ 第2版](https://jpn.nec.com/websam/jobcenter/download/relmemo/JB_CLS_REL_17_2.pdf) | 2.1.1 R17.2の認証・ワークスペース、3.1.2 対応OS、3.3.5 必要権限、3.4 ポート |
| S4 | [CLUSTERPRO X for Windows PPガイド (WebSAM JobCenter) 第8版](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_JobCenter_Windows_JP_08.pdf) | 第1章（Classic）(3)サイト作成、resolv.def、(4)サービス起動、(5)サービスリソース/監視（p.17～20）、(6)(7)キュー/切替確認。2024年版 |
| S5 | [CLUSTERPRO X 5.3 AWS向けHAクラスタ構築ガイド（Windows）リリース2](https://jpn.nec.com/clusterpro/clpx/doc/guide/HOWTO_AWS_X53_Windows_JP_02.pdf) | 2.2.1 VIP方式、第4章VIP構成（AWS CLI、ルートテーブル、AWS仮想IP、監視） |
| S6 | [R17.2 クラシックモード用運用・構築ガイド 第2版](https://jpn.nec.com/websam/jobcenter/download/manual/17_2/JB_CLS_OPE.pdf) | 1.2.2～1.2.3 HA/ネットワーク、2.2.1～2.2.3 MG-SV連携（本文p.14～17） |
| S7 | [R17.2 クラシックモード用コマンドリファレンス 第2版](https://jpn.nec.com/websam/jobcenter/download/manual/17_2/JB_CLS_CMD.pdf) | 4.12 nmapmgr（p.84～88）、4.13 qmgr（p.89以降）、7.2 jc_check、7.3 jc_ping（p.274以降） |
| S8 | [R17.2 クラシックモード用NQS機能利用の手引き 第1版](https://jpn.nec.com/websam/jobcenter/download/manual/17_2/JB_CLS_NQS.pdf) | 5.2 キュー作成、6.1.5.8 パイプキュー転送先、7.4.2 有効化/開始 |
| S9 | [R17.2 環境構築ガイド・基本操作ガイド・クイックスタート編（公式一覧のClassic欄）](https://jpn.nec.com/websam/jobcenter/download.html) | 環境構築ガイド2.4名前解決、3.1マシン登録、3.2ユーザマッピング、4章キュー、16.4ユーザ、28.3障害情報。基本操作ガイドのJNW・トラッカ操作。本文の直接取得は調査時不可 |
| S10 | [NEC公式ブログ：JobCenterの導通確認](https://jpn.nec.com/websam/jobcenter/blog/vol6.html) | jc_check、jc_pingの例。現行構文の根拠はS7 |
| S11 | [R17.1 クラシックモード用環境構築ガイド（旧版）3.1.2](https://jpn.nec.com/websam/jobcenter/download/manual/17_1/JB_CLS_ENV.pdf#page=40) | マシン登録、GUI操作の補助。R17.2の認証・ワークスペースはS1～S3を優先 |
| S12 | [NEC公式ブログ：ラウンドロビン方式の設定例](https://jpn.nec.com/websam/jobcenter/blog/vol20.html) | MGのパイプキュー→SVのバッチキュー実行、hostname、トラッカの出力結果確認。本書はラウンドロビンを使用しない |
| S13 | [JobCenter 試用版使用許諾条件](https://jpn.nec.com/websam/jobcenter/trial_agreement.html) | 第1条 利用台数等、第2条 期間 |
| S14 | [CLUSTERPROソフトウェア構築ガイド](https://jpn.nec.com/clusterpro/clpx/guide.html#anc-win) | PPガイドおよびAWS向け構築ガイドの入口 |

### 調査範囲・未確認事項

- R17.2のインストール、クラスタ機能、リリースメモ、運用構築、NQS、コマンドおよびX5.3 AWSガイドを確認して、4台構成に合わせて独自に手順を整理した。
- R17.2のクイックスタート、基本操作、環境構築ガイドのPDF本文は調査時に取得できなかったため、一部の画面文言は現行の他の公式ガイド、旧版およびNEC公式ブログから補助的に特定している。製品画面が異なるときはS9の現行版を優先する。
- PPガイド第8版の改版履歴はX5.2までの適用追記。X5.3のAWS固有部分はX5.3の資料を優先し、当該組合せの正式なサポートおよび試用版での許諾条件はNECに確認する。
- 現在のユーザ環境への実際のログイン・インストール・試験は行っていない。本書のIP、名前、UID、マシンID、ワークスペース、アカウントおよびキューはサンプル。
- 4台での試用許諾は未確認。公開条件を超える利用は実施しないこと。
````
