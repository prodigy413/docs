### ecr.tf

```
resource "aws_ecr_repository" "app" {
  name         = var.name
  force_delete = true
}
```

### s3.tf

```
resource "aws_s3_bucket" "artifacts" {
  bucket_prefix = "${var.name}-"
  force_destroy = true
}
```

### codebuild.tf

```
resource "aws_codebuild_project" "app" {
  name         = var.name
  service_role = aws_iam_role.codebuild.arn

  source {
    type = "CODEPIPELINE"
  }

  artifacts {
    type = "CODEPIPELINE"
  }

  environment {
    compute_type    = "BUILD_GENERAL1_SMALL"
    image           = "aws/codebuild/standard:8.0"
    type            = "LINUX_CONTAINER"
    privileged_mode = true

    environment_variable {
      name  = "ECR_URI"
      value = aws_ecr_repository.app.repository_url
    }

    environment_variable {
      name  = "CONTAINER_NAME"
      value = local.container
    }
  }

  logs_config {
    cloudwatch_logs {
      status = "DISABLED"
    }

    s3_logs {
      status = "DISABLED"
    }
  }

  depends_on = [aws_iam_role_policy.codebuild]
}
```

### codecommit.tf

```
resource "aws_codecommit_repository" "app" {
  repository_name = var.name
}
```

### codepipeline.tf

```
resource "aws_codepipeline" "app" {
  name           = var.name
  role_arn       = aws_iam_role.codepipeline.arn
  pipeline_type  = "V2"
  execution_mode = "QUEUED"

  artifact_store {
    location = aws_s3_bucket.artifacts.bucket
    type     = "S3"
  }

  stage {
    name = "Source"

    action {
      name             = "CodeCommit"
      category         = "Source"
      owner            = "AWS"
      provider         = "CodeCommit"
      version          = "1"
      output_artifacts = ["Source"]

      configuration = {
        RepositoryName       = aws_codecommit_repository.app.repository_name
        BranchName           = "main"
        PollForSourceChanges = "false"
      }
    }
  }

  stage {
    name = "Build"

    action {
      name             = "PrepareImage"
      category         = "Build"
      owner            = "AWS"
      provider         = "CodeBuild"
      version          = "1"
      input_artifacts  = ["Source"]
      output_artifacts = ["Image"]

      configuration = {
        ProjectName = aws_codebuild_project.app.name
      }
    }
  }

  stage {
    name = "Deploy"

    action {
      name            = "ECS"
      category        = "Deploy"
      owner           = "AWS"
      provider        = "ECS"
      version         = "1"
      input_artifacts = ["Image"]

      configuration = {
        ClusterName = aws_ecs_cluster.app.name
        ServiceName = aws_ecs_service.app.name
      }
    }
  }

  depends_on = [aws_iam_role_policy.codepipeline]
}
```

### ecs.tf

```
resource "aws_ecs_cluster" "app" {
  name = var.name
}

resource "aws_ecs_task_definition" "app" {
  family                   = var.name
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = 256
  memory                   = 512
  execution_role_arn       = aws_iam_role.ecs_execution.arn

  container_definitions = jsonencode([
    {
      name      = local.container
      image     = "mcr.microsoft.com/dotnet/samples:aspnetapp"
      essential = true
      portMappings = [
        {
          containerPort = 8080
          protocol      = "tcp"
        }
      ]
    }
  ])
}

resource "aws_ecs_service" "app" {
  name                  = var.name
  cluster               = aws_ecs_cluster.app.arn
  task_definition       = aws_ecs_task_definition.app.arn
  launch_type           = "FARGATE"
  desired_count         = 1
  wait_for_steady_state = true

  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }

  network_configuration {
    subnets          = data.aws_subnets.default.ids
    security_groups  = [aws_security_group.app.id]
    assign_public_ip = true
  }

  lifecycle {
    # The ECS deploy action registers and selects the active task revision.
    ignore_changes = [task_definition]
  }

  depends_on = [aws_iam_role_policy.ecs_execution]
}
```

### eventbridge.tf

```
resource "aws_cloudwatch_event_rule" "codecommit" {
  name = "${var.name}-codecommit"

  event_pattern = jsonencode({
    source        = ["aws.codecommit"]
    "detail-type" = ["CodeCommit Repository State Change"]
    resources     = [aws_codecommit_repository.app.arn]
    detail = {
      event         = ["referenceCreated", "referenceUpdated"]
      referenceType = ["branch"]
      referenceName = ["main"]
    }
  })
}

resource "aws_cloudwatch_event_target" "codecommit" {
  rule     = aws_cloudwatch_event_rule.codecommit.name
  arn      = aws_codepipeline.app.arn
  role_arn = aws_iam_role.eventbridge.arn

  input_transformer {
    input_paths = {
      commit = "$.detail.commitId"
    }

    input_template = <<-JSON
      {"sourceRevisions":[{"actionName":"CodeCommit","revisionType":"COMMIT_ID","revisionValue":"<commit>"}]}
    JSON
  }

  depends_on = [aws_iam_role_policy.eventbridge]
}

```

### iam.tf

