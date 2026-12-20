# チュートリアル：Compute EngineでWebサーバーを公開する

無料枠のe2-microでVMを1台作り、nginxで「Hello」ページを公開します。VMの外部IPは常時無料枠の対象外のため（無料は月1時間分だけ）、動かしている間は1時間あたり0.005ドル（1円未満）の料金がかかります（[料金と無料枠](pricing.md)）。無料トライアル中ならクレジットから引かれます。終わったら最後の片付けまで進めてください。VMの部品や料金の仕組みは、[Compute Engineの解説](compute-engine.md)にまとめています。所要時間は30〜45分程度です。各ステップは「GUI」と「CLI」のどちらか一方を実施すればOKです。

<figure markdown="span">
  ![ファイアウォールで許可した通信だけがVMに届く](images/tutorial-architecture.png){ .diagram }
  <figcaption>チュートリアルの完成形：PC→ファイアウォール→VM</figcaption>
</figure>

外から届く通信は、ファイアウォールルールで許可したものだけがVMに届きます。SSH用のルール `default-allow-ssh` は「default」ネットワークに最初からあります。HTTP用のルールは自分で追加します。

!!! note "`default-allow-ssh` を消している場合"

    [VPCネットワーク](vpc.md#iapssh)の手順で `default-allow-ssh` を消し、IAP経由に切り替えた場合は、このページの `gcloud compute ssh` に `--tunnel-through-iap` を付けてください。

## 今回作るもの

| 項目 | 設定値 | 理由 |
| --- | --- | --- |
| VM名 | web-server | 任意。小文字英数字とハイフン |
| ゾーン | us-central1-a | 無料枠の対象リージョン |
| マシンタイプ | e2-micro | 無料枠の対象 |
| OSイメージ | Debian GNU/Linux 12 (bookworm) | 軽量で定番 |
| ブートディスク | 標準永続ディスク、10GB | 無料枠は標準ディスク30GBまで |
| ネットワークタグ | http-server | ファイアウォールルールの適用先 |

## ステップ0：事前準備

1. [Google Cloudコンソール](https://console.cloud.google.com/)にGoogleアカウントでログインし、「無料で開始」から登録します。クレジットカードなどの入力を求められます。
2. 画面上部のプロジェクト選択 → 「新しいプロジェクト」で、練習用プロジェクトを作ります。表示される**プロジェクトID**をメモしておきます。
3. [料金と無料枠](pricing.md#budget-alert)の手順で、予算アラートを設定します。
4. CLIを使う場合は、コンソール右上の「Cloud Shellをアクティブにする」アイコンを押します。gcloudが入ったターミナルが開くので、インストールは不要です。手元のPCで使いたい場合は、[gcloud CLI](https://docs.cloud.google.com/sdk/docs/install-sdk)を入れて `gcloud init` を実行します。gcloudコマンドの読み方は[gcloud CLIの基本](gcloud-basics.md)にまとめています。

## ステップ1：Compute Engine APIを有効にする

Google Cloudでは、サービスを使う前にプロジェクトごとにAPIをオンにします。

**GUI**：左上のナビゲーションメニュー →「Compute Engine」を開き、「有効にする」を押します。初回は1〜2分かかることがあります。

**CLI**：

```bash
# 操作対象のプロジェクトを設定（PROJECT_IDは自分のものに置き換える）
gcloud config set project PROJECT_ID

# Compute Engine APIを有効化
gcloud services enable compute.googleapis.com
```

## ステップ2：VMを作成する

**GUI**：「Compute Engine」→「VMインスタンス」→「インスタンスを作成」を押し、次のように入力します。画面の項目名は、更新で少し変わることがあります。

1. **マシンの構成**：名前に `web-server`、リージョンに `us-central1`、ゾーンに `us-central1-a` を選びます。シリーズ「E2」で、マシンタイプを **e2-micro** に変えます（既定はe2-medium）。
2. **OSとストレージ**：「変更」を押し、OS「Debian GNU/Linux 12 (bookworm)」、ブートディスクの種類「**標準永続ディスク**」、サイズ「10」GBを選んで「選択」を押します。
3. **ネットワーキング**：ファイアウォールの「**HTTPトラフィックを許可する**」にチェックを入れます。VMに`http-server`タグが付き、ポート80を許可するルールも自動で作られます。
4. 画面右側の料金見積もりを確認し、「作成」を押します。見積もりは無料枠を差し引かない金額で表示されます。

**CLI**：

```bash
gcloud compute instances create web-server \
  --zone=us-central1-a \
  --machine-type=e2-micro \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=10GB \
  --boot-disk-type=pd-standard \
  --tags=http-server
```

`--boot-disk-type=pd-standard` が「標準永続ディスク」の指定です。無料枠に収めるための大事なオプションなので、省略しないでください。数十秒で、作成したVMの内部IPと外部IPが表示されます。

## ステップ3：HTTPのファイアウォールルールを確認・作成する

**GUI**：ステップ2でチェックを入れた場合は作成済みです。「VPCネットワーク」→「ファイアウォール」を開き、`default-allow-http`（tcp:80、ターゲットタグ http-server）があることを確認します。

**CLI**：CLIでVMを作った場合、タグは付きますがルールは自動で作られません。次のコマンドで作ります。

```bash
gcloud compute firewall-rules create allow-http \
  --network=default \
  --direction=INGRESS \
  --allow=tcp:80 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=http-server
```

`--target-tags` により、このルールは`http-server`タグの付いたVMにだけ適用されます。タグとルールの対応がずれると、ページにアクセスできません。

## ステップ4：SSHで接続する

**GUI**：「VMインスタンス」一覧で、web-serverの行の「SSH」を押します。ブラウザの別ウィンドウでターミナルが開きます。初回は接続の許可を求められるので「承認」を押します。

**CLI**：

```bash
gcloud compute ssh web-server --zone=us-central1-a

# default-allow-ssh を消してIAP経由にした場合
gcloud compute ssh web-server --zone=us-central1-a --tunnel-through-iap
```

初回はSSH鍵が自動で作られ、パスフレーズを聞かれます。空のままEnterでも進めます。

## ステップ5：nginxを入れてページを置く

ここからはVMの中での操作です。GUIとCLIのどちらで接続しても同じです。

```bash
# パッケージ一覧を更新してnginxをインストール
sudo apt update
sudo apt install -y nginx

# トップページを書き換える
echo '<h1>Hello from Google Cloud!</h1>' | sudo tee /var/www/html/index.html

# VMの中から動作確認
curl http://localhost
```

`<h1>Hello from Google Cloud!</h1>` と表示されれば成功です。`exit` でSSHを抜けます。

## ステップ6：ブラウザからアクセスする { #access }

**GUI**：「VMインスタンス」一覧の「外部IP」列にあるアドレスをクリックします。

**CLI**：外部IPを取り出してcurlで確かめます。

```bash
EXTERNAL_IP=$(gcloud compute instances describe web-server \
  --zone=us-central1-a \
  --format='get(networkInterfaces[0].accessConfigs[0].natIP)')
echo "http://${EXTERNAL_IP}"
curl "http://${EXTERNAL_IP}"
```

ブラウザでは必ず **http://** で開いてください。今回はHTTPSを設定していないので、https:// ではつながりません。「Hello from Google Cloud!」が表示されたら、インターネットにページが公開できています。

## ステップ7：片付ける { #cleanup }

練習が終わったら、作ったものを削除します。残すと、無料枠を超えたときに課金の原因になります。選択肢は3つです。

| 方法 | できること | 残る課金 |
| --- | --- | --- |
| 停止 | あとで再開できる | ディスクの保管料金（無料枠の30GB内なら0円） |
| VMとルールの削除 | プロジェクトは残して次の練習に使える | なし |
| プロジェクトごと削除 | 中のリソースをまとめて片付ける | ほぼなし（削除後30日間の扱いは[セキュリティの基本の片付け](security.md#cleanup)） |

続けて次のチュートリアルに進むなら、プロジェクトは残し、VMだけを削除します。HTTPのルールも、次の[起動スクリプトのチュートリアル](tutorial-startup-script.md)で使うなら残してかまいません（そのチュートリアルの最後で削除します）。

**GUI**：

1. 「VMインスタンス」でweb-serverにチェックを入れ、「削除」を押します。
2. 「VPCネットワーク」→「ファイアウォール」で、ステップ2で自動で作られた `default-allow-http` にチェックを入れ、「削除」を押します。
3. プロジェクトごと消す場合は、「IAMと管理」→「設定」→「シャットダウン」を押します。

**CLI**：

```bash
# VMを削除（ブートディスクも既定で一緒に消える）
gcloud compute instances delete web-server --zone=us-central1-a

# ファイアウォールルールを削除（CLIで作った場合）
gcloud compute firewall-rules delete allow-http

# GUIで作った場合は、こちらの名前になる
gcloud compute firewall-rules delete default-allow-http

# またはプロジェクトごと削除（30日間は復元可能）
gcloud projects delete PROJECT_ID
```

最後に「お支払い」→「レポート」で、想定外の請求がないかを確認しておくと安心です。グループ化を「SKU」にすると、何に課金されたかを細かく見られます。

次は、ステップ5の手作業を自動化する[起動スクリプトのチュートリアル](tutorial-startup-script.md)に進みましょう。うまくいかなかったときは、[よくあるつまずきと次のステップ](troubleshooting.md)を見てください。
