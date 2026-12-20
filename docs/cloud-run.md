# Cloud Run

**Cloud Run**は、コンテナイメージを渡すだけで、WebアプリやAPIを動かせるサービスです。サーバーやOSの管理はGoogleが行います。アクセスに合わせてインスタンスが自動で増減し、アクセスがなければ0台まで縮みます。HTTPSのURLも最初から付きます。

手を動かして試したい場合は、[チュートリアル：Cloud RunでHelloページを公開する](tutorial-cloud-run.md)に進んでください。

## サービス・リビジョン・インスタンス

Cloud Runの登場人物は3つです。

<figure markdown="span">
  ![サービスがURLを持ち、トラフィックをリビジョンに振り分け、リビジョンの中でインスタンスが増減する](images/cloudrun-structure.png){ .diagram }
  <figcaption>サービスの中にリビジョンがあり、リビジョンの中でインスタンスが動く</figcaption>
</figure>

| 名前 | 何か | ポイント |
| --- | --- | --- |
| **サービス** | アプリ1つ分の単位 | リージョンを指定して作る。固有のURLを持つ |
| **リビジョン** | デプロイ1回分のスナップショット | コンテナイメージと設定（環境変数、メモリなど）の組。**作成後は変更できない** |
| **インスタンス** | コンテナを実際に動かしている実体 | リクエストの量に応じて、自動で増えたり減ったりする |

デプロイするたびに新しいリビジョンが作られ、既定ではトラフィックの100%が最新のリビジョンに向きます。古いリビジョンは残るので、トラフィックを戻せば前の版に切り戻せます。

!!! tip "コンテナの約束ごと"

    Cloud Runのコンテナは、環境変数 `PORT` で渡されるポート（既定は **8080**）で、`0.0.0.0` に対してHTTPを待ち受けます。`127.0.0.1` だけで待ち受けると、リクエストが届きません。

## 自動スケーリングとコールドスタート

Cloud Runは、リクエストの量を見てインスタンスの数を決めます。

<figure markdown="span">
  ![アクセスがないと0台、リクエストが来ると起動して増え、処理がなくなるとしばらく待機してから0台に戻る](images/cloudrun-scaling.png){ .diagram }
  <figcaption>アクセスに合わせて増減する。0台からの最初のリクエストはコールドスタートになる</figcaption>
</figure>

| 動き | 内容 |
| --- | --- |
| 増える | 1台のインスタンスは、既定で同時に**80件**（1 vCPUのとき）までリクエストを処理する。足りなくなると自動で増える |
| 上限 | 既定では、リビジョンごとに最大**100台**まで |
| 減る | 処理がなくなったインスタンスは、最大15分ほど待機してから停止する |
| 0台 | アクセスがなければ0台まで縮む。このときCPUとメモリの料金はかからない |

0台の状態でリクエストが来ると、インスタンスの起動を待ってから処理されます。これを**コールドスタート**と呼びます。新しいインスタンスが起動するときに応答が遅くなり、0台からの最初のリクエストがその典型です。

!!! tip "コールドスタートを避けたいとき"

    **最小インスタンス数**を1以上にすると、その台数を常に起動しておけます。ただし、リクエストがない間も待機中の料金（アイドル料金）がかかります。練習や個人用途では0のままで十分です。

## 既定の設定

`gcloud run deploy` で特に指定しないと、次の設定になります。

| 項目 | 既定値 | 変える方法の例 |
| --- | --- | --- |
| CPU | 1 vCPU | `--cpu=2` |
| メモリ | 512 MiB | `--memory=1Gi` |
| 同時リクエスト数 | 1インスタンスあたり80（1 vCPUのとき） | `--concurrency=10` |
| 最大インスタンス数 | 100 | `--max-instances=3` |
| 最小インスタンス数 | 0 | `--min-instances=1` |
| リクエストのタイムアウト | 5分（最大60分） | `--timeout=600` |

## 料金と常時無料枠 { #pricing }

既定の**リクエストベースの課金**では、インスタンスが次の状態にある時間だけ、CPUとメモリに料金がかかります。時間は100ミリ秒単位で切り上げます。

