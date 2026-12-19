# 用語集

記事とチュートリアルに出てくる用語を37個、分類ごとにまとめました。コンソールの英語表示やエラーメッセージでも探せるように、英語名も併記しています。

| 分類 | 用語 | 英語 | 意味 |
| --- | --- | --- | --- |
| 基本 | プロジェクト | Project | リソース・権限・請求をまとめる単位。すべてのリソースはいずれかに属する |
| 基本 | プロジェクトID | Project ID | 世界で一意な識別子。作成後は変更できない。CLIで使う |
| 基本 | 組織／フォルダ | Organization / Folder | プロジェクトの上位階層。企業向けで、個人アカウントにはない |
| 基本 | リソース | Resource | VM、ディスク、バケットなど、作成して使うものの総称 |
| 基本 | APIの有効化 | Enable API | サービスを使う前に、プロジェクトごとにオンにする操作 |
| 基本 | マネージドサービス | Managed service | 運用（パッチ、バックアップ等）をGoogleが担うサービス |
| 基本 | サーバーレス | Serverless | サーバーを意識せず、リクエスト量に応じて自動で伸縮する形態 |
| 場所 | リージョン | Region | データセンターがある地域。例：asia-northeast1（東京） |
| 場所 | ゾーン | Zone | リージョン内の独立した区画。例：us-central1-a |
| 場所 | マルチリージョン | Multi-region | 複数リージョンにまたがる大きな地域。例：US、ASIA |
| 料金 | 請求先アカウント | Cloud Billing account | 支払い方法を登録する場所。プロジェクトに紐付ける |
| 料金 | 無料トライアル | Free Trial | 新規登録者向けの$300クレジット。90日間有効 |
| 料金 | 常時無料枠 | Free Tier | 毎月の上限まで無期限に無料で使える枠 |
| 料金 | 予算アラート | Budget alert | 利用額がしきい値を超えたらメールで知らせる。自動停止はしない |
| 料金 | 従量課金 | Pay-as-you-go | 使った分だけ支払う方式 |
| 料金 | 下り通信（エグレス） | Egress | Google Cloudから外へ出ていく通信。多くの場合課金対象 |
| 権限 | IAM | Identity and Access Management | 誰がどのリソースに何をできるかを定める仕組み |
| 権限 | プリンシパル | Principal | 権限を与える相手。Googleアカウント、グループ、サービスアカウントなど |
| 権限 | ロール | Role | 権限のセット。例：オーナー、編集者、閲覧者、Compute 管理者 |
| 権限 | サービスアカウント | Service account | 人ではなくプログラムやVMが使うアカウント |
| Compute Engine | VMインスタンス | VM instance | Compute Engine上の仮想マシン1台 |
| Compute Engine | マシンタイプ | Machine type | CPU数とメモリ量の組み合わせ。例：e2-medium |
| Compute Engine | e2-micro | — | 共有vCPUとメモリ1GBの小型マシンタイプ。常時無料枠の対象 |
| Compute Engine | イメージ | Image | VMのOSのひな形。例：Debian 12、Ubuntu |
| Compute Engine | ブートディスク | Boot disk | OSが入っている起動用のディスク |
| Compute Engine | 永続ディスク | Persistent Disk | VMに接続するネットワークディスク。標準・バランス・SSDなどがある |
| Compute Engine | スナップショット | Snapshot | ディスクのバックアップ。保管容量に応じて課金 |
| Compute Engine | 起動スクリプト | Startup script | VMの起動時に自動実行されるシェルスクリプト |
| ネットワーク | VPC | Virtual Private Cloud | プロジェクト内の仮想ネットワーク。既定で「default」がある |
| ネットワーク | サブネット | Subnet | VPCをリージョンごとに区切ったIPアドレス範囲 |
| ネットワーク | ファイアウォールルール | Firewall rule | どの通信を許可／拒否するかのルール。VPC単位で設定 |
| ネットワーク | ネットワークタグ | Network tag | VMに付けるラベル。ファイアウォールルールの適用先に使う |
| ネットワーク | 内部IP／外部IP | Internal / External IP | VPC内だけで使うアドレス／インターネットから届くアドレス |
| ネットワーク | エフェメラル／静的IP | Ephemeral / Static IP | 停止で変わる一時的なIP／予約して固定するIP |
| ツール | Cloudコンソール | Google Cloud console | ブラウザで操作する管理画面（console.cloud.google.com） |
| ツール | gcloud CLI | Google Cloud CLI | コマンドで操作するための公式ツール |
| ツール | Cloud Shell | Cloud Shell | ブラウザで使えるターミナル。gcloudが最初から入っている |