```
resource "aws_iam_role" "ecs_execution" {
  name = "${var.name}-ecs-execution"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ecs-tasks.amazonaws.com" }
      Action    = "sts:AssumeRole"
      Condition = {
        StringEquals = { "aws:SourceAccount" = local.account_id }
        ArnLike      = { "aws:SourceArn" = "arn:${local.partition}:ecs:${var.aws_region}:${local.account_id}:*" }
      }
    }]
  })
}

resource "aws_iam_role_policy" "ecs_execution" {
  name = "pull-image"
  role = aws_iam_role.ecs_execution.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = "ecr:GetAuthorizationToken"
        Resource = "*"
      },
      {
        Effect   = "Allow"
        Action   = ["ecr:BatchGetImage", "ecr:GetDownloadUrlForLayer"]
        Resource = aws_ecr_repository.app.arn
      }
    ]
  })
}

resource "aws_iam_role" "codebuild" {
  name = "${var.name}-codebuild"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "codebuild.amazonaws.com" }
      Action    = "sts:AssumeRole"
      Condition = {
        StringEquals = {
          "aws:SourceAccount" = local.account_id
          "aws:SourceArn"     = "arn:${local.partition}:codebuild:${var.aws_region}:${local.account_id}:project/${var.name}"
        }
      }
    }]
  })
}

resource "aws_iam_role_policy" "codebuild" {
  name = "prepare-image"
  role = aws_iam_role.codebuild.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["s3:GetBucketAcl", "s3:GetBucketLocation"]
        Resource = aws_s3_bucket.artifacts.arn
      },
      {
        Effect   = "Allow"
        Action   = ["s3:GetObject", "s3:GetObjectVersion", "s3:PutObject"]
        Resource = "${aws_s3_bucket.artifacts.arn}/*"
      },
      {
        Effect   = "Allow"
        Action   = "ecr:GetAuthorizationToken"
        Resource = "*"
      },
      {
        Effect = "Allow"
        Action = [
          "ecr:BatchCheckLayerAvailability",
          "ecr:BatchGetImage",
          "ecr:CompleteLayerUpload",
          "ecr:InitiateLayerUpload",
          "ecr:PutImage",
          "ecr:UploadLayerPart"
        ]
        Resource = aws_ecr_repository.app.arn
      }
    ]
  })
}

resource "aws_iam_role" "codepipeline" {
  name = "${var.name}-codepipeline"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "codepipeline.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy" "codepipeline" {
  name = "run-pipeline"
  role = aws_iam_role.codepipeline.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["s3:GetBucketAcl", "s3:GetBucketLocation", "s3:GetBucketVersioning"]
        Resource = aws_s3_bucket.artifacts.arn
      },
      {
        Effect   = "Allow"
        Action   = ["s3:GetObject", "s3:GetObjectVersion", "s3:PutObject", "s3:PutObjectAcl"]
        Resource = "${aws_s3_bucket.artifacts.arn}/*"
      },
      {
        Effect = "Allow"
        Action = [
          "codecommit:CancelUploadArchive",
          "codecommit:GetBranch",
          "codecommit:GetCommit",
          "codecommit:GetRepository",
          "codecommit:GetUploadArchiveStatus",
          "codecommit:UploadArchive"
        ]
        Resource = aws_codecommit_repository.app.arn
      },
      {
        Effect   = "Allow"
        Action   = ["codebuild:StartBuild", "codebuild:BatchGetBuilds"]
        Resource = aws_codebuild_project.app.arn
      },
      {
        Effect   = "Allow"
        Action   = ["ecs:DescribeTaskDefinition", "ecs:RegisterTaskDefinition"]
        Resource = "*"
      },
      {
        Effect   = "Allow"
        Action   = ["ecs:DescribeServices", "ecs:UpdateService"]
        Resource = aws_ecs_service.app.id
      },
      {
        Effect   = "Allow"
        Action   = "ecs:TagResource"
        Resource = "arn:${local.partition}:ecs:${var.aws_region}:${local.account_id}:task-definition/${aws_ecs_task_definition.app.family}:*"
        Condition = {
          StringEquals = { "ecs:CreateAction" = "RegisterTaskDefinition" }
        }
      },
      {
        Effect   = "Allow"
        Action   = "iam:PassRole"
        Resource = aws_iam_role.ecs_execution.arn
        Condition = {
          StringEquals = { "iam:PassedToService" = ["ecs.amazonaws.com", "ecs-tasks.amazonaws.com"] }
        }
      }
    ]
  })
}

resource "aws_iam_role" "eventbridge" {
  name = "${var.name}-eventbridge"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "events.amazonaws.com" }
      Action    = "sts:AssumeRole"
      Condition = {
        StringEquals = { "aws:SourceAccount" = local.account_id }
        ArnEquals    = { "aws:SourceArn" = aws_cloudwatch_event_rule.codecommit.arn }
      }
    }]
  })
}

resource "aws_iam_role_policy" "eventbridge" {
  name = "start-pipeline"
  role = aws_iam_role.eventbridge.id
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "codepipeline:StartPipelineExecution"
      Resource = aws_codepipeline.app.arn
    }]
  })
}
```

### outputs.tf

```
output "codecommit_clone_url" {
  value = aws_codecommit_repository.app.clone_url_http
}

```

### providers.tf

```
terraform {
  required_providers {
    aws = {
      # https://registry.terraform.io/providers/hashicorp/aws/latest
      source  = "hashicorp/aws"
      version = "~> 6.73"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

data "aws_caller_identity" "current" {}

data "aws_partition" "current" {}

locals {
  account_id = data.aws_caller_identity.current.account_id
  partition  = data.aws_partition.current.partition
  container  = "app"
}
```

### variables.tf

```
variable "aws_region" {
  type    = string
  default = "ap-northeast-1"
}

variable "name" {
  type    = string
  default = "aspnetcore-test"
}

variable "test_client_cidr" {
  type        = string
  description = "IPv4 CIDR allowed to access the test application on TCP 8080."
}
```

### vpc.tf

```
data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }

  filter {
    name   = "default-for-az"
    values = ["true"]
  }
}

resource "aws_security_group" "app" {
  name   = var.name
  vpc_id = data.aws_vpc.default.id

  ingress {
    from_port   = 8080
    to_port     = 8080
    protocol    = "tcp"
    cidr_blocks = [var.test_client_cidr]
  }

  egress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### app/TestApp.csproj

```
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
  </PropertyGroup>
</Project>
```

### app/Program.cs

```
using Microsoft.AspNetCore.Builder;

var app = WebApplication.CreateBuilder(args).Build();

app.MapGet("/", () => "Hello from ASP.NET Core 11");
app.Run();
```

### app/Dockerfile

```
FROM mcr.microsoft.com/dotnet/sdk:11.0 AS build
WORKDIR /src
COPY TestApp.csproj .
RUN dotnet restore
COPY Program.cs .
RUN dotnet publish --no-restore -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:11.0
WORKDIR /app
COPY --from=build /app .
USER $APP_UID
EXPOSE 8080
ENTRYPOINT ["dotnet", "TestApp.dll"]
```

### app/image-tag.txt

```
1.0
```

### app/buildspec.yml

```
version: 0.2

