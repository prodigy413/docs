### buildspec_apply.yml

```
version: "0.2"

env:
  variables:
    TF_IN_AUTOMATION: "true"

phases:
  build:
    commands:
      - cd ${CODEBUILD_SRC_DIR}/environments/${ENV}
      - terraform init -input=false -no-color
      - terraform apply -input=false -auto-approve -no-color
```

### buildspec_lint.yml

```
version: "0.2"

env:
  variables:
    TF_IN_AUTOMATION: "true"
    TFLINT_VERSION: v0.66.0

phases:
  install:
    commands:
      # https://github.com/terraform-linters/tflint/releases/expanded_assets/v0.64.0
      - |
        set -eu
        cd "$(mktemp -d)"
        wget -q "https://github.com/terraform-linters/tflint/releases/download/${TFLINT_VERSION}/tflint_linux_amd64.zip"
        unzip -q tflint_linux_amd64.zip tflint -d /usr/local/bin
  build:
    commands:
      - cd "${CODEBUILD_SRC_DIR}"
      - terraform fmt -check -diff -recursive -no-color
      - |
        set -eux
        for env in v nec lt stg prd; do
          echo "===== Checking ${env} ====="
          cd "${CODEBUILD_SRC_DIR}/environments/${env}"
          terraform init -backend=false -input=false -no-color
          terraform validate -no-color
          tflint --init
          tflint
        done
```

### buildspec_plan.yml

```
version: "0.2"

env:
  variables:
    TF_IN_AUTOMATION: "true"

phases:
  build:
    commands:
      - cd ${CODEBUILD_SRC_DIR}/environments/${ENV}
      - terraform init -input=false -no-color
      - terraform validate -no-color
      - terraform plan -input=false -no-color
```

### cloudwatch_logs.tf

```
resource "aws_cloudwatch_log_group" "logs" {
  name              = "/aws/codebuild/${local.repository_name}"
  retention_in_days = 30
}
```

### codebuild.tf

```
##############################
# CodeBuild (Plan/Dev)
##############################
resource "aws_codebuild_project" "plan_dev" {
  name         = local.dev_plan_build_name
  service_role = aws_iam_role.build_dev.arn

  artifacts {
    type = "CODEPIPELINE"
  }

  environment {
    compute_type = "BUILD_GENERAL1_SMALL"
    image        = "public.ecr.aws/hashicorp/terraform:1.17.3"
    type         = "LINUX_CONTAINER"
  }

  source {
    type      = "CODEPIPELINE"
    buildspec = file("${path.module}/buildspec_plan.yml")
  }

  logs_config {
    cloudwatch_logs {
      status      = "ENABLED"
      group_name  = aws_cloudwatch_log_group.logs.name
      stream_name = "dev-plan"
    }
  }

  depends_on = [
    aws_iam_role.build_dev,
    aws_s3_bucket_versioning.state,
  ]
}

##############################
# CodeBuild (Apply/Dev)
##############################
resource "aws_codebuild_project" "apply_dev" {
  name         = local.dev_apply_build_name
  service_role = aws_iam_role.build_dev.arn

  artifacts {
    type = "CODEPIPELINE"
  }

  environment {
    compute_type = "BUILD_GENERAL1_SMALL"
    image        = "public.ecr.aws/hashicorp/terraform:1.17.3"
    type         = "LINUX_CONTAINER"
  }

  source {
    type      = "CODEPIPELINE"
    buildspec = file("${path.module}/buildspec_apply.yml")
  }

  logs_config {
    cloudwatch_logs {
      status      = "ENABLED"
      group_name  = aws_cloudwatch_log_group.logs.name
      stream_name = "dev-apply"
    }
  }

  depends_on = [
    aws_iam_role.build_dev,
    aws_s3_bucket_versioning.state,
  ]
}

##############################
# CodeBuild (Plan/Stg)
##############################
resource "aws_codebuild_project" "plan_stg" {
  name         = local.stg_plan_build_name
  service_role = aws_iam_role.build_stg.arn

  artifacts {
    type = "CODEPIPELINE"
  }

  environment {
    compute_type = "BUILD_GENERAL1_SMALL"
    image        = "public.ecr.aws/hashicorp/terraform:1.17.3"
    type         = "LINUX_CONTAINER"
  }

  source {
    type      = "CODEPIPELINE"
    buildspec = file("${path.module}/buildspec_plan.yml")
  }

  logs_config {
    cloudwatch_logs {
      status      = "ENABLED"
      group_name  = aws_cloudwatch_log_group.logs.name
      stream_name = "stg-plan"
    }
  }

  depends_on = [
    aws_iam_role.build_stg,
    aws_s3_bucket_versioning.state,
  ]
}

##############################
# CodeBuild (Apply/Stg)
##############################
resource "aws_codebuild_project" "apply_stg" {
  name         = local.stg_apply_build_name
  service_role = aws_iam_role.build_stg.arn

  artifacts {
    type = "CODEPIPELINE"
  }

  environment {
    compute_type = "BUILD_GENERAL1_SMALL"
    image        = "public.ecr.aws/hashicorp/terraform:1.17.3"
    type         = "LINUX_CONTAINER"
  }

  source {
    type      = "CODEPIPELINE"
    buildspec = file("${path.module}/buildspec_apply.yml")
  }

  logs_config {
    cloudwatch_logs {
      status      = "ENABLED"
      group_name  = aws_cloudwatch_log_group.logs.name
      stream_name = "stg-apply"
    }
  }

  depends_on = [
    aws_iam_role.build_stg,
    aws_s3_bucket_versioning.state,
  ]
}

##############################
# CodeBuild (Plan/Prd)
##############################
resource "aws_codebuild_project" "plan_prd" {
  name         = local.prd_plan_build_name
  service_role = aws_iam_role.build_prd.arn

  artifacts {
    type = "CODEPIPELINE"
  }

  environment {
    compute_type = "BUILD_GENERAL1_SMALL"
    image        = "public.ecr.aws/hashicorp/terraform:1.17.3"
    type         = "LINUX_CONTAINER"
  }

  source {
    type      = "CODEPIPELINE"
    buildspec = file("${path.module}/buildspec_plan.yml")
  }

  logs_config {
    cloudwatch_logs {
      status      = "ENABLED"
      group_name  = aws_cloudwatch_log_group.logs.name
      stream_name = "prd-plan"
    }
  }

  depends_on = [
    aws_iam_role.build_prd,
    aws_s3_bucket_versioning.state,
  ]
}

##############################
# CodeBuild (Apply/Prd)
##############################
resource "aws_codebuild_project" "apply_prd" {
  name         = local.prd_apply_build_name
  service_role = aws_iam_role.build_prd.arn

  artifacts {
    type = "CODEPIPELINE"
  }

  environment {
    compute_type = "BUILD_GENERAL1_SMALL"
    image        = "public.ecr.aws/hashicorp/terraform:1.17.3"
    type         = "LINUX_CONTAINER"
  }

  source {
    type      = "CODEPIPELINE"
    buildspec = file("${path.module}/buildspec_apply.yml")
  }

  logs_config {
    cloudwatch_logs {
      status      = "ENABLED"
      group_name  = aws_cloudwatch_log_group.logs.name
      stream_name = "prd-apply"
    }
  }

  depends_on = [
    aws_iam_role.build_prd,
    aws_s3_bucket_versioning.state,
  ]
}
```

