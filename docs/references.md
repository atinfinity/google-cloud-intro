# 参考リンク

このサイトの記事を書くときに参照した公式ドキュメントです。サイトの目次の順に分類しています。

## リソース階層とプロジェクト

- [プロジェクトの削除と復元](https://docs.cloud.google.com/resource-manager/docs/delete-restore-projects)

## リージョンとゾーン

- [Google Cloud のロケーション（リージョンとゾーン一覧）](https://cloud.google.com/about/locations)
- [地域とリージョン（リージョンとゾーンの考え方）](https://docs.cloud.google.com/docs/geography-and-regions)

## 料金と無料枠

- [無料トライアルと常時無料枠（Compute Engine、Cloud Storage、Secret Manager、Security Command Center などの無料の条件）](https://docs.cloud.google.com/free/docs/free-cloud-features)
- [無料トライアルのよくある質問](https://cloud.google.com/signup-faqs)
- [予算で Google Cloud の支出を守る（予算アラート、公式ブログ）](https://cloud.google.com/blog/topics/developers-practitioners/protect-your-google-cloud-spending-budgets)

## Compute Engine

- [マシンファミリーとシリーズ](https://docs.cloud.google.com/compute/docs/machine-resource)
- [VMインスタンスのライフサイクル（状態と課金）](https://docs.cloud.google.com/compute/docs/instances/instance-lifecycle)
- [Spot VM](https://docs.cloud.google.com/compute/docs/instances/spot)
- [継続利用割引](https://docs.cloud.google.com/compute/docs/sustained-use-discounts)
- [Linux VM で起動スクリプトを使う](https://docs.cloud.google.com/compute/docs/instances/startup-scripts/linux)
- [VM メタデータへの問い合わせ（メタデータサーバー）](https://docs.cloud.google.com/compute/docs/metadata/querying-metadata)
- [定義済みのメタデータキー](https://docs.cloud.google.com/compute/docs/metadata/predefined-metadata-keys)
- [gcloud compute instances get-serial-port-output リファレンス](https://docs.cloud.google.com/sdk/gcloud/reference/compute/instances/get-serial-port-output)
- [gcloud compute ssh リファレンス](https://docs.cloud.google.com/sdk/gcloud/reference/compute/ssh)

## Cloud Run

- [Cloud Run の料金](https://cloud.google.com/run/pricing)
- [Cloud Run のリソースモデル（サービスとリビジョン）](https://docs.cloud.google.com/run/docs/resource-model)
- [Cloud Run のコンテナランタイムの契約（PORT と 8080）](https://docs.cloud.google.com/run/docs/container-contract)
- [Cloud Run のインスタンスの自動スケーリング](https://docs.cloud.google.com/run/docs/about-instance-autoscaling)
- [Cloud Run の最小インスタンス数](https://docs.cloud.google.com/run/docs/configuring/min-instances)
- [Cloud Run の同時実行数](https://docs.cloud.google.com/run/docs/about-concurrency)
- [ソースコードから Cloud Run にデプロイする](https://docs.cloud.google.com/run/docs/deploying-source-code)
- [Cloud Run の URL（run.app）](https://docs.cloud.google.com/run/docs/triggering/https-request)
- [gcloud run deploy リファレンス](https://docs.cloud.google.com/sdk/gcloud/reference/run/deploy)

## GKE（Kubernetes）

- [GKE の料金（クラスタ管理手数料、無料枠、Autopilot の課金）](https://cloud.google.com/kubernetes-engine/pricing)
- [GKE の概要](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/kubernetes-engine-overview)
- [Autopilot のリソース要求の既定値と最小値](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/autopilot-resource-requests)
- [クイックスタート：GKE クラスタにアプリをデプロイする](https://docs.cloud.google.com/kubernetes-engine/docs/deploy-app-cluster)
- [kubectl のインストールとクラスタへのアクセス（gke-gcloud-auth-plugin）](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/cluster-access-for-kubectl)
- [gcloud container clusters create-auto リファレンス](https://docs.cloud.google.com/sdk/gcloud/reference/container/clusters/create-auto)
- [クラスタの削除（ロードバランサのリソースは削除されない場合がある）](https://docs.cloud.google.com/kubernetes-engine/docs/reference/rest/v1/projects.zones.clusters/delete)
- [ネットワークの料金（転送ルール）](https://cloud.google.com/vpc/network-pricing)

## Cloud Storage

- [Cloud Storage のストレージクラス](https://docs.cloud.google.com/storage/docs/storage-classes)
- [Cloud Storage の料金](https://cloud.google.com/storage/pricing)
- [論理削除（Soft delete）](https://docs.cloud.google.com/storage/docs/soft-delete)
- [公開アクセスの防止](https://docs.cloud.google.com/storage/docs/public-access-prevention)
- [公開データへのアクセス](https://docs.cloud.google.com/storage/docs/access-public-data)
- [静的ウェブサイトをホストする](https://docs.cloud.google.com/storage/docs/hosting-static-website)
- [静的ウェブサイトの例とヒント（メインページ・404ページ・キャッシュ）](https://docs.cloud.google.com/storage/docs/static-website)
- [Cloud Storage のリクエストエンドポイント（CNAME・Aレコード）](https://docs.cloud.google.com/storage/docs/request-endpoints)
- [Cloud Storage のキャッシュ](https://docs.cloud.google.com/storage/docs/caching)
- [gcloud storage リファレンス](https://docs.cloud.google.com/sdk/gcloud/reference/storage)

## Cloud SQL

- [Cloud SQL の料金](https://cloud.google.com/sql/pricing)
- [Cloud SQL のエディション](https://docs.cloud.google.com/sql/docs/mysql/editions-intro)
- [Cloud SQL の無料トライアルインスタンス](https://docs.cloud.google.com/sql/docs/mysql/free-trial-instance)
- [Cloud SQL インスタンスの設定項目と既定値](https://docs.cloud.google.com/sql/docs/mysql/instance-settings)
- [Cloud SQL のストレージ縮小](https://docs.cloud.google.com/sql/docs/mysql/about-storage-shrink)
- [Cloud SQL インスタンスの起動・停止（アクティベーションポリシー）](https://docs.cloud.google.com/sql/docs/mysql/start-stop-restart-instance)
- [Cloud SQL への接続方法の選び方](https://docs.cloud.google.com/sql/docs/mysql/connection-options)
- [Cloud SQL Auth Proxy](https://docs.cloud.google.com/sql/docs/mysql/sql-proxy)
- [Cloud Run から Cloud SQL に接続する](https://docs.cloud.google.com/sql/docs/mysql/connect-run)
- [Cloud SQL のバックアップ](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/backups)
- [Cloud SQL のポイントインタイムリカバリ](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/pitr)
- [Cloud SQL の高可用性](https://docs.cloud.google.com/sql/docs/mysql/high-availability)
- [Cloud SQL のレプリケーション](https://docs.cloud.google.com/sql/docs/mysql/replication)
- [Cloud SQL の削除保護](https://docs.cloud.google.com/sql/docs/mysql/deletion-protection)
- [gcloud sql instances create リファレンス](https://docs.cloud.google.com/sdk/gcloud/reference/sql/instances/create)

## BigQuery

- [BigQuery の料金（オンデマンド料金、保存料金、無料枠）](https://cloud.google.com/bigquery/pricing)
- [BigQuery サンドボックス](https://docs.cloud.google.com/bigquery/docs/sandbox)
- [GoogleSQL のクエリ構文（SELECT・JOIN・WITH・QUALIFY）](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax)
- [GoogleSQL の集計関数（COUNT・SUM・MIN・MAX）](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/aggregate_functions)
- [GoogleSQL のウィンドウ関数（OVER・ROW_NUMBER）](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/window-function-calls)
- [BigQuery の費用管理のベストプラクティス（ドライラン、課金されるバイト数の上限）](https://docs.cloud.google.com/bigquery/docs/best-practices-costs)
- [クエリの費用を見積もる](https://docs.cloud.google.com/bigquery/docs/estimate-costs)
- [bq コマンドでクエリを実行する（クイックスタート）](https://docs.cloud.google.com/bigquery/docs/quickstarts/query-public-dataset-bq)
- [bq コマンドでデータを読み込んでクエリする](https://docs.cloud.google.com/bigquery/docs/bq-command-line-tool)
- [データの読み込み（CSV、追加と上書き）](https://docs.cloud.google.com/bigquery/docs/batch-loading-data)
- [データセットの更新（テーブルの既定の有効期限）](https://docs.cloud.google.com/bigquery/docs/updating-datasets)
- [キャッシュに保存されたクエリ結果](https://docs.cloud.google.com/bigquery/docs/cached-results)

## Pub/SubとCloud Run functions

- [gcloud CLI で Pub/Sub のメッセージを送受信する（クイックスタート）](https://docs.cloud.google.com/pubsub/docs/publish-receive-messages-gcloud)
- [Pub/Sub の料金（無料枠、保管料金）](https://cloud.google.com/pubsub/pricing)
- [gcloud CLI で Cloud Run functions をデプロイする（クイックスタート）](https://docs.cloud.google.com/run/docs/quickstarts/functions/deploy-functions-gcloud)
- [Eventarc を使って Pub/Sub から関数を起動する（チュートリアル）](https://docs.cloud.google.com/run/docs/tutorials/pubsub-eventdriven)
- [Pub/Sub のイベントからトリガーを作る（既存のトピックを使う）](https://docs.cloud.google.com/functions/docs/calling/pubsub)
- [Cloud Storage のイベントを受け取る（Eventarc、gcloud CLI）](https://docs.cloud.google.com/eventarc/standard/docs/run/create-trigger-storage-gcloud)
- [Cloud Run functions と Cloud Functions の比較（名前の変更と世代の違い）](https://docs.cloud.google.com/run/docs/functions/comparison)
- [関数のランタイム（対応するPython・Node.jsのバージョン）](https://docs.cloud.google.com/run/docs/runtimes/function-runtimes)
- [Eventarc の料金](https://cloud.google.com/eventarc/pricing)
- [gcloud run services logs read（リファレンス）](https://docs.cloud.google.com/sdk/gcloud/reference/run/services/logs/read)

## VPCネットワーク

- [ネットワークの料金（Cloud NATを含む）](https://cloud.google.com/vpc/network-pricing)
- [VPCネットワークの概要（グローバルとリージョン、自動モードとカスタムモード）](https://docs.cloud.google.com/vpc/docs/vpc)
- [VPCネットワークとサブネットの作成](https://docs.cloud.google.com/vpc/docs/create-modify-vpc-networks)
- [VPCファイアウォールルール](https://docs.cloud.google.com/firewall/docs/firewalls)
- [VPCファイアウォールルールの使い方（gcloudの例）](https://docs.cloud.google.com/firewall/docs/using-firewalls)
- [ファイアウォールポリシーとルールの評価順](https://docs.cloud.google.com/firewall/docs/firewall-policies-rule-eval-order)
- [IAPのTCP転送を使う](https://docs.cloud.google.com/iap/docs/using-tcp-forwarding)
- [Cloud NAT の概要](https://docs.cloud.google.com/nat/docs/overview)
- [限定公開のGoogleアクセス](https://docs.cloud.google.com/vpc/docs/private-google-access)

## IAMとサービスアカウント

- [IAM の概要（許可ポリシーと継承）](https://docs.cloud.google.com/iam/docs/overview)
- [ロールの種類（基本・事前定義・カスタム）](https://docs.cloud.google.com/iam/docs/roles-overview)
- [サービスアカウントの種類（既定のサービスアカウント）](https://docs.cloud.google.com/iam/docs/service-account-types)
- [Compute Engine のサービスアカウントとアクセススコープ](https://docs.cloud.google.com/compute/docs/access/service-accounts)
- [VM にサービスアカウントをアタッチする](https://docs.cloud.google.com/compute/docs/access/create-enable-service-accounts-for-instances)
- [Cloud Run のサービス ID](https://docs.cloud.google.com/run/docs/securing/service-identity)
- [サービスアカウントキーの管理のベストプラクティス](https://docs.cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys)
- [サービスアカウントの権限借用](https://docs.cloud.google.com/iam/docs/service-account-impersonation)
- [gcloud projects add-iam-policy-binding リファレンス](https://docs.cloud.google.com/sdk/gcloud/reference/projects/add-iam-policy-binding)

## セキュリティの基本

- [Google Cloud の2段階認証の必須化](https://docs.cloud.google.com/docs/authentication/mfa-requirement)
- [IAM を安全に使う（基本ロールとオーナーの扱い）](https://docs.cloud.google.com/iam/docs/using-iam-securely)
- [ロールの推奨事項の概要](https://docs.cloud.google.com/policy-intelligence/docs/role-recommendations-overview)
- [ロールの推奨事項を確認して適用する](https://docs.cloud.google.com/policy-intelligence/docs/review-apply-role-recommendations)
- [SSH のネットワークアクセスのベストプラクティス](https://docs.cloud.google.com/compute/docs/connect/ssh-best-practices/network-access)
- [Cloud Audit Logs の概要](https://docs.cloud.google.com/logging/docs/audit)
- [データアクセス監査ログを有効にする](https://docs.cloud.google.com/logging/docs/audit/configure-data-access)
- [監査ログを理解する（ログ名と gcloud logging read）](https://docs.cloud.google.com/logging/docs/audit/understanding-audit-logs)
- [ログバケットの保持期間（_Required は400日）](https://docs.cloud.google.com/logging/quotas)
- [Secret Manager でシークレットを作成する](https://docs.cloud.google.com/secret-manager/docs/create-secret-quickstart)
- [Secret Manager のベストプラクティス](https://docs.cloud.google.com/secret-manager/docs/best-practices)
- [Secret Manager のシークレットへのアクセス権を管理する](https://docs.cloud.google.com/secret-manager/docs/manage-access-to-secrets)
- [Cloud Run でシークレットを使う](https://docs.cloud.google.com/run/docs/configuring/services/secrets)
- [Security Command Center のサービスティア](https://docs.cloud.google.com/security-command-center/docs/service-tiers)
- [Security Command Center の有効化の概要](https://docs.cloud.google.com/security-command-center/docs/activate-scc-overview)

## Cloud LoggingとMonitoring

- [Google Cloud Observability の料金（Logging・Monitoring の無料枠）](https://cloud.google.com/stackdriver/pricing)
- [ログのルーティングとストレージの概要（ログルーター、_Required と _Default）](https://docs.cloud.google.com/logging/docs/routing/overview)
- [Cloud Logging の割り当てと上限（保持期間）](https://docs.cloud.google.com/logging/quotas)
- [gcloud logging read リファレンス](https://docs.cloud.google.com/sdk/gcloud/reference/logging/read)
- [Cloud Run のログ](https://docs.cloud.google.com/run/docs/logging)
- [Ops Agent の概要](https://docs.cloud.google.com/logging/docs/agent/ops-agent)
- [Compute Engine の VM を監視する](https://docs.cloud.google.com/compute/docs/instances/observe-monitor-vms)
- [アップタイムチェック](https://docs.cloud.google.com/monitoring/uptime-checks)

## gcloud CLI

- [gcloud CLI のインストール（クイックスタート）](https://docs.cloud.google.com/sdk/docs/install-sdk)
- [gcloud CLI のインストール（APT・DNF などの詳しい手順）](https://docs.cloud.google.com/sdk/docs/install)
- [gcloud CLI の概要（リリースレベル、構成、グローバルフラグ）](https://docs.cloud.google.com/sdk/gcloud)
- [gcloud CLI リファレンス（全コマンド）](https://docs.cloud.google.com/sdk/gcloud/reference)
- [gcloud CLI チートシート（コマンドの形）](https://docs.cloud.google.com/sdk/docs/cheatsheet)
- [gcloud CLI の初期化（gcloud init）](https://docs.cloud.google.com/sdk/docs/initialize)
- [gcloud CLI の認証](https://docs.cloud.google.com/sdk/docs/authenticate)
- [gcloud CLI の構成（configurations）](https://docs.cloud.google.com/sdk/docs/configurations)
- [gcloud auth application-default login（ADC）](https://docs.cloud.google.com/sdk/gcloud/reference/auth/application-default/login)
- [gcloud topic formats（--format）](https://docs.cloud.google.com/sdk/gcloud/reference/topic/formats)
- [gcloud topic filters（--filter）](https://docs.cloud.google.com/sdk/gcloud/reference/topic/filters)
- [gcloud topic projections（列の選択と変換）](https://docs.cloud.google.com/sdk/gcloud/reference/topic/projections)
- [gcloud iam roles list リファレンス](https://docs.cloud.google.com/sdk/gcloud/reference/iam/roles/list)
- [gcloud projects describe リファレンス](https://docs.cloud.google.com/sdk/gcloud/reference/projects/describe)
- [gcloud CLI のコンポーネント](https://docs.cloud.google.com/sdk/docs/components)

## Terraform

- [Terraform on Google Cloud](https://docs.cloud.google.com/docs/terraform)
- [Terraform のインストール（Cloud Shell・ローカル）](https://docs.cloud.google.com/docs/terraform/install-configure-terraform)
- [Terraform のインストール（HashiCorp、OS別・Homebrew）](https://developer.hashicorp.com/terraform/install)
- [Terraform の認証（Cloud Shell では追加の設定が不要）](https://docs.cloud.google.com/docs/terraform/authentication)
- [Terraform の基本コマンド（init・plan・apply・destroy・fmt・validate）](https://docs.cloud.google.com/docs/terraform/basic-commands)
- [Terraform の状態を Cloud Storage に保存する](https://docs.cloud.google.com/docs/terraform/resource-management/store-state)
- [Google プロバイダ（Terraform Registry）](https://registry.terraform.io/providers/hashicorp/google/latest)
- [google_compute_instance リファレンス](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_instance)
- [google_compute_firewall リファレンス](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_firewall)
- [状態ファイルの秘密情報（HashiCorp）](https://developer.hashicorp.com/terraform/language/state/sensitive-data)
- [バージョン制約の書き方（HashiCorp）](https://developer.hashicorp.com/terraform/language/expressions/version-constraints)

## Cloud BuildとCI/CD

- [Cloud Build の料金（ビルド時間の無料枠）](https://cloud.google.com/build/pricing)
- [GitHub のリポジトリに接続する（第2世代）](https://docs.cloud.google.com/build/docs/automating-builds/github/connect-repo-github)
- [GitHub のリポジトリからビルドする（トリガーの作成）](https://docs.cloud.google.com/build/docs/automating-builds/github/build-repos-from-github)
- [Cloud Build から Cloud Run にデプロイする](https://docs.cloud.google.com/build/docs/deploying-builds/deploy-cloud-run)
- [ユーザー指定のサービスアカウントを使う（ログの置き場所）](https://docs.cloud.google.com/build/docs/securing-builds/configure-user-specified-service-accounts)
- [Cloud Build の既定のサービスアカウントの変更](https://docs.cloud.google.com/build/docs/cloud-build-service-account-updates)
- [置換変数（$PROJECT_ID・$SHORT_SHA など）](https://docs.cloud.google.com/build/docs/configuring-builds/substitute-variable-values)
- [Cloud Run の IAM ロール（run.developer と run.admin）](https://docs.cloud.google.com/run/docs/reference/iam/roles)
- [Artifact Registry の料金](https://cloud.google.com/artifact-registry/pricing)
- [Secret Manager の料金](https://cloud.google.com/secret-manager/pricing)