env:
  shell: bash

phases:
  build:
    commands:
      - |
        set -euo pipefail
        tag=$(cat image-tag.txt)
        tag=${tag%$'\r'}
        if [[ ! "$tag" =~ ^[0-9]+(\.[0-9]+)+$ ]]; then
          echo 'image-tag.txt must contain a numeric version such as 1.0'
          exit 1
        fi

        image="$ECR_URI:$tag"
        aws ecr get-login-password | docker login --username AWS --password-stdin "${ECR_URI%%/*}"
        docker build -t "$image" .
        docker push "$image"

        printf '[{"name":"%s","imageUri":"%s"}]\n' "$CONTAINER_NAME" "$image" > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
```

### app/buildspec.yml.bak

```
version: 0.2

env:
  shell: bash

phases:
  build:
    commands:
      - |
        set -euo pipefail

        tag=$(<image-tag.txt)
        tag=${tag%$'\r'}
        if [[ ! "$tag" =~ ^[0-9]+(\.[0-9]+)+$ ]]; then
          echo 'image-tag.txt must contain a numeric version such as 1.0'
          exit 1
        fi

        aws ecr get-login-password | docker login --username AWS --password-stdin "${ECR_URI%%/*}"
        docker buildx build --platform linux/amd64 --provenance=false --push \
          --metadata-file /tmp/image-metadata.json --tag "$ECR_URI:$tag" .

        digest=$(jq -er '."containerimage.digest"' /tmp/image-metadata.json)
        jq -n --arg name "$CONTAINER_NAME" --arg image "$ECR_URI@$digest" \
          '[{name: $name, imageUri: $image}]' > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
```

### README.md

````
# ASP.NET Core 11 の ECS デプロイテスト

既定は東京リージョンです。インターネットへ HTTPS 接続できる既定 VPC・既定サブネットを使い、ECS Fargate で 1 タスクを起動します。アプリの TCP 8080 は `test_client_cidr` から接続できます。初回デプロイまでは Microsoft の ASP.NET Core サンプルイメージが動きます。

## 起動

Terraform を実行する AWS 認証情報と、CodeCommit への push 権限を用意します。例の IP を確認用クライアントのグローバル IPv4 に置き換えてください。

```bash
export TF_VAR_test_client_cidr='192.0.2.10/32'
terraform init
terraform plan
terraform apply
```

## CodeCommit の push をテスト

`app/image-tag.txt` に `1.0` などの番号を書きます。次の例では、必要な5ファイルを CodeCommit のリポジトリ直下に置き、AWS CLI の HTTPS 認証ヘルパーで初回 push を行います。

```bash
source_dir=$(mktemp -d)
git init -b main "$source_dir"
cp app/{Dockerfile,Program.cs,TestApp.csproj,buildspec.yml,image-tag.txt} "$source_dir/"
git -C "$source_dir" remote add origin "$(terraform output -raw codecommit_clone_url)"
git -C "$source_dir" config credential.helper '!aws codecommit credential-helper $@'
git -C "$source_dir" config credential.UseHttpPath true
git -C "$source_dir" add .
git -C "$source_dir" commit -m 'Add ASP.NET Core 11 test app'
git -C "$source_dir" push -u origin main
```

EventBridge が push されたコミットを指定して CodePipeline を起動します。CodeBuild が `docker build` と `docker push` で指定タグのイメージを ECR に登録します。ECS 標準デプロイには `imagedefinitions.json` でタグ付きのイメージ URI を渡します。

次のリリースでは CodeCommit 側の `image-tag.txt` を `1.1` などに変更し、`main` に push します。既存のテスト環境を更新する場合は、Terraform の変更を適用してから、新しい `app/buildspec.yml` を CodeCommit リポジトリの直下に反映して push します。

## 確認と削除

CodePipeline の実行履歴でデプロイを確認し、ECS コンソールで稼働タスクの Public IP を取得して `http://<Public-IP>:8080/` にアクセスします。タスクが入れ替わると IP は変わります。ECS の Circuit Breaker は起動に失敗したデプロイを検出し、直近の正常なデプロイへロールバックします。

```bash
terraform destroy
```

S3 の成果物と ECR のイメージは中身ごと削除されます。CodeBuild の CloudWatch Logs と S3 ログは無効です。
````

### .gitignore

```
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json
*.tfplan
app/bin/
app/obj/
```

### .terraform.lock.hcl

```
# This file is maintained automatically by "terraform init".
# Manual edits may be lost in future updates.

provider "registry.terraform.io/hashicorp/aws" {
  version     = "6.74.0"
  constraints = "~> 6.73"
  hashes = [
    "h1:GX7SKlV247NJ8PMuI3qvO//dcXb6UZYTXxJhLB4Yx/g=",
    "zh:0195ddb9287fe55c791d473cb8f9d4a14652d3f355790ad8ad52d76636b21b3d",
    "zh:03b01f71035a843b1e7c9b487be345a9b13cf2bd48d859ba0eb33690158b6ad5",
    "zh:07c300df46cbca514b1c77874cf1cd4c80ca661815c02b329dfd68e75d51db27",
    "zh:20f6f985d5079a0609b48c56470c93b60f9123664d1a97529e23f44835000186",
    "zh:2b273ebf95109a57a4fa07da7f4c1dba745d11cab1fcbf8c75167350f02865c6",
    "zh:2ede1946c7da024987f949000b07c274f81b387f994ab694f788721f338dd345",
    "zh:3ebc9ff8f1c5cea279869b842ae13cbe080d6366cfc2c16b87770f2be0819bc9",
    "zh:42d9fab178882caee2a2e17845c4a77220fd0a6e71abb592a160eb29d3b05da4",
    "zh:4a7a88e2f77b2c762fc197099c9bbd1982b73cd2d3f4bcbd3f433369ab696654",
    "zh:54adb2bb17ac83894464f534662277f8e3a8fd48580ef91ae163fef24f3aae61",
    "zh:60a43dc21cee60a345e5e5b96548c0dfe96412c48f98e881626ad93ba13355be",
    "zh:97b47a55644fc2ca4f53d0e277f6d8d3a3bb7279734185740580aba7de28ff29",
    "zh:9b12af85486a96aedd8d7984b0ff811a4b42e3d88dad1a3fb4c0b580d04fa425",
    "zh:9e58ab011c415054a5db9dbdc7b0a92a1761237f004307aaff840f6a814864c5",
    "zh:bfe27226aee65ce297c290ff9baf1dcb0fff5d41a28a5dcdd6f4a63b8404ac7e",
    "zh:f178adb7610193afe4aaba76ec058a0a72b04b0ccc9b1a7a420e69f7bc6a19aa",
  ]
}
```