### codecommit.tf

```
resource "aws_codecommit_repository" "repo" {
  repository_name = local.repository_name
}

output "repository_clone_url" {
  value = aws_codecommit_repository.repo.clone_url_http
}
```

### codepipeline.tf

```
##############################
# CodePipeline (nec)
##############################
resource "aws_codepipeline" "pipeline_nec" {
  name           = local.nec_pipeline_name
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
      name             = "Source"
      category         = "Source"
      owner            = "AWS"
      provider         = "CodeCommit"
      version          = "1"
      output_artifacts = ["SourceArtifact"]

      configuration = {
        RepositoryName       = aws_codecommit_repository.repo.repository_name
        BranchName           = local.nec_branch_name
        PollForSourceChanges = "false"
        OutputArtifactFormat = "CODE_ZIP"
      }
    }
  }

  stage {
    name = "Plan"

    action {
      name            = "Plan"
      category        = "Build"
      owner           = "AWS"
      provider        = "CodeBuild"
      version         = "1"
      input_artifacts = ["SourceArtifact"]

      configuration = {
        ProjectName = aws_codebuild_project.plan_dev.name

        EnvironmentVariables = jsonencode([
          {
            name  = "ENV"
            value = "nec"
            type  = "PLAINTEXT"
          }
        ])
      }
    }
  }

  stage {
    name = "Apply"

    action {
      name            = "Apply"
      category        = "Build"
      owner           = "AWS"
      provider        = "CodeBuild"
      version         = "1"
      input_artifacts = ["SourceArtifact"]

      configuration = {
        ProjectName = aws_codebuild_project.apply_dev.name

        EnvironmentVariables = jsonencode([
          {
            name  = "ENV"
            value = "nec"
            type  = "PLAINTEXT"
          }
        ])
      }
    }
  }

  depends_on = [
    aws_codebuild_project.plan_dev,
    aws_codebuild_project.apply_dev
  ]
}

##############################
# CodePipeline (v)
##############################
resource "aws_codepipeline" "pipeline_v" {
  name           = local.v_pipeline_name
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
      name             = "Source"
      category         = "Source"
      owner            = "AWS"
      provider         = "CodeCommit"
      version          = "1"
      output_artifacts = ["SourceArtifact"]

      configuration = {
        RepositoryName       = aws_codecommit_repository.repo.repository_name
        BranchName           = local.v_branch_name
        PollForSourceChanges = "false"
        OutputArtifactFormat = "CODE_ZIP"
      }
    }
  }

  stage {
    name = "Plan"

    action {
      name            = "Plan"
      category        = "Build"
      owner           = "AWS"
      provider        = "CodeBuild"
      version         = "1"
      input_artifacts = ["SourceArtifact"]

      configuration = {
        ProjectName = aws_codebuild_project.plan_dev.name

        EnvironmentVariables = jsonencode([
          {
            name  = "ENV"
            value = "v"
            type  = "PLAINTEXT"
          }
        ])
      }
    }
  }

  stage {
    name = "Apply"

    action {
      name            = "Apply"
      category        = "Build"
      owner           = "AWS"
      provider        = "CodeBuild"
      version         = "1"
      input_artifacts = ["SourceArtifact"]

      configuration = {
        ProjectName = aws_codebuild_project.apply_dev.name

        EnvironmentVariables = jsonencode([
          {
            name  = "ENV"
            value = "v"
            type  = "PLAINTEXT"
          }
        ])
      }
    }
  }

  depends_on = [
    aws_codebuild_project.plan_dev,
    aws_codebuild_project.apply_dev
  ]
}

##############################
# CodePipeline (lt)
##############################
resource "aws_codepipeline" "pipeline_lt" {
  name           = local.lt_pipeline_name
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
      name             = "Source"
      category         = "Source"
      owner            = "AWS"
      provider         = "CodeCommit"
      version          = "1"
      output_artifacts = ["SourceArtifact"]

      configuration = {
        RepositoryName       = aws_codecommit_repository.repo.repository_name
        BranchName           = local.lt_branch_name
        PollForSourceChanges = "false"
        OutputArtifactFormat = "CODE_ZIP"
      }
    }
  }

  stage {
    name = "Plan"

    action {
      name            = "Plan"
      category        = "Build"
      owner           = "AWS"
      provider        = "CodeBuild"
      version         = "1"
      input_artifacts = ["SourceArtifact"]

      configuration = {
        ProjectName = aws_codebuild_project.plan_stg.name

        EnvironmentVariables = jsonencode([
          {
            name  = "ENV"
            value = "lt"
            type  = "PLAINTEXT"
          }
        ])
      }
    }
  }

  stage {
    name = "Apply"

    action {
      name            = "Apply"
      category        = "Build"
      owner           = "AWS"
      provider        = "CodeBuild"
      version         = "1"
      input_artifacts = ["SourceArtifact"]

      configuration = {
        ProjectName = aws_codebuild_project.apply_stg.name

        EnvironmentVariables = jsonencode([
          {
            name  = "ENV"
            value = "lt"
            type  = "PLAINTEXT"
          }
        ])
      }
    }
  }

  depends_on = [
    aws_codebuild_project.plan_stg,
    aws_codebuild_project.apply_stg
  ]
}

##############################
# CodePipeline (stg)
##############################
resource "aws_codepipeline" "pipeline_stg" {
  name           = local.stg_pipeline_name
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
      name             = "Source"
      category         = "Source"
      owner            = "AWS"
      provider         = "CodeCommit"
      version          = "1"
      output_artifacts = ["SourceArtifact"]

      configuration = {
        RepositoryName       = aws_codecommit_repository.repo.repository_name
        BranchName           = local.stg_branch_name
        PollForSourceChanges = "false"
        OutputArtifactFormat = "CODE_ZIP"
      }
    }
  }

  stage {
    name = "Plan"

    action {
      name            = "Plan"
      category        = "Build"
      owner           = "AWS"
      provider        = "CodeBuild"
      version         = "1"
      input_artifacts = ["SourceArtifact"]

      configuration = {
        ProjectName = aws_codebuild_project.plan_stg.name

        EnvironmentVariables = jsonencode([
          {
            name  = "ENV"
            value = "stg"
            type  = "PLAINTEXT"
          }
        ])
      }
    }
  }

  stage {
    name = "Apply"

    action {
      name            = "Apply"
      category        = "Build"
      owner           = "AWS"
      provider        = "CodeBuild"
      version         = "1"
      input_artifacts = ["SourceArtifact"]

      configuration = {
        ProjectName = aws_codebuild_project.apply_stg.name

        EnvironmentVariables = jsonencode([
          {
            name  = "ENV"
            value = "stg"
            type  = "PLAINTEXT"
          }
        ])
      }
    }
  }

  depends_on = [
    aws_codebuild_project.plan_stg,
    aws_codebuild_project.apply_stg,
  ]
}

##############################
# CodePipeline (prd)
##############################
resource "aws_codepipeline" "pipeline_prd" {
  name           = local.prd_pipeline_name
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
      name             = "Source"
      category         = "Source"
      owner            = "AWS"
      provider         = "CodeCommit"
      version          = "1"
      output_artifacts = ["SourceArtifact"]

      configuration = {
        RepositoryName       = aws_codecommit_repository.repo.repository_name
        BranchName           = local.prd_branch_name
        PollForSourceChanges = "false"
        OutputArtifactFormat = "CODE_ZIP"
      }
    }
  }

  stage {
    name = "Plan"

    action {
      name            = "Plan"
      category        = "Build"
      owner           = "AWS"
      provider        = "CodeBuild"
      version         = "1"
      input_artifacts = ["SourceArtifact"]

      configuration = {
        ProjectName = aws_codebuild_project.plan_prd.name

        EnvironmentVariables = jsonencode([
          {
            name  = "ENV"
            value = "prd"
            type  = "PLAINTEXT"
          }
        ])
      }
    }
  }

  stage {
    name = "Approval1"

    action {
      name     = "Approve1"
      category = "Approval"
      owner    = "AWS"
      provider = "Manual"
      version  = "1"

      configuration = {
        NotificationArn = aws_sns_topic.approval_1.arn
        #CustomData      = "Terraform Plan のログを確認してください。\n問題がなければ、CodePipeline コンソールで承認してください。"
      }
    }
  }

  stage {
    name = "Approval2"

    action {
      name     = "Approve2"
      category = "Approval"
      owner    = "AWS"
      provider = "Manual"
      version  = "1"

      configuration = {
        NotificationArn = aws_sns_topic.approval_2.arn
        #CustomData      = "Terraform Plan のログを確認してください。\n問題がなければ、CodePipeline コンソールで承認してください。"
      }
    }
  }

  stage {
    name = "Approval3"

    action {
      name     = "Approve3"
      category = "Approval"
      owner    = "AWS"
      provider = "Manual"
      version  = "1"

      configuration = {
        NotificationArn = aws_sns_topic.approval_3.arn
        #CustomData      = "Terraform Plan のログを確認してください。\n問題がなければ、CodePipeline コンソールで承認してください。"
      }
    }
  }

  stage {
    name = "Apply"

    action {
      name            = "Apply"
      category        = "Build"
      owner           = "AWS"
      provider        = "CodeBuild"
      version         = "1"
      input_artifacts = ["SourceArtifact"]

      configuration = {
        ProjectName = aws_codebuild_project.apply_prd.name

        EnvironmentVariables = jsonencode([
          {
            name  = "ENV"
            value = "prd"
            type  = "PLAINTEXT"
          }
        ])
      }
    }
  }

  depends_on = [
    aws_codebuild_project.plan_prd,
    aws_codebuild_project.apply_prd
  ]
}
```

