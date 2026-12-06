# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： `  + website_bucket_name        = (known after apply)`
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

- STEP 4 の apply の最後の行： `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`： "E1KLR4V6U3Z1G"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）： `HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

     ```text
     2026-12-05T05:29:44.877000+00:00 2026/12/05/[$LATEST]d9d0321bd2d44795aed59dbee787bb78 Using model: us.amazon.nova-lite-v1:0
     2026-12-05T05:29:47.078000+00:00 2026/12/05/[$LATEST]d9d0321bd2d44795aed59dbee787bb78 Bedrock response: {"output": {"message": {"content": [{"text": "Bedrock Chatbotとは、Amazon Web Services (AWS) が提供する自然言語処理（NLP）および機械学習サービスに基づく、チャットボット構築のためのプラットフォームです。このプラットフォームは、開発者が高度なAIチャットボットを迅速かつ効率的に作成、展開、管理できるように設計されています。\n\n主な特徴と機能には以下が含まれます：\n\n1. **高度な自然言語理解（NLU）**：Bedrock Chatbotは、ユーザーのテキスト入力を正確に理解し、適切な応答を生成するために強力な自然言語理解機能を提供します。\n\n2. **機械学習の柔軟性**：開発者は、AWS Bedrockを通じて利用可能な幅広い機械学習モデルやサービスを活用して、独自のチャットボットロジックを構築できます。\n\n3. **統合されたサービス**：AWSの他のサービス（例：Lambda、API Gateway、DynamoDBなど）とシームレスに統合できるため、チャットボットの機能を拡張し、カスタムソリューションを構築することが容易です。\n\n4. **スケーラビリティと信頼性**：AWSのインフラストラクチャを利用することで、チャットボットは高度なスケーラビリティと信頼性を実現できます。これにより、大規模なユーザーベースに対応することが可能になります。\n\n5. **開発者フレンドリー**：AWSが提供する開発者ツールやサポートを通じて、開発者はチャットボットの構築と管理を容易に行えます。\n\nBedrock Chatbotは、企業が顧客エンゲージメントを向上させ、自動化されたサポートを提供し、業務効率を高めるための強力なツールとなります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 396, "totalTokens": 402, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
     2026-12-05T05:29:47.080000+00:00 2026/12/05/[$LATEST]d9d0321bd2d44795aed59dbee787bb78 REPORT RequestId: 573b5d19-1bb1-4adc-9467-113aa726a257    Duration: 3960.06 ms    Billed Duration: 4284 ms Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 323.34 ms
     ```

- 気づき・疑問： AWS の webサイトでは手軽な雰囲気が醸し出されていたが、実際はファイル数や手続きが多く複雑

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装
- やったこと：
     - 基礎： 初回デプロイを完了し、動作を確かめます
     - 実装： 設定かコードを 1 か所変更し、差分を読んで再デプロイします
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     - 動作：
          - 時刻： 2026-12-05T05:29:44.877000+00:00 ～ 2026-12-05T05:29:47.080000+00:00
          - 使ったモデル： `us.amazon.nova-lite-v1:0`
          - トークン数： 合計 402 (入力 6, 出力 396)
          - 実行時間： 3960.06 ms (`Duration`)
     - 公開範囲： 登録済み email address・変更済み password 保有者
     - 構成 `terraform state list`：
          ```
          data.archive_file.chat_lambda
          data.aws_caller_identity.current
          data.aws_cloudfront_cache_policy.caching_optimized
          data.aws_cloudfront_response_headers_policy.security_headers
          data.aws_iam_policy_document.chat_lambda_bedrock
          data.aws_iam_policy_document.lambda_assume_role
          data.aws_iam_policy_document.website_bucket
          data.aws_region.current
          aws_api_gateway_authorizer.cognito
          aws_api_gateway_deployment.chatbot
          aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
          aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
          aws_api_gateway_integration.chat_post
          aws_api_gateway_integration.options["chat"]
          aws_api_gateway_integration.options["root"]
          aws_api_gateway_integration_response.options["chat"]
          aws_api_gateway_integration_response.options["root"]
          aws_api_gateway_method.chat_post
          aws_api_gateway_method.options["chat"]
          aws_api_gateway_method.options["root"]
          aws_api_gateway_method_response.options["chat"]
          aws_api_gateway_method_response.options["root"]
          aws_api_gateway_resource.chat
          aws_api_gateway_rest_api.chatbot
          aws_api_gateway_stage.prod
          aws_cloudfront_distribution.website
          aws_cloudfront_origin_access_control.website
          aws_cloudwatch_log_group.chat_lambda
          aws_cognito_user.allowed[0]
          aws_cognito_user_pool.chatbot
          aws_cognito_user_pool_client.chatbot
          aws_iam_role.chat_lambda
          aws_iam_role_policy.chat_lambda_bedrock
          aws_iam_role_policy_attachment.chat_lambda_basic
          aws_lambda_function.chat
          aws_lambda_permission.api_gateway
          aws_s3_bucket.website
          aws_s3_bucket_cors_configuration.website
          aws_s3_bucket_policy.website
          aws_s3_bucket_public_access_block.website
          aws_s3_object.config_js
          aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
          aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
          aws_s3_object.index_html
          ```

     - 月額試算： USD 1.908 (305.28円、$/160円換算)
          1. 1 か月の質問数を仮定： 利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回;
          2. 1 回あたりの入力・出力のトークン数： 入力 6, 出力 396;
          3. 使ったモデル（Amazon Nova Lite `us.amazon.nova-lite-v1:0`; region "us-east-1 米国東部（バージニア北部）"; "地理的クロスリージョン推論およびリージョン内"; "Standard Tier"）の入力・出力の単価 (https://aws.amazon.com/jp/bedrock/pricing/)：
               - Price per 1M input tokens: USD 0.06;
               - Price per 1M output tokens: USD 0.24;
          4. 20,000 回 × (6/1M × 0.06 + 396/1M × 0.24) = USD 1.908 (305.28円、160円/$換算)
- AI ツールを使った箇所と、自分で確かめた範囲：
     - AI ツールを使った箇所：
          - `Rebuild Containder` ができず（検索結果に該当なし）、原因（結果的に、拡張機能が未インストール）を調べた;
          - 複数ある "Duration" の違い（どれが "実行時間" に該当するか）を調べた;
          - "`terraform state list` で一覧を表示" の仕方を調べた;
     - 自分で確かめた範囲： 全部
- 気づき・疑問： region により単価が異なる ("米国東部" < "アジアパシフィック")

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
     - 変更したところ： モデル (`terraform.tfvars` の `us.amazon.nova-lite-v1:0` → `us.amazon.nova-micro-v1:0`);
     - 理由： 最終課題に向けて、Nova Micro に興味があったから;
- plan の差分（最後の行と、変わるリソース）：
     - 最後の行： `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`;
     - 変わるリソース：
          ```
          # aws_lambda_function.chat will be updated in-place
          ~ resource "aws_lambda_function" "chat" {
               id                             = "simplechat-chat"
               tags                           = {}
               # (32 unchanged attributes hidden)

               ~ environment {
                    ~ variables = {
                    ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                         # (1 unchanged element hidden)
                    }
               }

               # (3 unchanged blocks hidden)
          }
          ```
- 変更の前後の結果（同じ質問での違い）：
     - 要旨や論調は変わらず;
     - 初期化に要する時間は Nova Lite の方が短く、実行時間・課金対象時間は Nova Micro の方が短い（56 tokens 差の影響?）;

     || Nova Lite | Nova Micro |
     |-|-|-|
     | inputTokens（同じ質問） | 6 | 6 |
     | outputTokens | 396 | 340 |
     | totalTokens | 402 | 346 |
     |  |  |  |
     | Duration | 3960.06 ms | **3344.63 ms** |
     | Billed Duration | 4284 ms | **3705 ms** |
     | Memory Size（変わらず） | 128 MB | 128 MB |
     | Max Memory Used（変わらず） | 90 MB | 90 MB |
     | Init Duration | **323.34 ms** | 360.20 ms |

- 戻し方と、戻した結果：
     - 戻し方：
          1. `terraform.tfvars` の `us.amazon.nova-micro-v1:0` → `us.amazon.nova-lite-v1:0`;
          2. 以下のコマンド実行：
               ```
               cd simplechat/terraform
               terraform plan -out=day7.tfplan
               terraform apply day7.tfplan
               ```
     - 戻した結果：
          ```
          Plan: 0 to add, 1 to change, 0 to destroy.

          Changes to Outputs:
          ~ model_id                   = "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"

          ...

          Saved the plan to: day7.tfplan

          ...

          Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
          ```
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

- 片付けの状況：済
- `terraform destroy` の最後の行： `Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）： `バケット simplechat-tfstate-<アカウント ID>-us-east-1 を削除しました。`