# CI/CD 基本設計書

## 1\. 概要

- 1.1 目的
- 1.2 設計対象・適用範囲
- 1.3 前提条件・制約事項
- 1.4 機能要件・非機能要件

## 2\. システム構成設計

- 2.1 全体アーキテクチャ構成
- 2.2 AWSサービス構成
- 2.3 各サービスの役割
- 2.4 AWSアカウント・環境構成（開発・検証・本番）

## 3\. ソースコード管理設計

- 3.1 リポジトリ構成
- 3.2 ブランチ管理方式
- 3.3 マージ・レビュー方式

## 4\. パイプライン設計

- 4.1 パイプライン構成
- 4.2 ステージ・アクション構成
- 4.3 起動条件
- 4.4 実行モード・同時実行制御
- 4.5 承認方式
- 4.6 環境間のリリース方式
- 4.7 アーティファクト管理

## 5\. ビルド・テスト設計

- 5.1 ビルド環境
- 5.2 ビルド方式
- 5.3 テスト方式
- 5.4 コード品質チェック
- 5.5 コンテナイメージ作成方式
- 5.6 キャッシュ管理

## 6\. コンテナイメージ管理設計

- 6.1 ECRリポジトリ構成
- 6.2 イメージタグ管理
- 6.3 イメージの脆弱性検査
- 6.4 イメージのライフサイクル管理

## 7\. デプロイ設計

- 7.1 デプロイ対象・単位
- 7.2 デプロイ方式（Rolling Update・Blue/Green等）
- 7.3 ECSタスク定義管理
- 7.4 環境変数・設定情報管理
- 7.5 ヘルスチェック方式
- 7.6 デプロイ成功・失敗判定
- 7.7 ロールバック方式
- 7.8 サービス停止・影響の最小化

## 8\. ネットワーク設計

- 8.1 ネットワーク構成
- 8.2 サービス間通信
- 8.3 VPCエンドポイント
- 8.4 外部通信制御

## 9\. セキュリティ設計

- 9.1 ユーザーアクセス権限
- 9.2 AWSサービス実行権限
- 9.3 クロスアカウントアクセス
- 9.4 シークレット管理
- 9.5 データ暗号化
- 9.6 監査・証跡管理

## 10\. ログ・監視・通知設計

- 10.1 ログ収集・保管方式
- 10.2 監視対象・監視項目
- 10.3 異常検知方式
- 10.4 通知条件・通知方式
- 10.5 実行履歴管理

## 11\. 運用・保守設計

- 11.1 手動実行方式
- 11.2 失敗時の再実行方式
- 11.3 障害対応・復旧方式
- 11.4 CI/CD基盤の変更管理
- 11.5 IaCによる構成管理
- 11.6 バージョン管理
- 11.7 AWSサービスクォータ管理
- 11.8 コスト管理

## 12\. 設計課題・決定事項管理

- 12.1 未決定事項
- 12.2 リスク・課題
- 12.3 設計決定履歴

---

# CI/CD 基本設計書

| 項目 | 内容 |
|---|---|
| 対象 | AWS CodePipeline・ECSによるアプリケーションCI/CD |
| アプリケーション | ASP.NET Core 11（.NET 11） |
| 版数 | 0.1（レビュー用設計案） |
| 作成日 | 2026-11-29 |

本書は採用方式とその理由を定める基本設計案である。未提示の要件については設計上の仮決定とし、確定が必要な事項を第12章に集約する。リソース名、IAMポリシーの具体値、Terraformコード等は詳細設計で定義する。

## 1. 概要

### 1.1 目的

ソースコードの変更からビルド、テスト、コンテナイメージの登録、ECSへのデプロイまでを自動化し、リリース品質と再現性を確保する。

### 1.2 設計対象・適用範囲

CI/CD基盤、デプロイに必要なECS設定、関連する権限・通信・監視・運用を対象とする。アプリケーション内部設計、DB設計、ECS基盤全体の詳細設計は対象外とする。

### 1.3 前提条件・制約事項

- AWS東京リージョン（ap-northeast-1）、Linux/x86_64のECS Fargateを利用する。
- ASP.NET Core 11をKestrelで実行する。既存ECSサービスおよび初期タスク定義をIaCで準備する。
- アプリケーションは水平分散および新旧バージョンの一時的な混在に対応することを前提とする。
- アプリケーションの改修とインフラの変更は別の変更管理対象とする。

### 1.4 機能要件・非機能要件

| 区分 | 設計目標 |
|---|---|
| 機能 | コード変更検知、自動テスト、イメージ作成・登録、環境別デプロイ、承認、失敗通知 |
| 可用性 | 本番リリース時のサービス停止を原則回避する |
| 信頼性 | 品質チェック失敗時は後続デプロイを実行しない。正常版へ復旧可能とする |
| 追跡性 | コミット、イメージ、パイプライン実行、タスク定義の対応を確認可能とする |
| セキュリティ | 最小権限、秘密情報の分離、通信・保存データの保護 |
| 運用性 | 手動実行、再実行、障害調査、構成変更を管理可能とする |

## 2. システム構成設計

### 2.1 全体アーキテクチャ構成

