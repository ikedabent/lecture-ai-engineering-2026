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
- STEP 4 の `cloudfront_distribution_id`："E35F1IQM6PXEOY"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
Using model: us.amazon.nova-lite-v1:0

Bedrock response: {"output": {"message": {"content": [{"text": "ドラえもんは、藤本弘（藤本哲郎）によって創作された日本の漫画『ドラえもん』の主人公である。1969年に『週刊少年サンデー』で連載が開始され、その後多くのアニメ化、映画化作品にもなっている。\n\n### 特徴\n- **外見**: ネコ型ロボットで、青い毛並みと赤い耳、丸い目が特徴。服装は、赤いリボンと青いズボンを着用している。\n- **誕生**: 22世紀の科学技術が発達した時代からやってきた。ドラえもんは、のび太を助けるために送り込まれた。\n- **道具**: 4次元ポケットから様々な未来の道具を取り出して、のび太やその友人たちを助ける。これらの道具には「のび太を叱る巻き返し笛」や「空気鉛筆」、「タイムマシン」など、多岐にわたる。\n- **性格**: 基本的に優しく、心優しい性格で、のび太の友情や努力を応援する。しかし、のび太の怠け癖や泣き虫な性格にイライラすることもしばしば。\n\n### 主な登場人物\n- **野比のび太**: 主人公の少年。怠け者で、勉強が苦手だが、純粋で友情に厚い。\n- **源静香**: のび太の幼なじみで、しっかり者。のび太をよく叱る役回りだが、のび太のことを本当に大切に思っている。\n- **剛田武**: のび太の友人で、少し短気で乱暴な性格。\n- **出木杉英才**: のび太のクラスメイトで、頭脳明晰な少年。のび太とは対照的。\n\n### 影響力\nドラえもんは、多くの子供たちに愛され、日本のみならず世界中で多くのファンを獲得している。また、道具を用いた科学的な発想や、友情、努力の大切さを教えてくれるストーリーは、多くの人々の心に響いている。\n\n### メディア展開\n- **アニメ**:"}]], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 5, "outputTokens": 512, "totalTokens": 517, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}

REPORT RequestId: c927ae8e-ce17-4a8a-827b-22002cb5f479    Duration: 9350.75 ms     Billed Duration: 9694 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 342.94 ms
```

- 気づき・疑問：用意されたファイルを利用して次々実行しているだけで、実際の構築ではこれらを自ら作成しなくてはならず、フロントエンド・バックエンド・インフラの知識が必要だとわかった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- 動作：2026-12-05T17:31:46.055Z にログイン。Using model: us.amazon.nova-lite-v1:0 のモデルを使用。Duration: 9350.75 msの実行時間を要した。
- 公開範囲：URLは知っていれば誰でもアクセス可能だが、サインアップはCognitoに登録済みのメールアドレスに限られ、ログインしないとチャットが使えない。認証情報のないAPIは "HTTP/2 401" ステータスとなり、失敗する。
- 構成：terraform state list の出力結果のawsサービス名と突合すれば自明のため記載は省略
- 月額試算：100人 x 1日10回 x 20日 = 20,000回/月、したがって　推論の月額 = 20,000 x (2 x 0.06 + 512 x 0.24) / 1,000,000 = $2.46
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：モデルを適切に使用すれば、かなりの回数の推論があっても安く済む。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：チャットの質問「ドラえもんとはどういう漫画であるか、主要な登場人物をまとめながら説明してください。」に対して、回答が途中で切れてしまったため、最大トークン数を変更した。 simplechat の index.py ファイルのrequest_payload 内の "maxTokens":  を 512 から 2048 に変更した。
- plan の差分（最後の行と、変わるリソース）：Plan: 0 to add, 1 to change, 0 to destroy. aws_lambda_function.chat
- 変更の前後の結果（同じ質問での違い）：前回は途中で切れていた回答が、最後まで表示された。
- 戻し方と、戻した結果：変更した際と基本的に同じ。設定を 512 に戻し、terraform で初期化して変更計画の plan を作成、apply で適用し確認を行う。戻した結果は、やはり回答の途中で token が足らず途切れる結果となった。なお、LLMは聞くたびに回答が異なる印象だが、今回は全て同じ回答となった。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：Google Gemini Developer API, "gemini-3.5-flash-lite"
- API の仕様（認証・リクエストとレスポンスの形）：x-goog-api-key ヘッダー付きの HTTPS POST で、発言を contents[].parts[].text として渡す。画面上の assistant は Gemini に送るときに model に変換する。回答本文は candidates[0].content.parts から取得し、トークン情報は usageMetadata で確認する。
- API キーの渡し方：Codespaces secret に保存してあるキーを AWS Secrets Manager に保存した。Lambda の環境変数にシークレットの ARN を渡し、実行ロールにはその ARN を対象にした secretsmanager:GetSecretValue を付与した。
- 観測した失敗と、その原因・修正の根拠：当初、index.py のコメントアウトに不備があり、 Request failed with status code 502 が表示されエラーとなった。
- 動作の結果（Lambda のログなど）：gemini にモデルを切り替え回答させることができた。 Using model: gemini-3.5-flash-lite, Gemini response: {'usageMetadata': {'promptTokenCount': 2093, 'candidatesTokenCount': 508, 'totalTokenCount': 2601, 'promptTokensDetails': [{'modality': 'TEXT', 'tokenCount': 2093}], 'serviceTier': 'standard'}, 'finishReason': 'MAX_TOKENS', 'blockReason': None}, REPORT RequestId: ee80da61-d388-4abc-bb70-c57f3bb57e11      Duration: 4745.44 ms    Billed Duration: 5133 ms        Memory Size: 128 MB      Max Memory Used: 92 MB  Init Duration: 387.26 ms
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：Plan: 0 to add, 1 to change, 1 to destroy.,  model_id = "us.amazon.nova-lite-v1:0"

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：Versions: 24 件を削除しました。
DeleteMarkers: 14 件を削除しました。
バケット simplechat-tfstate-************-us-east-1 を削除しました。, "Name": "simplechat/gemini-api-key",
    "DeletionDate": "2026-12-05T19:49:41.139000+00:00"