- 起動している途中
- リクエストを1件以上処理している間
- 停止の処理をしている間

処理を終えて待機しているだけのインスタンスは課金されません（最小インスタンス数で残している分を除く）。これに、リクエスト数に応じた料金が加わります。

[公式の料金ページ](https://cloud.google.com/run/pricing)によると、リクエストベースの課金の常時無料枠は、毎月次のとおりです。

| 項目 | 毎月の無料枠 |
| --- | --- |
| CPU | 180,000 vCPU秒 |
| メモリ | 360,000 GiB秒 |
| リクエスト | 200万件 |
| 下り通信 | 北米から1GiB |

無料枠は請求先アカウント単位で合計され、毎月リセットされます。1 vCPU・512 MiBのインスタンスなら、処理している時間の合計が月50時間（180,000秒）までは、CPUとメモリが無料という計算です。

!!! warning "イメージの保管とビルドは別料金"

    ソースコードからデプロイすると、Cloud Buildでイメージを作り、Artifact Registryに保管します。これらはCloud Runとは別の料金です。常時無料枠は、Cloud Buildがビルド時間で月2,500分（e2-standard-2）、Artifact Registryが0.5GBの保管です。サービスを消してもイメージは残るので、練習が終わったらリポジトリも削除します。

## よく使うコマンド

`--region` を毎回書くのが面倒なら、[既定値を設定する](gcloud-basics.md#config)の方法で `run/region` を設定すると省略できます。

```bash
# ソースコードからビルドしてデプロイ（Dockerfileがあればそれを使う）
gcloud run deploy hello --source . --region=us-central1

# 作成済みのコンテナイメージをデプロイ
gcloud run deploy hello --image=IMAGE_URL --region=us-central1

# サービスの一覧と、URLの確認
gcloud run services list
gcloud run services describe hello --region=us-central1 \
  --format='value(status.url)'

# リビジョンの一覧
gcloud run revisions list --service=hello --region=us-central1

# 設定だけを変える（新しいリビジョンができる）
gcloud run services update hello --region=us-central1 --max-instances=3

# サービスを削除
gcloud run services delete hello --region=us-central1
```

## 権限とほかのサービスへの接続 { #connections }

| 項目 | 押さえること | 詳しく |
| --- | --- | --- |
| 実行時のID | 指定しないと、Compute Engineの既定のサービスアカウントで動く。本番では `--service-account` でアプリ専用のものを指定する | [既定のサービスアカウントに注意](iam.md#default-sa) |
| 公開範囲 | `--allow-unauthenticated` を付けると、URLを知っている誰でも呼び出せる。付けなければ、Cloud Run 起動元（`roles/run.invoker`）を持つ呼び出しだけを受け付ける | [権限は最小限に](security.md#permissions) |
| 秘密情報 | 環境変数に直接書かず、Secret Managerに置いて `--set-secrets` で渡す | [秘密情報はSecret Managerに](security.md#secrets) |
| データベース | `--add-cloudsql-instances` で、Cloud SQLにUnixソケットでつなぐ | [Cloud Runからつなぐ](cloud-sql.md#cloud-run) |

## Compute Engineとの使い分け

どちらも「アプリを動かす」サービスですが、管理する範囲と料金のかかり方が違います。比較表は[Compute EngineのページのCloud Runとの使い分け](compute-engine.md#cloud-run)にまとめています。

| こんなとき | 選ぶもの |
| --- | --- |
| HTTPで応答するWebアプリやAPIを、手間をかけずに公開したい | Cloud Run |
| アクセスが少ない・波がある（使わない時間は料金を0にしたい） | Cloud Run |
| OSの設定を自由に変えたい、常駐プロセスを動かしたい | Compute Engine |
| 既存のサーバーを、構成を変えずに移したい | Compute Engine |

同じHelloページを両方で公開してみると、違いがよくわかります。[Compute Engine版](tutorial.md)と[Cloud Run版](tutorial-cloud-run.md)のチュートリアルを用意しています。