```mermaid
flowchart TD
    DEV[開発者] --> CC[CodeCommit]
    CC --> EB[EventBridge: 変更検知]
    EB --> CP[CodePipeline: 実行制御]
    CP --> SRC[Source]
    SRC --> B[CodeBuild: Build / Test / Scan]
    B --> ECR[ECR]
    B --> S3[S3: 成果物]
    S3 --> D[Deploy: 開発]
    D --> T[Deploy: 検証]
    T --> Q[スモークテスト]
    Q --> A[手動承認]
    A --> P[Deploy: 本番]
    D --> ED[ECS 開発]
    T --> ET[ECS 検証]
    P --> EP[ECS 本番]
    ECR -. イメージ取得 .-> ED
    ECR -. イメージ取得 .-> ET
    ECR -. イメージ取得 .-> EP
    U[利用者] --> ALB[ALB / HTTPS]
    ALB --> EP
    CP -. 失敗イベント .-> N[EventBridge / SNS]
    N --> M[運用担当者]
    B -. ログ .-> CW[CloudWatch]
    EP -. ログ / メトリクス .-> CW
```

図は論理構成を示す。開発・検証環境のALB等は省略する。

### 2.2 AWSサービス構成

AWSマネージドサービスを中心とし、専用のCIサーバーは設置しない。デプロイにはCodePipelineのECS標準デプロイアクションを採用し、CodeDeployは使用しない。

### 2.3 各サービスの役割

| サービス | 役割 |
|---|---|
| CodeCommit | ソースコード管理 |
| CodePipeline | 実行順序・承認・デプロイ制御 |
| CodeBuild | テスト、ビルド、品質判定、イメージ登録 |
| ECR | コンテナイメージ保管・脆弱性検査 |
| ECS Fargate | コンテナ実行・更新 |
| ALB / ACM | HTTPS受付・負荷分散・証明書管理 |
| S3 | パイプライン成果物・リリース記録の保管 |
| EventBridge / SNS | 起動イベント・通知 |
| CloudWatch / CloudTrail | ログ・監視・操作監査 |
| IAM / KMS / Secrets Manager | 権限・暗号化・秘密情報管理 |

### 2.4 AWSアカウント・環境構成（開発・検証・本番）

初期設計は同一AWSアカウントに開発・検証・本番環境を設け、ECSクラスター、サービス、設定、実行ロールを環境別に分離する。CodePipelineとECRはアプリケーション単位で共用する。本番のアカウント分離要件は第12章で確認する。

## 3. ソースコード管理設計

### 3.1 リポジトリ構成

アプリケーション単位でプライベートリポジトリを作成する。アプリケーションコード、テストコード、Dockerfile、buildspec.ymlを同一リポジトリで管理し、Terraformコードは別リポジトリで管理する。

### 3.2 ブランチ管理方式

`main`をリリース用、`feature/*`を開発用とする。環境ごとにブランチを分けず、同じコミットから作成したイメージを順次昇格させる。

### 3.3 マージ・レビュー方式

Pull Requestによるレビューと承認を必須とし、一般開発者による`main`への直接Pushを制限する。マージ前CIは必要に応じて別途設計する。これにより未レビューの変更がリリース経路に入ることを防止する。

## 4. パイプライン設計

### 4.1 パイプライン構成

アプリケーションごとに1つのリリースパイプラインを設置する。複数アプリケーション間のリリース依存は原則設けない。

### 4.2 ステージ・アクション構成

| ステージ | アクション | 完了条件 |
|---|---|---|
| Source | CodeCommitから取得 | 対象コミットの取得成功 |
| Build | CodeBuild | ビルド・テスト・脆弱性判定成功、成果物出力 |
| Deploy-Dev | ECS標準デプロイ | 開発サービスの更新成功 |
| Deploy-Stg | ECS標準デプロイ | 検証サービスの更新成功 |
| Verify-Stg | CodeBuild | 検証環境のスモークテスト成功 |
| Approve | Manual Approval | リリース責任者の承認 |
| Deploy-Prod | ECS標準デプロイ | 本番サービスの更新成功 |

### 4.3 起動条件

`main`更新をEventBridgeで検知し、パイプラインを起動する。イベントのコミットIDをSourceのリビジョン指定に渡し、対象を固定する。ポーリングは無効とし、二重起動経路を設けない。

### 4.4 実行モード・同時実行制御

CodePipeline V2の`QUEUED`を採用する。各ステージを実行順に処理し、同一サービスへの並行デプロイを避ける。承認待ちがある場合は後続実行が滞留するため、不要な実行は本番承認前に停止する。

### 4.5 承認方式

本番のみ手動承認を必須とする。承認者は対象コミット、イメージ、テスト結果、変更内容、復旧方法を確認する。承認依頼はSNSで通知する。

### 4.6 環境間のリリース方式

Build Once, Deploy Manyを採用する。開発・検証・本番で同一のイメージを使用し、環境固有の設定はECS側で管理する。環境間で再ビルドしないことで検証済み成果物と本番成果物の差異を防ぐ。

### 4.7 アーティファクト管理

| 成果物 | 内容 |
|---|---|
| Source成果物 | 対象コミットのソース一式 |
| デプロイ成果物 | `imagedefinitions.json` |
| リリース記録 | Commit ID、イメージURI・digest、実行ID、品質判定結果 |

成果物は専用S3バケットに保存する。コンテナイメージ本体はECRで管理する。保持期間は第11章に従う。

## 5. ビルド・テスト設計

### 5.1 ビルド環境

CodeBuildのLinux/x86_64環境を利用する。Dockerによるビルドに必要な実行設定を有効化し、特権モードは対象ビルドプロジェクトのみに許可する。スモークテスト用プロジェクトとは分離する。

### 5.2 ビルド方式

`buildspec.yml`で依存関係復元、コンパイル、テスト、イメージ作成、ECR登録、脆弱性判定、成果物出力を管理する。失敗時は非ゼロ終了とし、後続ステージへ進まない。

### 5.3 テスト方式

| テスト | 実施時点 | 判定 |
|---|---|---|
| 単体テスト（`dotnet test`） | イメージ登録前 | 全テスト成功 |
| スモークテスト | 検証環境デプロイ後 | ヘルスエンドポイントと代表的なAPIの応答が期待値を満たす |

テスト仕様・カバレッジ基準はアプリケーション担当と合意する。

### 5.4 コード品質チェック

