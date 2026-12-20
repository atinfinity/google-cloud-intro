# 主要サービス早見表

開発者が最初に名前を覚えておくと便利なサービスは、次の17個です。「こういうことがしたい」から引けるように並べています。

| したいこと | サービス | ひとことで |
| --- | --- | --- |
| Linuxサーバーを立てたい | **[Compute Engine](compute-engine.md)** | 仮想マシン（VM）。OSから自由に使える |
| コンテナを動かしたい | **[Cloud Run](cloud-run.md)** | コンテナを置くだけでHTTPSのURLがもらえる |
| イベントで小さな処理を動かしたい | **[Cloud Run functions](pubsub-functions.md)** | 関数単位のサーバーレス（旧Cloud Functions） |
| サービス間でメッセージを受け渡したい | **[Pub/Sub](pubsub-functions.md#pubsub)** | 送る側と受け取る側を切り離すメッセージング |
| 多数のコンテナをまとめて運用したい | **[GKE](gke.md)** | マネージドKubernetes。Autopilotならノードの管理も任せられる |
| ファイルや画像を置きたい | **[Cloud Storage](cloud-storage.md)** | 容量無制限のオブジェクトストレージ |
| MySQL / PostgreSQLを使いたい | **[Cloud SQL](cloud-sql.md)** | バックアップやパッチを任せられるRDB |
| スマホアプリのデータを保存したい | **Firestore** | ドキュメント型NoSQL。Firebaseと連携 |
| 大量データをSQLで分析したい | **[BigQuery](bigquery.md)** | サーバー管理不要のデータウェアハウス |
| 生成AIや機械学習を使いたい | **Vertex AI** | Geminiなどのモデル利用と、学習・運用の基盤 |
| コンテナイメージを保管したい | **Artifact Registry** | イメージやパッケージの置き場 |
| ビルドとデプロイを自動化したい | **Cloud Build** | CI/CDサービス |
| ログやメトリクスを見たい | **[Cloud Logging / Cloud Monitoring](logging-monitoring.md)** | ログ検索と監視・アラート |
| ネットワークを分けたい | **[VPC](vpc.md)** | VMなどをつなぐ自分専用のネットワークとファイアウォール |
| 権限を管理したい | **[IAM](iam.md)** | 誰が何をできるかを制御 |
| パスワードやAPIキーを安全に置きたい | **[Secret Manager](security.md)** | 秘密情報をバージョン付きで保管し、読める相手をIAMで決める |
| ブラウザでコマンドを打ちたい | **Cloud Shell** | gcloud導入済みの無料ターミナル |

迷ったら、WebアプリはCloud Run、自由にいじれるサーバーが必要ならCompute Engineから始めるのが定番です。
