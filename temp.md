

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
