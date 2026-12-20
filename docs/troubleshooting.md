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
| SSHがつながらない | VMの起動直後、またはSSHのルールを削除した | 1〜2分待つ。`default-allow-ssh` があるか確認 |
| 無料のはずが少額請求された | ディスクが「バランス」、リージョンが米国3か所以外、e2-micro以外 | 条件を満たすVMに作り直す |

## チュートリアルごとのつまずき

ほかのチュートリアルは、それぞれのページの最後に表があります。

| チュートリアル | 主なつまずき |
| --- | --- |
| [起動スクリプト](tutorial-startup-script.md#troubleshooting) | curlがつながらない、スクリプトが動かない、ログに何も出ない |
| [Cloud Run](tutorial-cloud-run.md#troubleshooting) | ビルドの `PERMISSION_DENIED`、ポートで待ち受けていない、URLが `403` |
| [Cloud Storage](tutorial-storage.md#troubleshooting) | バケット名の重複、公開アクセスの防止、論理削除で容量が減らない |
| [静的サイト公開](tutorial-static-site.md#troubleshooting) | `allUsers` を追加できない、XMLが出る、更新がすぐ反映されない |

## 次のステップ

- **起動スクリプトで自動化する**：VMを作るたびに手でnginxを入れる代わりに、起動時に自動で実行させます。「手作業をコードにする」第一歩です。→ [チュートリアル：起動スクリプト](tutorial-startup-script.md)
- **Cloud Runを試す**：同じWebページをコンテナとしてデプロイすると、OS管理もHTTPS設定も不要になります。VMとの違いを体感するのに最適です。→ [Cloud Runの解説](cloud-run.md)・[チュートリアル：Cloud Run](tutorial-cloud-run.md)
- **権限とネットワークを理解する**：チュートリアルで何気なく使っていたロールやファイアウォールルールの仕組みを知ると、エラーの原因がすぐわかるようになります。→ [IAMとサービスアカウント](iam.md)・[VPCネットワーク](vpc.md)
- **データベースを使う**：アプリのデータを置く場所として、マネージドなMySQL・PostgreSQLを試します。常に料金がかかるので、料金の節を先に読んでください。→ [Cloud SQL](cloud-sql.md)
- **安全に使う**：本番で使う前に、アカウント・権限・秘密情報の守り方を確認しておきましょう。→ [セキュリティの基本](security.md)
- **Infrastructure as Code**：Terraformなどで、今回のVMとファイアウォールルールをコードで定義してみましょう。
- **体系的に学ぶ**：Google公式のハンズオンラボ（Google Skills）や、入門資格「Cloud Digital Leader」「Associate Cloud Engineer」が学習の道しるべになります。
