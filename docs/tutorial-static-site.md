# チュートリアル：Cloud Storageで静的サイトを公開する

[Cloud Storageのチュートリアル](tutorial-storage.md)の続きです。バケットにHTMLと画像を置き、インターネットの誰でも見られるように公開します。サーバーを用意せずに、ブラウザでページを表示できるところまで進めます。常時無料枠の範囲で、所要時間は20分程度です。

<figure markdown="span">
  ![Cloud Shellからバケットにファイルをアップロードし、ブラウザがstorage.googleapis.com経由でバケットのファイルを読む](images/static-site-flow.png){ .diagram }
  <figcaption>今回の構成</figcaption>
</figure>

**静的サイト**とは、HTML・CSS・JavaScript・画像だけでできたサイトです。PHPのようにサーバー側でプログラムを動かすページは、置いても動きません。

!!! danger "公開バケットには、見られて困るものを置かない"

    このチュートリアルでは、バケットの中身を**インターネット全体に公開**します。URLを知っている人なら誰でも、ログインなしで読めます。個人情報、鍵、社内資料などは絶対に置かないでください。練習用の新しいバケットを作り、終わったら削除します。

## 今回作るもの

| 項目 | 設定値 | 理由 |
| --- | --- | --- |
| バケット名 | `gcs-site-` ＋ランダムな文字列 | 世界で一意にするため |
| 場所 | us-central1 | 常時無料枠の対象リージョン |
| ストレージクラス | Standard | 常時無料枠の対象 |
| アクセス | 均一なバケットレベルのアクセス | 権限をIAMにそろえる |
| 公開アクセスの防止 | **オフ** | オンのままだと `allUsers` に公開できない |
| 公開範囲 | `allUsers` に Storage オブジェクト閲覧者 | 誰でも読み取りだけできる |
| 置くファイル | `index.html`、`404.html`、`images/logo.svg` | トップページ、エラーページ、画像 |

前回のチュートリアルとの違いは、**公開アクセスの防止をオフ**にすることです。公開用のバケットは、ほかの用途のバケットと分けておきます。

## ステップ0：事前準備

[Compute Engineのチュートリアル](tutorial.md)のステップ0と同じです。練習用プロジェクトを作り、予算アラートを設定し、**Cloud Shell**を開きます。前のチュートリアルのプロジェクトを、そのまま使ってかまいません。以降のコマンドはすべてCloud Shellで実行します。

```bash
# 操作対象のプロジェクトを設定（PROJECT_IDは自分のものに置き換える）
gcloud config set project PROJECT_ID
```

## ステップ1：公開用のバケットを作る

```bash
BUCKET=gs://gcs-site-$(openssl rand -hex 4)
echo $BUCKET

gcloud storage buckets create $BUCKET \
  --location=us-central1 \
  --default-storage-class=STANDARD \
  --uniform-bucket-level-access \
  --no-public-access-prevention
```

| オプション | 意味 |
| --- | --- |
| `--location=us-central1` | 場所。省略するとマルチリージョンの `us` になり、無料枠の対象外 |
| `--default-storage-class=STANDARD` | ストレージクラス。常時無料枠の対象 |
| `--uniform-bucket-level-access` | 権限をバケット単位のIAMだけで管理する |
| `--no-public-access-prevention` | 公開アクセスの防止を**強制しない**。これで `allUsers` に公開できるようになる |

```bash
gcloud storage buckets describe $BUCKET
```

`public_access_prevention: inherited` が見えればOKです。`inherited` は「バケットでは強制せず、上位の設定に従う」という意味です。

!!! note "会社のアカウントでは公開できないことがある"

    組織のポリシー（公開アクセスの防止の強制 `storage.publicAccessPrevention`、ドメイン制限付き共有 `iam.allowedPolicyMemberDomains`）で公開が禁止されていると、`inherited` でも公開できません。会社の組織に属するプロジェクトで試すときは、管理者に確認してください。個人のGoogleアカウントで作ったプロジェクトなら、この制限はありません。

## ステップ2：サイトのファイルを作る

トップページ、エラーページ、画像の3つを作ります。

```bash
mkdir -p mysite/images

# トップページ
cat > mysite/index.html <<'EOF'
<!DOCTYPE html>
<html lang="ja">
<head><meta charset="utf-8"><title>はじめての静的サイト</title></head>
<body>
  <h1>Cloud Storageから配信しています</h1>
  <img src="images/logo.svg" width="120" alt="ロゴ">
</body>
</html>
EOF

# 404ページ
cat > mysite/404.html <<'EOF'
<!DOCTYPE html>
<html lang="ja">
<head><meta charset="utf-8"><title>ページが見つかりません</title></head>
<body><h1>404：ページが見つかりません</h1></body>
</html>
EOF

# 画像（青い丸のSVG）
cat > mysite/images/logo.svg <<'EOF'
<svg xmlns="http://www.w3.org/2000/svg" width="120" height="120"><circle cx="60" cy="60" r="50" fill="#4285f4"/></svg>
EOF
```

画像は `src="images/logo.svg"` のように**相対パス**で書きます。こうすると、あとでURLの形が変わっても、そのまま表示できます。

