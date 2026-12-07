# AWS コンソールで Terraform CI/CD 基盤を構築する

Agent Toolkit for AWS 1.4.0 の `aws-deployment`、`aws-serverless`、`aws-messaging-and-streaming`、`aws-observability`、`aws-iam` と、2026 年 12 月 7 日に確認した AWS 公式ドキュメントに基づく手順です。コンソールの項目名は英語表示を併記しています。

本番環境 `prd` を例に、CodeCommit の `release/prod` 更新で EventBridge が起動し、CodePipeline が `Source → Plan → Approval1 → Approval2 → Approval3 → Apply` を実行する構成を扱います。この手順ではコンソールが作る `Build` ステージで Plan を実行します。CodeBuild は Plan を作る手順を例にし、Apply は同じ手順に入力値を変えて作成します。参照元は [variables.tf](variables.tf)、[codebuild.tf](codebuild.tf)、[codepipeline.tf](codepipeline.tf)、[eventbridge.tf](eventbridge.tf) です。

## 事前準備

- AWS アカウントは `844065555252`、リージョンは東京 `ap-northeast-1` です。別アカウントで組む場合は、ARN、S3 バケット名、ワークロードの backend と AssumeRole 設定を一緒に置き換えます。構築に使う IAM プリンシパルには、各リソースの作成権限と、対象サービスロールを渡す `iam:PassRole` が必要です。
- 同じアカウントとリージョンに CodeCommit リポジトリ `ihv-terraform` と、コミット済みのブランチ `release/prod` を用意します。ソース ZIP のルートから `environments/prd/` を参照できるよう、サンプルの [workload/terraform_prd.tf](workload/terraform_prd.tf) を `environments/prd/terraform_prd.tf` に配置します。CodeCommit は新規顧客にも一般提供されています。 [codecommit.tf](codecommit.tf) · [AWS の CodeCommit 一般提供案内](https://aws.amazon.com/blogs/devops/aws-codecommit-returns-to-general-availability/)
- S3 のステート用バケット `000-irs-tfstate-844065555252` と成果物用バケット `codepipeline-ap-northeast-1-844065555252` を同リージョンに用意します。Terraform では両方でパブリックアクセスブロックと `BucketOwnerEnforced` を設定し、ステート用ではバージョニングを有効にします。成果物用のバケットポリシーは HTTPS と書き込み時の暗号化ヘッダーを要求します。ワークロードの state キーは `production/ihv-prd.tfstate`、ロックは `use_lockfile = true` です。 [s3.tf](s3.tf) · [workload/terraform_prd.tf](workload/terraform_prd.tf)
- 同名のリソースを Terraform ですでに管理している場合は、そのリソースを参照します。以下の新規作成手順は、同名リソースをまだ作成していない環境向けです。

## 1. CloudWatch Logs のロググループを作成する

1. CloudWatch コンソールで **Logs → Log Management**（ロググループ一覧）を開き、**Actions → Create log group** を選びます。
2. ロググループ名に `/aws/codebuild/ihv-terraform` を指定して作成します。
3. ロググループ一覧で対象の **Retention** を編集し、**30 days** を保存します。作成画面に保持期間が表示される場合はそこで指定できます。
4. CodeBuild 実行後に `prd-plan` と `prd-apply` を接頭辞とするログストリームが作成されます。

[cloudwatch_logs.tf](cloudwatch_logs.tf) · [AWS 公式のロググループ作成・保持期間の設定](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html)

## 2. SNS トピックを作成する

1. Amazon SNS コンソールで **Topics → Create topic** を選びます。
2. **Type** を **Standard**、**Name** を `020-ihv-test-fn` にします。暗号化の追加設定は省略し、アクセス設定は既定値で作成します。
3. 詳細画面で ARN `arn:aws:sns:ap-northeast-1:844065555252:020-ihv-test-fn` を確認します。CodePipeline の手動承認に使うトピックはパイプラインと同じリージョンに作ります。

[sns.tf](sns.tf) · [AWS 公式のトピック作成](https://docs.aws.amazon.com/sns/latest/dg/sns-create-topic.html) · [AWS 公式の手動承認の設定](https://docs.aws.amazon.com/codepipeline/latest/userguide/approvals.html)

## 3. SNS のメールサブスクリプションを作成する

1. Amazon SNS コンソールで **Subscriptions → Create subscription** を選びます。
2. **Topic ARN** に `020-ihv-test-fn` の ARN、**Protocol** に **Email**、**Endpoint** に `test01@great-obi.net` を指定して作成します。
3. 受信者が SNS の確認メールを開き、**Confirm subscription** を選びます。SNS の一覧でステータスが **Confirmed** になったことを確認します。

本番パイプラインの残り 2 段も構築する場合は、手順 2・3 を繰り返し、`020-ihv-test-tokai` に `test02@great-obi.net`、`020-ihv-test-tokai2` に `test03@great-obi.net` を登録します。

[sns.tf](sns.tf) · [AWS 公式のサブスクリプション作成と確認](https://docs.aws.amazon.com/sns/latest/dg/sns-create-subscribe-endpoint-to-topic.html)

## 4. IAM ロールとポリシーを作成する

### ロールの作成とポリシーの設定

1. IAM コンソールの **Roles → Create role → Custom trust policy** で、下の信頼ポリシーを貼り付けます。ロールごとに `Principal.Service` を表の値にして作成します。
2. カスタマー管理ポリシーは **Policies → Create policy → JSON** で作成し、対象ロールの **Permissions → Add permissions → Attach policies** からアタッチします。
3. インラインポリシーは対象ロールの **Permissions → Add permissions → Create inline policy → JSON** から作成します。

| ロール名 | 信頼するサービス | 設定する権限 |
| --- | --- | --- |
| `ihv-terraform-prd-codebuild-role` | `codebuild.amazonaws.com` | 下記のカスタマー管理ポリシー 3 件 |
| `terraform-codepipeline-role` | `codepipeline.amazonaws.com` | インラインポリシー `pipeline` |
| `cwe-role-ap-northeast-1-ihv-terraform-prd` | `events.amazonaws.com` | インラインポリシー `start-pipeline-execution` |

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "codebuild.amazonaws.com"},
    "Action": "sts:AssumeRole"
  }]
}
```

CodeBuild ロールは Plan と Apply で共用します。本手順で信頼先を絞る場合は、CodeBuild ロールの上記 Statement に次の `Condition` を追加できます。元の Terraform の信頼ポリシーはサービスプリンシパルのみを指定しています。

```json
{
  "StringEquals": {"aws:SourceAccount": "844065555252"},
  "ArnEquals": {
    "aws:SourceArn": [
      "arn:aws:codebuild:ap-northeast-1:844065555252:project/test-terraform-plan-prd",
      "arn:aws:codebuild:ap-northeast-1:844065555252:project/test-terraform-apply-prd"
    ]
  }
}
```

EventBridge ロールの信頼先も絞る場合は、`Principal.Service` を `events.amazonaws.com` にしたうえで、Statement の `Condition` に `StringEquals` で `aws:SourceAccount` の `844065555252`、`ArnEquals` で `aws:SourceArn` の `arn:aws:events:ap-northeast-1:844065555252:rule/codepipeline-ihv-terraform-prd` を指定します。 [AWS 公式の EventBridge の信頼ポリシー例](https://docs.aws.amazon.com/eventbridge/latest/userguide/cross-service-confused-deputy-prevention.html)

[iam.tf](iam.tf) · [AWS 公式のカスタム信頼ポリシー](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-custom.html) · [ポリシー作成](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_create-console.html) · [ポリシーの追加](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_manage-attach-detach.html) · [CodeBuild サービスロール](https://docs.aws.amazon.com/codebuild/latest/userguide/setting-up-service-role.html)

### CodeBuild のカスタマー管理ポリシー

`ihv-terraform-bucket-codebuild-policy`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetBucketAcl", "s3:GetBucketLocation"],
      "Resource": "arn:aws:s3:::codepipeline-ap-northeast-1-844065555252"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:GetObjectVersion"],
      "Resource": "arn:aws:s3:::codepipeline-ap-northeast-1-844065555252/*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::000-irs-tfstate-844065555252"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::000-irs-tfstate-844065555252/*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::000-irs-tfstate-844065555252/*.tflock"
    }
  ]
}
```

