# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
resource "aws_lambda_function" "chat" {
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-e1304439c4a75de07898c8eacd"
- STEP 4 の `cloudfront_distribution_id`："ES1CO8D1RDK9F"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Bedrock response: {"output": {"message": {"content": [{"text": "「Bedrock」は英語で「岩盤」や「基盤」を意味します。この言葉は様々な文脈で使用され、その意味は状況によって異なります。\n\n1. **コンピュータとゲーム**: \n   - Minecraftのプラットフォームの一つとして「Bedrock Edition」があります。これは主にモバイルデバイス、コンソール、Windows 10、Xbox Cloud Gaming、Lumiaなどのデバイスで動作するバージョンです。Java Editionとは異なるコードベースを使用しています。\n\n2. **地質学**:\n   - 地質学では、「bedrock」は地表の下に存在する固体の岩石層を指します。これは土壌や堆積物の下にある主要な岩盤の層で、地球の構造を形成しています。\n\n3. **建設**:\n   - 建設業界では、基礎となる岩盤のことを指すことがあります。建物の基礎を設置する際に、この岩盤に達することが重要です。\n\n4. **比喩的用法**:\n   - 比喩的に使用されることもある。例えば、「彼の信念はBedrock（基盤）のような堅固なものだ」といった表現は、その人の信念が揺るがないことを意味します。\n\nこのように、「Bedrock」は様々な分野で異なる意味を持っていますが、いずれの場合も「強固な基盤」や「土台」といったニュアンスが含まれています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 318, "totalTokens": 321, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T15:10:55.645000+00:00 2026/12/03/[$LATEST]cb24986342c3441699811aa0d4fd1def REPORT RequestId: cae07336-2406-4f54-a1e9-c90cbc707b0c  Duration: 4647.63 ms     Billed Duration: 5022 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 373.47 ms
```

- 気づき・疑問：Bedrockを使ってチャットボットと会話することができた。しかしBedrockについて聞いてみたら、一般的なBedrockの用語の一覧が出てきてしまった。GeminiやGithub Copilotに比べると性能は劣っていると感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：Nova Lite（us.amazon.nova-lite-v1:0）で回答を確認。ログは入力3・出力318トークン、Lambda実行時間は約4.65秒。
  - 公開範囲：ログイン必須で、登録済みメールアドレスのみ利用可能。未ログイン時のAPI応答は401。
  - 構成：CloudFront・S3で画面を配信し、Cognitoで認証。API Gateway → Lambda → Bedrockで回答を生成し、CloudWatch Logsに記録。
  - 月額試算：Nova Liteの料金は入力 $0.06／100万トークン、出力 $0.24／100万トークン。ログと同じ使用量で月20,000回なら、推論料金は 約$1.53（他のAWSサービス料金は別）。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AIツールはログから上記項目の情報を抽出することとBedrockの単価を料金ページで調べることに使用。ログの該当箇所と料金ページのURLを表示するために使用し、目視で確認した。
- 気づき・疑問：AIをつかって調査すると進めやすいことに気づけてよかった。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-xxxxxxxxxxxx-us-east-1 を削除しました。
