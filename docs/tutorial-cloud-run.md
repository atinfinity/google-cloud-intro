# チュートリアル：Cloud RunでHelloページを公開する

[Compute Engineのチュートリアル](tutorial.md)と同じ「Hello from Google Cloud!」のページを、今度はCloud Runで公開します。VMは作らず、nginxのコンテナを1つデプロイするだけです。Cloud Runの仕組みは[Cloud Runの解説](cloud-run.md)にまとめています。所要時間は20〜30分程度で、常時無料枠の範囲で試せます。

<figure markdown="span">
  ![Cloud Shellのフォルダをアップロードし、Cloud Buildでイメージを作ってArtifact Registryに保管し、Cloud RunがHTTPSのURLで公開する](images/cloudrun-deploy-flow.png){ .diagram }
  <figcaption>コマンド1つで、アップロード・ビルド・保管・デプロイまで進む</figcaption>
</figure>

`gcloud run deploy --source .` を実行すると、フォルダの中身がアップロードされ、**Cloud Build**がDockerfileどおりにコンテナイメージを作ります。イメージは**Artifact Registry**に保管され、そこからCloud Runのサービスが作られます。手元にDockerを入れる必要はありません。

## 今回作るもの

| 項目 | 設定値 | 理由 |
| --- | --- | --- |
| サービス名 | hello | 任意。小文字英数字とハイフン |
| リージョン | us-central1 | 料金が安い「Tier 1」のリージョン |
| コンテナ | nginx（`nginx:alpine` をもとにする） | VM版と同じnginxで、ページを返すだけ |
| 待ち受けポート | 8080 | Cloud Runがリクエストを送る既定のポート |
| 公開範囲 | 認証なしで誰でもアクセス可 | ブラウザで開いて確かめるため |

## ステップ0：事前準備

[Compute Engineのチュートリアル](tutorial.md)のステップ0と同じです。練習用プロジェクトを作り、予算アラートを設定し、**Cloud Shell**を開きます。前のチュートリアルのプロジェクトを、そのまま使ってかまいません。以降のコマンドはすべてCloud Shellで実行します。

```bash
# 操作対象のプロジェクトを設定（PROJECT_IDは自分のものに置き換える）
gcloud config set project PROJECT_ID
```

## ステップ1：APIを有効にする

ソースからのデプロイでは、Cloud Run・Cloud Build・Artifact Registryの3つのサービスを使います。まとめて有効にします。

```bash
gcloud services enable \
  run.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com
```

| API | 使い道 |
| --- | --- |
| `run.googleapis.com` | Cloud Run本体（Cloud Run Admin API） |
| `cloudbuild.googleapis.com` | ソースからコンテナイメージを作る |
| `artifactregistry.googleapis.com` | 作ったイメージを保管する |

ここで有効にしなくても、デプロイ時に「有効にしますか」と聞かれます。そのときは `y` で進めます。

## ステップ2：ファイルを3つ作る

作業用のフォルダを作り、その中にファイルを置きます。

```bash
mkdir hello-run && cd hello-run

# 1. 表示するページ（VM版と同じ内容）
echo '<h1>Hello from Google Cloud!</h1>' > index.html

# 2. nginxの設定：8080番ポートで待ち受ける
cat > nginx.conf <<'EOF'
server {
    listen 8080;
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }
}
EOF

# 3. Dockerfile：nginxのイメージに、設定とページを入れる
cat > Dockerfile <<'EOF'
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/index.html
EOF

ls
```

`Dockerfile  index.html  nginx.conf` の3つが表示されればOKです。

| ファイル | 役割 |
| --- | --- |
| `index.html` | 公開するページ |
| `nginx.conf` | nginxの設定。標準の80番ではなく **8080番** で待ち受ける |
| `Dockerfile` | コンテナイメージの作り方。公式の `nginx:alpine` に2つのファイルをコピーする |

!!! tip "なぜ8080番なのか"

    Cloud Runは、環境変数 `PORT` で指定したポートにリクエストを送ります。既定値は8080です。今回は簡単のため、nginxの設定で8080に固定しています。VM版のnginxは80番で待ち受けていましたが、ここが変わる点です。

## ステップ3：デプロイする

フォルダの中で、次のコマンドを実行します。

```bash
gcloud run deploy hello \
  --source . \
  --region=us-central1 \
  --allow-unauthenticated
```

| オプション | 意味 |
| --- | --- |
| `hello` | サービス名 |
| `--source .` | 今いるフォルダのソースからビルドする。Dockerfileがあればそれを使う |
| `--region=us-central1` | サービスを置くリージョン |
| `--allow-unauthenticated` | ログインなしで誰でもアクセスできるようにする |

初回は、Artifact Registryのリポジトリ `cloud-run-source-deploy` を作るか聞かれるので、`y` で進めます。数分でビルドとデプロイが終わり、最後に次のような行が表示されます。

```text
Service URL: https://hello-123456789012.us-central1.run.app
```

途中で表示されるログのリンクを開くと、Cloud Buildがイメージを作っている様子を見られます。

## ステップ4：ブラウザで開く

表示された **Service URL** をブラウザで開きます。「Hello from Google Cloud!」が表示されれば成功です。CLIで確かめる場合は、URLを取り出してcurlします。

```bash
URL=$(gcloud run services describe hello \
  --region=us-central1 \
  --format='value(status.url)')
echo "$URL"
curl "$URL"
```

VM版と違い、URLは最初から **https://** です。証明書の取得や更新は、Cloud Runが行います。ファイアウォールルールの作成も不要です。