`ihv-terraform-log-codebuild-policy`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
    "Resource": "arn:aws:logs:ap-northeast-1:844065555252:log-group:/aws/codebuild/ihv-terraform:log-stream:*"
  }]
}
```

`terraform-exec-prd-assume-role-policy`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "sts:AssumeRole",
    "Resource": "arn:aws:iam::844065555252:role/terraform-exec-role"
  }]
}
```

この例では、成果物用 S3 バケットの権限をバケット ARN とオブジェクト ARN に分け、ログの書き込み先を指定ロググループのストリームに絞っています。

### ワークロードの Terraform 実行ロール

`terraform-exec-role` を **Custom trust policy** で作成します。Terraform の定義どおりに再現する場合は AWS 管理ポリシー `AdministratorAccess` をこのロールにアタッチします。これは AWS Provider がワークロードを操作するために引き受けるロールで、Terraform の S3 backend は CodeBuild ロールの権限を使います。

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"AWS": "arn:aws:iam::844065555252:role/ihv-terraform-prd-codebuild-role"},
    "Action": "sts:AssumeRole"
  }]
}
```

[iam.tf](iam.tf) · [workload/terraform_prd.tf](workload/terraform_prd.tf)

### CodePipeline のインラインポリシー `pipeline`

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "codecommit:GetBranch", "codecommit:GetCommit", "codecommit:GetRepository",
        "codecommit:UploadArchive", "codecommit:GetUploadArchiveStatus", "codecommit:CancelUploadArchive"
      ],
      "Resource": "arn:aws:codecommit:ap-northeast-1:844065555252:ihv-terraform"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetBucketAcl", "s3:GetBucketLocation", "s3:GetBucketVersioning"],
      "Resource": "arn:aws:s3:::codepipeline-ap-northeast-1-844065555252"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject", "s3:GetObjectVersion", "s3:PutObject", "s3:PutObjectAcl",
        "s3:GetObjectTagging", "s3:GetObjectVersionTagging", "s3:PutObjectTagging"
      ],
      "Resource": "arn:aws:s3:::codepipeline-ap-northeast-1-844065555252/*"
    },
    {
      "Effect": "Allow",
      "Action": ["codebuild:StartBuild", "codebuild:BatchGetBuilds"],
      "Resource": [
        "arn:aws:codebuild:ap-northeast-1:844065555252:project/test-terraform-plan-prd",
        "arn:aws:codebuild:ap-northeast-1:844065555252:project/test-terraform-apply-prd"
      ]
    },
    {
      "Effect": "Allow",
      "Action": "sns:Publish",
      "Resource": [
        "arn:aws:sns:ap-northeast-1:844065555252:020-ihv-test-fn",
        "arn:aws:sns:ap-northeast-1:844065555252:020-ihv-test-tokai",
        "arn:aws:sns:ap-northeast-1:844065555252:020-ihv-test-tokai2"
      ]
    }
  ]
}
```

