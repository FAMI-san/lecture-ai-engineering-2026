# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
Plan: 36 to add, 0 to change, 0 to destroy.

# aws_iam_role_policy.chat_lambda_bedrock will be created
  + resource "aws_iam_role_policy" "chat_lambda_bedrock" {
      + id          = (known after apply)
      + name        = "bedrock-invoke"
      + name_prefix = (known after apply)
      + policy      = jsonencode(
            {
              + Statement = [
                  + {
                      + Action   = [
                          + "bedrock:InvokeModelWithResponseStream",
                          + "bedrock:InvokeModel",
                        ]
                      + Effect   = "Allow"
                      + Resource = "*"
                    },
                  + {
                      + Action   = "sts:AssumeRole"
                      + Effect   = "Allow"
                      + Resource = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
                    },
                ]
              + Version   = "2012-10-17"
            }
        )
      + role        = (known after apply)
    }
```

- STEP 4 の apply の最後の行：s
- STEP 4 の `cloudfront_distribution_id`：
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
cloudfront_distribution_id = "E3CY7DVO7E0QQ7"
HTTP/2 401 
と改称され、1947年（昭和22年）に現在の名称に改められた。\n\n東京大学は日本を代表する最高学府の一つであり、幅広い分野にわたる研究と教育で知られている。学部、大学院、専門職大学院、そして複数の研究所を有し、文系、理系、医学系、工学系、法学系、経済学系など多岐にわたる専攻を提供している。\n\n東京大学は、国内外の大学ランキングで常に上位に位置しており、特に理系分野では世界トップクラスの評価を受けている。多くのノーベル賞受賞者や著名な研究者を輩出しており、その学術的影響力は非常に大きい。\n\n東京大学のキャンパスは、本郷キャンパス（文京区）と白金キャンパス（港区）に大きく分かれており、それぞれが独自の歴史と特徴を持つ。また、駒場キャンパス（世田谷区）や柏キャンパス（千葉県柏市）なども含め、広大な敷地と充実した研究環境を提供している。\n\n学生生活においても、東京大学は活発なサークル活動や学生自治会を通じて、学生たちに豊かな経験と多様な活動の機会を提供している。\n\n東京大学は、日本の高等教育の中心として、そして世界の学術コミュニティにおいて重要な役割を果たし続けている。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 384, "totalTokens": 387, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T03:37:17.206000+00:00 2026/12/05/[$LATEST]294b74db9b424ac1821496e5d996fc84 REPORT RequestId: 8bf1c71f-b9dc-467b-989f-ea046fa87c31    Duration: 4998.96 ms   Billed Duration: 5287 ms Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 287.45 ms
2026-12-05T03:37:31.361000+00:00 2026/12/05/[$LATEST]294b74db9b424ac1821496e5d996fc84 Using model: us.amazon.nova-lite-v1:0
2026-12-05T03:37:36.079000+00:00 2026/12/05/[$LATEST]294b74db9b424ac1821496e5d996fc84 Bedrock response: {"output": {"message": {"content": [{"text": "東京大学の「白金（しろかね）キャンパス」は、東京都港区にある大学の施設の一つです。白金キャンパスは、東京大学のキャンパスの中でも特に理系学部（理学部、工学部、医学部など）や理系系研究所が集中しているエリアです。以下に白金キャンパスに関する詳細を示します：\n\n### 主な特徴\n\n1. **立地**:\n   - 白金キャンパスは、東京都港区白金台に位置しています。東京の都心部から少し離れた場所にありますが、交通の便が良く、複数の駅からアクセス可能です。\n\n2. **施設**:\n   - 白金キャンパスには、多くの理系学部や研究所が設置されており、特に工学部、理学部、医学部などの施設が充実しています。\n   - キャンパス内には、講義室、実験室、研究室、図書館、体育館、学生寮など、様々な教育・研究施設が設備されています。\n   - 多くの実験施設や研究設備があり、最先端の研究活動が行われる場所となっています。\n\n3. **周辺環境**:\n   - 白金キャンパスは、自然豊かな環境に囲まれています。広い緑地や公園が多く、散歩やジョギングをするのに適しています。\n   - キャンパス周辺には、商業施設や飲食店、スーパーマーケットなども多く、学生生活をサポートするインフラが整っています。\n\n4. **交通アクセス**:\n   - 白金キャンパスへのアクセスは、JR山手線の目黒駅や都営地下鉄大江戸線の赤羽橋駅、白金高輪駅などが便利です。また、東京メトロ南北線の白金高輪駅からも徒歩圏内です。\n\n### 主な学部と研究所\n\n1. **工学部**:\n   - 工学部は、幅広い工学分野の教育と研究を行っています。機械工学、電気工学、情報工学、建築学、化学工学など多岐にわたる専攻を提供しています。\n\n2. **理学部**:\n   - 理学部は、基礎科学の研究と教育に重点を置いており、物理学、化学、数学、生物学などの分野で幅広"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 397, "outputTokens": 512, "totalTokens": 909, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T03:37:36.086000+00:00 2026/12/05/[$LATEST]294b74db9b424ac1821496e5d996fc84 REPORT RequestId: cfc3d167-eed5-49ab-aa78-20bcd377a0aa    Duration: 4725.97 ms   Billed Duration: 4726 ms Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作:2026-12-05 03:37 UTC、us.amazon.nova-lite-v1:0 を使用。入力397・出力512トークン、実行時間約4.73秒。stopReason: max_tokens で、回答は上限に達して途中で終了。
構成:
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
月額試算:
演習の例（月20,000回）と、ログの1回分（入力397・出力512トークン）で計算すると、推論料金は概算 月約 $2.93 です。

Amazon Nova Lite v1 の単価を入力 $0.06／100万トークン、出力 $0.24／100万トークンとして計算しています。


20,000 × (397 × 0.06 + 512 × 0.24) ÷ 1,000,000= $2.934
- AI ツールを使った箇所と、自分で確かめた範囲：指定の箇所がどこにあるのかを目視で確かめたどこにあるのかを目視で確かめた。エラーが出た際に、対応策を参照するためにAIツールを用いた。
- 気づき・疑問：AI21 Labs　jurassic 2 ultraはOpen AIのAstraよりも性能は圧倒的に低いはずなのに、月の利用料金が8ドルも高いことに驚いてしまった。あるベンダーによって複数社のモデルが提供される場合は値段と性能が必ずしも比例するわけではないことがわかった。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