## ステップ5：ページを書き換えて、もう一度デプロイする

ページを変えて同じコマンドを実行すると、新しい**リビジョン**ができ、トラフィックが切り替わります。

```bash
echo '<h1>Hello from Cloud Run!</h1>' > index.html

gcloud run deploy hello \
  --source . \
  --region=us-central1 \
  --allow-unauthenticated

# リビジョンの一覧（2つ並び、新しいほうがACTIVE＝トラフィックを受けている）
gcloud run revisions list --service=hello --region=us-central1

# URLが空なら（Cloud Shellが再接続した場合など）、ステップ4の URL=... の行をもう一度実行する
curl "$URL"
```

URLは変わらず、中身だけが新しくなります。VM版のようにSSHでサーバーに入ってファイルを書き換える作業はありません。

## Compute Engine版との違い

| | Compute Engine版 | Cloud Run版 |
| --- | --- | --- |
| 用意するもの | VM、ディスク、ファイアウォールルール | Dockerfileとファイル |
| OSの更新・パッチ | 自分で行う（`apt upgrade` など） | 不要。コンテナの中身だけ自分で管理する |
| ページの更新 | SSHで入って書き換える | 書き換えて再デプロイ。新しいリビジョンになる |
| URL | `http://外部IP`（HTTPSは自分で設定） | `https://….run.app`（最初からHTTPS） |
| アクセスが増えたとき | VMを自分で増やす | 自動でインスタンスが増える |
| 料金 | VMが動いている間ずっと | リクエストを処理している間だけ。アクセスがなければCPU・メモリは0円 |
| 別にかかるもの | ディスク、静的IP | イメージの保管（Artifact Registry）、ビルド（Cloud Build） |

## ステップ6：片付ける { #cleanup }

Cloud Runのサービスは、アクセスがなければ料金がほぼかかりません。ただし、イメージとアップロードしたソースは残り、保管料金の対象になります。次の3つを削除します。

```bash
# 1. Cloud Runのサービスを削除
gcloud run services delete hello --region=us-central1

# 2. イメージを保管しているリポジトリを削除（中のイメージもすべて消える）
gcloud artifacts repositories delete cloud-run-source-deploy \
  --location=us-central1

# 3. ソースのアップロード先のバケットを確認する
gcloud storage ls
```

3つ目の一覧に、ソースのアップロード用に自動で作られたバケットがあれば削除します。現在のgcloudでは `run-sources-PROJECT_ID-us-central1`（古いバージョンでは `PROJECT_ID_cloudbuild`）という名前なので、表示された名前を使ってください。消したオブジェクトは論理削除で7日間残りますが、量はわずかです（[Cloud Storageのチュートリアル](tutorial-storage.md)のステップ6）。

```bash
# 表示されたバケット名に置き換える
gcloud storage rm --recursive gs://run-sources-PROJECT_ID-us-central1
```

!!! danger "消すバケットの名前を必ず確かめる"

    `gcloud storage rm --recursive` は、バケットの中身ごと削除します。消したデータは、論理削除の期間（既定は7日）を過ぎると戻せません。論理削除を無効にしていれば、すぐに消えます。**取り消せない前提で**、他の練習で作ったバケットを消さないよう、名前をよく確認してから実行してください。

プロジェクトごと消す場合は、[Compute Engineのチュートリアル](tutorial.md)のステップ7と同じです。最後に「お支払い」→「レポート」で、想定外の請求がないかを確認しておくと安心です。

## よくあるつまずき { #troubleshooting }

| 症状 | よくある原因 | 対処 |
| --- | --- | --- |
| デプロイ時にAPIが無効だというエラーが出る | APIが有効になっていない | ステップ1を実行する。聞かれたら `y` で有効にする |
| ビルドが `PERMISSION_DENIED` で失敗する | Cloud Buildが使うサービスアカウントに必要なロールがない | Compute Engineの既定のサービスアカウントに **Cloud Run Builder**（`roles/run.builder`）のロールを付ける（表の下のコマンド）。反映まで数分かかる |
| デプロイの最後に `Container failed to start. Failed to start and then listen on the port defined by the PORT environment variable.` のようなエラーが出る | コンテナが8080番で待ち受けていない | `nginx.conf` の `listen 8080;` を確認する |
| URLを開くと `403 Forbidden` | 認証なしのアクセスが許可されていない | `--allow-unauthenticated` を付けて再デプロイする。組織のポリシーで禁止されている場合もある |
| 最初のアクセスだけ遅い | コールドスタート | 0台から起動しているため。正常な動作 |
| サービスを消したのに少額請求された | イメージやソースが残っている | ステップ6の2と3（リポジトリとバケット）を削除する |

`--source` でのデプロイでは、Cloud Buildが既定で**Compute Engineの既定のサービスアカウント**を使ってビルドします。そのため、ロールはこのサービスアカウントに付けます。既定のサービスアカウントの注意点は[IAMとサービスアカウント](iam.md#default-sa)を見てください。

`PERMISSION_DENIED` が出たときは、次のコマンドでビルド用のロールを付けます。`PROJECT_NUMBER` は `gcloud projects describe PROJECT_ID --format='value(projectNumber)'` で調べられます。

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member=serviceAccount:PROJECT_NUMBER-compute@developer.gserviceaccount.com \
  --role=roles/run.builder
```

次は、ファイルの置き場所を扱う[チュートリアル：Cloud Storage](tutorial-storage.md)に進みましょう。