### commands.md

````
```
${REGION}/environments/${ENV}
ap-northeast-1/environments/dev/test.tf
obi
obi@test.local
```
````

### eventbridge.tf

```
##############################
# EventBridge (nec)
##############################
resource "aws_cloudwatch_event_rule" "nec" {
  name = local.nec_event_rule_name

  event_pattern = jsonencode({
    source        = ["aws.codecommit"]
    "detail-type" = ["CodeCommit Repository State Change"]
    resources     = [aws_codecommit_repository.repo.arn]
    detail = {
      event         = ["referenceCreated", "referenceUpdated"]
      referenceType = ["branch"]
      referenceName = [local.nec_branch_name]
    }
  })
}

resource "aws_cloudwatch_event_target" "nec" {
  rule     = aws_cloudwatch_event_rule.nec.name
  arn      = aws_codepipeline.pipeline_nec.arn
  role_arn = aws_iam_role.event_rule_dev.arn

  input_transformer {
    input_paths = {
      commit = "$.detail.commitId"
    }
    input_template = <<-JSON
      {
        "sourceRevisions": [
          {
            "actionName": "Source",
            "revisionType": "COMMIT_ID",
            "revisionValue": "<commit>"
          }
        ]
      }
    JSON
  }

  depends_on = [aws_iam_role_policy.event_rule_dev]
}

##############################
# EventBridge (v)
##############################
resource "aws_cloudwatch_event_rule" "v" {
  name = local.v_event_rule_name

  event_pattern = jsonencode({
    source        = ["aws.codecommit"]
    "detail-type" = ["CodeCommit Repository State Change"]
    resources     = [aws_codecommit_repository.repo.arn]
    detail = {
      event         = ["referenceCreated", "referenceUpdated"]
      referenceType = ["branch"]
      referenceName = [local.v_branch_name]
    }
  })
}

resource "aws_cloudwatch_event_target" "v" {
  rule     = aws_cloudwatch_event_rule.v.name
  arn      = aws_codepipeline.pipeline_v.arn
  role_arn = aws_iam_role.event_rule_dev.arn

  input_transformer {
    input_paths = {
      commit = "$.detail.commitId"
    }
    input_template = <<-JSON
      {
        "sourceRevisions": [
          {
            "actionName": "Source",
            "revisionType": "COMMIT_ID",
            "revisionValue": "<commit>"
          }
        ]
      }
    JSON
  }

  depends_on = [aws_iam_role_policy.event_rule_dev]
}

##############################
# EventBridge (lt)
##############################
resource "aws_cloudwatch_event_rule" "lt" {
  name = local.lt_event_rule_name

  event_pattern = jsonencode({
    source        = ["aws.codecommit"]
    "detail-type" = ["CodeCommit Repository State Change"]
    resources     = [aws_codecommit_repository.repo.arn]
    detail = {
      event         = ["referenceCreated", "referenceUpdated"]
      referenceType = ["branch"]
      referenceName = [local.lt_branch_name]
    }
  })
}

resource "aws_cloudwatch_event_target" "lt" {
  rule     = aws_cloudwatch_event_rule.lt.name
  arn      = aws_codepipeline.pipeline_lt.arn
  role_arn = aws_iam_role.event_rule_stg.arn

  input_transformer {
    input_paths = {
      commit = "$.detail.commitId"
    }
    input_template = <<-JSON
      {
        "sourceRevisions": [
          {
            "actionName": "Source",
            "revisionType": "COMMIT_ID",
            "revisionValue": "<commit>"
          }
        ]
      }
    JSON
  }

  depends_on = [aws_iam_role_policy.event_rule_stg]
}

##############################
# EventBridge (stg)
##############################
resource "aws_cloudwatch_event_rule" "stg" {
  name = local.stg_event_rule_name

  event_pattern = jsonencode({
    source        = ["aws.codecommit"]
    "detail-type" = ["CodeCommit Repository State Change"]
    resources     = [aws_codecommit_repository.repo.arn]
    detail = {
      event         = ["referenceCreated", "referenceUpdated"]
      referenceType = ["branch"]
      referenceName = [local.stg_branch_name]
    }
  })
}

resource "aws_cloudwatch_event_target" "stg" {
  rule     = aws_cloudwatch_event_rule.stg.name
  arn      = aws_codepipeline.pipeline_stg.arn
  role_arn = aws_iam_role.event_rule_stg.arn

  input_transformer {
    input_paths = {
      commit = "$.detail.commitId"
    }
    input_template = <<-JSON
      {
        "sourceRevisions": [
          {
            "actionName": "Source",
            "revisionType": "COMMIT_ID",
            "revisionValue": "<commit>"
          }
        ]
      }
    JSON
  }

  depends_on = [aws_iam_role_policy.event_rule_stg]
}

##############################
# EventBridge (prd)
##############################
resource "aws_cloudwatch_event_rule" "prd" {
  name = local.prd_event_rule_name

  event_pattern = jsonencode({
    source        = ["aws.codecommit"]
    "detail-type" = ["CodeCommit Repository State Change"]
    resources     = [aws_codecommit_repository.repo.arn]
    detail = {
      event         = ["referenceCreated", "referenceUpdated"]
      referenceType = ["branch"]
      referenceName = [local.prd_branch_name]
    }
  })
}

resource "aws_cloudwatch_event_target" "prd" {
  rule     = aws_cloudwatch_event_rule.prd.name
  arn      = aws_codepipeline.pipeline_prd.arn
  role_arn = aws_iam_role.event_rule_prd.arn

  input_transformer {
    input_paths = {
      commit = "$.detail.commitId"
    }
    input_template = <<-JSON
      {
        "sourceRevisions": [
          {
            "actionName": "Source",
            "revisionType": "COMMIT_ID",
            "revisionValue": "<commit>"
          }
        ]
      }
    JSON
  }

  depends_on = [aws_iam_role_policy.event_rule_prd]
}
```

