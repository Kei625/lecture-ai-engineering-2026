# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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

- STEP 4 の apply の最後の行： Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`： EHWL8E5CXP8QM
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-11-30T14:31:50.810000+00:00 2026/11/30/[$LATEST]98d5f00d9ffb45ceb439a014f9cc47c0 Using model: us.amazon.nova-lite-v1:0
2026-11-30T14:31:54.195000+00:00 2026/11/30/[$LATEST]98d5f00d9ffb45ceb439a014f9cc47c0 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need help with something, feel free to let me know."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 28, "totalTokens": 32, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-11-30T14:31:54.206000+00:00 2026/11/30/[$LATEST]98d5f00d9ffb45ceb439a014f9cc47c0 REPORT RequestId: 46a69667-c342-480f-b748-3edf4c296b37     Duration: 5148.78 ms    Billed Duration: 5518 ms Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 368.76 ms
```

- 気づき・疑問： planを見ることで実際に適用する前にどのリソースが作成されるかを確認できるのは便利だと感じました。Lambdaのログから、モデルが正しく呼び出されていることが確認でき、APIのレスポンスも期待通りでした。ログインせずにアクセスした場合に401エラーが返ることも確認でき、セキュリティが適切に機能していることがわかりました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：演習 STEP 1〜5 を実施し、初回デプロイ・ログイン後の動作・ログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-11-30 14:31:50〜54（UTC）にリクエストを処理。モデルは `us.amazon.nova-lite-v1:0`。トークン数は入力 4・出力 28（合計 32）。実行時間は 5148.78 ms（課金 5518 ms、コールドスタート Init 368.76 ms）、メモリ使用量は 128 MB 中 92 MB。
  - **公開範囲**：画面の URL（CloudFront）は誰でも開ける。API（POST /chat）は Cognito のトークンが必要で、ログイン前は 401。サインアップは無効（`allow_admin_create_user_only = true`）で、`allowed_emails` に書いたアドレスだけがログインできる。ログインしないと、チャット（API 呼び出し・回答の生成）ができない。
  - **構成**：
    - 画面の配信：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website`、`aws_s3_bucket_policy`・`public_access_block`・`cors_configuration`、`aws_s3_object.frontend` / `index_html` / `config_js`
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`resource.chat`、`authorizer.cognito`、`method` / `integration`（POST・OPTIONS）、`gateway_response.cors`、`deployment.chatbot`、`stage.prod`、`aws_lambda_permission.api_gateway`
    - アプリの処理：`aws_lambda_function.chat`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - 回答の生成：`aws_iam_role_policy.chat_lambda_bedrock`（共有 Bedrock ロールの AssumeRole 権限）と Lambda の環境変数 `MODEL_ID`
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
  - **月額試算**：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回/月。Nova Lite の単価は入力 $0.06 / 100 万トークン、出力 $0.24 / 100 万トークン。
    - ログの値（入力 4・出力 28）の場合：20,000 ×（4 × $0.06 + 28 × $0.24）/ 100 万 ≒ **$0.14/月**
    - 会話を続けて入力が増える場合（入力 500・出力 300 と仮定）：20,000 ×（500 × $0.06 + 300 × $0.24）/ 100 万 ≒ **$2.04/月**
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は別途かかる（無料利用枠を引く前の金額で、無料枠の条件は別に確認する）。
- AI ツールを使った箇所と、自分で確かめた範囲： ログから動作や公開範囲、構成の情報を探しまとめるのにAIツールを使用した。Nova Lite の単価や月額試算の計算、気づき・疑問は自分で行った。
- 気づき・疑問：ログの時刻を見ると、Using model が 50.81 秒、Bedrock response が 54.19 秒です。約 5.1 秒の実行のうち、約 3.4 秒が Bedrock の応答待ちであることがログより分かった。今回はNova Lite での応答時間でしたが、より大きなモデルでは応答時間が長くなる可能性があるため、ユーザー体験を考慮して応答時間の改善や非同期処理の検討が必要かもしれない。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：aws_lambda_function.chat の環境変数 MODEL_ID （"us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"）、~ update in-place 
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy.
aws_lambda_function.chat（update in-place）
  ~ "MODEL_ID" = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
- 変更の前後の結果（同じ質問での違い）：質問：Terraform の plan と apply の違いを、ちょうど 3 行の箇条書きで説明してください。各行は 40 文字以内にしてください。
"us.amazon.nova-micro-v1:0"：

```text
2026-12-02T06:11:59.452000+00:00 2026/12/02/[$LATEST]9753b13aedbd459ca2c1873718dbf3e9 Using model: us.amazon.nova-micro-v1:0
2026-12-02T06:12:02.129000+00:00 2026/12/02/[$LATEST]9753b13aedbd459ca2c1873718dbf3e9 Bedrock response: {"output": {"message": {"content": [{"text": "* `terraform plan` は変更をプレビュー。\n* `terraform apply` は計画を実際の変更に適用。\n* 両者でリソースの管理を効率化。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 39, "outputTokens": 45, "totalTokens": 84, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T06:12:02.132000+00:00 2026/12/02/[$LATEST]9753b13aedbd459ca2c1873718dbf3e9 REPORT RequestId: de4e719e-13e7-4f5a-b7a9-5d9051e0083a    Duration: 4475.77 ms    Billed Duration: 4819 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 342.56 ms
```

  - 回答：3 行・各 40 文字以内の条件は守れた。1・2 行目は正しいが、3 行目「両者でリソースの管理を効率化」は違いの説明になっておらず、行数を埋める内容だった。
  - トークン数は入力 39・出力 45、stopReason は `end_turn`。
  - Duration 4475.77 ms はコールドスタート（Init 342.56 ms）で、最初に自分のアカウントで Bedrock を呼んで `ThrottlingException` になり、共有の Bedrock ロールに切り替えた時間（約 1.45 秒）も含む。切り替えてから `Bedrock response` までは約 1.2 秒。
  - 推論の月額（20,000 回/月、この 1 回の量）：20,000 ×（39 × $0.035 + 45 × $0.14）/ 100 万 ≒ $0.15/月

"us.amazon.nova-lite-v1:0"（戻したあと）：

```text
2026-12-02T06:22:12.033000+00:00 2026/12/02/[$LATEST]38f86f41e5d84326ba638250c5d50b1a Using model: us.amazon.nova-lite-v1:0
2026-12-02T06:22:16.259000+00:00 2026/12/02/[$LATEST]38f86f41e5d84326ba638250c5d50b1a Bedrock response: {"output": {"message": {"content": [{"text": "* `plan` は変更点を表示する\n* `apply` は変更を実行する\n* 両者は異なるアクション"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 39, "outputTokens": 30, "totalTokens": 69, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T06:22:16.262000+00:00 2026/12/02/[$LATEST]38f86f41e5d84326ba638250c5d50b1a REPORT RequestId: 82f084ec-49fb-4fb9-8143-c00162642f6a    Duration: 5962.19 ms    Billed Duration: 6355 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 391.89 ms
```

  - 回答：3 行・各 40 文字以内の条件は守れた。1・2 行目は正しいが、3 行目「両者は異なるアクション」は Micro と同じく、違いの説明になっていない行数を埋める内容だった。
  - トークン数は入力 39・出力 30、stopReason は `end_turn`。
  - Duration 5962.19 ms もコールドスタート（Init 391.89 ms）で、`ThrottlingException` から共有ロールへの切り替えまで約 2.6 秒を含む。切り替えてから `Bedrock response` までは約 1.6 秒。
  - 推論の月額（20,000 回/月、この 1 回の量）：20,000 ×（39 × $0.06 + 30 × $0.24）/ 100 万 ≒ $0.19/月

| 項目 | Nova Micro（変更後） | Nova Lite（変更前の設定） |
|---|---|---|
| 条件（3 行・各 40 文字以内） | 守れた | 守れた |
| 3 行目の内容 | 違いの説明でない | 違いの説明でない |
| トークン数（入力・出力） | 39・45 | 39・30 |
| Bedrock の応答待ち（共有ロールへ切り替えてから） | 約 1.2 秒 | 約 1.6 秒 |
| Duration（どちらもコールドスタート） | 4475.77 ms | 5962.19 ms |
| 推論の月額（この 1 回の量 × 20,000 回） | 約 $0.15 | 約 $0.19 |

  - まとめ：この質問では、回答の質に差は見えなかった（どちらも条件は守り、3 行目は中身が薄い）。Micro は出力トークンが多かったが単価が安く、月額は約 8 割になった。Duration の差の多くは `ThrottlingException` からの切り替え時間の違い（約 1.45 秒と約 2.6 秒）で、モデルの速さの差ではない。各モデル 1 回ずつで temperature が 0.7 のため、差は偶然の範囲かもしれない。

- 戻し方と、戻した結果：`terraform.tfvars` の `model_id` を手で `us.amazon.nova-lite-v1:0` に書き直し、plan を作って差分を読んでから apply した。戻したあとのログで `Using model: us.amazon.nova-lite-v1:0` を確認した（上のログ）。
  - 戻すときの plan の最後の行：（`terraform show -no-color day7.tfplan | sed ...` の結果から貼る）

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
