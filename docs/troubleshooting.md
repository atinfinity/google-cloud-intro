# よくあるつまずきと次のステップ

チュートリアルで詰まりやすいのは、ほとんどが「プロジェクト」「API」「権限」「場所（リージョン・ゾーン）」のどれかが原因です。まずは全サービス共通の表を見て、当てはまらなければ各チュートリアルの表に進んでください。

## どのサービスでも起きること

| 症状 | よくある原因 | 対処 |
| --- | --- | --- |
| `API has not been used in project ...` と出る | そのサービスのAPIが未有効 | `gcloud services enable` で有効にし、数分待つ |
| コマンドで「リソースが見つからない」 | 別のプロジェクトやリージョン・ゾーンを操作している | `gcloud config list` で設定を確認し、`--zone` や `--region` を付ける（[gcloud CLIの基本](gcloud-basics.md)） |
| `PERMISSION_DENIED` や `403` | 自分やサービスアカウントに必要なロールがない | まず `gcloud config list` でプロジェクトを確認する。次にどのロールが要るかエラーを読み、付与する。自分で付与できなければ、オーナーなど管理者に依頼する（[IAMとサービスアカウント](iam.md)） |
| 課金が有効でないというエラー | プロジェクトに請求先アカウントがリンクされていない | コンソールの「お支払い」でプロジェクトを請求先アカウントにリンクする |
| `gcloud` で認証エラー | ログインしていない、または別のアカウントが有効 | `gcloud auth list` で有効なアカウントを確認し、`gcloud auth login` でログインし直すか、`gcloud config set account` で切り替える（[gcloud CLIの基本](gcloud-basics.md)） |
| 無料のはずが少額請求された | 無料枠の条件（リージョン・マシンの種類・ディスクの種類など）から外れている | 請求レポートをSKU別に見て原因を特定する（[料金と無料枠](pricing.md)） |

## Compute Engine

[チュートリアル：Compute Engine](tutorial.md)でよくあるつまずきです。

| 症状 | よくある原因 | 対処 |
| --- | --- | --- |
| ブラウザでページが開かない | https:// で開いている、またはタグとルールが不一致 | http:// で開く。VMのタグとルールのターゲットタグを揃える |
| `ZONE_RESOURCE_POOL_EXHAUSTED` | そのゾーンの空きが一時的に不足 | 同じリージョンの別ゾーン（us-central1-bなど）で作り直す |
| SSHがつながらない | VMの起動直後、SSHを許可するルールがない、またはIAP経由なのにフラグがない | 1〜2分待つ。`gcloud compute firewall-rules list` で `default-allow-ssh` か `allow-ssh-from-iap` があるか確認する。IAP経由なら `--tunnel-through-iap` を付ける（[IAPでSSHする](vpc.md#iapssh)） |
| 無料のはずが少額請求された | ディスクが「バランス」、リージョンが米国3か所以外、e2-micro以外 | 条件を満たすVMに作り直す |

## チュートリアルごとのつまずき

ほかのチュートリアルは、それぞれのページの最後に表があります。

| チュートリアル | 主なつまずき |
| --- | --- |
| [gcloudの出力を整える](gcloud-format.md#troubleshooting) | 引用符がなく `syntax error`、`--filter` の項目名の誤り、`:` の警告 |
| [起動スクリプト](tutorial-startup-script.md#troubleshooting) | curlがつながらない、スクリプトが動かない、ログに何も出ない |
| [Cloud Run](tutorial-cloud-run.md#troubleshooting) | ビルドの `PERMISSION_DENIED`、ポートで待ち受けていない、URLが `403` |
| [Cloud Storage](tutorial-storage.md#troubleshooting) | バケット名の重複、公開アクセスの防止、論理削除で容量が減らない |
| [静的サイト公開](tutorial-static-site.md#troubleshooting) | `allUsers` を追加できない、XMLが出る、更新がすぐ反映されない |
| [BigQueryサンドボックス](tutorial-bigquery-sandbox.md#troubleshooting) | `Billing has not been enabled` で追加できない、テーブルが60日で消えた、集計が2倍になった |
| [BigQueryの練習問題](bigquery-exercises.md#troubleshooting) | `Unrecognized name`、`neither grouped nor aggregated`、`Column name ... is ambiguous` |
| [Terraform](tutorial-terraform.md#troubleshooting) | APIが無効で `Error 403`、`var.project_id` の入力を求められる、名前の重複 |
| [Cloud BuildでCI/CD](tutorial-cicd.md#troubleshooting) | トリガー作成の `INVALID_ARGUMENT`、GitHubとの接続が完了しない、ログの指定がなくビルドが失敗、デプロイ時の権限エラー |

## 次のステップ

チュートリアルを一通り終えたら、次のどれかに進んでください。

| やりたいこと | 内容 | 読むページ |
| --- | --- | --- |
| データベースを使う | アプリのデータを置く場所として、マネージドなMySQL・PostgreSQLを試す。常時無料枠がないので、料金の節を先に読む | [Cloud SQL](cloud-sql.md) |
| データを分析する | 大量のデータをSQLで集計する。毎月1TiBまでクエリが無料なので、一般公開データセットで試せる。クレジットカードなしでも始められる | [チュートリアル：BigQueryサンドボックス](tutorial-bigquery-sandbox.md)・[BigQuery](bigquery.md) |
| イベントで処理を動かす | ファイルのアップロードやメッセージをきっかけに、関数を動かす。小さく試すぶんは無料枠に収まる | [Pub/SubとCloud Run functions](pubsub-functions.md) |
| 動いているか見張る | チュートリアルで動かしたサービスのログを探し、落ちたらメールが届くようにする | [Cloud LoggingとMonitoring](logging-monitoring.md) |
| 権限を理解する | チュートリアルで何気なく使っていたロールやサービスアカウントの仕組みを知る。`PERMISSION_DENIED` の原因がすぐわかるようになる | [IAMとサービスアカウント](iam.md) |
| ネットワークを理解する | ファイアウォールルールの評価の順番や、外部IPを持たないVMへのSSH（IAP）を知る | [VPCネットワーク](vpc.md) |
| 安全に使う | 本番で使う前に、アカウント・権限・秘密情報の守り方を確認する | [セキュリティの基本](security.md)・[チェックリスト](security.md#checklist) |
| Infrastructure as Code | Terraformで、チュートリアルのVMやファイアウォールルールをコードで定義する。慣れたら、状態ファイルをCloud Storageに置いてチームで使う | [チュートリアル：Terraform](tutorial-terraform.md)・[Terraform on Google Cloud](https://docs.cloud.google.com/docs/terraform) |
| CI/CD | GitHubにpushしたら、Cloud Buildでビルドし、Cloud Runまで自動でデプロイする。慣れたら、テストのステップやプルリクエスト用のトリガーを足す | [チュートリアル：Cloud BuildでCI/CD](tutorial-cicd.md)・[Cloud Buildのドキュメント](https://docs.cloud.google.com/build/docs) |
| 体系的に学ぶ | Google公式のハンズオンラボ（Google Skills）や、入門資格「Cloud Digital Leader」「Associate Cloud Engineer」を道しるべにする | [参考リンク](references.md) |