この例の CodeBuild 起動権限は `prd` の 2 プロジェクトに絞っています。Terraform の共有ロールでは `project/*` です。他の環境でも同じロールを使う場合は、そのプロジェクト ARN を追加します。承認者本人には、対象アクションに対する `codepipeline:PutApprovalResult` とコンソールの参照権限を別途付与します。 [iam.tf](iam.tf) · [AWS 公式の CodeCommit アクション権限](https://docs.aws.amazon.com/codepipeline/latest/userguide/action-reference-CodeCommit.html) · [承認者の IAM 権限](https://docs.aws.amazon.com/codepipeline/latest/userguide/approvals-iam-permissions.html)

### EventBridge のインラインポリシー `start-pipeline-execution`

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "codepipeline:StartPipelineExecution",
    "Resource": "arn:aws:codepipeline:ap-northeast-1:844065555252:ihv-terraform-prd"
  }]
}
```

[iam.tf](iam.tf) · [AWS 公式の EventBridge ターゲット用 IAM ロール](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-events-iam-roles.html)

## 5. CodePipeline の作成ウィザードを開く

1. 東京リージョンの CodePipeline コンソールで **Pipelines → Create pipeline → Build custom pipeline → Next** を選びます。
2. **Choose pipeline settings** で以下を設定します。

   | 項目 | 設定値 |
   | --- | --- |
   | Pipeline name | `ihv-terraform-prd` |
   | Pipeline type | **V2** |
   | Execution mode | **Queued**。作成時に表示されない場合は手順 6 で設定 |
   | Service role | **Existing service role** → `terraform-codepipeline-role` |
   | Advanced settings → Artifact store | **Custom location** → `codepipeline-ap-northeast-1-844065555252` |
   | Encryption key | **Default AWS managed key** |

3. **Next** を選び、**Add source stage** で、**Source provider** に **AWS CodeCommit**、**Repository name** に `ihv-terraform`、**Branch name** に `release/prod` を指定します。
4. **Output artifact format** は **CodePipeline default**（ZIP）を選びます。**Change detection options** は **Amazon CloudWatch Events** を使う設定を選びます。この設定ではポーリングが無効になり、ウィザードが EventBridge ルールを作成します。画面に表示されたルール名を控えてから **Next** を選びます。
5. **Add build stage** で **Build provider → AWS CodeBuild** を選び、**Create project** をクリックします。開いた CodeBuild の画面で次の手順に進みます。

[codepipeline.tf](codepipeline.tf) · [AWS 公式のカスタムパイプライン作成](https://docs.aws.amazon.com/codepipeline/latest/userguide/pipelines-create.html) · [CodeCommit の変更検知設定](https://docs.aws.amazon.com/codepipeline/latest/userguide/PollForSourceChanges-defaults.html)

## 6. CodeBuild を作成してパイプラインを完成させる

### 6.1 Plan 用 CodeBuild プロジェクト

CodePipeline の **Create project** から開くと、CodePipeline をソースとするプロジェクトを構成できます。プロジェクトはパイプラインが渡す ZIP を使います。

1. **Project configuration → Project name** に `test-terraform-plan-prd` を入力します。ソースや成果物の項目が表示される場合は、CodePipeline 連携の設定を使います。
2. **Environment** を以下のように設定します。

   | 項目 | 設定値 |
   | --- | --- |
   | Provisioning model | **On-demand** |
   | Environment image | **Custom image** |
   | Environment type | **Linux**（x86_64） |
   | Image registry | **Other registry** |
   | External registry URL | `public.ecr.aws/hashicorp/terraform:1.17.3` |
   | Registry credential | 空欄 |
   | Service role | **Existing service role** → `ihv-terraform-prd-codebuild-role` |
   | Additional configuration → Compute | **Small**（`BUILD_GENERAL1_SMALL`） |
   | VPC、Privileged | VPC は未指定、特権モードはオフ |

3. **Buildspec → Insert build commands → Switch to editor** を選び、[buildspec_plan.yml](buildspec_plan.yml) の全文を貼り付けます。
4. **Logs → CloudWatch logs** を有効にし、**Group name** に `/aws/codebuild/ihv-terraform`、**Stream name** に `prd-plan` を入力します。S3 ログはオフにします。
5. **Continue to CodePipeline**（または **Return to CodePipeline**）を選び、**Add build stage** に戻ります。

[codebuild.tf](codebuild.tf) · [AWS 公式の CodePipeline からの CodeBuild 作成例](https://docs.aws.amazon.com/codepipeline/latest/userguide/tutorials-pipeline-variables.html) · [CodeBuild の環境・ログ設定](https://docs.aws.amazon.com/codebuild/latest/userguide/create-project.html) · [CodePipeline と CodeBuild の連携](https://docs.aws.amazon.com/codepipeline/latest/userguide/action-reference-CodeBuild.html)

### 6.2 パイプラインを作成する

1. **Add build stage** で、**Project name** に `test-terraform-plan-prd` が選ばれていることを確認します。**Environment variables → Add environment variable** で **Name** に `ENV`、**Value** に `prd`、**Type** に **Plaintext** を指定します。**Build type** が表示されたら **Single build** を選びます。
2. **Next → Skip test stage → Skip deploy stage** と進み、確認画面で **Create pipeline** を選びます。最初は **Source → Build** の 2 段です。作成直後の自動実行もこの 2 段で終わります。
3. パイプライン詳細で **Edit → Edit: Pipeline properties** を開き、**V2** と **Queued** を確認して、変更があれば **Done → Save** を選びます。
4. **Source** アクションの出力アーティファクト名を確認します。通常は `SourceArtifact` です。次の手順で Apply の入力に同じ名前を選びます。
5. EventBridge の **Rules** で、手順 5 で控えた自動作成ルールを開きます。対象が `ihv-terraform-prd` であることを確認し、手順 7 で別のルールを作成する場合は、このルールを選択して **Disable → Disable** を選びます。

作成ウィザードが付ける `Build` が Terraform の `Plan` ステージに相当します。以降は `Build` の直後に承認を追加します。

[AWS 公式の実行モード設定](https://docs.aws.amazon.com/codepipeline/latest/userguide/execution-modes.html) · [EventBridge ルールの無効化](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-delete-rule.html)

### 6.3 手動承認と Apply を追加する

1. CodePipeline で `ihv-terraform-prd` を開き、**Edit** を選びます。**Build** の直後で **+ Add stage** を選び、ステージ名を `Approval1` とします。
2. **+ Add action group** を選び、**Action name** に `Approve1`、**Action provider** に **Manual approval**、**SNS topic ARN** に `020-ihv-test-fn` の ARN を指定します。**URL for review** と **Comments** は空欄にし、**Done** または **Save** でアクションを確定します。
3. 同じ操作で `Approval2` / `Approve2` / `020-ihv-test-tokai`、`Approval3` / `Approve3` / `020-ihv-test-tokai2` を順に追加します。
4. `Approval3` の後に **+ Add stage** で `Apply` を作り、**+ Add action group → AWS CodeBuild** を選びます。**Project name** の近くに **Create project** が表示される場合は、手順 6.1 と同じ操作でプロジェクトを作成します。変更するのは、プロジェクト名 `test-terraform-apply-prd`、buildspec [buildspec_apply.yml](buildspec_apply.yml)、ログストリーム名 `prd-apply` の 3 点です。
5. 編集画面に **Create project** が表示されない場合は、別タブの CodeBuild コンソールで **Build projects → Create build project** を選びます。手順 6.1 と前項の Apply 用の値を使い、**Source provider** は **No source**、**Artifacts → Type** は **No artifacts** にして作成します。CodePipeline に戻ってこのプロジェクトを選びます。ビルドアクションとの関連付けにより CodePipeline が入力を渡します。
6. **Action name** に `Apply`、**Project name** に `test-terraform-apply-prd`、**Input artifacts** に手順 6.2 で確認したソースの出力アーティファクトを設定します。**Environment variables** に `ENV` / `prd` / **Plaintext** を追加し、**Output artifacts** は空欄にします。
7. アクションを確定し、全体の **Save** を選びます。**Source → Build → Approval1 → Approval2 → Approval3 → Apply** の順で表示されることと、Build・Apply がどちらも Source の出力を使うことを確認します。

Plan は計画を CloudWatch Logs に記録します。Apply は承認後に同じソースから計画を再計算し、`terraform apply -auto-approve` を実行します。

[codepipeline.tf](codepipeline.tf) · [AWS 公式の手動承認の追加](https://docs.aws.amazon.com/codepipeline/latest/userguide/approvals-action-add.html) · [CodeBuild アクションの追加](https://docs.aws.amazon.com/codebuild/latest/userguide/how-to-create-pipeline-add.html) · [CodeBuild アクションの入出力](https://docs.aws.amazon.com/codepipeline/latest/userguide/action-reference-CodeBuild.html)

## 7. EventBridge ルールを作成する

1. EventBridge コンソールで **Rules** を開き、イベントバスを `default` にします。自動作成ルールの名前が `codepipeline-ihv-terraform-prd` と同じ場合は、既存ルールを開いて **Edit** を選びます。別名の場合は、手順 6.2 で自動作成ルールが無効になっていることを確認して **Create rule** を選び、ルール名に `codepipeline-ihv-terraform-prd` を指定します。
2. イベントパターンを使うルールとして、次の JSON を入力します。ビジュアルビルダーでは、イベントパターンの JSON を編集できる表示を選びます。

```json
{
  "source": ["aws.codecommit"],
  "detail-type": ["CodeCommit Repository State Change"],
  "resources": ["arn:aws:codecommit:ap-northeast-1:844065555252:ihv-terraform"],
  "detail": {
    "event": ["referenceCreated", "referenceUpdated"],
    "referenceType": ["branch"],
    "referenceName": ["release/prod"]
  }
}
```

3. ターゲットは **AWS service → CodePipeline** で `ihv-terraform-prd` を選びます。実行ロールは **Use existing role** で `cwe-role-ap-northeast-1-ihv-terraform-prd` を指定します。
4. ターゲットの **Input transformer** を有効にします。クラシック画面では **Additional settings → Configure target input → Input transformer** を開きます。**Input path** と **Template** に以下を入れます。

**Input path**

```json
{"commit": "$.detail.commitId"}
```

**Template**

```json
{
  "sourceRevisions": [
    {
      "actionName": "Source",
      "revisionType": "COMMIT_ID",
      "revisionValue": "<commit>"
    }
  ]
}
```

5. 必要に応じて変換プレビューで `revisionValue` にサンプルイベントのコミット ID が入ることを確認し、ルールを作成または保存して有効にします。既存のルールも確認し、同じブランチのイベントで同じパイプラインを起動する有効なルールが 1 本だけであることを確認します。

`actionName` は CodePipeline のソースアクション名です。この変換により、ブランチが続けて更新されたときも、各実行にイベントのコミット ID を渡せます。

[eventbridge.tf](eventbridge.tf) · [AWS 公式の CodeCommit 用 EventBridge ルール作成](https://docs.aws.amazon.com/codepipeline/latest/userguide/pipelines-trigger-source-repo-changes-console.html) · [ビジュアルビルダー](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-create-rule-visual.html) · [入力変換](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-transform-target-input.html)

## 8. 動作確認

1. CodeCommit コンソールで **Repositories → ihv-terraform** を開き、ブランチ `release/prod` を選びます。確認用に変更するテキストファイルを開き、**Edit → Commit changes** でコミットします。CodePipeline の **Execution history** で、そのコミット ID の実行が 1 回だけ開始されたことを確認します。
2. Plan が成功したら、CloudWatch Logs の `/aws/codebuild/ihv-terraform` で `prd-plan` から始まるストリームを開き、`terraform init`、`terraform validate`、`terraform plan` の結果を確認します。
3. `Approval1` で実行が止まり、最初の SNS トピックの確認済み購読者に承認通知が届けば、通知まで確認できています。実際に変更を適用する場合は、Plan の内容を確認したうえで権限を持つ承認者が 3 段を順に承認し、Apply の結果を `prd-apply` のログで確認します。

[AWS 公式の CodeCommit ファイル編集](https://docs.aws.amazon.com/codecommit/latest/userguide/how-to-edit-file.html) · [AWS 公式の実行履歴の表示](https://docs.aws.amazon.com/codepipeline/latest/userguide/executions-view.html) · [手動承認の動作](https://docs.aws.amazon.com/codepipeline/latest/userguide/approvals.html)