### guide.md

````
# Terraform用Pipeline

- 実際、プロジェクトで構築する構成をここでテストする。

### CodeCommit

- 担当：FN
- 構成
  - レポジトリ名：obi-test-terraform
  - ブランチ
    - release/nec
    - release/v
    - release/lt
    - release/stg
    - release/prod

```
git -c credential.helper= \
    -c credential.helper='!aws codecommit credential-helper $@' \
    -c credential.UseHttpPath=true \
    clone https://git-codecommit.ap-northeast-1.amazonaws.com/v1/repos/obi-test-terraform

cd obi-test-terraform

git config --local user.email "obi@test.local"
git config --local user.name "obi"

git config --local --unset-all credential.helper
git config --local --add credential.helper ''
git config --local --add credential.helper '!aws codecommit credential-helper $@'
git config --local credential.UseHttpPath true

git switch -c master

mkdir -p environments/nec
mkdir -p environments/v
mkdir -p environments/lt
mkdir -p environments/stg
mkdir -p environments/prd

cp /home/obi/test/obi-test-lab/myproject/cicd-test-env_real_final/workload/terraform_nec.tf ./environments/nec/
cp /home/obi/test/obi-test-lab/myproject/cicd-test-env_real_final/workload/terraform_v.tf ./environments/v/
cp /home/obi/test/obi-test-lab/myproject/cicd-test-env_real_final/workload/terraform_lt.tf ./environments/lt/
cp /home/obi/test/obi-test-lab/myproject/cicd-test-env_real_final/workload/terraform_stg.tf ./environments/stg/
cp /home/obi/test/obi-test-lab/myproject/cicd-test-env_real_final/workload/terraform_prd.tf ./environments/prd/
cp /home/obi/test/obi-test-lab/myproject/cicd-test-env_real_final/workload/lists.sh ./
cp /home/obi/test/obi-test-lab/myproject/cicd-test-env_real_final/workload/pipeline_lists.sh ./
cp /home/obi/test/obi-test-lab/myproject/cicd-test-env_real_final/workload/trust-policy-dev.json ./
cp /home/obi/test/obi-test-lab/myproject/cicd-test-env_real_final/workload/trust-policy-stg.json ./

aws iam update-assume-role-policy \
  --profile system-prd \
  --role-name terraform-exec-role \
  --policy-document file://trust-policy-dev.json

aws iam update-assume-role-policy \
  --profile system-stg \
  --role-name terraform-exec-role \
  --policy-document file://trust-policy-stg.json

git add . ; git commit -m "update" ; git push -u origin master
```

### 各アカウントのロール更新

```
aws iam update-assume-role-policy \
  --profile system-prd
  --role-name terraform-exec-role \
  --policy-document file://trust-policy.json

aws iam update-assume-role-policy \
  --profile system-stg
  --role-name terraform-exec-role \
  --policy-document file://trust-policy.json
```

### 各ブランチにpush

```
git switch -c release/prod

git add . ; git commit -m "update" ; git push -u origin release/prod

echo "Sleep 10s" ; sleep 10

git switch -c release/nec

git add . ; git commit -m "update" ; git push -u origin release/nec

echo "Sleep 10s" ; sleep 10

git switch -c release/v

git add . ; git commit -m "update" ; git push -u origin release/v

echo "Sleep 10s" ; sleep 10

git switch -c release/lt

git add . ; git commit -m "update" ; git push -u origin release/lt

echo "Sleep 10s" ; sleep 10

git switch -c release/stg

git add . ; git commit -m "update" ; git push -u origin release/stg
```

```
aws codepipeline list-action-executions \
  --pipeline-name obi-test-terraform-nec \
  --region ap-northeast-1 \
  --query 'actionExecutionDetails[].{Stage:stageName,Action:actionName,Status:status}' \
  --output table
aws codepipeline list-action-executions \
  --pipeline-name obi-test-terraform-prd \
  --query 'actionExecutionDetails[].{Stage:stageName,Action:actionName,Status:status}' \
  --output table
aws codepipeline list-action-executions \
  --pipeline-name obi-test-terraform-nec \
  --query 'actionExecutionDetails[].{Stage:stageName,Action:actionName,Status:status}' \
  --output table
aws codepipeline list-action-executions \
  --pipeline-name obi-test-terraform-v \
  --query 'actionExecutionDetails[].{Stage:stageName,Action:actionName,Status:status}' \
  --output table
aws codepipeline list-action-executions \
  --pipeline-name obi-test-terraform-lt \
  --query 'actionExecutionDetails[].{Stage:stageName,Action:actionName,Status:status}' \
  --output table
aws codepipeline list-action-executions \
  --pipeline-name obi-test-terraform-stg \
  --query 'actionExecutionDetails[].{Stage:stageName,Action:actionName,Status:status}' \
  --output table
```

### CodePipeline

- obi-test-terraform-nec
- obi-test-terraform-v
- obi-test-terraform-lt
- obi-test-terraform-stg
- obi-test-terraform-prod

### CodeBuild

- obi-test-terraform-apply-prd
- obi-test-terraform-apply-stg
- obi-test-terraform-apply-dev
- obi-test-terraform-plan-prd
- obi-test-terraform-plan-stg
- obi-test-terraform-plan-dev

# EventBridge

- codepipeline-obi-test-terraform-nec
- codepipeline-obi-test-terraform-v
- codepipeline-obi-test-terraform-lt
- codepipeline-obi-test-terraform-stg
- codepipeline-obi-test-terraform-prod

# CloudWatch Logs

- /aws/codebuild/obi-test-terraform

### IAM

- obi-test-terraform-codebuild-role
- cwe-role-ap-northeast-1-obi-test-terraform-etc
- cwe-role-ap-northeast-1-obi-test-terraform-prd

### Commands

```
bash ./lists.sh
bash ./pipeline_lists.sh
```

