# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E5PA93FOOMP8A
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T09:50:35.537000+00:00 Using model: us.amazon.nova-lite-v1:0
Bedrock response: {"output": {"message": {"content": [{"text": "生成AI（Generative AI）とは、与えられたデータから新しいデータを生成する人工知能の一種です。これにより、テキスト、画像、音声などの様々な形式のコンテンツを作成できます。例えば、自然言語処理では文章や会話を生成し、画像生成では写真や絵を作り出すことができます。生成AIは、深層学習や強化学習などの技術を活用して、既存のデータから新しいパターンや構造を学習し、独自の創造性を示します。これにより、自動的にコンテンツを生成し、人間のクリエイティブな作業を支援したり、新しいアイデアを生み出したりすることができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 16, "outputTokens": 159, "totalTokens": 175, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
REPORT Duration: 3287.03 ms Billed Duration: 3661 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 373.39 ms
```

- 気づき・疑問：Terraformで変更計画を確認してから、36個のリソースをまとめて作成できた。個別にAWSのサービスを設定するよりも、構成を管理しやすいと感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraformを使ってAWS上にチャットアプリをデプロイし、ログイン、回答生成、APIの認証、実行ログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：
    - 実行日時：2026年12月13日18時50分35秒（JST）
    - 質問：生成AIとは何ですか？簡潔に説明してください。
    - モデル：us.amazon.nova-lite-v1:0
    - 入力16トークン、出力159トークン、合計175トークン
    - Lambda実行時間：3287.03 ms
    - 最大メモリ使用量：90 MB（割当128 MB）
  - 公開範囲：
    - CloudFrontのURLを知っていればログイン画面にアクセスできる。
    - Cognitoに登録されたユーザーのみログインできる構成になっている。
    - 一般利用者によるサインアップは許可されていない設定だった。
    - 認証情報なしでチャットAPIにアクセスするとHTTP 401が返った。
  - 構成：
    - CloudFront：aws_cloudfront_distribution.website
    - S3：aws_s3_bucket.website
    - Cognito：aws_cognito_user_pool.chatbot
    - API Gateway：aws_api_gateway_rest_api.chatbot
    - Lambda：aws_lambda_function.chat
    - Bedrock：Amazon Nova Liteによる回答生成
    - CloudWatch Logs：aws_cloudwatch_log_group.chat_lambda
    - IAM：aws_iam_role.chat_lambda
  - 月額試算：
    - 利用者100人、1日10回、月20日と仮定する。
    - 月間質問数：20,000回
    - 入力単価：100万トークンあたり0.06ドル
    - 出力単価：100万トークンあたり0.24ドル
    - 20,000 × (16 × 0.06 + 159 × 0.24) / 1,000,000
    - 月額推論費用：0.7824ドル
    - AWSの無料利用枠や他のAWSサービスの料金は含まない。
    - 1回の測定結果に基づく概算であり、会話履歴や回答の長さによって費用は変わる。
    - 参考：https://aws.amazon.com/bedrock/pricing/
    - 単価の参考：https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPTを手順の確認、ログの整理、料金計算、解答作成に利用した。コマンドの実行、AWSへのログイン、デプロイ、チャットの動作、APIの応答、ログの取得は自分で確認した。
- 気づき・疑問：今回の質問では入力より出力のトークン数が多く、推論費用の大部分が出力側だった。会話を続ける場合に入力トークン数や実行時間がどの程度増加するのか気になった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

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
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
