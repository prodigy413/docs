```
lambda_function.py

import time


def handler(event, context):
    time.sleep(0.1)
    return {"statusCode": 200, "body": "OK"}






data "archive_file" "lambda" {
  type        = "zip"
  source_file = "${path.module}/lambda_function.py"
  output_path = "${path.module}/.lambda.zip"
}

resource "aws_iam_role" "lambda" {
  name_prefix = "apigateway-throttle-test-"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "lambda.amazonaws.com" }
    }]
  })
}

resource "aws_lambda_function" "test" {
  function_name = aws_iam_role.lambda.name
  role          = aws_iam_role.lambda.arn
  filename      = data.archive_file.lambda.output_path
  code_sha256   = data.archive_file.lambda.output_base64sha256
  runtime       = "python3.13"
  handler       = "lambda_function.handler"
  timeout       = 20
}

resource "aws_apigatewayv2_api" "test" {
  name          = "apigateway-throttle-test"
  protocol_type = "HTTP"
}

resource "aws_apigatewayv2_integration" "lambda" {
  api_id                 = aws_apigatewayv2_api.test.id
  integration_type       = "AWS_PROXY"
  integration_method     = "POST"
  integration_uri        = aws_lambda_function.test.invoke_arn
  payload_format_version = "2.0"
  timeout_milliseconds   = 30000
}

resource "aws_apigatewayv2_route" "test" {
  for_each = toset(["limited", "unlimited"])

  api_id    = aws_apigatewayv2_api.test.id
  route_key = "ANY /{id}/{path1}/{path2}/${each.key}"
  target    = "integrations/${aws_apigatewayv2_integration.lambda.id}"
}

resource "aws_lambda_permission" "api_gateway" {
  statement_id  = "AllowHttpApiInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.test.function_name
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_apigatewayv2_api.test.execution_arn}/$default/*/*"
}

resource "aws_apigatewayv2_stage" "test" {
  api_id      = aws_apigatewayv2_api.test.id
  name        = "$default"
  auto_deploy = true

  route_settings {
    route_key              = aws_apigatewayv2_route.test["limited"].route_key
    throttling_burst_limit = 4
    throttling_rate_limit  = 0.4
  }

  depends_on = [aws_lambda_permission.api_gateway]
}

output "api_url" {
  value = aws_apigatewayv2_api.test.api_endpoint
}






terraform {
  required_version = "~> 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    tls = {
      source  = "hashicorp/tls"
      version = "~> 4.0"
    }
  }
}

provider "aws" {
  region = "ap-northeast-1"
}






```
#!/bin/bash

BASE="https://8z1zv7fx9k.execute-api.ap-northeast-1.amazonaws.com/"

for i in {1..20}; do
  URL="${BASE}${i}/test${i}/test${i}${i}/limited"
  echo "Requesting: $URL"
  curl -s -o /dev/null -w "Status [$i]: %{http_code}\n" "$URL" &
  sleep 0.1
done

wait
echo "All requests completed."
```

```
#!/bin/bash

BASE="https://8z1zv7fx9k.execute-api.ap-northeast-1.amazonaws.com/"

for i in {1..20}; do
  URL="${BASE}${i}/test${i}/test${i}${i}/unlimited"
  echo "Requesting: $URL"
  curl -s -o /dev/null -w "Status [$i]: %{http_code}\n" "$URL" &
  sleep 0.1
done

wait
echo "All requests completed."
```

```