## ステップ3：アップロードする

フォルダごと `rsync` で送ります。2回目以降は、変更したファイルだけが転送されます。

```bash
gcloud storage rsync mysite $BUCKET --recursive
gcloud storage ls --recursive $BUCKET
```

1ファイルだけ送るなら `cp` でも構いません。

```bash
gcloud storage cp mysite/index.html $BUCKET/
```

## ステップ4：インターネットに公開する

バケットのIAMに、`allUsers`（ログインしていない人を含む全員）を **Storage オブジェクト閲覧者** として追加します。

```bash
gcloud storage buckets add-iam-policy-binding $BUCKET \
  --member=allUsers \
  --role=roles/storage.objectViewer
```

| 項目 | 意味 |
| --- | --- |
| `--member=allUsers` | インターネット上の誰でも。Googleアカウントがなくてもよい |
| `--role=roles/storage.objectViewer` | オブジェクトの一覧と読み取りだけ。書き込みや削除はできない |

!!! warning "Storage オブジェクト閲覧者は「一覧」も見せる"

    このロールにはオブジェクトの一覧を取る権限も含まれます。そのため、`https://storage.googleapis.com/バケット名` を開くと、バケット内のファイル名がXMLで丸見えになります。一覧を見せたくないときは、読み取りだけを許す **Storage Legacy Object Reader**（`roles/storage.legacyObjectReader`）を使います。

## ステップ5：ブラウザで見る

公開したオブジェクトは、次の形のURLで読めます。

```text
https://storage.googleapis.com/バケット名/オブジェクト名
```

```bash
# 開くURLを表示する（gs:// を取り除いて組み立てる）
echo "https://storage.googleapis.com/${BUCKET#gs://}/index.html"

# ログインなしで取得できるか確かめる
curl -s "https://storage.googleapis.com/${BUCKET#gs://}/index.html"
```

表示されたURLをブラウザで開くと、見出しと青い丸の画像が出ます。シークレットウィンドウ（ログインしていない状態）でも見られれば、公開は成功です。

!!! tip "storage.cloud.google.com のURLは使わない"

    コンソールでオブジェクトを開くと、`https://storage.cloud.google.com/…` というURLが出ることがあります。こちらは公開済みでも**Googleアカウントでのログインが必要**です。誰でも見られるURLは `https://storage.googleapis.com/…` のほうです。

## ステップ6：メインページと404ページを設定する

ウェブサーバーでよくある次の2つの動きを、バケットに設定できます。

| 設定 | オプション | 動き |
| --- | --- | --- |
| メインページ | `--web-main-page-suffix=index.html` | `/` や `/dir` のようにファイル名のないURLで、`index.html` を返す |
| エラーページ | `--web-error-page=404.html` | 存在しないURLで、`404.html` をステータス404で返す |

```bash
gcloud storage buckets update $BUCKET \
  --web-main-page-suffix=index.html \
  --web-error-page=404.html
```

ただし、**この設定は `storage.googleapis.com` のURLでは使われません**。`https://storage.googleapis.com/バケット名/` を開いても `index.html` は出ず、ステップ4の警告のとおりファイルの一覧（XML）が返ります。存在しないファイルを開いても、`404.html` ではなくXMLのエラーが返ります。

メインページと404ページが効くのは、**独自ドメイン**から届いたリクエストだけです。独自ドメインをつなぐ方法は2つあります。

<figure markdown="span">
  ![storage.googleapis.comへの直接アクセス、CNAMEによる独自ドメイン、外部アプリケーションロードバランサによる独自ドメインの3つの経路を比べた図](images/static-site-routes.png){ .diagram }
  <figcaption>公開URLの3つの経路</figcaption>
</figure>

| 経路 | HTTPS | メイン／404 | 条件・注意 |
| --- | --- | --- | --- |
| ① `storage.googleapis.com`（今回） | ○ | × | ファイル名までURLに書く。追加の料金なし |
| ② CNAMEレコード | × （HTTPのみ） | ○ | DNSで `c.storage.googleapis.com.` に向ける。バケット名をドメイン名（例：`www.example.com`）と同じにし、ドメインの所有確認が必要。サブドメインだけで使える |
| ③ 外部アプリケーションロードバランサ | ○ | ○ | DNSのAレコードをロードバランサのIPに向け、SSL証明書を付ける。ロードバランサの料金がかかる |

Cloud Storageだけでは、独自ドメインをHTTPSで配信できません。本番のサイトでHTTPSを使うなら③です。この入門では、ドメインやロードバランサを用意しなくて済む①で確認します。

## ステップ7：キャッシュを理解する

`allUsers` が読めるオブジェクトには、自分で指定しない限り、**3600秒（1時間）のキャッシュ設定**（`public, max-age=3600`）が使われます。公開オブジェクトはCloud Storageのネットワーク内でもキャッシュされます。そのため、`index.html` を書き換えてアップロードしても、ブラウザや途中のキャッシュによっては、最大1時間ほど古いページが見えることがあります。