```
echo "prod tokyo"
aws logs describe-log-groups --query "logGroups[*].logGroupName" --output text --profile management --region ap-northeast-1
echo "prod osaka"
aws logs describe-log-groups --query "logGroups[*].logGroupName" --output text --profile management --region ap-northeast-3
echo "dev tokyo"
aws logs describe-log-groups --query "logGroups[*].logGroupName" --output text --profile system-prd --region ap-northeast-1
echo "dev osaka"
aws logs describe-log-groups --query "logGroups[*].logGroupName" --output text --profile system-prd --region ap-northeast-3
echo "stg tokyo"
aws logs describe-log-groups --query "logGroups[*].logGroupName" --output text --profile system-stg --region ap-northeast-1
echo "stg osaka"
aws logs describe-log-groups --query "logGroups[*].logGroupName" --output text --profile system-stg --region ap-northeast-3
```

```
aws logs delete-log-group --log-group-name /aws/codebuild/test-tokyo_prd --profile management --region ap-northeast-1
aws logs delete-log-group --log-group-name /aws/codebuild/test-osaka_prd --profile management --region ap-northeast-3
aws logs delete-log-group --log-group-name /aws/codebuild/test-tokyo_v --profile system-prd --region ap-northeast-1
aws logs delete-log-group --log-group-name /aws/codebuild/test-osaka_v --profile system-prd --region ap-northeast-3
aws logs delete-log-group --log-group-name /aws/codebuild/test-tokyo_nec --profile system-prd --region ap-northeast-1
aws logs delete-log-group --log-group-name /aws/codebuild/test-osaka_nec --profile system-prd --region ap-northeast-3
aws logs delete-log-group --log-group-name /aws/codebuild/test-tokyo_stg --profile system-stg --region ap-northeast-1
aws logs delete-log-group --log-group-name /aws/codebuild/test-osaka_stg --profile system-stg --region ap-northeast-3
aws logs delete-log-group --log-group-name /aws/codebuild/test-tokyo_lt --profile system-stg --region ap-northeast-1
aws logs delete-log-group --log-group-name /aws/codebuild/test-osaka_lt --profile system-stg --region ap-northeast-3
```

```
以下ファイルをサンプルのように出力してmarkdownファイルに作ってください。

- buildspec_apply.yml
- buildspec_lint.yml
- buildspec_plan.yml
- cloudwatch_logs.tf
- codebuild.tf
- codecommit.tf
- codepipeline.tf
- commands.md
- eventbridge.tf
- guide.md
- iam.tf
- lint.tf
- providers.tf
- s3.tf
- sns.tf
- variables.tf
- workload/lists.sh
- workload/pipeline_lists.sh
- workload/terraform_lt.tf
- workload/terraform_nec.tf
- workload/terraform_prd.tf
- workload/terraform_stg.tf
- workload/terraform_v.tf
- workload/trust-policy-dev.json
- workload/trust-policy-stg.json

[サンプル]
### buildspec_apply.yml

```
version: "0.2"

env:
  variables:
    TF_IN_AUTOMATION: "true"

phases:
  build:
    commands:
      - cd ${CODEBUILD_SRC_DIR}/environments/${ENV}
      - terraform init -input=false -no-color
      - terraform apply -input=false -auto-approve -no-color
```

```
````

### iam.tf

```
##############################
# CodePipeline
##############################
resource "aws_iam_role" "codepipeline" {
  name = local.pipeline_role_name

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "codepipeline.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy" "codepipeline" {
  name = "pipeline"
  role = aws_iam_role.codepipeline.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "codecommit:GetBranch",
          "codecommit:GetCommit",
          "codecommit:UploadArchive",
          "codecommit:GetUploadArchiveStatus",
          "codecommit:CancelUploadArchive",
        ]
        Resource = aws_codecommit_repository.repo.arn
      },
      {
        Effect = "Allow"
        Action = [
          "s3:GetBucketAcl",
          "s3:GetBucketLocation",
          "s3:GetBucketVersioning"
        ]
        Resource = aws_s3_bucket.artifacts.arn
      },
      {
        Effect = "Allow"
        Action = [
          "s3:GetObject",
          "s3:GetObjectVersion",
          "s3:PutObject",
          "s3:PutObjectAcl",
          "s3:GetObjectTagging",
          "s3:GetObjectVersionTagging",
          "s3:PutObjectTagging",
        ]
        Resource = "${aws_s3_bucket.artifacts.arn}/*"
      },
      {
        Effect = "Allow"
        Action = [
          "codebuild:StartBuild",
          "codebuild:BatchGetBuilds"
        ]
        Resource = ["arn:aws:codebuild:${var.aws_region}:${local.account_id}:project/*"]
      },
      {
        Effect = "Allow"
        Action = "sns:Publish"
        Resource = [
          aws_sns_topic.approval_1.arn,
          aws_sns_topic.approval_2.arn,
          aws_sns_topic.approval_3.arn,
        ]
      },
    ]
  })
}

##############################
# EventBridge (dev)
##############################
resource "aws_iam_role" "event_rule_dev" {
  name = local.dev_event_role_name

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "events.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy" "event_rule_dev" {
  name = local.event_policy_name
  role = aws_iam_role.event_rule_dev.name

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = "codepipeline:StartPipelineExecution"
      Resource = [
        aws_codepipeline.pipeline_nec.arn,
        aws_codepipeline.pipeline_v.arn,
        aws_codepipeline.lint.arn
      ]
    }]
  })
}

##############################
# EventBridge (stg)
##############################
resource "aws_iam_role" "event_rule_stg" {
  name = local.stg_event_role_name

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "events.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy" "event_rule_stg" {
  name = local.event_policy_name
  role = aws_iam_role.event_rule_stg.name

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = "codepipeline:StartPipelineExecution"
      Resource = [
        aws_codepipeline.pipeline_lt.arn,
        aws_codepipeline.pipeline_stg.arn
      ]
    }]
  })
}

##############################
# EventBridge (prd)
##############################
resource "aws_iam_role" "event_rule_prd" {
  name = local.prd_event_role_name

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "events.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy" "event_rule_prd" {
  name = local.event_policy_name
  role = aws_iam_role.event_rule_prd.name

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = "codepipeline:StartPipelineExecution"
      Resource = [
        aws_codepipeline.pipeline_prd.arn
      ]
    }]
  })
}

##############################
# CodeBuild (Common Policy)
##############################
resource "aws_iam_policy" "build" {
  name = local.common_build_policy_name

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "s3:GetBucketAcl",
          "s3:GetBucketLocation",
          "s3:GetObject",
          "s3:GetObjectVersion"
        ]
        Resource = "${aws_s3_bucket.artifacts.arn}*"
      },
      {
        Effect   = "Allow"
        Action   = "s3:ListBucket"
        Resource = aws_s3_bucket.state.arn
      },
      {
        Effect = "Allow"
        Action = [
          "s3:GetObject",
          "s3:PutObject"
        ]
        Resource = "${aws_s3_bucket.state.arn}/*"
      },
      {
        Effect   = "Allow"
        Action   = "s3:DeleteObject"
        Resource = "${aws_s3_bucket.state.arn}/*.tflock"
      },
      {
        Effect = "Allow"
        Action = [
          "logs:CreateLogStream",
          "logs:PutLogEvents"
        ]
        Resource = [
          aws_cloudwatch_log_group.logs.arn,
          "${aws_cloudwatch_log_group.logs.arn}:*",
        ]
      },
    ]
  })
}

resource "aws_iam_policy" "exec_dev" {
  name = local.exec_dev_assume_policy_name

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "sts:AssumeRole"
      Resource = "arn:aws:iam::668453838861:role/terraform-exec-role"
    }]
  })
}

resource "aws_iam_policy" "exec_stg" {
  name = local.exec_stg_assume_policy_name

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "sts:AssumeRole"
      Resource = "arn:aws:iam::297245370441:role/terraform-exec-role"
    }]
  })
}

resource "aws_iam_policy" "exec_prd" {
  name = local.exec_prd_assume_policy_name

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect   = "Allow"
      Action   = "sts:AssumeRole"
      Resource = "arn:aws:iam::844065555252:role/terraform-exec-role"
    }]
  })
}

locals {
  dev_role_policies = {
    build    = aws_iam_policy.build.arn
    exec_dev = aws_iam_policy.exec_dev.arn
  }
  stg_role_policies = {
    build    = aws_iam_policy.build.arn
    exec_stg = aws_iam_policy.exec_stg.arn
  }
  prd_role_policies = {
    build    = aws_iam_policy.build.arn
    exec_prd = aws_iam_policy.exec_prd.arn
  }
}

##############################
# CodeBuild (Dev)
##############################
resource "aws_iam_role" "build_dev" {
  name = local.dev_build_role_name

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "codebuild.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "build_dev" {
  for_each   = local.dev_role_policies
  role       = aws_iam_role.build_dev.name
  policy_arn = each.value
}

##############################
# CodeBuild (Stg)
##############################
resource "aws_iam_role" "build_stg" {
  name = local.stg_build_role_name

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "codebuild.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "build_stg" {
  for_each   = local.stg_role_policies
  role       = aws_iam_role.build_stg.name
  policy_arn = each.value
}

##############################
# CodeBuild (Prd)
##############################
resource "aws_iam_role" "build_prd" {
  name = local.prd_build_role_name

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "codebuild.amazonaws.com" }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "build_prd" {
  for_each   = local.prd_role_policies
  role       = aws_iam_role.build_prd.name
  policy_arn = each.value
}

##############################
# Terraform Exec Role
##############################
resource "aws_iam_role" "terraform_exec" {
  name = "terraform-exec-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Action = "sts:AssumeRole"
      Principal = {
        AWS = [
          aws_iam_role.build_prd.arn
        ]
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "terraform_deploy_admin" {
  role       = aws_iam_role.terraform_exec.name
  policy_arn = "arn:aws:iam::aws:policy/AdministratorAccess"
}
```

