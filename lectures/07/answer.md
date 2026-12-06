# 第7回 解答

基礎課題に取り組んだ。2026年12月6日にデプロイし、ログイン後の回答と、ログイン前のAPIが401になることを確認した。配布コードは [lec07-start（5600938）](https://github.com/matsuolab/lecture-ai-engineering-2026/tree/5600938ffd222707dc597b50e45d1f439546bc79/simplechat) を使用した。

## 演習

- STEP 3 の plan：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の Lambda の設定：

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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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

- STEP 4 の apply：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- CloudFront distribution ID：`EPP1TRLLYI3BY`
- STEP 5 のログイン前のAPI：`HTTP/2 401 `。本文は `{"message":"Unauthorized"}` だった。
- STEP 5 のLambdaログ（時刻は日本時間）：

```text
2026-12-06T13:34:34.050+09:00 Using model: us.amazon.nova-lite-v1:0
2026-12-06T13:34:35.054+09:00 Bedrock response: {"output": {"message": {"content": [{"text": "AWS Lambdaは、コードを実行するためのサーバーレスコンピューティングサービスで、必要な分だけリソースを動的にスケーリングします。一方、API Gatewayは、Lambda関数などのバックエンドサービスにクライアントからのリクエストを安全かつ効率的に転送するAPI管理サービスです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 24, "outputTokens": 68, "totalTokens": 92, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T13:34:35.072+09:00 REPORT RequestId: 2c88d39a-d56a-4266-b059-e72953f135e3	Duration: 2766.45 ms	Billed Duration: 3050 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 282.88 ms
```

## 宿題

### やったこと

教材の `lec07-start` を使い、Macから講座用AWSのStudent権限で実行した。画面をビルドし、state用S3を教材のスクリプトで作成した。Terraformの書式・構文・planを確認してから、保存したplanをapplyした。教材の構成やアプリのコードは変更していない。

### 動作

画面へのアクセスはHTTP 200、認証情報を付けない `POST /chat` はHTTP 401になった。ログイン後に「AWS LambdaとAPI Gatewayの役割の違いを、初心者向けに2文で説明してください。」と質問すると、Lambdaはコードの実行、API Gatewayはバックエンドへのリクエストの受付・転送を担うという回答が返った。

12月6日13:34:34のログで、モデルは `us.amazon.nova-lite-v1:0`、入力24・出力68トークンだった。Lambdaの実行時間は2,766.45ms、課金対象時間は3,050ms、初期化は282.88msだった。割り当てメモリ128MBに対し、最大使用量は90MBだった。

### 公開範囲

画面はURLを知っていれば開けるが、チャットAPIにはCognitoの認証が必要だった。利用者の自己登録は無効で、登録したメールアドレス1件だけを許可している。画面ファイルを置くS3は、公開アクセスのブロックがすべて有効で、バケットポリシーも非公開になっていることを確認した。

### 構成

`terraform state list` で、データ参照を除く管理対象が36件あることを確認した。

| 役割 | リソース |
|---|---|
| 画面の配信・保存 | CloudFront・S3 |
| 利用者の認証 | Cognito |
| APIの受付・認証確認 | API Gateway |
| チャットの処理 | Lambda |
| 回答の生成 | Bedrock（Nova Lite） |
| ログの保存 | CloudWatch Logs |
| Terraform stateの保存 | アプリ用とは別のS3バケット |

### 月額試算

月100人 × 1日10回 × 20日 = 20,000回を仮定する。Nova LiteのStandard料金は、100万トークンあたり入力0.06米ドル・出力0.24米ドルだった（2026年12月6日、[AWS料金ページ](https://aws.amazon.com/jp/bedrock/pricing/)の米国東部・バージニア北部で確認）。

今回の入力24・出力68トークンを使うと、`20,000 × (24 × 0.06 + 68 × 0.24) / 1,000,000 = 0.3552` で、推論の月額は約0.36米ドルになる。

これは短い質問1回をもとにした試算なので、質問が長くなったり、会話履歴を付けたりすると増える。Lambda、API Gateway、Cognito、CloudFront、S3、CloudWatch Logsの料金は含めていない。無料枠も差し引いていない。

### 気づき

画面が開くことと、チャットを使えることは別だった。ログイン後の回答だけでなく、ログイン前にAPIが401を返すところまで確かめると、認証が働いていることが分かる。短い質問では推論費は小さかったが、この1回だけで会話を続けた場合の費用までは判断できない。

### AIツールと本人の確認

Codexを使って環境準備、planの確認、デプロイ、質問の送信と回答・ログの照合、費用の試算、記録の整理を行った。AWSへのログイン、Student権限の表示確認、アクセス許可と利用予算の判断、チャットアプリの初回パスワード設定とログインは本人が行った。

## 片付け

2026年12月6日、提出後に片付けた。

- `terraform destroy`：`Destroy complete! Resources: 36 destroyed.`
- `terraform state list`：表示なし（管理対象0件）。
- state用S3：削除済み。教材の削除スクリプトはクエリの解釈エラーで止まったため、AWS SDKで同じバケットのバージョン・削除マーカー13件を消してから、バケットを削除した。
- AWSのAPIで、今回のS3、CloudFront、Lambda、API Gateway、Cognito、CloudWatch Logs、Lambda用IAMロールが残っていないことを確認した。