```bash
# index.html を書き換えて、もう一度アップロード
sed -i 's/配信しています/配信しています（更新しました）/' mysite/index.html
gcloud storage rsync mysite $BUCKET --recursive

# Cache-Control を確認する（ヘッダーだけ表示）
curl -sI "https://storage.googleapis.com/${BUCKET#gs://}/index.html" | grep -i cache-control
```

すぐに反映させたいファイルには、**Cache-Control**メタデータで短いキャッシュ時間を指定します。

```bash
# 既存のオブジェクトのキャッシュ時間を60秒にする
gcloud storage objects update $BUCKET/index.html \
  --cache-control="public, max-age=60"

# アップロードと同時に指定することもできる
gcloud storage cp mysite/index.html $BUCKET/ \
  --cache-control="public, max-age=60"
```

| 値の例 | 意味 | 向いているファイル |
| --- | --- | --- |
| `public, max-age=60` | 60秒間はキャッシュしてよい | よく更新するHTML |
| `public, max-age=86400` | 1日キャッシュしてよい | めったに変えない画像 |
| `no-store` | キャッシュしない | 常に最新が必要なもの |

ブラウザに古いページが残っているときは、スーパーリロード（Ctrl＋Shift＋R、Macは⌘＋Shift＋R）で確かめます。

## 料金の目安

| 項目 | 今回の使い方 | 常時無料枠（毎月） |
| --- | --- | --- |
| 保管 | 数KB | Standard、us-central1などで5GB・月まで |
| 操作 | アップロード（クラスA）、閲覧（クラスB） | クラスA 5,000回、クラスB 50,000回 |
| 下り通信 | ブラウザに送ったデータ量 | 北米から100GB（中国・豪州向けを除く） |
| ロードバランサ | 使わない | 対象外。③の構成では大きな費用になりやすい |

練習の範囲なら、ほぼ無料で収まります。ただし公開URLは誰でも何度でも読めるため、大きなファイルを置いて多くの人にダウンロードされると、下り通信の料金が増えます。[予算アラート](pricing.md#budget-alert)は必ず設定しておきます。料金の考え方は[料金と無料枠](pricing.md)と[Cloud Storage](cloud-storage.md)を参照してください。

## ステップ8：片付ける

公開をやめてから、バケットを削除します。

```bash
# 1. allUsers の公開をやめる
gcloud storage buckets remove-iam-policy-binding $BUCKET \
  --member=allUsers \
  --role=roles/storage.objectViewer

# ログインなしで読めなくなったことを確認する
# （キャッシュのため、1分ほど待ってから試す。エラーのXMLが返ればOK）
curl -s "https://storage.googleapis.com/${BUCKET#gs://}/index.html"

# 2. 中のオブジェクトごと、バケットを削除
gcloud storage rm --recursive $BUCKET

# 3. バケットの一覧に残っていないことを確認する
gcloud storage ls

# 手元のファイルも消す（任意）
rm -rf mysite
```

キャッシュの関係で、公開をやめた直後も、しばらくは古い内容が見えることがあります。削除したオブジェクトは論理削除で残り、その間も保管料金がかかります。数KBなので気にしなくて構いませんが、すぐ消したい場合は[Cloud Storageのチュートリアル](tutorial-storage.md)のステップ6を参照してください。`rm --recursive` で消したものは、論理削除の期間（既定は7日）を過ぎると戻せません。論理削除を無効にしていれば、すぐに消えます。**取り消せない前提で**、`echo $BUCKET` で対象を確かめてから実行してください。

## よくあるつまずき { #troubleshooting }

| 症状 | よくある原因 | 対処 |
| --- | --- | --- |
| `allUsers` の追加が失敗する | 公開アクセスの防止が有効、または組織のポリシー（公開アクセスの防止の強制、ドメイン制限付き共有）で禁止されている | `buckets describe` で `inherited` か確認する。組織のポリシーは管理者に相談する |
| ブラウザでログインを求められる | `storage.cloud.google.com` のURLを開いている | `https://storage.googleapis.com/バケット名/…` を使う |
| バケット名だけのURLで、ファイル一覧のXMLが出る | `storage.googleapis.com` ではメインページの設定が使われない | `/index.html` まで書く。一覧を隠すなら `legacyObjectReader` に替える |
| 404ページが出ず、XMLのエラーになる | 同上。エラーページは独自ドメイン経由でだけ使われる | 仕様どおり。独自ドメインとロードバランサの構成で使う |
| 更新したのに古いページが出る | 公開オブジェクトの既定のキャッシュ（1時間） | Cache-Controlで `max-age` を短くする。スーパーリロードで確認する |
| 画像だけ表示されない | パスの書き間違い、または画像をアップロードしていない | `gcloud storage ls --recursive $BUCKET` で場所を確認する |

次は、最初のチュートリアルと同じVMとファイアウォールルールをコードで作る[チュートリアル：Terraform](tutorial-terraform.md)に進みましょう。うまくいかなかったことの確認や次に学ぶことは[よくあるつまずきと次のステップ](troubleshooting.md)を、本番で使う前の確認は[セキュリティのチェックリスト](security.md#checklist)を見てください。
