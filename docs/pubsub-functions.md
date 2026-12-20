# Pub/SubとCloud Run functions

「ファイルがアップロードされたらサムネイルを作る」「注文が入ったらメールを送る」のように、**何かが起きたら処理を動かす**仕組みを、イベント駆動と呼びます。Google Cloudでは、次の3つを組み合わせて作るのが基本です。

| サービス | 役割 |
| --- | --- |
| **Pub/Sub** | メッセージを受け取り、受け取りたい相手に配る郵便局 |
| **Eventarc** | Cloud Storageなどで起きたイベントを選んで、届け先に送る仕組み |
| **Cloud Run functions** | 届いたイベントで動く、関数1つ分のコード（旧称 Cloud Functions） |

このページでは、まずPub/Subの考え方を押さえ、次にCloud Run functionsとCloud Run・Eventarcの関係を説明します。最後に、メッセージを送って受け取り、関数をPub/Subで動かす[小さなハンズオン](#try)をします。

## Pub/Subの基本 { #pubsub }

Pub/Sub（パブサブ）は、**送る側と受け取る側を切り離す**ためのメッセージングサービスです。送る側は相手を知らなくてよく、決まった宛先（トピック）にメッセージを送るだけです。

<figure markdown="span">
  ![パブリッシャーがトピックにメッセージを送ると、トピックにつながった2つのサブスクリプションに1通ずつ届く。プル型はサブスクライバーが取りに行き、プッシュ型はCloud Run functionsにHTTPSで送られる。確認応答を返すまでメッセージは残る](images/pubsub-structure.png){ .diagram }
  <figcaption>トピックに1回送ると、サブスクリプションごとに1通ずつ届く</figcaption>
</figure>

| 用語 | 何か | ポイント |
| --- | --- | --- |
| **トピック** | メッセージの宛先 | 送る側（**パブリッシャー**）は、トピックに送るだけ |
| **サブスクリプション** | トピックから届いたメッセージを、受け取る側のために保管する窓口 | 1つのトピックに複数つなげられる。サブスクリプションごとに1通ずつ届く |
| **サブスクライバー** | メッセージを受け取って処理する側 | アプリ、関数、gcloudコマンドなど |
| **確認応答（ack）** | 「処理し終えた」という返事 | ackが返るまで、メッセージは届け直される。返すと消える |

サブスクリプションには、受け取り方の違う2種類があります。

| | プル型 | プッシュ型 |
| --- | --- | --- |
| 届け方 | サブスクライバーが**取りに行く** | Pub/Subが、決めておいたURL（エンドポイント）に**HTTPSで送る** |
| ackの返し方 | 受け取った側がackを送る | エンドポイントが成功（HTTP 2xx）を返すとack |
| 向いている例 | 常に動いているワーカーが、自分のペースでまとめて処理する | Cloud Runなど、HTTPで呼ばれると動くサービス |

Cloud Run functionsをPub/Subで動かすときは、次の節のEventarcが、関数あてのプッシュ型サブスクリプションを自動で作ります。自分で作る必要はありません。

!!! note "ackしないと何度も届く"

    プル型で受け取ったのにackを返さないと、確認応答の期限（既定は10秒）が過ぎたあとに、同じメッセージがもう一度届きます。届いたメッセージは、既定で7日間サブスクリプションに保管されます。処理が途中で失敗しても、メッセージが失われにくい仕組みです。そのかわり、**同じメッセージが2回以上届くことがある**前提で処理を書きます。

## Cloud Run functionsとCloud Run・Eventarc { #functions }

**Cloud Run functions**は、関数を1つ書いて置くだけで動かせるサービスです。Dockerfileは要りません。以前は**Cloud Functions**という名前で、現在の世代（旧「第2世代」）はCloud Runに統合され、Cloud Run functionsという名前になりました。最初の世代は「Cloud Run functions（第1世代）」と呼ばれています。

中身は、[Cloud Run](cloud-run.md)のサービスそのものです。関数をデプロイすると、Cloud Buildがコンテナイメージを作ってArtifact Registryに保管し、Cloud Runのサービスとして動きます。そのため、自動スケーリングや0台まで縮むこと、料金のしくみは、Cloud Runと同じです。

| | Cloud Run（コンテナ） | Cloud Run functions |
| --- | --- | --- |
| 用意するもの | Dockerfile（またはコンテナイメージ） | 関数のコードと依存関係のファイルだけ |
| デプロイ | `gcloud run deploy --source .` | `gcloud run deploy --source . --function 関数名` |
| 動く単位 | Cloud Runのサービス | Cloud Runのサービス（同じ） |
| 呼び出し方 | HTTPS | HTTPS、またはEventarcから届くイベント |

!!! note "gcloud functions deploy との違い"

    古い記事では `gcloud functions deploy --gen2` でデプロイしています。このコマンドも使えますが、公式のクイックスタートは `gcloud run deploy --function` を使っており、Cloud Run側で作る方法が推奨です。このページも `gcloud run deploy` で進めます。

**Eventarc**は、イベントと届け先をつなぐサービスです。「どのイベントを」「どこに届けるか」を**トリガー**として登録すると、条件に合うイベントが起きたときに、Cloud Runのサービス（関数）へ送ってくれます。イベントを運ぶ裏側には、Pub/Subが使われています。

| イベントの例 | イベントの種類（`type`） |
| --- | --- |
| Pub/Subのトピックにメッセージが届いた | `google.cloud.pubsub.topic.v1.messagePublished` |
| Cloud Storageのバケットにオブジェクトができた（アップロード完了） | `google.cloud.storage.object.v1.finalized` |
| Cloud Storageのオブジェクトが削除された | `google.cloud.storage.object.v1.deleted` |

## よくある使い方 { #use-cases }

代表的なのが、**Cloud Storageにファイルが置かれたら関数が動く**という使い方です。

<figure markdown="span">
  ![利用者がファイルをアップロードすると、Cloud Storageでオブジェクト作成のイベントが起き、Eventarcのトリガーが条件に合うイベントを選んでCloud Run functionsに送り、関数のprint出力がCloud Loggingに残る](images/pubsub-event-flow.png){ .diagram }
  <figcaption>Cloud Storage → Eventarc → Cloud Run functions → Cloud Logging の順に流れる</figcaption>
</figure>

| やりたいこと | 起点（イベント） | 関数でやること |
| --- | --- | --- |
| アップロードされた画像のサムネイルを作る | Cloud Storageへのアップロード | 画像を縮小して、別のバケットに保存する |
| CSVが置かれたらBigQueryに読み込む | Cloud Storageへのアップロード | [BigQuery](bigquery.md)に読み込みジョブを投げる |
| 注文が入ったらメールを送る | アプリがPub/Subのトピックに送ったメッセージ | メール送信サービスを呼ぶ |
| 重い処理を後回しにする | Webアプリが送ったPub/Subのメッセージ | 時間のかかる処理を、画面の応答とは別に実行する |

Cloud Storageを起点にするときは、Eventarcのトリガーにバケット名を指定します。トリガーとバケットは、同じプロジェクトの同じ場所（リージョンまたはマルチリージョン）に置く必要があります。

!!! warning "関数の中で同じバケットに書き込まない"

    アップロードで動く関数が、**同じバケット**にファイルを書くと、そのファイルでまた関数が動き、処理が止まらなくなります。書き込み先は別のバケットにしてください。

## 権限 { #permissions }

イベントで関数を動かすときは、自分のアカウントに加えて、いくつかの**サービスアカウント**と**サービスエージェント**（Googleが各サービス用に自動で作るサービスアカウント）に権限が要ります。

| 誰に | ロール | 必要なとき |
| --- | --- | --- |
| トリガーのサービスアカウント | Cloud Run 起動元（`roles/run.invoker`） | いつも。関数を呼び出すため |
| トリガーのサービスアカウント | Eventarc イベント受信者（`roles/eventarc.eventReceiver`） | Cloud Storageなど、Pub/Sub以外のイベントを受け取るとき。Pub/Subのイベントだけなら不要ですが、公式チュートリアルに合わせてここでも付けます |
| Cloud Storageのサービスエージェント | Pub/Sub パブリッシャー（`roles/pubsub.publisher`） | Cloud Storageのイベントを使うとき |
| Pub/Subのサービスエージェント（`service-PROJECT_NUMBER@gcp-sa-pubsub.iam.gserviceaccount.com`） | サービス アカウント トークン作成者（`roles/iam.serviceAccountTokenCreator`） | **2021年4月8日以前に**Pub/Sub APIを有効にしたプロジェクトだけ。それより後のプロジェクトでは、最初から同じ権限がある |

公式のチュートリアルは、トリガーのサービスアカウントに**Compute Engineの既定のサービスアカウント**を使っています。このページのハンズオンも同じにしますが、既定のサービスアカウントは強い権限を持っていることがあります。本番では専用のサービスアカウントを作ってください（[既定のサービスアカウントに注意](iam.md#default-sa)）。

## 料金と無料枠 { #pricing }

イベント駆動の構成では、複数のサービスの料金が合わさります。小さく試すぶんには、どれも無料枠に収まります。

| サービス | 何に課金されるか | 毎月の無料枠 | 無料枠を超えた分 |
| --- | --- | --- | --- |
| **Pub/Sub** | 送受信したデータの量（スループット） | **10GiB**（請求先アカウントごと） | 1TiBあたり40ドル。1回のリクエストは最低1KBとして数える |
| **Cloud Run functions** | Cloud Runと同じ（CPU・メモリの時間とリクエスト数） | Cloud Runと共通：180,000 vCPU秒、360,000 GiB秒、200万リクエスト | [Cloud Runの料金](cloud-run.md#pricing)と同じ |
| **Eventarc**（Standard） | イベントの数 | 50,000イベント | Google Cloudのサービス（Cloud Storageなど）とPub/Subからのイベントは**無料**。運ぶのに使うPub/Subの料金は別にかかる |
| **Cloud Build・Artifact Registry** | 関数のビルドと、イメージの保管 | ビルド2,500分、保管0.5GB | 関数を消しても**イメージは残る**ので、[片付け](#cleanup)で消す |

Pub/Subには、これに加えて**メッセージの保管料金**（1GiB・月あたり0.27ドル）があります。保管期間が1日より長いサブスクリプション（既定の7日も該当）で、1日以上ackされずに残ったメッセージなどが対象です。練習で作ったサブスクリプションは、最後に消しておきます。

!!! note "第1世代は料金が別"

    Cloud Run functions（第1世代）だけは、Cloud Runとは別の料金表です。このページの方法（`gcloud run deploy --function`）で作った関数は、Cloud Runの料金と無料枠が適用されます。

## 小さなハンズオン { #try }

Cloud Shellで、次の2つを試します。所要時間は20分ほどです。

1. **パート1**：Pub/Subだけで、メッセージを送って受け取る（プル型）
2. **パート2**：Pub/Subのメッセージで動く関数をデプロイし、ログで確かめる

!!! warning "料金について"

    パート1はPub/Subの無料枠（毎月10GiB）に十分収まります。パート2では、Cloud Buildでのビルドと、Artifact Registryへのイメージの保管が発生します。どちらも常時無料枠の範囲ですが、**関数を消してもイメージは残ります**。最後の[片付け](#cleanup)まで必ず実行してください。何かを作る前に[予算アラート](pricing.md#budget-alert)を設定しておくと安心です。

### 準備

```bash
# 操作対象のプロジェクトを設定（PROJECT_IDは自分のものに置き換える）
gcloud config set project PROJECT_ID

# 使うAPIをまとめて有効にする
gcloud services enable \
  pubsub.googleapis.com \
  run.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com \
  eventarc.googleapis.com \
  logging.googleapis.com
```

### パート1：メッセージを送って受け取る { #try-pull }

トピックとプル型のサブスクリプションを作り、メッセージを送って受け取ります。

```bash
# 1. トピックを作る
gcloud pubsub topics create hello-topic

# 2. トピックにつながるサブスクリプション（プル型）を作る
gcloud pubsub subscriptions create hello-sub --topic=hello-topic

# 3. トピックにメッセージを送る
gcloud pubsub topics publish hello-topic --message="hello"

# 4. サブスクリプションから受け取り、同時にackを返す
gcloud pubsub subscriptions pull hello-sub --auto-ack --limit=5
```

4の結果の表で、`DATA` の列に `hello` と出れば成功です。もう一度4を実行しても、ackを返したので何も出ません。

!!! tip "サブスクリプションを作る前のメッセージは届かない"

    サブスクリプションが受け取るのは、**作ったあとに**トピックに送られたメッセージだけです。手順2より前に送ったメッセージは、どこにも届きません。

`--auto-ack` を付けずに受け取ると、ackを返さないので、10秒ほどたつと同じメッセージがまた届きます。試してみると、[ackしないと何度も届く](#pubsub)の動きがわかります。

### パート2：Pub/Subで動く関数 { #try-function }

パート1のトピック `hello-topic` にメッセージが届いたら動く関数を作ります。Pythonの関数を、Cloud Run functionsにデプロイします。

**1. 関数のファイルを2つ作る**

```bash
mkdir ~/hello-pubsub && cd ~/hello-pubsub

# 関数本体：届いたメッセージを取り出して、ログに出す
cat > main.py <<'EOF'
import base64

import functions_framework


@functions_framework.cloud_event
def subscribe(cloud_event):
    # Pub/Subのメッセージ本文はBase64で届くので、元に戻す
    data = base64.b64decode(cloud_event.data["message"]["data"]).decode()
    print(f"Hello, {data}!")
EOF

# 依存関係
cat > requirements.txt <<'EOF'
functions-framework==3.*
EOF
```

`@functions_framework.cloud_event` は、「この関数はイベントで呼ばれる」という印です。`print` した内容は、そのまま[Cloud Logging](logging-monitoring.md)のログになります。

**2. 関数をデプロイする**

```bash
gcloud run deploy hello-pubsub \
  --source . \
  --function subscribe \
  --base-image python315 \
  --region us-central1 \
  --no-allow-unauthenticated \
  --max-instances 1
```

| フラグ | 意味 |
| --- | --- |
| `--function subscribe` | 呼び出す関数の名前（`main.py` の関数名） |
| `--base-image python315` | 実行環境（ランタイム）。ここではPython 3.15 |
| `--no-allow-unauthenticated` | URLを直接呼べないようにする。イベントは、権限を持つトリガーだけが届けられる |
| `--max-instances 1` | 練習なので、インスタンスを最大1台に抑える |

初回は、Artifact Registryのリポジトリ `cloud-run-source-deploy` を作るか聞かれるので、`y` で進めます。ビルドには数分かかります。

**3. トリガーのサービスアカウントにロールを付ける**

ここでは[権限](#permissions)の表のとおり、Compute Engineの既定のサービスアカウントをトリガーに使います。`PROJECT_NUMBER` は `gcloud projects describe PROJECT_ID --format='value(projectNumber)'` で調べられます。

```bash
# 関数を呼び出す権限
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member=serviceAccount:PROJECT_NUMBER-compute@developer.gserviceaccount.com \
  --role=roles/run.invoker

# イベントを受け取る権限（Pub/Subのイベントだけなら不要だが、公式チュートリアルに合わせて付ける）
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member=serviceAccount:PROJECT_NUMBER-compute@developer.gserviceaccount.com \
  --role=roles/eventarc.eventReceiver
```

2021年4月8日以前にPub/Sub APIを有効にした古いプロジェクトでは、Pub/Subのサービスエージェントにもロールを付けます（新しいプロジェクトでは不要です）。

```bash
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member=serviceAccount:service-PROJECT_NUMBER@gcp-sa-pubsub.iam.gserviceaccount.com \
  --role=roles/iam.serviceAccountTokenCreator
```

**4. Eventarcのトリガーを作る**

「`hello-topic` にメッセージが届いたら、関数 `hello-pubsub` に送る」というトリガーを作ります。`--transport-topic` で、パート1で作ったトピックを指定します。

```bash
gcloud eventarc triggers create hello-pubsub-trigger \
  --location=us-central1 \
  --destination-run-service=hello-pubsub \
  --destination-run-region=us-central1 \
  --event-filters="type=google.cloud.pubsub.topic.v1.messagePublished" \
  --transport-topic=projects/PROJECT_ID/topics/hello-topic \
  --service-account=PROJECT_NUMBER-compute@developer.gserviceaccount.com
```

トリガーを作ると、Eventarcが `hello-topic` にプッシュ型のサブスクリプションを自動で追加します。`gcloud pubsub subscriptions list` で確かめると、`hello-sub` と並んで、`eventarc-` で始まる名前のサブスクリプションが見えます。

**5. メッセージを送って、ログで確かめる**

トリガーが使えるようになるまで、作成から2分ほど待ってから送ります。

```bash
# メッセージを送る
gcloud pubsub topics publish hello-topic --message="Pub/Sub"

# 30秒ほど待ってから、関数のログを読む
gcloud run services logs read hello-pubsub --region=us-central1 --limit=20
```

ログに `Hello, Pub/Sub!` と出れば成功です。コンソールでは、Cloud Runの画面でサービス `hello-pubsub` を開き、「ログ」タブでも見られます。ログエクスプローラでの探し方は[ログを探す](logging-monitoring.md#find-logs)を見てください。

!!! note "gcloud functions logs read は使わない"

    古い記事にある `gcloud functions logs read` は、`gcloud functions deploy` で作った関数向けです。`gcloud run deploy` で作った関数は、Cloud Runのサービスなので、`gcloud run services logs read` で読みます。

このときパート1の `hello-sub` も残っているので、同じメッセージは `hello-sub` にも1通届いています。`gcloud pubsub subscriptions pull hello-sub --auto-ack` で受け取れます。**1回送ると、サブスクリプションごとに1通ずつ届く**ことが確かめられます。

### 片付け { #cleanup }

関数とトリガー、Pub/Subのトピックとサブスクリプション、ビルドで作られたイメージを削除します。トピックを消しても、つながっているサブスクリプションは**自動では消えない**ので、別に消します。

```bash
# 1. Eventarcのトリガーを削除（自動で作られたサブスクリプションも通常は一緒に消える。
#    残っていたら gcloud pubsub subscriptions delete で消す）
gcloud eventarc triggers delete hello-pubsub-trigger --location=us-central1

# 2. 関数（Cloud Runのサービス）を削除
gcloud run services delete hello-pubsub --region=us-central1

# 3. パート1で作ったサブスクリプションとトピックを削除
gcloud pubsub subscriptions delete hello-sub
gcloud pubsub topics delete hello-topic
```

ビルドで作られたイメージと、アップロードされたソースは、[Cloud Runのチュートリアルの片付け](tutorial-cloud-run.md#cleanup)と同じ場所に残っています。同じ手順で、Artifact Registryのリポジトリ `cloud-run-source-deploy` と、ソースのアップロード用のバケットを削除します。Cloud Runのチュートリアルのサービスがまだ残っていて使い続けるなら、そのイメージも一緒に消える点に注意してください。`gcloud storage rm --recursive` は中身ごと消すので、**バケット名を必ず確かめてから**実行します。

```bash
# 4. イメージを保管しているリポジトリを削除（中のイメージもすべて消える）
gcloud artifacts repositories delete cloud-run-source-deploy \
  --location=us-central1

# 5. ソースのアップロード先のバケットを確認し、表示された名前で削除する
gcloud storage ls
gcloud storage rm --recursive gs://run-sources-PROJECT_ID-us-central1
```

最後に、何も残っていないことを確かめます。どれも、今回作ったものが表示されなければ片付けは完了です。

```bash
gcloud eventarc triggers list --location=us-central1
gcloud run services list --region=us-central1
gcloud pubsub subscriptions list --format='value(name)'
gcloud pubsub topics list --format='value(name)'
gcloud artifacts repositories list --location=us-central1
```

付けたロールを外す場合は、手順3の `add-iam-policy-binding` を `remove-iam-policy-binding` に変えて実行します。ロール自体に料金はかかりません。

## よくあるつまずき { #troubleshooting }

| 症状 | よくある原因 | 対処 |
| --- | --- | --- |
| デプロイのビルドが `PERMISSION_DENIED` で失敗する | Cloud Buildが使うサービスアカウントにロールがない | [Cloud Runのチュートリアルのつまずき](tutorial-cloud-run.md#troubleshooting)と同じく、既定のサービスアカウントに `roles/run.builder` を付ける |
| メッセージを送っても関数のログに何も出ない | トリガーができた直後、またはログを読むのが早すぎる | トリガー作成から2分ほど待って、もう一度送る。`gcloud eventarc triggers describe hello-pubsub-trigger --location=us-central1` でトリガーを確認する |
| ログに `403` や権限のエラーが出て、関数が動かない | トリガーのサービスアカウントに `roles/run.invoker` がない | 手順3のロールを付け、数分待つ |
| 古いプロジェクトだけ、イベントが届かない | Pub/Subのサービスエージェントにトークン作成者のロールがない | 手順3の後半のコマンドを実行する |
| `pull` で何も受け取れない | サブスクリプションを作る前に送った、またはすでにackした | サブスクリプションを作ってから、もう一度 `publish` する |
| 片付けたのに少額請求された | イメージやソースのバケットが残っている | 片付けの4と5を実行する |

## あわせて読む

- [Cloud Run](cloud-run.md)：Cloud Run functionsの土台。スケーリングと料金のしくみ
- [Cloud Storage](cloud-storage.md)：イベントの起点としてよく使うバケット
- [IAMとサービスアカウント](iam.md)：トリガーに使うサービスアカウントとロール
- [Cloud LoggingとMonitoring](logging-monitoring.md)：関数のログの探し方とアラート

!!! note "情報の時点"

    このページの料金、無料枠、コマンドは、2026年12月時点の公式ドキュメントに基づいています。
