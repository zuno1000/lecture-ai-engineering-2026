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
- STEP 4 の `cloudfront_distribution_id`：EMQ5SRWFYDHW9
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T08:03:14.419000+00:00 2026/12/07/[$LATEST]58987ab68e834e7fbc848aea3a76f68c Using model: us.amazon.nova-lite-v1:0
2026-12-07T08:03:15.179000+00:00 2026/12/07/[$LATEST]58987ab68e834e7fbc848aea3a76f68c Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをして過ごしていますか？何かお手伝いできることはありますか？質問があれば、いつでも聞いてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 35, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T08:03:15.199000+00:00 2026/12/07/[$LATEST]58987ab68e834e7fbc848aea3a76f68c REPORT RequestId: b8eca61f-a899-4848-bf01-67d7d7623e1a   Duration: 2594.67 ms    Billed Duration: 2930 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 334.50 ms
2026-12-07T08:03:58.959000+00:00 2026/12/07/[$LATEST]58987ab68e834e7fbc848aea3a76f68c Using model: us.amazon.nova-lite-v1:0
2026-12-07T08:03:59.794000+00:00 2026/12/07/[$LATEST]58987ab68e834e7fbc848aea3a76f68c Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの天気情報は提供できません。最新の天気情報は、天気予報のウェブサイトやアプリ、または地元の気象局のウェブサイトで確認することをお勧めします。例えば、ウェザーニュース、tenki.jp、または気象庁のウェブサイトなどが信頼できる情報源です。\n\n天気をチェックすることで、外出先での服装や計画に役立つかもしれません。安全で快適な一日をお過ごしください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 50, "outputTokens": 109, "totalTokens": 159, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T08:03:59.799000+00:00 2026/12/07/[$LATEST]58987ab68e834e7fbc848aea3a76f68c REPORT RequestId: 31bff750-574e-47c2-a1f0-b3a7d4168aa2   Duration: 840.22 ms     Billed Duration: 841 ms Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-07T08:04:09.629000+00:00 2026/12/07/[$LATEST]58987ab68e834e7fbc848aea3a76f68c Using model: us.amazon.nova-lite-v1:0
2026-12-07T08:04:10.284000+00:00 2026/12/07/[$LATEST]58987ab68e834e7fbc848aea3a76f68c Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、リアルタイムの時間情報は提供できません。時計やスマートフォン、PCの時計など、身近にあるデバイスで現在の時間を確認することをお勧めします。\n\nもし何か他にお手伝いできることがあれば、いつでも教えてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 168, "outputTokens": 61, "totalTokens": 229, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T08:04:10.286000+00:00 2026/12/07/[$LATEST]58987ab68e834e7fbc848aea3a76f68c REPORT RequestId: 7a52c9d1-1b59-4a49-af1b-378384fb3a1e   Duration: 656.28 ms     Billed Duration: 657 ms Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-07T08:04:19.598000+00:00 2026/12/07/[$LATEST]58987ab68e834e7fbc848aea3a76f68c Using model: us.amazon.nova-lite-v1:0
2026-12-07T08:04:20.067000+00:00 2026/12/07/[$LATEST]58987ab68e834e7fbc848aea3a76f68c Bedrock response: {"output": {"message": {"content": [{"text": "1 + 1 は 2 です。数学の基本ですね。何か他の質問やお手伝いできることがあれば、どうぞお知らせください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 239, "outputTokens": 37, "totalTokens": 276, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T08:04:20.069000+00:00 2026/12/07/[$LATEST]58987ab68e834e7fbc848aea3a76f68c REPORT RequestId: 7e49b80c-cadd-49e7-8378-7b5cb533fe9a   Duration: 501.07 ms     Billed Duration: 502 ms Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-07T08:04:29.545000+00:00 2026/12/07/[$LATEST]58987ab68e834e7fbc848aea3a76f68c Using model: us.amazon.nova-lite-v1:0
2026-12-07T08:04:32.104000+00:00 2026/12/07/[$LATEST]58987ab68e834e7fbc848aea3a76f68c Bedrock response: {"output": {"message": {"content": [{"text": "円周率（π）の最初の100桁は以下の通りです：\n\n```\n3.1415926535 8979323846 2643383279 5028841971 6939937510\n5820974944 5923078164 0628620899 8628034825 3421170679\n8214808651 3282306647 0938446095 5058223172 5359408128\n4811174502 8410270193 8521105559 6446229489 5493038196\n```\n\n円周率は非有理数で無限小数であり、その値は無数に続きます。上記は最初の100桁までの部分です。もしもっと長い桁数が必要であれば、ウェブ上の数学リソースや数値計算ツールをご利用ください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 293, "outputTokens": 312, "totalTokens": 605, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T08:04:32.119000+00:00 2026/12/07/[$LATEST]58987ab68e834e7fbc848aea3a76f68c REPORT RequestId: 60e9b5a6-8548-4139-b342-ac725197abeb   Duration: 2573.77 ms    Billed Duration: 2574 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：planで作成のみ36件であることを確かめてからapplyした。ログインなしのAPI呼び出しは401になり、API Gatewayの段階で止まることを確認した。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：AWSへのSSOログイン、state用バケットの作成、画面のビルド、plan・applyによる初回デプロイ、ログイン・質問・401・ログの確認、月額試算
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作
- 2026-12-07 08:03〜08:04（UTC）において5回質問し、すべて返答があることを確認した。モデルはus.amazon.nova-lite-v1:0、stopReasonはすべてend_turnであった。トークン数は入力2〜293、出力35〜312。実行時間は約0.5〜2.6秒で、初回はコールドスタートが加わり2.6秒、出力312トークンの回も2.6秒かかった。メモリは128MB中90MB使用であった。

公開範囲
- 画面のURLは誰でも開くことができるがログインできるのはallowed_emailsに書いた自分のアドレスだけであり、画面からサインアップすることはできない。APIはCognitoのトークンが必要であるため、ログインなしのcurlは401になりLambdaは呼ばれない。

構成

| 役割 | リソース |
|---|---|
| 画面の配信（CDN） | aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website |
| 画面ファイルの保存 | aws_s3_bucket.website（＋ bucket_policy・public_access_block・cors_configuration）、aws_s3_object.index_html・config_js・frontend |
| 利用者の認証 | aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0] |
| API の入口 | aws_api_gateway_rest_api.chatbot、aws_api_gateway_resource.chat、aws_api_gateway_method.chat_post、aws_api_gateway_integration.chat_post、aws_api_gateway_authorizer.cognito、aws_api_gateway_deployment.chatbot、aws_api_gateway_stage.prod |
| アプリの処理 | aws_lambda_function.chat、aws_iam_role.chat_lambda、aws_lambda_permission.api_gateway |
| 回答の生成 | aws_iam_role_policy.chat_lambda_bedrock、Lambda の環境変数 MODEL_ID |
| ログ | aws_cloudwatch_log_group.chat_lambda、aws_iam_role_policy_attachment.chat_lambda_basic |

月額試算

- 前提：利用者100人 × 1日10回 × 20日 = 20,000回/月。1回あたりのトークン数は今回の5回の平均。単価はNova Liteで100万トークンあたり入力$0.06、出力$0.24。
- 入力：20,000 × 150.4 = 3.008M × $0.06 = $0.18
- 出力：20,000 × 110.8 = 2.216M × $0.24 = $0.53
- 推論の月額：約$0.71。会話が続くと履歴が入力に含まれて増えるため、長い会話が多いとこれより高くなると推察される。Lambda・API Gateway・CloudFront・S3・CloudWatch Logsの料金は別にかかる。
- AI ツールを使った箇所と、自分で確かめた範囲：手順の整理と記録の下書きにClaudeを使用した。コマンドの実行、plan・ログの確認、数値の計算の確認は自分で行った。
- 気づき・疑問：会話を続けるとinputTokensが毎回増え、履歴を全部送っていることがログから分かった。初回だけInit Durationが確認できたことから、コールドスタートであることを確認することができた。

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