`dotnet format --verify-no-changes`および.NETアナライザーを利用する。判定対象のルールと重大度はリポジトリ内の設定で統一し、基準違反時はビルドを失敗とする。

### 5.5 コンテナイメージ作成方式

マルチステージビルドを採用し、SDKと実行環境を分離する。

| 項目 | 採用方式 |
|---|---|
| ビルド用イメージ | `mcr.microsoft.com/dotnet/sdk:11.0` 系列 |
| 実行用イメージ | `mcr.microsoft.com/dotnet/aspnet:11.0` 系列 |
| 発行方式 | `dotnet publish -c Release`（framework-dependent） |
| 実行方式 | Kestrel、非rootユーザー、HTTP 8080 |

ベースイメージは承認済みのdigestで固定し、セキュリティ更新時に変更する。実行イメージには発行済みファイルのみ含める。待受ポートは明示設定する。

### 5.6 キャッシュ管理

初期構成ではCodeBuildの追加キャッシュを使用しない。ビルド時間や費用に問題がある場合、NuGetキャッシュやDockerレイヤーキャッシュを評価する。

## 6. コンテナイメージ管理設計

### 6.1 ECRリポジトリ構成

アプリケーション単位でプライベートECRリポジトリを設置する。環境間で共有し、Push権限はCI用ロールに限定する。

### 6.2 イメージタグ管理

完全なCommit IDをタグとし、`CODEBUILD_RESOLVED_SOURCE_VERSION`から自動生成する。タグは変更不可（`IMMUTABLE`）とし、`latest`は使用しない。デプロイ成果物にはdigest付きURIを記録し、対象イメージを一意に固定する。

同一コミットの再実行時は既存イメージを確認し、テスト・脆弱性判定を再実施して再利用する。依存関係やベースイメージを更新して再ビルドする場合は、変更をコミットして新規タグを発行する。

### 6.3 イメージの脆弱性検査

ECRの拡張スキャン（Amazon Inspector）を採用する。.NET依存関係を含む検出結果をCodeBuildで確認し、初期基準としてCriticalまたはHighの検出時はデプロイを停止する。結果が取得できない場合も失敗扱いとする。例外は責任者の承認と期限を必要とする。登録後に発見された脆弱性は運用担当へ通知する。

### 6.4 イメージのライフサイクル管理

稼働中および復旧対象のイメージを保護し、それ以外の不要イメージを削除する。ECRライフサイクルポリシーはECSの参照状態を自動判定しないため、使用中イメージを一律の件数・日数で削除しない。保護対象を識別するルールまたは参照確認付き削除手順を定める。

## 7. デプロイ設計

### 7.1 デプロイ対象・単位

1アプリケーションにつき1 ECSサービスを基本とし、対象コンテナのイメージを更新する。デプロイ先クラスター・サービス・コンテナ名は環境ごとに明示する。

### 7.2 デプロイ方式（Rolling Update・Blue/Green等）

ECS Rolling Updateを採用する。Blue/Green等に必要な追加構成を避けながら、新旧タスクを順次切り替えられるためである。トラフィックの段階的切替や即時復旧が必須となる場合は再検討する。

### 7.3 ECSタスク定義管理

CodeBuildが作成する`imagedefinitions.json`にコンテナ名とイメージURIを設定する。ECS標準デプロイアクションは、サービスが現在使用しているタスク定義を基に、対象イメージを差し替えた新リビジョンを登録し、サービスを更新する。[1]

CPU、メモリ、ポート、ロール等の変更はTerraformで管理する。Terraformの適用によってCI/CDが更新したイメージが意図せず旧版へ戻らないよう、第11.5節の責任分界に従う。

### 7.4 環境変数・設定情報管理

環境差分はECSタスク定義の環境変数で管理する。ASP.NET Coreの実行環境には`ASPNETCORE_ENVIRONMENT`を設定し、秘密情報は第9.4節に従う。環境固有の設定をイメージに埋め込まない。

### 7.5 ヘルスチェック方式

ALBターゲットグループおよびECSコンテナヘルスチェックからHTTP 8080の`/health`を確認する。ASP.NET Core側でエンドポイントを実装し、コンテナ内チェックには実行イメージで利用可能なプローブ手段を用意する。起動時間、タイムアウト、失敗閾値は実測値を基に設定する。

### 7.6 デプロイ成功・失敗判定

ECS標準デプロイアクションのサービス安定化判定を利用する。加えて検証環境では第5.3節のテストを実施する。本番はデプロイ後にALBの異常応答率と正常ターゲット数を監視する。インフラ上の正常判定だけで業務機能の正常性を保証できないことに留意する。

### 7.7 ロールバック方式

ECS Deployment Circuit Breakerと自動ロールバックを有効化し、更新失敗時は直近の完了済みデプロイへ復旧する。[2] デプロイ完了後に不具合を検知した場合は、承認済みの正常版タスク定義を指定して手動復旧する。復旧後は実際の稼働版とヘルスを確認する。DB等の外部状態は自動復元されない。

### 7.8 サービス停止・影響の最小化

本番は異なるAZに最低2タスクを配置し、更新中の正常タスク数を維持する。初期方針は`minimumHealthyPercent = 100`、`maximumPercent = 200`とする。新旧タスク混在に対応し、ALBの接続ドレインとASP.NET Coreの正常終了を調整する。追加タスク用のIP・クォータを確保する。

## 8. ネットワーク設計

### 8.1 ネットワーク構成

インターネット向けALBをPublic Subnet、ECS Fargateを複数AZのPrivate Subnetに配置する。ECSタスクにPublic IPを割り当てない。ビルド用CodeBuildは初期構成ではVPCに接続せず、内部テスト用CodeBuildは対象VPCに接続する。

### 8.2 サービス間通信

| 通信経路 | 方針 |
|---|---|
| 利用者 → ALB | HTTPS 443（ACM証明書） |
| ALB → ECS | HTTP 8080、ALBのSGからのみ許可 |
| ECS → ECR / S3 / CloudWatch Logs等 | HTTPS 443、VPCエンドポイント経由 |
| CodeBuild → MCR / NuGet / AWS API | HTTPS 443、ビルド環境から接続 |
| 検証用CodeBuild → 検証ALB | 対象エンドポイントに必要な通信のみ許可 |

