# 用語集

記事とチュートリアルに出てくる用語を193個、分類ごとにまとめました。コンソールの英語表示やエラーメッセージでも探せるように、英語名も併記しています。

| 分類 | 用語 | 英語 | 意味 |
| --- | --- | --- | --- |
| 基本 | GCP | Google Cloud Platform | Google Cloudの以前の名前。今も略称として広く使われる |
| 基本 | IaaS／PaaS | Infrastructure as a Service / Platform as a Service | IaaSは仮想マシンなどの基盤を借り、OSから上を自分で管理する形態（例：Compute Engine）。PaaSはアプリを動かす基盤までをクラウド側が管理し、自分はアプリとデータを用意する形態 |
| 基本 | マネージドサービス | Managed service | 運用（パッチ、バックアップ等）をGoogleが担うサービス |
| 基本 | サーバーレス | Serverless | サーバーを意識せず、リクエスト量に応じて自動で伸縮する形態 |
| 基本 | SLA | Service Level Agreement | 提供者が約束する稼働率などの水準。例：Cloud SQLのEnterpriseエディションは99.95%。共有コアのように対象外のものもある |
| 基本 | リソース | Resource | VM、ディスク、バケットなど、作成して使うものの総称 |
| 基本 | プロジェクト | Project | リソース・権限・請求をまとめる単位。すべてのリソースはいずれかに属する |
| 基本 | プロジェクトID | Project ID | 世界で一意な識別子。作成後は変更できない。CLIで使う |
| 基本 | 組織／フォルダ | Organization / Folder | プロジェクトの上位階層。企業向けで、個人アカウントにはない |
| 基本 | APIの有効化 | Enable API | サービスを使う前に、プロジェクトごとにオンにする操作 |
| 場所 | リージョン | Region | データセンターがある地域。例：asia-northeast1（東京） |
| 場所 | ゾーン | Zone | リージョン内の独立した区画。例：us-central1-a |
| 場所 | マルチリージョン | Multi-region | 複数リージョンにまたがる大きな地域。例：`us`、`asia` |
| 場所 | デュアルリージョン | Dual-region | 2つのリージョンの組み合わせ。例：`asia1`（東京＋大阪）。Cloud Storageで使う |
| 料金 | 請求先アカウント | Cloud Billing account | 支払い方法を登録する場所。プロジェクトに紐付ける |
| 料金 | 従量課金 | Pay-as-you-go | 使った分だけ支払う方式 |
| 料金 | 無料トライアル | Free Trial | 新規登録者向けの$300クレジット。90日間有効 |
| 料金 | 常時無料枠 | Free Tier | 毎月の上限まで無期限に無料で使える枠 |
| 料金 | 予算アラート | Budget alert | 利用額がしきい値を超えたらメールで知らせる。自動停止はしない |
| 料金 | SKU | SKU (Stock Keeping Unit) | 料金が決まる品目ごとの区分。請求レポートをSKU別に見ると、何に課金されたかを細かく確かめられる |
| 料金 | 下り通信（エグレス） | Egress | Google Cloudから外へ出ていく通信。多くの場合課金対象 |
| 料金 | 継続利用割引 | Sustained use discount | 1か月のうち長く動かしたVMに自動で付く割引。E2は対象外 |
| 料金 | 確約利用割引 | Committed use discount | 1年または3年の利用を約束して受ける割引 |
| Compute Engine | VMインスタンス | VM instance | Compute Engine上の仮想マシン1台 |
| Compute Engine | マシンタイプ | Machine type | CPU数とメモリ量の組み合わせ。例：e2-medium |
| Compute Engine | マシンファミリー／シリーズ | Machine family / series | マシンタイプの分類。汎用・メモリ最適化などのファミリーの下に、E2・N4などのシリーズがある |
| Compute Engine | 共有コア（Compute Engine） | Shared-core | 物理コアを他のVMと分け合う安価なマシンタイプ。例：e2-micro、e2-small |
| Compute Engine | e2-micro | — | 共有vCPUとメモリ1GBの小型マシンタイプ。常時無料枠の対象 |
| Compute Engine | イメージ | Image | VMのOSのひな形。例：Debian 12、Ubuntu |
| Compute Engine | ブートディスク | Boot disk | OSが入っている起動用のディスク |
| Compute Engine | 永続ディスク | Persistent Disk | VMに接続するネットワークディスク。標準・バランス・SSDなどがある |
| Compute Engine | Hyperdisk | Hyperdisk | 性能を容量と別に指定できる新しいディスク。新しいマシンシリーズでは永続ディスクの代わりに使う |
| Compute Engine | スナップショット | Snapshot | ディスクのバックアップ。保管容量に応じて課金 |
| Compute Engine | 停止／一時停止 | Stop / Suspend | 停止はメモリを捨てて止める。一時停止はメモリの中身を保存して止める。どちらもディスクの料金は続く |
| Compute Engine | Spot VM | Spot VM | 余った設備を大幅割引で使うVM。Google Cloudの都合でいつでも停止される |
| Compute Engine | メタデータ | Metadata | VMやプロジェクトに付けるキーと値の組。起動スクリプトもstartup-scriptキーに保存する |
| Compute Engine | メタデータサーバー | Metadata server | VMの中からだけ使える問い合わせ先。VM名やゾーン、メタデータの値を返す |
| Compute Engine | 起動スクリプト | Startup script | VMの起動時に自動実行されるシェルスクリプト |
| Compute Engine | 冪等（べきとう） | Idempotent | 何回実行しても同じ結果になること。起動のたびに動く起動スクリプトで大切 |
| Compute Engine | シリアルポート出力 | Serial port output | VMの起動メッセージなどのログ。SSHできなくてもVMの外から読める |
| Cloud Run | コンテナイメージ | Container image | アプリと実行環境をまとめたもの。Dockerfileから作り、Cloud Runなどで動かす |
| Cloud Run | Dockerfile | Dockerfile | コンテナイメージの作り方を書いたファイル |
| Cloud Run | Artifact Registry | Artifact Registry | コンテナイメージやパッケージを保管するサービス |
| Cloud Run | Cloud Build | Cloud Build | ソースコードからイメージのビルドなどを実行するサービス |
| Cloud Run | サービス（Cloud Run） | Service | Cloud Runでアプリ1つ分を表す単位。リージョンごとに作り、固有のURLを持つ |
| Cloud Run | リビジョン | Revision | デプロイ1回分のイメージと設定の組。作成後は変更できず、トラフィックの振り分け先になる |
| Cloud Run | インスタンス（Cloud Run） | Instance | リビジョンのコンテナを実際に動かす実体。リクエスト量に応じて自動で増減し、0台まで縮む |
| Cloud Run | コールドスタート | Cold start | インスタンスが0台のときにリクエストが来て、起動を待つために応答が遅れること |
| Cloud Run | 最小インスタンス数 | Minimum instances | 常に起動しておくインスタンスの数。コールドスタートを減らせるが、待機中も課金される |
| Cloud Run | 同時実行数 | Concurrency | 1つのインスタンスが同時に処理するリクエストの上限。gcloudの既定は1 vCPUあたり80 |
| Cloud Run | リクエストベースの課金 | Request-based billing | Cloud Runの既定の課金方式。インスタンスが起動中・リクエスト処理中・停止処理中の時間だけCPUとメモリに課金し、リクエスト数の料金が加わる |
| Cloud Run | ソースからのデプロイ | Deploy from source | `gcloud run deploy --source` で、Cloud Buildによるビルドからデプロイまでを一度に行う方法 |
| GKE | Kubernetes | Kubernetes | 多数のコンテナを複数のマシンに配置し、数を保ち、増減させるオープンソースの仕組み |
| GKE | GKE | Google Kubernetes Engine | GoogleがKubernetesのコントロールプレーンなどを管理するサービス |
| GKE | クラスタ | Cluster | Kubernetesの環境1つ分。コントロールプレーンとノードのまとまり |
| GKE | コントロールプレーン | Control plane | クラスタの頭脳。命令を受け、Podの配置などを決める。GKEではGoogleが管理する |
| GKE | ノード | Node | Podを実際に動かすマシン。GKEではCompute EngineのVM |
| GKE | Pod | Pod | Kubernetesで動かすいちばん小さな単位。1個以上のコンテナの組 |
| GKE | Deployment | Deployment | 指定した数のPodを保ち、イメージの更新時にPodを順に入れ替えるKubernetesのリソース |
| GKE | Service（Kubernetes） | Service | Podへの固定の入口。`type: LoadBalancer` にすると外部IPが付き、ロードバランサが作られる |
| GKE | Autopilot | Autopilot | GKEのモードの1つ。ノードの管理をGoogleが行い、Podが要求したリソースの量に課金する |
| GKE | Standard（GKE） | Standard mode | GKEのモードの1つ。ノードプールを自分で作り、ノードのVMの時間に課金される |
| GKE | kubectl | kubectl | Kubernetesを操作するコマンド。Cloud Shellには最初から入っている |
| GKE | クラスタ管理手数料 | Cluster management fee | GKEのクラスタ1つあたり1時間0.10ドルの料金。毎月74.40ドル分のクレジットで1つ分が相殺される |
| GKE | 転送ルール | Forwarding rule | ロードバランサの入口（IPアドレスとポート）を表すリソース。動いている時間に課金される |
| Cloud Storage | バケット | Bucket | オブジェクトを入れる入れ物。名前は世界で一意で、場所は作成後に変えられない |
| Cloud Storage | オブジェクト | Object | バケットに入れるファイル本体とメタデータ |
| Cloud Storage | gs:// URI | gs:// URI | `gs://バケット名/オブジェクト名` という場所の書き方。gcloud storageで使う |
| Cloud Storage | ストレージクラス | Storage class | 取り出す頻度に応じた料金体系。Standard、Nearline、Coldline、Archive |
| Cloud Storage | 最低保存期間 | Minimum storage duration | これより前に消すと残り日数分も課金される期間。Nearline 30日、Coldline 90日、Archive 365日 |
| Cloud Storage | クラスA／クラスB操作 | Class A / Class B operations | Cloud StorageのAPI呼び出しの区分。書き込み・一覧がA、読み取りがBで、Aのほうが高い |
| Cloud Storage | 均一なバケットレベルのアクセス | Uniform bucket-level access | 権限をバケット単位のIAMだけで管理する設定。オブジェクトごとのACLを無効にする |
| Cloud Storage | 公開アクセスの防止 | Public access prevention | allUsers（インターネット全体）への公開を禁止する設定 |
| Cloud Storage | 論理削除（ソフトデリート） | Soft delete | 削除したオブジェクトを既定で7日間残し、復元できるようにする機能。残っている間も課金 |
| Cloud Storage | オブジェクトのバージョニング | Object Versioning | 上書き・削除前の古い版を「非現行バージョン」として残す機能 |
| Cloud Storage | ライフサイクルルール | Lifecycle rule | 「作成から30日で削除」のように、条件に合うオブジェクトを自動で処理するルール |
| Cloud Storage | 署名付きURL | Signed URL | 期限付きで、ログインなしにオブジェクトを読み書きできるURL |
| Cloud Storage | 静的ウェブサイト | Static website | HTML・CSS・画像など、サーバー側の処理がないファイルだけでできたサイト。バケットから配信できる |
| Cloud Storage | Cache-Control | Cache-Control | オブジェクトをどれだけキャッシュしてよいかを示すメタデータ。公開オブジェクトは指定しないと3600秒 |
| Cloud SQL | インスタンス（Cloud SQL） | Instance | DBサーバー1台分。中にデータベースとユーザーを作る。料金の単位 |
| Cloud SQL | Cloud SQLのエディション | Cloud SQL edition | Enterprise と Enterprise Plus の2種類。性能・可用性・使えるマシンが違う |
| Cloud SQL | 共有コア（Cloud SQL） | Shared-core | db-f1-micro や db-g1-small のようにCPUを分け合う安いマシン。SLAの対象外 |
| Cloud SQL | 無料トライアルインスタンス（Cloud SQL） | Cloud SQL free trial instance | 30日間無料で使えるEnterprise Plusのインスタンス。1プロジェクト1台で、請求先アカウントの設定が必要 |
| Cloud SQL | アクティベーションポリシー | Activation policy | インスタンスを動かすか（ALWAYS）止めるか（NEVER）の設定。止めてもストレージは課金 |
| Cloud SQL | 承認済みネットワーク | Authorized networks | パブリックIPへの直接接続を許可する送信元IPアドレスの一覧 |
| Cloud SQL | Cloud SQL Auth Proxy | Cloud SQL Auth Proxy | IAMで認可し、TLSで暗号化してインスタンスにつなぐクライアント側のプロキシ |
| Cloud SQL | 接続名 | Instance connection name | `プロジェクトID:リージョン:インスタンスID` という形のインスタンスの識別子 |
| Cloud SQL | 自動バックアップ／オンデマンドバックアップ | Automated backup / On-demand backup | 自動は毎日決まった時間帯に取り、既定で7個を保持する。オンデマンドは好きなときに手動で取り、自分で消すまで残って課金も続く |
| Cloud SQL | 最終バックアップ | Final backup | インスタンスを削除するときに最後に取るバックアップ。任意で、既定の保持は30日 |
| Cloud SQL | ポイントインタイムリカバリ（PITR） | Point-in-time recovery | 指定した時刻の状態を、新しいインスタンスとして復元する機能 |
| Cloud SQL | 高可用性（HA） | High availability | 別ゾーンにスタンバイを置き、障害時に自動で切り替える構成。料金は2倍 |
| Cloud SQL | リードレプリカ | Read replica | プライマリを非同期でコピーした読み取り専用のインスタンス |
| Cloud SQL | 削除保護 | Deletion protection | インスタンスの誤削除を防ぐ設定。オンの間は削除できない |
| BigQuery | データセット | Dataset | BigQueryでテーブルを入れるフォルダ。作成時に場所（`US` など）を決め、あとから変えられない |
| BigQuery | ジョブ | Job | BigQueryに頼んだ1回分の処理。クエリ、読み込み、コピー、エクスポートなどがある |
| BigQuery | スキャン量 | Bytes processed | クエリが読んだデータの量。オンデマンド料金ではこの量で課金され、毎月1TiBまで無料 |
| BigQuery | ドライラン | Dry run | クエリを実行せずに、読む量だけを見積もる機能。`bq query --dry_run` で使う |
| BigQuery | 課金されるバイト数の上限 | Maximum bytes billed | クエリが読む量の上限。見積もりが上限を超えると、実行されずにエラーになり料金もかからない。`--maximum_bytes_billed` で指定する |
| BigQuery | パーティション分割テーブル | Partitioned table | 日付などで区切って保存したテーブル。`WHERE` で区切りを絞ると、その範囲だけを読む |
| BigQuery | 一般公開データセット | Public dataset | Googleが公開し、誰でもクエリできるデータセット。払うのはクエリの料金だけ |
| BigQuery | BigQueryサンドボックス | BigQuery sandbox | クレジットカードなしでBigQueryを試せる仕組み。無料枠の範囲に限られ、テーブルは60日で消える。[チュートリアル](tutorial-bigquery-sandbox.md)で使う |
| BigQuery | データウェアハウス | Data warehouse | 分析のために大量のデータを集めておく場所。BigQueryはGoogle Cloudのデータウェアハウス |
| BigQuery | テーブル（BigQuery） | Table | 行と列でできたデータ本体。`プロジェクトID.データセット.テーブル` の形で指定する |
| BigQuery | スキーマ | Schema | テーブルの列の名前と型の定義。例：`item:STRING,price:INTEGER` |
| BigQuery | 読み込みジョブ | Load job | CSVなどのファイルをテーブルに取り込む処理。`bq load` で実行する。既定では今ある行に追加し、`--replace` を付けると置き換える |
| BigQuery | オンデマンド料金 | On-demand pricing | クエリが読んだデータの量で支払う料金の形。BigQueryを使い始めたときの既定 |
| BigQuery | クエリのキャッシュ | Cached query results | 前と同じクエリの結果を約24時間使い回す仕組み。キャッシュから返ったクエリには料金がかからない |
| BigQuery | DML | Data manipulation language | `INSERT`・`UPDATE`・`DELETE` など、テーブルの行を変えるSQL文。サンドボックスでは使えない |
| BigQuery | テーブルの有効期限 | Table expiration | 過ぎるとテーブルが自動で消える期限。サンドボックスでは60日が自動で付く |
| BigQuery | 結合（JOIN） | Join | 2つのテーブルを、共通の列でつなげて1つの結果にするSQLの書き方。`LEFT JOIN` は、相手のない行も残す。[練習問題](bigquery-exercises.md#join)で使う |
| BigQuery | ウィンドウ関数 | Window function | 行をまとめずに、各行に「その行までの合計」や「グループ内の順位」を付ける関数。`SUM(...) OVER (...)`、`ROW_NUMBER()` など |
| BigQuery | CTE（WITH句） | Common table expression | `WITH 名前 AS (SELECT ...)` で、クエリの途中の結果に名前を付けて、あとから使う書き方 |
| イベント | Pub/Sub | Pub/Sub | 送る側と受け取る側を切り離すメッセージングサービス。トピックに送ったメッセージを、サブスクリプションごとに配る |
| イベント | トピック | Topic | Pub/Subでメッセージを送る宛先。送る側は受け取る側を知らなくてよい |
| イベント | サブスクリプション | Subscription | トピックに届いたメッセージを、受け取る側のために保管する窓口。プル型とプッシュ型がある |
| イベント | 確認応答（ack） | Acknowledgement | 受け取った側が返す「処理し終えた」という返事。返すまでメッセージは届け直される |
| イベント | Cloud Run functions | Cloud Run functions | 関数のコードだけを置いて動かすサービス。旧称Cloud Functions。中身はCloud Runのサービス |
| イベント | Eventarc | Eventarc | Cloud Storageなどで起きたイベントを選んで、Cloud Runのサービスや関数に届けるサービス |
| イベント | トリガー（Eventarc） | Trigger | Eventarcに登録する「どのイベントを、どこに届けるか」の設定 |
| ネットワーク | VPC | Virtual Private Cloud | プロジェクト内の仮想ネットワーク。既定で「default」がある |
| ネットワーク | defaultネットワーク | Default network | 新しいプロジェクトに最初からある自動モードのVPC。SSHなどの許可ルールが入っている |
| ネットワーク | 自動モード／カスタムモード | Auto mode / Custom mode | VPCのサブネットの作り方。自動は全リージョンに自動作成、カスタムは自分で作る。本番はカスタム推奨 |
| ネットワーク | サブネット | Subnet | VPCをリージョンごとに区切ったIPアドレス範囲 |
| ネットワーク | ファイアウォールルール | Firewall rule | どの通信を許可／拒否するかのルール。VPC単位で設定 |
| ネットワーク | 上り／下り（ファイアウォール） | Ingress / Egress | VMに入る通信／VMから出る通信。ファイアウォールルールはどちらか一方に適用する |
| ネットワーク | 優先度（ファイアウォール） | Priority | 0〜65535の数字。小さいほど先に評価され、最初に当てはまったルールで決まる。既定は1000 |
| ネットワーク | 暗黙の動作（暗黙のルール） | Implied action | どのファイアウォールルールにも当てはまらないときの動作。上りは拒否、下りは許可 |
| ネットワーク | ステートフル | Stateful | ファイアウォールルールの性質。許可した通信の戻りパケットは、反対向きのルールがなくても自動で通る |
| ネットワーク | ネットワークタグ | Network tag | VMに付けるラベル。ファイアウォールルールの適用先に使う |
| ネットワーク | 内部IP／外部IP | Internal / External IP | VPC内だけで使うアドレス／インターネットから届くアドレス |
| ネットワーク | エフェメラル／静的IP | Ephemeral / Static IP | 停止で変わる一時的なIP／予約して固定するIP |
| ネットワーク | Cloud NAT | Cloud NAT | 外部IPのないVMがインターネットへ出るための、マネージドなNAT。外から始まる接続は通さない |
| ネットワーク | IAP（TCP転送） | Identity-Aware Proxy TCP forwarding | IAMで本人確認してから、外部IPのないVMへSSHなどを中継する仕組み。送信元は35.235.240.0/20 |
| ネットワーク | 限定公開のGoogleアクセス | Private Google Access | 外部IPのないVMから、Cloud StorageなどのGoogle APIに届くようにするサブネットの設定 |
| ネットワーク | 外部アプリケーションロードバランサ | External Application Load Balancer | インターネットからのHTTP(S)を受けて振り分ける。独自ドメインのHTTPS配信に使う |
| 権限 | IAM | Identity and Access Management | 誰がどのリソースに何をできるかを定める仕組み |
| 権限 | プリンシパル | Principal | 権限を与える相手。Googleアカウント、グループ、サービスアカウントなど |
| 権限 | allUsers | allUsers | インターネット上の全員を表すプリンシパル。ログインしていない人も含む。ロールを付けると公開になる |
| 権限 | ロール | Role | 権限のセット。例：オーナー、編集者、閲覧者、Compute 管理者 |
| 権限 | 基本ロール | Basic role | オーナー・編集者・閲覧者など、全サービスにまたがる広いロール。本番では使わない |
| 権限 | 事前定義ロール | Predefined role | サービスごとに細かく分かれた、Googleが管理するロール。例：roles/storage.objectViewer |
| 権限 | カスタムロール | Custom role | 必要な権限だけを選んで自分で作るロール |
| 権限 | 許可ポリシー | Allow policy | 「どのプリンシパルにどのロールを付けるか」の一覧。リソースに付け、下の階層へ継承される |
| 権限 | ロールバインディング | Role binding | プリンシパルとロールの組。許可ポリシーの1行にあたる |
| 権限 | 最小権限の原則 | Principle of least privilege | 必要な操作だけを、必要なリソースにだけ許可する考え方 |
| 権限 | サービスアカウント | Service account | 人ではなくプログラムやVMが使うアカウント |
| 権限 | 既定のサービスアカウント | Compute Engine default service account | Compute Engine APIを有効にすると自動で作られるサービスアカウント（`PROJECT_NUMBER-compute@developer.gserviceaccount.com`）。VMやCloud Runで何も指定しないと使われ、編集者ロールが付いていることがある |
| 権限 | アタッチ | Attach | VMやCloud Runのサービスにサービスアカウントを結び付けること。中のアプリはキーなしでそのサービスアカウントとして認証される |
| 権限 | アクセススコープ | Access scope | VMから呼べるAPIの範囲を絞る古い仕組み。cloud-platformにしてIAMロールで絞るのが推奨 |
| 権限 | サービスアカウントキー | Service account key | サービスアカウントとして認証するためのJSONファイル。漏れると悪用されるので、なるべく作らない |
| 権限 | 権限借用 | Service account impersonation | 自分のアカウントで認証したうえで、一時的にサービスアカウントとして操作する仕組み |
| セキュリティ | 2段階認証 | 2-Step Verification (2SV) | パスワードに加えて、スマートフォンやセキュリティキーでも本人確認する仕組み。多要素認証（MFA）とも呼ぶ |
| セキュリティ | Secret Manager | Secret Manager | パスワードやAPIキーなどの秘密情報を、バージョン付きで保管するサービス。読める相手はIAMで決める |
| セキュリティ | シークレット | Secret | Secret Managerに保管する秘密情報1つ分。値を変えるたびに新しいバージョンが増える |
| セキュリティ | 監査ログ（Cloud Audit Logs） | Cloud Audit Logs | 「誰が、いつ、どのリソースに、何をしたか」の記録 |
| セキュリティ | 管理アクティビティ監査ログ | Admin Activity audit logs | VMの作成やIAMの変更など、設定を変える操作の監査ログ。常にオンで、無効にできない |
| セキュリティ | データアクセス監査ログ | Data Access audit logs | データの読み取りなどの監査ログ。BigQueryを除き、既定ではオフ |
| セキュリティ | システムイベント監査ログ | System Event audit logs | Google Cloudが自動で行った設定変更の監査ログ。常にオン |
| セキュリティ | ログエクスプローラ | Logs Explorer | コンソールでログを検索して見る画面。監査ログもここで見られる |
| セキュリティ | ロールの推奨事項 | Role recommendations | 使われていない権限を見つけ、外すか狭いロールに替えるよう提案するIAMの機能 |
| セキュリティ | Security Command Center | Security Command Center | 設定ミスや脆弱性を見つけるセキュリティ管理サービス。Standardティアは追加料金なし |
| 監視 | ログバケット | Log bucket | Cloud Loggingのログの保存場所。`_Required`（400日、無料）と `_Default`（既定30日）が最初からある |
| 監視 | ログルーター／シンク | Log Router / Sink | 集まったログを、シンクのルールに従ってログバケットなどの行き先に振り分ける仕組み |
| 監視 | Ops Agent | Ops Agent | Compute EngineのVMに入れて、VMの中のログやメモリ使用率などのメトリクスをCloud Logging・Cloud Monitoringに送るエージェント |
| 監視 | メトリクス | Metric | CPU使用率やリクエスト数など、時間とともに変わる数値。Cloud Monitoringで集めてグラフにする |
| 監視 | ダッシュボード | Dashboard | メトリクスのグラフを並べた画面 |
| 監視 | アップタイムチェック | Uptime check | 世界の複数の場所から、URLに定期的にアクセスして応答を確かめる機能 |
| 監視 | アラートポリシー | Alerting policy | メトリクスを見張る条件。満たすと通知チャネルに知らせる |
| 監視 | 通知チャネル | Notification channel | アラートの知らせ先。メール、SMS、Slack、Webhookなど |
| ツール | Google Cloudコンソール | Google Cloud console | ブラウザで操作する管理画面（console.cloud.google.com） |
| ツール | Cloud Shell | Cloud Shell | ブラウザで使えるターミナル。gcloudが最初から入っている |
| ツール | gcloud CLI | Google Cloud CLI | コマンドで操作するための公式ツール |
| ツール | コンポーネント（gcloud） | Component | gcloudの追加機能の配布単位。`gcloud components install` で入れる。パッケージマネージャーで入れたgcloudでは使えない |
| ツール | 構成 | Configuration | gcloudのプロパティ（プロジェクト、アカウント、既定のゾーンなど）をまとめたセット。切り替えて使い分ける |
| ツール | プロパティ | Property | gcloudの設定値。`gcloud config set` で設定する。例：project、compute/zone |
| ツール | リリースレベル | Release level | gcloudコマンドの成熟度。GA（一般提供）、beta、alpha など |
| ツール | ADC（アプリケーションのデフォルト認証情報） | Application Default Credentials | クライアントライブラリが自動で探して使う認証情報。手元では `gcloud auth application-default login` で作る |
| ツール | bq | bq command-line tool | BigQueryを操作するコマンド。Cloud Shellとgcloud CLIに入っている。例：`bq query`、`bq load` |
| ツール | --format | --format flag | gcloudの出力の形を変えるフラグ。`table(...)`、`value(...)`、`csv(...)`、`json` など。[gcloudの出力を整える](gcloud-format.md)で練習する |
| ツール | --filter | --filter flag | gcloudの一覧に表示する行を、条件で絞るフラグ。完全一致は `=`、正規表現の部分一致は `~` |
| ツール | 変換（gcloud） | Transform | `--format` の中で値を加工する書き方。例：`name.basename()`、`createTime.date("%Y-%m-%d")` |
| ツール | gcloud storage | gcloud storage | Cloud Storageを操作するgcloudのコマンド群。旧来のgsutilの後継 |
| ツール | Infrastructure as Code | Infrastructure as Code (IaC) | VMやファイアウォールルールなどの構成をコードで定義し、そのコードから作る方法。例：Terraform |
| ツール | Terraform | Terraform | HashiCorpが開発するIaCのツール。構成を `.tf` ファイルに書き、`plan` で差分を確かめて `apply` で作る。[チュートリアル](tutorial-terraform.md)で使う |
| ツール | HCL | HashiCorp Configuration Language | Terraformの設定ファイルの書式。`resource "種類" "名前" { ... }` のようなブロックを並べて書く |
| ツール | プロバイダ（Terraform） | Provider | TerraformからGoogle CloudなどのAPIを操作するためのプラグイン。Google Cloud用は `hashicorp/google`。`terraform init` でダウンロードする |
| ツール | 状態ファイル（tfstate） | Terraform state | Terraformが作ったリソースを記録するファイル（`terraform.tfstate`）。平文で秘密情報が入ることがあるので、Gitにコミットしない。チームではCloud Storageなどに置く |
| ツール | ドリフト | Drift | Terraformで作ったリソースを手で変更し、コードと実物がずれた状態。次の `plan` で差分として表れる |
| CI/CD | CI/CD | Continuous Integration / Continuous Delivery | コードの変更をきっかけに、ビルド・テスト・デプロイを自動で行う仕組み。[チュートリアル](tutorial-cicd.md)では、GitHubへのpushでCloud Runまでデプロイする |
| CI/CD | ビルド構成ファイル | Build config file | Cloud Buildに実行させる手順を書いたファイル。ふつうは `cloudbuild.yaml`。`steps` を上から順に実行する |
| CI/CD | ビルドトリガー | Build trigger | GitHubへのpushなどのイベントで、Cloud Buildのビルドを自動で始める設定 |
| CI/CD | ホスト接続（Cloud Build） | Host connection | Cloud BuildとGitHubなどをつなぐ第2世代の接続。Cloud BuildのGitHubアプリを認可・インストールして作り、リージョンごとに置く |
| CI/CD | 置換変数 | Substitution | `cloudbuild.yaml` の中で、ビルド時に値が入る変数。例：`$PROJECT_ID`、コミットIDの先頭7文字の `$SHORT_SHA` |