### lint.tf

```

locals {
  lint_pipeline_name = "obi-test-terraform-lint"
}

resource "aws_codepipeline" "lint" {
  name           = local.lint_pipeline_name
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
      name             = "Source"
      category         = "Source"
      owner            = "AWS"
      provider         = "CodeCommit"
      version          = "1"
      output_artifacts = ["SourceArtifact"]

      configuration = {
        RepositoryName       = aws_codecommit_repository.repo.repository_name
        BranchName           = "master"
        PollForSourceChanges = "false"
      }
    }
  }

  stage {
    name = "Lint"

    action {
      name            = "TerraformLint"
      category        = "Build"
      owner           = "AWS"
      provider        = "CodeBuild"
      version         = "1"
      input_artifacts = ["SourceArtifact"]

      configuration = {
        ProjectName = aws_codebuild_project.lint.name
      }
    }
  }

  depends_on = [aws_iam_role.codepipeline]
}

resource "aws_codebuild_project" "lint" {
  name         = "test-terraform-lint"
  service_role = aws_iam_role.build_prd.arn

  artifacts {
    type = "CODEPIPELINE"
  }

  environment {
    compute_type = "BUILD_GENERAL1_SMALL"
    image        = "public.ecr.aws/hashicorp/terraform:1.17.3"
    type         = "LINUX_CONTAINER"
  }

  source {
    type      = "CODEPIPELINE"
    buildspec = file("${path.module}/buildspec_lint.yml")
  }

  logs_config {
    cloudwatch_logs {
      status      = "ENABLED"
      group_name  = aws_cloudwatch_log_group.logs.name
      stream_name = "lint"
    }
  }

  depends_on = [aws_iam_role.build_prd]
}

resource "aws_cloudwatch_event_rule" "lint" {
  name = "codepipeline-${local.lint_pipeline_name}"

  event_pattern = jsonencode({
    source        = ["aws.codecommit"]
    "detail-type" = ["CodeCommit Repository State Change"]
    resources     = [aws_codecommit_repository.repo.arn]
    detail = {
      event         = ["referenceCreated", "referenceUpdated"]
      referenceType = ["branch"]
      referenceName = ["master"]
    }
  })
}

resource "aws_cloudwatch_event_target" "lint" {
  rule     = aws_cloudwatch_event_rule.lint.name
  arn      = aws_codepipeline.lint.arn
  role_arn = aws_iam_role.event_rule_dev.arn

  # Source の既定ブランチをイベントのコミットで上書きする。
  input_transformer {
    input_paths = {
      commit = "$.detail.commitId"
    }
    input_template = <<-JSON
      {
        "sourceRevisions": [
          {
            "actionName": "Source",
            "revisionType": "COMMIT_ID",
            "revisionValue": "<commit>"
          }
        ]
      }
    JSON
  }

  depends_on = [aws_iam_role.event_rule_dev]
}
```

### providers.tf

```
terraform {
  required_version = ">= 1.11.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "6.73.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}
```

### s3.tf