内部区間の暗号化が必要な場合はALBからECSへのHTTPS化を検討する。

### 8.3 VPCエンドポイント

ECSの外部通信をAWSサービスに限定できる前提で、ECR API、ECR DKR、CloudWatch Logs、Secrets ManagerのInterface EndpointとS3 Gateway Endpointを利用する。Private DNSとエンドポイントのSG・ポリシーを設定する。追加サービスは必要時のみ設ける。

### 8.4 外部通信制御

ECSからインターネットへの直接通信は原則不要とし、NAT Gatewayは初期構成に含めない。外部API連携などが必要な場合は通信先と経路を追加設計する。MCR・NuGetへのアクセスはビルド側で行う。

## 9. セキュリティ設計

### 9.1 ユーザーアクセス権限

IAM Identity Center等の一時認証情報を利用し、個人に長期アクセスキーを原則発行しない。権限は担当ごとに分離する。

| 担当 | 権限方針 |
|---|---|
| 開発者 | 自担当リポジトリの操作、CI/CD実行結果の参照 |
| リリース責任者 | 本番承認、対象実行の参照 |
| 運用担当 | 監視、再実行、停止、承認済み復旧操作 |
| 基盤管理者 | IaCによる基盤構成・権限変更 |

### 9.2 AWSサービス実行権限

| ロール | 必要な権限の範囲 |
|---|---|
| EventBridge | 対象パイプラインの起動 |
| CodePipeline | ソース取得、CodeBuild起動、S3成果物、ECS更新、限定された`iam:PassRole`、承認通知 |
| CodeBuild（ビルド） | S3入出力、対象ECRへのPush/Pull、検査結果参照、ログ出力 |
| CodeBuild（検証） | テストに必要な通信、S3成果物、ログ出力、VPC接続に必要な権限 |
| ECS Task Execution Role | イメージ取得、ログ出力、起動時の秘密情報取得 |
| ECS Task Role | アプリケーションが使用するAWS APIのみ |

必要に応じてKMS利用権限を付与する。リソース単位で制限できないAPIはAWSの仕様に従い、条件キー等で補完する。

### 9.3 クロスアカウントアクセス

初期構成では使用しない。アカウント分離時にはAssumeRole、S3/KMSのクロスアカウント権限、ECRリポジトリポリシーを追加設計する。

### 9.4 シークレット管理

DB認証情報・APIキー等はSecrets Managerに保存し、ECSタスクへの注入またはアプリケーションからの取得を採用する。ソース、Dockerfile、イメージ、平文環境変数の定義、ログに秘密値を記載しない。起動時注入方式では更新後にタスクを再起動する。

### 9.5 データ暗号化

S3成果物とECRはKMSによる保存時暗号化を採用し、通信は原則TLSを使用する。ALB以降の通信は第8.2節に従う。S3のパブリックアクセスは遮断する。

### 9.6 監査・証跡管理

CloudTrailでAWS API操作を記録し、CodeCommitの変更履歴、CodePipelineの実行・承認履歴と合わせて確認する。証跡の削除・設定変更は基盤管理者等に限定する。

## 10. ログ・監視・通知設計

### 10.1 ログ収集・保管方式

CodeBuildログとECSの標準出力・標準エラーをCloudWatch Logsへ出力する。ロググループはアプリケーションおよび環境単位で分離する。ASP.NET Coreのログはコンソールへ構造化出力し、秘密情報を除外する。

### 10.2 監視対象・監視項目

| 対象 | 監視項目 |
|---|---|
| CodePipeline | 実行結果、実行時間、承認待ち |
| CodeBuild | ビルド結果、実行時間 |
| ECS | デプロイ失敗、稼働タスク数、CPU・メモリ使用率 |
| ALB | 正常ターゲット数、HTTP 5xx、応答時間 |
| ECR / Inspector | イメージ脆弱性 |

### 10.3 異常検知方式

CI/CDの状態変化はEventBridge、ECS・ALBのメトリクス異常はCloudWatch Alarmで検知する。閾値はサービスの通常負荷、可用性目標、試験結果に基づいて決定する。

### 10.4 通知条件・通知方式

| 条件 | 通知先 |
|---|---|
| CodePipeline実行 `FAILED` | CI/CD運用担当 |
| 本番承認待ち | リリース責任者 |
| ECS・ALBのサービス異常 | サービス運用担当 |
| 新規の重大な脆弱性 | セキュリティ・運用担当 |

SNSメール通知を採用する。CodeBuild失敗はパイプライン失敗通知に集約し、同じ原因による二重通知経路を作らない。ただしEventBridge/SNSの配送自体は重複する可能性がある。通知には環境、対象、実行ID、発生時刻、調査先を含める。

### 10.5 実行履歴管理

CodePipeline実行履歴を起点として、CodeBuildのログ、コミット、イメージdigest、タスク定義リビジョンを関連付ける。実行履歴だけに依存せず、復旧に必要なリリース記録をS3に保管する。

## 11. 運用・保守設計

### 11.1 手動実行方式

運用担当はAWSコンソールまたはCLIから対象コミットを指定して実行する。本番承認を省略しない。実行者と実行理由を変更記録に残す。

### 11.2 失敗時の再実行方式

一時的な障害は失敗ステージを再実行する。コード不具合は修正コミットを作成し、新規実行する。古い実行を再開する場合は現在の稼働版を確認し、意図しないバージョン降格を防止する。

### 11.3 障害対応・復旧方式

実行履歴から失敗箇所を特定し、原因に応じて修正、再実行、または第7.7節の復旧を行う。障害対応中は後続リリースを停止し、サービス正常性と稼働イメージの確認後に再開する。

### 11.4 CI/CD基盤の変更管理

パイプライン、ビルド環境、権限等の変更はレビューと検証を経て適用する。実行中の変更は避け、緊急変更後はIaCへ反映する。

### 11.5 IaCによる構成管理

