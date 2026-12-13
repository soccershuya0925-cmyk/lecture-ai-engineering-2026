# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：EMCZ9TDDJN2JW
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ：

```text
2026-12-07T03:26:05.613000+00:00 2026/12/07/[$LATEST]eb157f2e4eff447b988f220f54ebd42c Using model: us.amazon.nova-lite-v1:0
2026-12-07T03:26:06.459000+00:00 2026/12/07/[$LATEST]eb157f2e4eff447b988f220f54ebd42c Bedrock response: {"output": {"message": {"content": [{"text": "よろしくお願いします！何かお手伝いできることがあれば、いつでも教えてください。楽しい時間を過ごしましょう！質問や相談があれば、どんどん聞いてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 42, "totalTokens": 46, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T03:26:06.475000+00:00 2026/12/07/[$LATEST]eb157f2e4eff447b988f220f54ebd42c REPORT RequestId: c6bda152-b8b8-4c1c-a5c5-f3e25c21a98d	Duration: 2642.84 ms	Billed Duration: 2943 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 299.54 ms
```

- 気づき・疑問：自分のアカウントの Bedrock がそのまま使えたので、共有の Bedrock への切り替え（`Switching to the shared Bedrock role`）はログに出なかった。ログインしないで API を呼ぶと 401 になり、Lambda のログには何も出なかった＝API Gateway の段階で止まっている。最初の 1 回は Init Duration（約 0.3 秒）が付き、全体で約 2.6 秒かかった。

## 宿題

- どこまで進んだか：基礎・実装
- やったこと：演習の STEP 1〜6 を通し、基礎の 4 つを記録した。実装では `terraform.tfvars` の `model_id` を Nova Lite から Nova Micro に変え、plan で差分を読んでから再デプロイし、同じ質問で前後を比べた。そのあと Nova Lite に戻した。
- 基礎の記録：
  - 動作：2026-12-07 12:26（日本時間）に画面から質問。使ったモデル＝us.amazon.nova-lite-v1:0、トークン数＝入力 4・出力 42、実行時間＝2642.84 ms（初回のため Init Duration 299.54 ms が付いた）。2 回目の質問（入力 14・出力 8）は 448.13 ms。
  - 公開範囲：画面の URL（CloudFront）は誰でも開けるが、ログイン画面しか出ない。ログインできるのは `allowed_emails` に書いた 1 アドレスだけで、画面からのサインアップはできない（Create Account のタブが無い）。API はログインのトークンが無いと 401 で、質問の送信と回答の取得はできない。
  - 構成（`terraform state list` から）：画面の配信＝aws_cloudfront_distribution.website／画面ファイルの保存＝aws_s3_bucket.website と aws_s3_object（index.html・config.js・assets）／認証＝aws_cognito_user_pool.chatbot・aws_cognito_user_pool_client.chatbot・aws_cognito_user.allowed[0]／API の入口＝aws_api_gateway_rest_api.chatbot・aws_api_gateway_authorizer.cognito・aws_api_gateway_stage.prod／アプリの処理＝aws_lambda_function.chat／回答の生成の権限＝aws_iam_role_policy.chat_lambda_bedrock／ログ＝aws_cloudwatch_log_group.chat_lambda。
  - 月額試算（推論だけ）：単価は AWS Price List API（AmazonBedrock・us-east-1、2026-12-07 取得）で Nova Lite＝入力 $0.00006／1K トークン、出力 $0.00024／1K トークン。質問数＝100 人 × 1 日 10 回 × 20 日＝20,000 回。
    - ログと同じ 1 回（入力 4・出力 42）なら：20,000 ×（4 × 0.00006 ＋ 42 × 0.00024）÷ 1,000 ＝ 約 $0.21／月
    - 会話を続けて入力が増える場合（入力 300・出力 300 と仮定）：20,000 ×（300 × 0.00006 ＋ 300 × 0.00024）÷ 1,000 ＝ $1.80／月
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は、この金額に入っていない（無料利用枠の条件は別に確かめる必要がある）。
- AI ツールを使った箇所と、自分で確かめた範囲：Codespace の中のコマンド（SSO の設定、state のバケット作成、plan・apply、curl、ログの取得、実装の変更と戻し）と、この answer.md の下書きは AI（Claude Code）が行った。AWS のアクセスポータルへのログインと許可、アプリへのログインとパスワードの変更、画面からの質問は自分で行い、回答が返ることを画面で確かめた。plan が 36 to add・0 to destroy で、Lambda の権限が bedrock:InvokeModel と InvokeModelWithResponseStream（と共有ロール用の sts:AssumeRole）だけであることは、適用前に確かめた。
- 気づき・疑問：推論の料金は 1 回あたりでは小さいが、会話の履歴を毎回入力に入れるので、会話が長いほど入力のトークンが増えて料金が上がる。履歴をどこで切るかが料金に効きそうだと思った。

### 実装 の記録

- 変更したところと理由：`terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変えた。短い質問なら、より安いモデルでも同じ答えになるかを確かめるため（単価は入力 $0.000035・出力 $0.00014／1K トークン）。
- plan の差分：Plan: 0 to add, 1 to change, 0 to destroy.／変わるリソース＝aws_lambda_function.chat（update in-place）の環境変数 `MODEL_ID` だけ（"us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"）。
- 変更の前後の結果（同じ質問「日本の首都はどこですか？一文で答えてください。」を Lambda に直接送った）：

```text
2026-12-07T03:28:04.045000+00:00 2026/12/07/[$LATEST]eb157f2e4eff447b988f220f54ebd42c Bedrock response: {"output": {"message": {"content": [{"text": "日本の首都は東京です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 14, "outputTokens": 8, "totalTokens": 22, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T03:28:04.055000+00:00 2026/12/07/[$LATEST]eb157f2e4eff447b988f220f54ebd42c REPORT RequestId: fc7bcab7-257c-43a0-854b-dccdaec06ca7	Duration: 448.13 ms	Billed Duration: 449 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
2026-12-07T03:29:02.222000+00:00 2026/12/07/[$LATEST]a7d9c254365348d2aa154dc6b69c1b3c Bedrock response: {"output": {"message": {"content": [{"text": "日本の首都は東京です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 14, "outputTokens": 8, "totalTokens": 22, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T03:29:02.235000+00:00 2026/12/07/[$LATEST]a7d9c254365348d2aa154dc6b69c1b3c REPORT RequestId: 8cd68ec5-8b81-452e-8f87-27e8ceeee1b5	Duration: 2730.99 ms	Billed Duration: 3127 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 395.37 ms
```

  - 答えはどちらも「日本の首都は東京です。」、トークン数も同じ（入力 14・出力 8）。前（Nova Lite）は 448.13 ms、後（Nova Micro）は 2730.99 ms だったが、後は更新直後の 1 回目で Init Duration（395.37 ms）が付いており、モデルの差だけとは言えない。
  - 1 回あたりの推論の料金は、Nova Lite が約 $0.0000028、Nova Micro が約 $0.0000016（約 58%）。
- 戻し方と、戻した結果：`terraform.tfvars` の `model_id` を手で `us.amazon.nova-lite-v1:0` に書き直し、plan（Plan: 0 to add, 1 to change, 0 to destroy.・MODEL_ID が micro -> lite）を読んで apply した（Apply complete! Resources: 0 added, 1 changed, 0 destroyed.）。そのあとの `terraform plan` は No changes.

## 片付け

- 片付けの状況：済み（2026-12-13）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除：済み（delete-state-bucket.sh で削除。head-bucket は 404 Not Found）