```
locals {
  buckets = {
    state     = aws_s3_bucket.state
    artifacts = aws_s3_bucket.artifacts
  }
}

##############################
# Terraform state bucket
##############################
resource "aws_s3_bucket" "state" {
  bucket        = local.bucket_state_name
  force_destroy = true
}

resource "aws_s3_bucket_versioning" "state" {
  bucket = aws_s3_bucket.state.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_lifecycle_configuration" "state" {
  bucket = aws_s3_bucket.state.id

  rule {
    id     = "noncurrent-versions"
    status = "Enabled"
    filter {}

    noncurrent_version_expiration {
      noncurrent_days           = 90
      newer_noncurrent_versions = 10 # 最新10世代は日数に関係なく保持
    }

    abort_incomplete_multipart_upload {
      days_after_initiation = 7
    }
  }

  depends_on = [aws_s3_bucket_versioning.state]
}

##############################
# Artifacts bucket for CodePipeline
##############################
resource "aws_s3_bucket" "artifacts" {
  bucket        = local.bucket_artifact_name
  force_destroy = true
}

resource "aws_s3_bucket_lifecycle_configuration" "artifacts" {
  bucket = aws_s3_bucket.artifacts.id

  rule {
    id     = "expire-artifacts"
    status = "Enabled"
    filter {}

    expiration {
      days = 30
    }

    abort_incomplete_multipart_upload {
      days_after_initiation = 7
    }
  }
}

data "aws_iam_policy_document" "artifacts" {
  statement {
    sid       = "DenyUnEncryptedObjectUploads"
    effect    = "Deny"
    actions   = ["s3:PutObject"]
    resources = ["${aws_s3_bucket.artifacts.arn}/*"]
    principals {
      type        = "*"
      identifiers = ["*"]
    }
    condition {
      test     = "StringNotEquals"
      variable = "s3:x-amz-server-side-encryption"
      values   = ["aws:kms", "AES256"]
    }
  }

  statement {
    sid     = "DenyInsecureConnections"
    effect  = "Deny"
    actions = ["s3:*"]
    resources = [
      aws_s3_bucket.artifacts.arn,
      "${aws_s3_bucket.artifacts.arn}/*",
    ]
    principals {
      type        = "*"
      identifiers = ["*"]
    }
    condition {
      test     = "Bool"
      variable = "aws:SecureTransport"
      values   = ["false"]
    }
  }
}

resource "aws_s3_bucket_policy" "artifacts" {
  bucket = aws_s3_bucket.artifacts.id
  policy = data.aws_iam_policy_document.artifacts.json

  depends_on = [aws_s3_bucket_public_access_block.this, aws_s3_bucket.artifacts]
}

##############################
# Public access block and ownership controls for S3 buckets
##############################
resource "aws_s3_bucket_public_access_block" "this" {
  for_each = local.buckets
  bucket   = each.value.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_ownership_controls" "this" {
  for_each = local.buckets
  bucket   = each.value.id
  rule {
    object_ownership = "BucketOwnerEnforced"
  }
}

output "state_bucket" {
  value = aws_s3_bucket.state.bucket
}

output "artifacts_bucket" {
  value = aws_s3_bucket.artifacts.bucket
}
```

### sns.tf

```
resource "aws_sns_topic" "approval_1" {
  name = local.sns_topic_01
}

resource "aws_sns_topic_subscription" "approval_1" {
  topic_arn = aws_sns_topic.approval_1.arn
  protocol  = "email"
  endpoint  = "test01@great-obi.net"
}

resource "aws_sns_topic" "approval_2" {
  name = local.sns_topic_02
}

resource "aws_sns_topic_subscription" "approval_2" {
  topic_arn = aws_sns_topic.approval_2.arn
  protocol  = "email"
  endpoint  = "test02@great-obi.net"
}

resource "aws_sns_topic" "approval_3" {
  name = local.sns_topic_03
}

resource "aws_sns_topic_subscription" "approval_3" {
  topic_arn = aws_sns_topic.approval_3.arn
  protocol  = "email"
  endpoint  = "test03@great-obi.net"
}
```

### variables.tf

```
locals {
  repository_name = "obi-test-terraform"

  nec_pipeline_name = "obi-test-terraform-nec"
  v_pipeline_name   = "obi-test-terraform-v"
  lt_pipeline_name  = "obi-test-terraform-lt"
  stg_pipeline_name = "obi-test-terraform-stg"
  prd_pipeline_name = "obi-test-terraform-prd"

  nec_branch_name = "release/nec"
  v_branch_name   = "release/v"
  lt_branch_name  = "release/lt"
  stg_branch_name = "release/stg"
  prd_branch_name = "release/prod"

  dev_plan_build_name  = "test-terraform-plan-dev"
  dev_apply_build_name = "test-terraform-apply-dev"
  stg_plan_build_name  = "test-terraform-plan-stg"
  stg_apply_build_name = "test-terraform-apply-stg"
  prd_plan_build_name  = "test-terraform-plan-prd"
  prd_apply_build_name = "test-terraform-apply-prd"

  account_id = "844065555252"

  nec_event_rule_name = "codepipeline-${local.nec_pipeline_name}"
  v_event_rule_name   = "codepipeline-${local.v_pipeline_name}"
  lt_event_rule_name  = "codepipeline-${local.lt_pipeline_name}"
  stg_event_rule_name = "codepipeline-${local.stg_pipeline_name}"
  prd_event_rule_name = "codepipeline-${local.prd_pipeline_name}"

  dev_build_role_name      = "obi-test-terraform-dev-codebuild-role"
  dev_build_policy_name    = "obi-test-terraform-dev-codebuild-policy"
  stg_build_role_name      = "obi-test-terraform-stg-codebuild-role"
  stg_build_policy_name    = "obi-test-terraform-stg-codebuild-policy"
  prd_build_role_name      = "obi-test-terraform-prd-codebuild-role"
  prd_build_policy_name    = "obi-test-terraform-prd-codebuild-policy"
  common_build_policy_name = "obi-test-terraform-codebuild-policy"

  dev_event_role_name = "cwe-role-ap-northeast-1-obi-test-terraform-dev"
  stg_event_role_name = "cwe-role-ap-northeast-1-obi-test-terraform-stg"
  prd_event_role_name = "cwe-role-ap-northeast-1-obi-test-terraform-prd"
  event_policy_name   = "start-pipeline-execution"
  pipeline_role_name  = "terraform-codepipeline-role"

  exec_dev_assume_policy_name = "terraform-exec-dev-assume-role-policy"
  exec_stg_assume_policy_name = "terraform-exec-stg-assume-role-policy"
  exec_prd_assume_policy_name = "terraform-exec-prd-assume-role-policy"

  sns_topic_01 = "123456789-obi-test-test-fn"
  sns_topic_02 = "123456789-obi-test-test-tokai"
  sns_topic_03 = "123456789-obi-test-test-tokai2"

  bucket_state_name    = "000-irs-tfstate-844065555252"
  bucket_artifact_name = "codepipeline-ap-northeast-1-844065555252"
}

variable "aws_region" {
  description = "CI/CD 基盤を作成する AWS リージョン"
  type        = string
  default     = "ap-northeast-1"
}
```

### workload/lists.sh

```
#!/bin/bash

echo "prod tokyo"
aws logs describe-log-groups --query "logGroups[*].[logGroupName]" --output text --profile management --region ap-northeast-1
echo;echo "prod osaka"
aws logs describe-log-groups --query "logGroups[*].[logGroupName]" --output text --profile management --region ap-northeast-3
echo;echo "dev tokyo"
aws logs describe-log-groups --query "logGroups[*].[logGroupName]" --output text --profile system-prd --region ap-northeast-1
echo;echo "dev osaka"
aws logs describe-log-groups --query "logGroups[*].[logGroupName]" --output text --profile system-prd --region ap-northeast-3
echo;echo "stg tokyo"
aws logs describe-log-groups --query "logGroups[*].[logGroupName]" --output text --profile system-stg --region ap-northeast-1
echo;echo "stg osaka"
aws logs describe-log-groups --query "logGroups[*].[logGroupName]" --output text --profile system-stg --region ap-northeast-3
```

### workload/pipeline_lists.sh