TerraformでAWSリソースを管理する。Stateはアクセス制御・暗号化・バージョニング・ロックを備えたリモートバックエンドで環境別に管理する。

| 管理対象 | 更新主体 |
|---|---|
| AWSリソース・タスク定義の構成 | Terraform |
| イメージ・デプロイ時のタスク定義リビジョン・ECSサービスの稼働リビジョン | CI/CD |

ECSサービスの`task_definition`についてはTerraformによる通常の差分適用対象から除外する方針とする（例：`ignore_changes`）。そのため、タスク定義の構成変更時は最新の稼働イメージを引き継いだ新リビジョンを登録し、承認済みの構成変更手順でサービスへ反映する。反映結果と次回CI/CDの参照元を確認する。

### 11.6 バージョン管理

.NET 11はSTSであり、サポート終了日は2028年11月14日である（2026年11月時点）。[3] SDK・実行イメージ・Terraform Provider等のバージョンを管理し、セキュリティ更新と次期バージョン移行を計画する。

### 11.7 AWSサービスクォータ管理

CodeBuildの同時実行、CodePipelineの実行数、Fargate vCPU、Subnetの空きIP、ECRの容量・API制限等を確認する。通常稼働に加え、Rolling Update時の追加タスクを考慮する。

### 11.8 コスト管理

主な費用対象はCodePipeline V2のアクション実行、CodeBuild実行時間、Fargate、ALB、ECR・Inspector、S3、CloudWatch、VPCエンドポイントとする。AWS Budgetsで予算超過を監視する。初期保持方針は以下のとおりとし、監査要件に応じて確定する。

| 対象 | 保持方針（仮） |
|---|---|
| CloudWatch Logs | 90日 |
| S3ビルド成果物 | 90日（進行中・復旧に必要なものは保護） |
| リリース記録・CloudTrail証跡 | 1年 |
| ECR | 稼働中イメージと直近10件の正常リリースを最低限保護。不要イメージは30日経過後に削除候補とする |

## 12. 設計課題・決定事項管理

### 12.1 未決定事項

| ID | 確認事項 | 仮方針・確認内容 |
|---|---|---|
| Q-01 | 環境・アカウント構成 | 3環境・同一アカウント。本番分離の要否 |
| Q-02 | 可用性・復旧目標 | 停止許容時間、RTO/RPO、リリース頻度、必要タスク数 |
| Q-03 | 承認・運用体制 | 承認者、通知先、対応時間、緊急時の権限 |
| Q-04 | 品質基準 | テスト対象、カバレッジ、脆弱性例外、スモークテスト仕様 |
| Q-05 | アプリケーション制約 | DBマイグレーション、セッション、Data Protection鍵共有、外部API、ヘルスチェック仕様 |
| Q-06 | セキュリティ・接続要件 | ドメイン、公開範囲、内部TLS、鍵管理、監査保持期間 |
| Q-07 | 性能・費用 | ビルド時間、CPU/メモリ、監視閾値、月額予算、保持期間 |
| Q-08 | 基盤変更との連携 | タスク定義変更時の手順、排他制御、TerraformとCI/CDの反映試験 |

### 12.2 リスク・課題

| リスク | 対応方針 |
|---|---|
| 新旧バージョン混在による不整合 | DB・APIの後方互換性を確保し、必要な移行は別途設計する |
| 稼働・復旧用イメージの削除 | 第6.4節の保護方式を検証する |
| Terraformによる旧イメージへの戻り | 第11.5節の責任分界と排他手順を検証する |
| ロールバックが業務データを復元できない | DB変更を伴うリリースの復旧手順を別途定義する |
| 外部依存・STS終了によるビルドや運用の継続性低下 | 依存バージョンを管理し、計画的な更新を実施する |
| 承認待ち・重複イベントによる滞留 | 実行状況を監視し、不要実行を停止する |

### 12.3 設計決定履歴

| ID | 設計項目 | 仮決定 | 参照先 |
|---|---|---|---|
| D-01 | ソース管理 | CodeCommit・mainベース | 第3章 |
| D-02 | リリース制御 | V2・QUEUED・本番承認 | 第4章 |
| D-03 | 成果物管理 | Commit ID・IMMUTABLE・同一イメージ昇格 | 第4・6章 |
| D-04 | デプロイ | ECS標準・Rolling Update・Circuit Breaker | 第7章 |
| D-05 | ネットワーク | Fargate Private Subnet・VPCエンドポイント | 第8章 |
| D-06 | 構成管理 | TerraformとCI/CDの更新責任を分離 | 第11章 |

正式な決定は要件確認とレビュー後に承認者・承認日を記録する。

## 参考資料

AWSおよびMicrosoftの公式資料（確認日：2026-11-29）。

- [1] [AWS CodePipeline：Amazon ECS デプロイアクションリファレンス](https://docs.aws.amazon.com/ja_jp/codepipeline/latest/userguide/action-reference-ECS.html)
- [2] [Amazon ECS：Deployment Circuit Breaker](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html)
- [3] [Microsoft：.NET サポートポリシー](https://dotnet.microsoft.com/ja-jp/platform/support/policy)
- [AWS CodePipeline：CodeCommit ソースアクション](https://docs.aws.amazon.com/ja_jp/codepipeline/latest/userguide/action-reference-CodeCommit.html)
- [AWS CodePipeline：実行モード](https://docs.aws.amazon.com/ja_jp/codepipeline/latest/userguide/execution-modes.html)
- [AWS CodeBuild：環境変数](https://docs.aws.amazon.com/ja_jp/codebuild/latest/userguide/build-env-ref-env-vars.html)
- [AWS ECR：イメージタグの変更防止](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html)
- [AWS ECR：ライフサイクルポリシー](https://docs.aws.amazon.com/AmazonECR/latest/userguide/LifecyclePolicies.html)
- [AWS CodePipeline：イベント監視](https://docs.aws.amazon.com/ja_jp/codepipeline/latest/userguide/detect-state-changes-cloudwatch-events.html)
- [Microsoft：ASP.NET Core コンテナの既定ポート](https://learn.microsoft.com/en-us/dotnet/core/compatibility/containers/8.0/aspnet-port)
- 
