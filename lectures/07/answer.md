# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
  Plan: 36 to add, 0 to change, 0 to destroy.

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

- STEP 4 の apply の最後の行：
  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：
  E2EP6QCFPDX6X0

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
  HTTPステータスコード：401
  レスポンス：{"message":"Unauthorized"}
  ステータスコードのみを取得するcurlコマンドでも401を確認した。

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-01T14:39:49.084000+00:00 2026/12/01/[$LATEST]6979b2c2fca44ef5bfcdceece5238c76 Using model: us.amazon.nova-lite-v1:0
2026-12-01T14:39:50.538000+00:00 2026/12/01/[$LATEST]6979b2c2fca44ef5bfcdceece5238c76 Bedrock response: {"output": {"message": {"content": [{"text": "人工知能（AI）とは、コンピューターが人間に類似した知的行動を示すように設計されたシステムのことです。機械学習、自然言語処理、知識表現などの技術を用いて、データから学習し、自動的に判断や意思決定を行うことができます。AIはさまざまな分野で応用され、医療、金融、交通など、効率化や新たな価値創造に貢献しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 18, "outputTokens": 101, "totalTokens": 119, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T14:39:50.545000+00:00 2026/12/01/[$LATEST]6979b2c2fca44ef5bfcdceece5238c76 REPORT RequestId: 9ef9a2f0-b9d2-41f1-aad9-98ad445568fd  Duration: 3207.59 ms    Billed Duration: 3565 ms      Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 357.01 ms
```

- 気づき・疑問：

  Terraformを利用することで、複数のAWSサービスから構成されるAIチャットアプリケーションのインフラを一括して構築できることを確認した。特に、planによって実際の構築前にリソースの変更内容や権限設定を確認できる点は、安全なシステム運用において重要であると感じた。

  また、CognitoとAPI Gatewayを組み合わせることで、未認証ユーザーによるAIモデルの利用を防止できることを実際に確認した。AIアプリケーションの開発では、モデルの回答精度だけでなく、認証・認可、アクセス制御、ログ管理、利用料金の管理も重要であると理解した。

  CloudWatch Logsから入力・出力トークン数や処理時間を取得できるため、これらの情報を活用することで、性能評価や運用コストの見積もりが可能になると考えた。

  一方、実運用においては、Bedrockの呼び出し権限の最小化や、利用者数の増加に伴う処理性能・利用料金の変化についても検討する必要があると感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎

- やったこと：

  Terraformを用いて、AWS上にAmazon Bedrockを利用した
  AIチャットアプリケーションを構築した。
  36件のAWSリソースを作成し、ブラウザからのログイン、
  AIへの質問と回答の取得、未認証アクセスの拒否、
  CloudWatch Logsによる実行状況の確認を行った。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  **① 動作**

  「人工知能とは何ですか？100文字程度で説明してください。」
  という質問を送信し、正常に回答が返ってくることを確認した。

  | 項目 | 実測値 |
  |---|---|
  | 実行日時（日本時間） | 2026年12月1日 23:39:49 |
  | リージョン | us-east-1 |
  | 使用モデル | Amazon Nova Lite |
  | モデルID | us.amazon.nova-lite-v1:0 |
  | 入力トークン数 | 18 |
  | 出力トークン数 | 101 |
  | 合計トークン数 | 119 |
  | Lambda処理時間 | 3207.59 ms |
  | 課金対象処理時間 | 3565 ms |
  | 初期化時間 | 357.01 ms |
  | 割当メモリ | 128 MB |
  | 最大メモリ使用量 | 90 MB |

  **② 公開範囲**

  CloudFrontを通じて、インターネットからチャットアプリの
  ログイン画面にアクセスできる構成となっている。

  ただし、Cognitoによるユーザー認証が設定されており、
  管理者が事前に登録したユーザーのみがログインできる。
  今回は自分のメールアドレスのみを登録した。

  ユーザーによる自由なアカウント登録は禁止されており、
  ログイン画面に新規登録ボタンが表示されないことを確認した。

  また、認証情報を付与せずにcurlでAPIへ直接リクエストを
  送信したところ、HTTP 401とUnauthorizedが返された。
  これにより、未認証のリクエストがAPI Gatewayによって
  拒否されることを確認した。

  S3バケットについても、直接のパブリックアクセスを
  ブロックする設定が行われている。

  **③ 構成**

  terraform state listを実行し、36件の管理対象リソースと
  8件のデータソースが存在することを確認した。

  | AWSサービス | リソース数 | 役割 |
  |---|---:|---|
  | Amazon API Gateway | 17 | APIの提供、認証確認、Lambdaへの接続 |
  | Amazon CloudFront | 2 | フロントエンドの配信、S3へのアクセス制御 |
  | Amazon CloudWatch | 1 | Lambdaの実行ログの記録 |
  | Amazon Cognito | 3 | ユーザー管理、ログイン認証 |
  | AWS IAM | 3 | Lambdaの実行権限、Bedrockの呼び出し権限の管理 |
  | AWS Lambda | 2 | バックエンド処理、API Gatewayからの呼び出し許可 |
  | Amazon S3 | 8 | フロントエンドのファイル保存、アクセス制御 |
  | 合計 | 36 | |

  Amazon Bedrockは、既存のマネージドサービスをAPI経由で
  呼び出しているため、新規作成リソースには含まれない。
  また、Terraformのstateを保存するS3バケットは、
  上記36件とは別に作成している。

  システムの処理の流れは以下のとおりである。

  ・ブラウザからCloudFrontにアクセスする。
  ・CloudFrontを経由してS3からフロントエンドを取得する。
  ・Cognitoによってユーザー認証を行う。
  ・認証情報を付与してAPI Gatewayに質問を送信する。
  ・API Gatewayが認証を確認し、Lambdaを呼び出す。
  ・LambdaがAmazon Bedrockを呼び出して回答を生成する。
  ・生成された回答をブラウザに返す。
  ・Lambdaの処理状況をCloudWatch Logsに記録する。

  **④ 月額試算**

  業務用AIチャットアプリケーションとして利用することを想定し、
  以下の条件で月額のモデル推論料金を試算した。

  【想定条件】

  ・利用者数：100人
  ・1人当たりの質問回数：1日10回
  ・月間利用日数：20日
  ・1回当たりの入力トークン数：18
  ・1回当たりの出力トークン数：101
  ・想定為替レート：1ドル155円

  月間質問回数：
  100 × 10 × 20 = 20,000回

  月間入力トークン数：
  20,000 × 18 = 360,000トークン

  月間出力トークン数：
  20,000 × 101 = 2,020,000トークン

  【料金単価】

  Amazon Nova Liteの参考単価として、AWS公式技術ブログに
  掲載された以下の単価を使用した。

  ・入力：100万トークン当たり0.06ドル
  ・出力：100万トークン当たり0.24ドル

  【計算結果】

  入力トークン料金：
  360,000 × 0.06 ÷ 1,000,000 = 0.0216ドル

  出力トークン料金：
  2,020,000 × 0.24 ÷ 1,000,000 = 0.4848ドル

  月額モデル推論料金：
  0.0216 + 0.4848 = 0.5064ドル

  日本円換算：
  0.5064 × 155 = 78.492円

  以上から、月間20,000回の質問に対するモデル推論料金は、
  月額約0.51ドル（約78円）と試算された。

  ただし、この試算は短い質問1回の実測値に基づくものであり、
  会話履歴や入力文書の長さ、回答の長さによって変動する。
  また、無料利用枠や税金は考慮しておらず、Lambda、
  API Gateway、CloudFront、Cognito、S3、CloudWatch等の
  利用料金は含まれていない。

  料金単価は2025年5月21日時点のAWS公式技術ブログに
  掲載された参考値であり、実運用時には最新の地域別料金を
  確認する必要がある。

  【参考資料】

  Amazon Bedrock公式料金ページ
  https://aws.amazon.com/bedrock/pricing/

  AWS公式技術ブログ
  Effective cost optimization strategies for Amazon Bedrock
  https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/

- AI ツールを使った箇所と、自分で確かめた範囲：

  ChatGPTを利用し、講座資料に沿った作業手順の整理、
  コマンドの確認、実行結果の解釈、AWSリソースの構成整理、
  料金情報の調査、月額利用料金の試算、回答文の作成支援を
  行った。

  一方、AWSへのログイン、Terraformの設定ファイルの編集、
  コマンドの実行、planおよびapplyの結果確認、
  ブラウザからのログイン、AIへの質問と回答の確認、
  未認証APIアクセスのテスト、CloudWatch Logsの取得、
  terraform state listによるリソースの確認については、
  自分で実際に操作し、結果を確認した。

  料金単価の調査はChatGPTの支援を受けたものであり、
  最新の地域別料金を自分で独立して確認したものではない。
  月額試算の利用規模については、自分で妥当性を判断した。

  また、AWSアカウントIDやメールアドレス等が提出ファイルに
  含まれないよう、planの出力をマスキングし、
  設定ファイルやplanファイルがGitの管理対象外になっている
  ことを確認した。

- 気づき・疑問：

  今回の演習を通じて、AIアプリケーションを実際に運用する
  ためには、AIモデルそのものだけではなく、認証、認可、
  API管理、フロントエンドの配信、ログ管理、コスト管理など、
  多くの技術要素を組み合わせる必要があることを理解した。

  特に、Terraformによってインフラ構成をコードとして管理し、
  デプロイ前に変更内容を確認できることは、安全性や再現性の
  確保という観点から重要であると感じた。

  また、AWSのマネージドサービスを組み合わせることで、
  サーバーの直接的な管理を行わずにAIチャットアプリを
  構築できる点も興味深かった。

  業務利用を想定した場合には、利用者の増加に伴う同時接続数、
  応答時間、利用料金の変化について検証する必要がある。
  さらに、IAMによる権限の最小化、ログに含まれる情報の管理、
  利用者ごとのアクセス制御、予算超過の防止なども
  重要な検討課題になると考えた。

  今回は1回の質問による動作確認にとどまったが、今後は
  複数の利用条件で性能やトークン消費量を測定し、
  実際の業務に適したシステム構成や運用方法について
  理解を深めたい。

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

- `terraform destroy` の最後の行：

  Destroy complete! Resources: 36 destroyed.

- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：

  バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。