```
#!/bin/bash

echo "obi-test-terraform-prd"
aws codepipeline list-action-executions \
  --pipeline-name obi-test-terraform-prd \
  --query 'actionExecutionDetails[].{Stage:stageName,Action:actionName,Status:status}' \
  --output table

echo;echo "obi-test-terraform-nec"
aws codepipeline list-action-executions \
  --pipeline-name obi-test-terraform-nec \
  --query 'actionExecutionDetails[].{Stage:stageName,Action:actionName,Status:status}' \
  --output table

echo;echo "obi-test-terraform-v"
aws codepipeline list-action-executions \
  --pipeline-name obi-test-terraform-v \
  --query 'actionExecutionDetails[].{Stage:stageName,Action:actionName,Status:status}' \
  --output table

echo;echo "obi-test-terraform-lt"
aws codepipeline list-action-executions \
  --pipeline-name obi-test-terraform-lt \
  --query 'actionExecutionDetails[].{Stage:stageName,Action:actionName,Status:status}' \
  --output table

echo;echo "obi-test-terraform-stg"
aws codepipeline list-action-executions \
  --pipeline-name obi-test-terraform-stg \
  --query 'actionExecutionDetails[].{Stage:stageName,Action:actionName,Status:status}' \
  --output table
```

### workload/terraform_lt.tf

```
# ${REGION}/environments/${ENV}
# ap-northeast-1/environments/dev/test.tf
# obi
# obi@test.local

terraform {
  required_version = ">= 1.11.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "6.73.0"
    }
  }

  backend "s3" {
    bucket       = "000-irs-tfstate-844065555252"
    key          = "staging/obi-test-lt.tfstate"
    region       = "ap-northeast-1"
    use_lockfile = true
  }
}

locals {
  account_id = "297245370441"
}

provider "aws" {
  alias  = "osaka"
  region = "ap-northeast-3"

  assume_role {
    role_arn = "arn:aws:iam::${local.account_id}:role/terraform-exec-role"
  }
}

provider "aws" {
  region = "ap-northeast-1"

  assume_role {
    role_arn = "arn:aws:iam::${local.account_id}:role/terraform-exec-role"
  }
}

resource "aws_cloudwatch_log_group" "terraform_tokyo" {
  name              = "/aws/codebuild/test-tokyo_lt"
  retention_in_days = 14
}

resource "aws_cloudwatch_log_group" "terraform_osaka" {
  provider          = aws.osaka
  name              = "/aws/codebuild/test-osaka_lt"
  retention_in_days = 7
}
```

### workload/terraform_nec.tf

```
# ${REGION}/environments/${ENV}
# ap-northeast-1/environments/dev/test.tf
# obi
# obi@test.local

terraform {
  required_version = ">= 1.11.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "6.73.0"
    }
  }

  backend "s3" {
    bucket       = "000-irs-tfstate-844065555252"
    key          = "develop/obi-test-nec.tfstate"
    region       = "ap-northeast-1"
    use_lockfile = true
  }
}

locals {
  account_id = "668453838861"
}

provider "aws" {
  alias  = "osaka"
  region = "ap-northeast-3"

  assume_role {
    role_arn = "arn:aws:iam::${local.account_id}:role/terraform-exec-role"
  }
}

provider "aws" {
  region = "ap-northeast-1"

  assume_role {
    role_arn = "arn:aws:iam::${local.account_id}:role/terraform-exec-role"
  }
}

resource "aws_cloudwatch_log_group" "terraform_tokyo" {
  name              = "/aws/codebuild/test-tokyo_nec"
  retention_in_days = 7
}

resource "aws_cloudwatch_log_group" "terraform_osaka" {
  provider          = aws.osaka
  name              = "/aws/codebuild/test-osaka_nec"
  retention_in_days = 7
}
```

### workload/terraform_prd.tf

```
# ${REGION}/environments/${ENV}
# ap-northeast-1/environments/dev/test.tf
# obi
# obi@test.local

terraform {
  required_version = ">= 1.11.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "6.73.0"
    }
  }

  backend "s3" {
    bucket       = "000-irs-tfstate-844065555252"
    key          = "production/obi-test-prd.tfstate"
    region       = "ap-northeast-1"
    use_lockfile = true
  }
}

locals {
  account_id = "844065555252"
}

provider "aws" {
  alias  = "osaka"
  region = "ap-northeast-3"

  assume_role {
    role_arn = "arn:aws:iam::${local.account_id}:role/terraform-exec-role"
  }
}

provider "aws" {
  region = "ap-northeast-1"

  assume_role {
    role_arn = "arn:aws:iam::${local.account_id}:role/terraform-exec-role"
  }
}

resource "aws_cloudwatch_log_group" "terraform_tokyo" {
  name              = "/aws/codebuild/test-tokyo_prd"
  retention_in_days = 7
}

resource "aws_cloudwatch_log_group" "terraform_osaka" {
  provider          = aws.osaka
  name              = "/aws/codebuild/test-osaka_prd"
  retention_in_days = 7
}
```

### workload/terraform_stg.tf

```
# ${REGION}/environments/${ENV}
# ap-northeast-1/environments/dev/test.tf
# obi
# obi@test.local

terraform {
  required_version = ">= 1.11.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "6.73.0"
    }
  }

  backend "s3" {
    bucket       = "000-irs-tfstate-844065555252"
    key          = "staging/obi-test-stg.tfstate"
    region       = "ap-northeast-1"
    use_lockfile = true
  }
}

locals {
  account_id = "297245370441"
}

provider "aws" {
  alias  = "osaka"
  region = "ap-northeast-3"

  assume_role {
    role_arn = "arn:aws:iam::${local.account_id}:role/terraform-exec-role"
  }
}

provider "aws" {
  region = "ap-northeast-1"

  assume_role {
    role_arn = "arn:aws:iam::${local.account_id}:role/terraform-exec-role"
  }
}

resource "aws_cloudwatch_log_group" "terraform_tokyo" {
  name              = "/aws/codebuild/test-tokyo_stg"
  retention_in_days = 7
}

resource "aws_cloudwatch_log_group" "terraform_osaka" {
  provider          = aws.osaka
  name              = "/aws/codebuild/test-osaka_stg"
  retention_in_days = 7
}
```

### workload/terraform_v.tf

```
# ${REGION}/environments/${ENV}
# ap-northeast-1/environments/dev/test.tf
# obi
# obi@test.local

terraform {
  required_version = ">= 1.11.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "6.73.0"
    }
  }

  backend "s3" {
    bucket       = "000-irs-tfstate-844065555252"
    key          = "develop/obi-test-v.tfstate"
    region       = "ap-northeast-1"
    use_lockfile = true
  }
}

locals {
  account_id = "668453838861"
}

provider "aws" {
  alias  = "osaka"
  region = "ap-northeast-3"

  assume_role {
    role_arn = "arn:aws:iam::${local.account_id}:role/terraform-exec-role"
  }
}

provider "aws" {
  region = "ap-northeast-1"

  assume_role {
    role_arn = "arn:aws:iam::${local.account_id}:role/terraform-exec-role"
  }
}

resource "aws_cloudwatch_log_group" "terraform_tokyo" {
  name              = "/aws/codebuild/test-tokyo_v"
  retention_in_days = 7
}

resource "aws_cloudwatch_log_group" "terraform_osaka" {
  provider          = aws.osaka
  name              = "/aws/codebuild/test-osaka_v"
  retention_in_days = 7
}
```

### workload/trust-policy-dev.json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::844065555252:role/obi-test-terraform-dev-codebuild-role"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

### workload/trust-policy-stg.json

```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::844065555252:role/obi-test-terraform-stg-codebuild-role"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```
