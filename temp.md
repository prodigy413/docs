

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
