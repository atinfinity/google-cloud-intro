# チュートリアル：Cloud StorageをCLIで操作する

`gcloud storage` コマンドで、バケットを作ってファイルを出し入れし、最後に片付けます。常時無料枠の範囲で、所要時間は20分程度です。Cloud Storageの仕組みは[Cloud Storage](cloud-storage.md)で先に確認しておくと、スムーズに進められます。

<figure markdown="span">
  ![Cloud Shellとバケットの間で、作成・アップロード・一覧・ダウンロード・同期・削除を行う](images/storage-tutorial.png){ .diagram }
  <figcaption>このチュートリアルの流れ</figcaption>
</figure>

!!! note "gsutil ではなく gcloud storage を使う"

    古い記事では `gsutil` コマンドがよく使われています。現在、Googleは `gsutil` を推奨しておらず、`gcloud storage` への移行を勧めています。このサイトでは `gcloud storage` だけを使います。対応表は[コマンド早見表](#cheatsheet)にあります。

## 今回作るもの

| 項目 | 設定値 | 理由 |
| --- | --- | --- |
| バケット名 | `gcs-tutorial-` ＋ランダムな文字列 | 世界で一意にするため |
| 場所 | us-central1 | 常時無料枠の対象リージョン |
| ストレージクラス | Standard | 常時無料枠の対象 |
| アクセス | 均一なバケットレベルのアクセス、公開アクセスの防止 | 権限をIAMにそろえ、うっかり公開を防ぐ |

## ステップ0：事前準備

[Compute Engineのチュートリアル](tutorial.md)のステップ0と同じです。練習用プロジェクトを作り、予算アラートを設定し、**Cloud Shell**を開きます。前のチュートリアルのプロジェクトを、そのまま使ってかまいません。以降のコマンドはすべてCloud Shellで実行します。

```bash
# 操作対象のプロジェクトを設定（PROJECT_IDは自分のものに置き換える）
gcloud config set project PROJECT_ID

# Cloud Storage APIを有効化（多くの場合、最初から有効）
gcloud services enable storage.googleapis.com
```

## ステップ1：バケットを作る

バケット名をシェル変数に入れておきます。Cloud Shellを開き直すと変数は消えるので、そのときは表示された名前で設定し直してください。

```bash
BUCKET=gs://gcs-tutorial-$(openssl rand -hex 4)
echo $BUCKET

gcloud storage buckets create $BUCKET \
  --location=us-central1 \
  --default-storage-class=STANDARD \
  --uniform-bucket-level-access \
  --public-access-prevention
```

| オプション | 意味 |
| --- | --- |
| `--location=us-central1` | 場所。省略するとマルチリージョンの `us` になり、無料枠の対象外 |
| `--default-storage-class=STANDARD` | 既定のストレージクラス |
| `--uniform-bucket-level-access` | 権限をバケット単位のIAMだけで管理する（gcloudでは既定でオフ） |
| `--public-access-prevention` | インターネット全体への公開を禁止する |

作成できたら、設定を確認します。

```bash
gcloud storage buckets describe $BUCKET
```

場所が `US-CENTRAL1`、既定のストレージクラスが `STANDARD`、`public_access_prevention` が `enforced` になっていればOKです（`location: US-CENTRAL1` のような形で表示されます）。コンソールの **Cloud Storage → バケット** にも表示されます。

## ステップ2：ファイルをアップロードする

```bash
echo 'Hello, Cloud Storage!' > hello.txt
gcloud storage cp hello.txt $BUCKET/
```

`cp` は「コピー元 コピー先」の順です。`gs://` で始まるほうがバケット側です。

## ステップ3：一覧と中身を見る

```bash
# 一覧
gcloud storage ls $BUCKET

# サイズと更新日時つきの一覧
gcloud storage ls -l $BUCKET

# 中身をそのまま表示
gcloud storage cat $BUCKET/hello.txt

# メタデータ（種類、サイズ、ストレージクラスなど）を表示
gcloud storage objects describe $BUCKET/hello.txt
```

`objects describe` の結果に `content_type: text/plain` や `storage_class: STANDARD` が含まれます。これがオブジェクトの**メタデータ**です。

## ステップ4：ダウンロードする

```bash
mkdir -p download
gcloud storage cp $BUCKET/hello.txt download/
cat download/hello.txt
```

アップロードとは、コピー元とコピー先が逆になるだけです。

## ステップ5：フォルダごと同期する

複数のファイルをまとめて扱うときは `rsync` が便利です。変更のあったファイルだけを転送します。

```bash
mkdir -p site
echo '<h1>Top</h1>' > site/index.html
echo '<h1>About</h1>' > site/about.html

# site/ の中身を、バケットの site/ にそろえる
gcloud storage rsync site $BUCKET/site --recursive
gcloud storage ls $BUCKET/site/
```

1ファイルだけ書き換えて、もう一度実行してみます。

```bash
echo '<h1>About us</h1>' > site/about.html
gcloud storage rsync site $BUCKET/site --recursive
```

今度は `about.html` だけが転送されます。最後に、バケット全体の使用量を確認します。

```bash
gcloud storage du $BUCKET --summarize --readable-sizes
```

!!! warning "`--delete-unmatched-destination-objects` は慎重に"

    このオプションを付けると、コピー元にないファイルをコピー先から削除します。コピー元とコピー先を逆に書くと、手元のファイルが消えます。付けるのは、向きを確認してからにしてください。

## ステップ6：消して、戻してみる

バケットは最初から**論理削除**が有効で、削除したオブジェクトは7日間残ります。

```bash
# 削除する
gcloud storage rm $BUCKET/hello.txt
gcloud storage ls $BUCKET          # hello.txt が見えなくなる

# 論理削除されたオブジェクトを表示する
gcloud storage ls --soft-deleted $BUCKET

# 元に戻す
gcloud storage restore $BUCKET/hello.txt
gcloud storage ls $BUCKET          # hello.txt が戻っている
```

`restore` は、最後に消した版を戻します。同じ名前で何度も消している場合は、`ls --soft-deleted` に表示される `#` 以降の世代番号を付けて、戻す版を指定できます。

論理削除の間も保管料金はかかります。一時ファイル置き場のように「消したらすぐ消えてほしい」バケットでは、作成時に `--soft-delete-duration=0` を付けて無効にします。

## ステップ7：片付ける

```bash
# 論理削除の設定を外す（任意。このあと消すデータが論理削除で残らなくなる）
gcloud storage buckets update $BUCKET --clear-soft-delete

# 中のオブジェクトごと、バケットを削除
gcloud storage rm --recursive $BUCKET

# バケットの一覧を表示（echo $BUCKET の名前が出てこなければOK）
gcloud storage ls
```

設定を外しても、それより前に消したデータ（ステップ5で上書きした古い `about.html` など）は、元の保持期間が終わるまで残ります。練習で使った数KBなら、料金はほぼかかりません。

`rm --recursive` にバケットを指定すると、中身をすべて消してからバケットも削除します。消したデータは、論理削除の期間（既定は7日）を過ぎると戻せません。論理削除を無効にしていれば、すぐに消えます。**取り消せない前提で**、`$BUCKET` の中身を `echo $BUCKET` で確かめてから実行してください。プロジェクトごと消す場合は、[Compute Engineのチュートリアル](tutorial.md)のステップ7と同じです。

## コマンド早見表 { #cheatsheet }

| したいこと | gcloud storage | gsutil（旧） |
| --- | --- | --- |
| バケットを作る | `gcloud storage buckets create gs://B --location=L` | `gsutil mb -l L gs://B` |
| バケットの一覧 | `gcloud storage ls` | `gsutil ls` |
| オブジェクトの一覧 | `gcloud storage ls -l gs://B` | `gsutil ls -l gs://B` |
| アップロード／ダウンロード | `gcloud storage cp SRC DST` | `gsutil cp SRC DST` |
| フォルダごとコピー | `gcloud storage cp -r DIR gs://B` | `gsutil cp -r DIR gs://B` |
| 同期 | `gcloud storage rsync SRC DST --recursive` | `gsutil rsync -r SRC DST` |
| 移動・名前変更 | `gcloud storage mv SRC DST` | `gsutil mv SRC DST` |
| 中身を表示 | `gcloud storage cat gs://B/O` | `gsutil cat gs://B/O` |
| メタデータを表示 | `gcloud storage objects describe gs://B/O` | `gsutil stat gs://B/O` |
| 使用量 | `gcloud storage du --summarize --readable-sizes gs://B` | `gsutil du -sh gs://B` |
| 削除 | `gcloud storage rm gs://B/O` | `gsutil rm gs://B/O` |
| 論理削除から復元 | `gcloud storage restore gs://B/O` | — |
| バケットごと削除 | `gcloud storage rm --recursive gs://B` | `gsutil rm -r gs://B` |
| バージョニングを有効化 | `gcloud storage buckets update gs://B --versioning` | `gsutil versioning set on gs://B` |
| ライフサイクルを設定 | `gcloud storage buckets update gs://B --lifecycle-file=F` | `gsutil lifecycle set F gs://B` |

`B` はバケット名、`O` はオブジェクト名、`L` は場所、`F` は設定ファイルです。

## よくあるつまずき { #troubleshooting }

| 症状 | よくある原因 | 対処 |
| --- | --- | --- |
| `409` や「already exists」で作れない | バケット名が世界のどこかで使われている | 名前を変える。ランダムな文字列を付けると衝突しにくい |
| `403` や「doesn't have storage.objects.get access…」のようなエラー | 権限がない、または別のプロジェクトを操作している | `gcloud config list` でプロジェクトを確認する |
| `allUsers` を追加しようとすると失敗する | 公開アクセスの防止がオン | 意図どおりの動作。公開が必要なら設計から見直す |
| 無料のはずが少額請求された | 場所が `us` などで、無料枠の対象外 | `buckets describe` で場所を確認し、us-central1 に作り直す |
| 消したのに容量が減らない | 論理削除で7日間残っている | `--soft-deleted` で確認する。急ぐなら論理削除を無効にする |

続けて、バケットでウェブサイトを公開してみるなら[チュートリアル：Cloud Storageで静的サイトを公開する](tutorial-static-site.md)へ進んでください。
