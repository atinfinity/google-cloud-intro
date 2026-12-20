# チュートリアル：Cloud BuildでCI/CD

[Cloud Runのチュートリアル](tutorial-cloud-run.md)では、Cloud Shellで `gcloud run deploy` を実行して、手でデプロイしました。今回は、GitHubの `main` ブランチに**pushするだけで**、Cloud Runまで自動でデプロイされる仕組みを作ります。このような、ビルドからデプロイまでを自動で行う仕組みを**CI/CD**（継続的インテグレーション／継続的デリバリー）と呼びます。所要時間は40〜60分程度です。GitHubのアカウントが必要です。

<figure markdown="span">
  ![GitHubのmainブランチにpushすると、Cloud Buildのトリガーが起動してcloudbuild.yamlのとおりにイメージをビルドし、Artifact Registryに保管して、Cloud Runに新しいリビジョンをデプロイする。ブラウザでは同じURLで新しいページが見える](images/cicd-pipeline.png){ .diagram }
  <figcaption>GitHub → Cloud Buildのトリガー → Artifact Registry → Cloud Run の流れ</figcaption>
</figure>

使う部品は次の4つです。

| 部品 | 役割 |
| --- | --- |
| **GitHubのリポジトリ** | アプリのソースと、手順書の `cloudbuild.yaml` を置く |
| **Cloud Buildの接続とトリガー** | GitHubへのpushを受け取り、ビルドを始める |
| **Artifact Registry** | ビルドしたコンテナイメージを保管する |
| **Cloud Run** | イメージからサービスを動かし、URLで公開する |

!!! note "料金"

    Cloud Buildは、請求先アカウントごとに**ビルド時間が月2,500分まで無料**です（既定のプールのe2-standard-2）。超えると1分あたり0.006ドルです。今回のビルドは1回1〜2分なので、何度pushしても無料枠に収まります。Artifact Registryの保管は0.5GBまで無料で、Cloud Runも[常時無料枠](pricing.md)の範囲で試せます。GitHubとの接続に使うトークンはSecret Managerに保管されますが、シークレットのバージョン6個までは無料です。最後の片付けで、すべて削除します。

## 今回作るもの

| 項目 | 設定値 | 理由 |
| --- | --- | --- |
| GitHubのリポジトリ | hello-cicd（自分のアカウントに作る） | 非公開（Private）でもよい |
| リージョン | us-central1 | ほかのチュートリアルと同じ |
| Artifact Registryのリポジトリ | hello-cicd-repo | Cloud Runのチュートリアルの `cloud-run-source-deploy` とは別にする |
| Cloud Runのサービス | hello-cicd | Cloud Runのチュートリアルの `hello` とぶつからない名前 |
| ビルド用のサービスアカウント | cicd-builder | ビルドとデプロイだけを行う専用のID |
| 実行用のサービスアカウント | hello-cicd-run | Cloud Runのサービスが動くときのID |
| GitHubとの接続 | github-conn | Cloud Buildの「第2世代」のリポジトリ接続 |
| トリガー | hello-cicd-push | `main` へのpushで起動する |

## ステップ0：事前準備とAPIの有効化

[Compute Engineのチュートリアル](tutorial.md)のステップ0と同じです。練習用プロジェクトと予算アラートを用意し、**Cloud Shell**を開きます。前のチュートリアルのプロジェクトを、そのまま使ってかまいません。

```bash
# 操作対象のプロジェクトを設定（PROJECT_IDは自分のものに置き換える）
gcloud config set project PROJECT_ID

# 以降のコマンドで使う値を変数にしておく
PROJECT_ID=$(gcloud config get-value project)
REGION=us-central1
echo "$PROJECT_ID"

# 使うAPIをまとめて有効にする
gcloud services enable \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com \
  run.googleapis.com \
  secretmanager.googleapis.com \
  iam.googleapis.com
```

| API | 使い道 |
| --- | --- |
| `cloudbuild.googleapis.com` | ビルドの実行、GitHubとの接続、トリガー |
| `artifactregistry.googleapis.com` | イメージの保管 |
| `run.googleapis.com` | Cloud Run本体 |
| `secretmanager.googleapis.com` | GitHubとの接続で使うトークンの保管（Cloud Buildが自動で使う） |
| `iam.googleapis.com` | サービスアカウントの作成 |

!!! tip "変数が消えたら"

    Cloud Shellは、しばらく操作しないと接続が切れます。開き直したら、`PROJECT_ID=...` と `REGION=...` の2行を、もう一度実行してください。

## ステップ1：サービスアカウントを2つ作り、最小限のロールを付ける { #service-accounts }

トリガーで動くビルドは、**サービスアカウント**の権限で実行されます。以前は、何も指定しなければCloud Build専用の既定のサービスアカウントが使われました。2024年5〜6月以降に作られた新しいプロジェクトでは、既定が**Compute Engineの既定のサービスアカウント**に変わり、トリガーを作るときにサービスアカウントの指定が必要になっています。Compute Engineの既定のサービスアカウントは強い権限を持っていることがあるので（[IAMとサービスアカウント](iam.md#default-sa)）、ここでは**専用のサービスアカウント**を作ります。

<figure markdown="span">
  ![トリガーは、ビルド用のサービスアカウントcicd-builderとしてビルドを実行する。cicd-builderには、プロジェクトのログ書き込み、リポジトリ1つへのイメージのpush、Cloud Runへのデプロイ、実行用サービスアカウント1つの利用、の4つのロールだけを付ける。実行用のhello-cicd-runにはロールを付けない。誰でも見られるようにする公開の設定は、オーナーが1回だけ行う](images/cicd-service-accounts.png){ .diagram }
  <figcaption>ビルド用と実行用のサービスアカウントを分け、ロールは必要な範囲だけに付ける</figcaption>
</figure>

```bash
# ビルド用：ビルド・イメージのpush・デプロイだけを行う
gcloud iam service-accounts create cicd-builder \
  --display-name="Cloud Build for hello-cicd"

# 実行用：Cloud Runのサービスが、動くときに使う
gcloud iam service-accounts create hello-cicd-run \
  --display-name="Cloud Run runtime for hello-cicd"

BUILD_SA=cicd-builder@${PROJECT_ID}.iam.gserviceaccount.com
RUN_SA=hello-cicd-run@${PROJECT_ID}.iam.gserviceaccount.com
```

ビルド用のサービスアカウントに、次の3つのロールを付けます。Artifact Registryのロールは、リポジトリを作るステップ2で付けます。

```bash
# 1. ビルドのログをCloud Loggingに書く
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:${BUILD_SA}" \
  --role="roles/logging.logWriter"

# 2. Cloud Runのサービスを作成・更新する
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:${BUILD_SA}" \
  --role="roles/run.developer"

# 3. 実行用のサービスアカウントを、Cloud Runのサービスに設定できるようにする
#    （プロジェクト全体ではなく、hello-cicd-run 1つにだけ付ける）
gcloud iam service-accounts add-iam-policy-binding "$RUN_SA" \
  --member="serviceAccount:${BUILD_SA}" \
  --role="roles/iam.serviceAccountUser"
```

!!! tip "「does not exist」と出たら"
    作ったばかりのサービスアカウントは、反映されるまで少し時間がかかります。ロールを付けるコマンドが「存在しない」というエラーになったら、数十秒待ってから実行し直します。

| ロール | 付ける場所 | なぜ必要か |
| --- | --- | --- |
| ログ書き込み（`roles/logging.logWriter`） | プロジェクト | ビルドのログを書く。自分で指定したサービスアカウントでは、ログの置き場所を自分で決める必要がある（ステップ3の `options`） |
| Artifact Registry 書き込み（`roles/artifactregistry.writer`） | リポジトリ hello-cicd-repo | イメージをpushする。ステップ2で付ける |
| Cloud Run デベロッパー（`roles/run.developer`） | プロジェクト | サービスを作り、新しいリビジョンをデプロイする |
| サービス アカウント ユーザー（`roles/iam.serviceAccountUser`） | 実行用のサービスアカウント hello-cicd-run | サービスに「このサービスアカウントで動く」と設定するには、そのサービスアカウントを使う権限が要る |

!!! note "Cloud Run 管理者ではなくデベロッパーにする理由"

    Cloud Run 管理者（`roles/run.admin`）は、サービスの許可ポリシーも変えられます。つまり、ビルドが「誰でもアクセスできる」設定を勝手に付けたり外したりできます。デベロッパーはデプロイはできますが、許可ポリシーは変えられません。公開の設定はステップ8で、あなたが1回だけ行います。

実行用のサービスアカウント hello-cicd-run には、ロールを何も付けません。今回のアプリはページを返すだけで、ほかのサービスを呼ばないからです。何も指定しないと、Cloud RunはCompute Engineの既定のサービスアカウントで動くので、専用のものを使います。

トリガーを作るあなた自身にも、ビルド用のサービスアカウントに対する**サービス アカウント ユーザー**ロールが必要です。プロジェクトのオーナーは最初から持っています（[アタッチするにも権限がいる](iam.md#service-account)）。

## ステップ2：Artifact Registryにリポジトリを作る

イメージの置き場所を作り、ビルド用のサービスアカウントに、**このリポジトリだけ**への書き込み権限を付けます。

```bash
gcloud artifacts repositories create hello-cicd-repo \
  --repository-format=docker \
  --location="$REGION" \
  --description="Images for hello-cicd"

gcloud artifacts repositories add-iam-policy-binding hello-cicd-repo \
  --location="$REGION" \
  --member="serviceAccount:${BUILD_SA}" \
  --role="roles/artifactregistry.writer"
```

イメージの名前は `us-central1-docker.pkg.dev/PROJECT_ID/hello-cicd-repo/hello:タグ` になります。

## ステップ3：GitHubにリポジトリとファイルを作る { #files }

GitHubにログインし、右上の「+」→「New repository」で、`hello-cicd` という名前のリポジトリを作ります。公開（Public）でも非公開（Private）でもかまいません。「Add a README file」にチェックを入れておくと、`main` ブランチが最初からできます。

次の4つのファイルを作ります。GitHubの画面では、「Add file」→「Create new file」でファイル名と中身を入力し、「Commit changes」で `main` に直接コミットします。gitに慣れていれば、手元でクローンしてpushしてもかまいません。この時点ではまだトリガーがないので、コミットしてもビルドは始まりません。

最初の3つは、[Cloud Runのチュートリアル](tutorial-cloud-run.md)のステップ2と同じ内容です。

`index.html`

```html
<h1>Hello from Google Cloud!</h1>
```

`nginx.conf`

```nginx
server {
    listen 8080;
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }
}
```

`Dockerfile`

```dockerfile
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/index.html
```

4つ目が、Cloud Buildへの手順書 `cloudbuild.yaml` です。`$PROJECT_ID` と `$SHORT_SHA` は、Cloud Buildがビルドのときに置き換えるので、**そのまま**書きます。

`cloudbuild.yaml`

```yaml
steps:
  # 1. Dockerfileからイメージを作る。タグはコミットの短縮SHA
  - name: 'gcr.io/cloud-builders/docker'
    args:
      - 'build'
      - '-t'
      - 'us-central1-docker.pkg.dev/$PROJECT_ID/hello-cicd-repo/hello:$SHORT_SHA'
      - '.'

  # 2. Artifact Registryにpushする
  - name: 'gcr.io/cloud-builders/docker'
    args:
      - 'push'
      - 'us-central1-docker.pkg.dev/$PROJECT_ID/hello-cicd-repo/hello:$SHORT_SHA'

  # 3. pushしたイメージでCloud Runにデプロイする
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    entrypoint: 'gcloud'
    args:
      - 'run'
      - 'deploy'
      - 'hello-cicd'
      - '--image=us-central1-docker.pkg.dev/$PROJECT_ID/hello-cicd-repo/hello:$SHORT_SHA'
      - '--region=us-central1'
      - '--service-account=hello-cicd-run@$PROJECT_ID.iam.gserviceaccount.com'

# 自分で指定したサービスアカウントでは、ログの置き場所の指定が必須
options:
  logging: CLOUD_LOGGING_ONLY
```

| 項目 | 意味 |
| --- | --- |
| `steps` | 上から順に実行する手順。1つ1つが、`name` で指定したコンテナの中で動く |
| `gcr.io/cloud-builders/docker` | Cloud Buildが用意している、`docker` コマンドの入ったイメージ |
| `gcr.io/google.com/cloudsdktool/cloud-sdk` | `gcloud` コマンドの入ったイメージ。`entrypoint: 'gcloud'` で、`args` を `gcloud` に渡す |
| `$PROJECT_ID` | ビルドを実行するプロジェクトのID。どのビルドでも使える |
| `$SHORT_SHA` | コミットIDの先頭7文字。トリガーから起動したビルドで使える。コミットごとにイメージのタグが変わるので、どのコミットから作ったイメージかがわかる |
| `--service-account` | Cloud Runのサービスを、実行用のサービスアカウントで動かす |
| `options: logging: CLOUD_LOGGING_ONLY` | ビルドのログをCloud Loggingだけに書く。自分で指定したサービスアカウントを使うときは、これ（またはログ用バケットの指定）がないとビルドが失敗する |

`gcloud run deploy` に `--allow-unauthenticated` は付けません。付けると許可ポリシーの変更が必要になり、Cloud Run デベロッパーのロールではその権限がないため、公開の設定ができずにエラーや警告になります。

!!! danger "パスワードやAPIキーをcloudbuild.yamlに書かない"

    `cloudbuild.yaml` はリポジトリに入り、履歴にも残ります。ビルドやアプリで秘密情報が必要になったら、**Secret Manager**に置き、`cloudbuild.yaml` の `availableSecrets` やCloud Runの `--set-secrets` で受け取ります（[秘密情報はSecret Managerに](security.md#secrets)）。

## ステップ4：GitHubと接続する { #connect }

Cloud BuildからGitHubのリポジトリを見られるように、**接続**（host connection）を作ります。Cloud Buildのリポジトリ接続には第1世代と第2世代があり、ここでは新しい**第2世代**を使います。接続はリージョンごとに作り、トリガーと同じリージョンにします。

```bash
gcloud builds connections create github github-conn --region="$REGION"
```

実行すると、GitHubで認可するためのリンクが表示されます。次の順に進めます。

1. 表示されたリンクをブラウザで開き、GitHubにログインした状態で **Cloud BuildのGitHubアプリ**（Google Cloud Build）を認可する。GitHubのアクセストークンが、Secret Managerにシークレットとして保管される
2. 続けて、GitHubアプリを自分のアカウントに**インストール**する。リポジトリを選ぶ画面では「Only select repositories」を選び、`hello-cicd` だけを選ぶ
3. 認可とインストールは、**あなた自身がGitHubの画面で承認する**必要がある。コマンドだけでは完了しない

終わったら、接続の状態を確かめます。

```bash
gcloud builds connections describe github-conn --region="$REGION"
```

`installationState` の `stage` が `COMPLETE` になっていれば成功です。まだ途中なら、表示されたリンクから残りの手順を進めます。

!!! tip "コンソールで接続する場合"

    コンソールで「Cloud Build」→「リポジトリ」を開き、「第2世代」タブで「ホスト接続を作成」を選びます。プロバイダに「GitHub」、リージョンに `us-central1`、名前に `github-conn` を入れて「接続」を押すと、GitHubの認可とアプリのインストールの画面に進みます。続けて「リポジトリをリンク」で `hello-cicd` を選べば、ステップ5も画面で済みます。

## ステップ5：リポジトリをリンクする

接続の中に、使うGitHubのリポジトリを登録します。`GITHUB_USER` は自分のGitHubのユーザー名に置き換えます。

```bash
gcloud builds repositories create hello-cicd \
  --remote-uri=https://github.com/GITHUB_USER/hello-cicd.git \
  --connection=github-conn \
  --region="$REGION"
```

## ステップ6：トリガーを作る { #trigger }

`main` ブランチにpushされたら `cloudbuild.yaml` を実行する、という**トリガー**を作ります。

```bash
gcloud builds triggers create github \
  --name=hello-cicd-push \
  --region="$REGION" \
  --repository="projects/${PROJECT_ID}/locations/${REGION}/connections/github-conn/repositories/hello-cicd" \
  --branch-pattern='^main$' \
  --build-config=cloudbuild.yaml \
  --service-account="projects/${PROJECT_ID}/serviceAccounts/${BUILD_SA}"
```

| オプション | 意味 |
| --- | --- |
| `--name` | トリガーの名前 |
| `--region` | トリガーのリージョン。第2世代のリポジトリでは必須で、接続と同じリージョンにする |
| `--repository` | ステップ5でリンクしたリポジトリの、フルの名前 |
| `--branch-pattern` | どのブランチへのpushで起動するか（正規表現）。`^main$` は `main` だけ |
| `--build-config` | リポジトリの中の、ビルド構成ファイルのパス |
| `--service-account` | ビルドを実行するサービスアカウント。新しいプロジェクトでは省略できない |

トリガーで動くビルドには、ここで指定したサービスアカウントだけが使われます。`cloudbuild.yaml` に `serviceAccount` を書いても無視されます。

## ステップ7：pushして、ビルドを見る

GitHubの画面で `index.html` を開き、鉛筆のアイコン（Edit this file）で次のように書き換えて、`main` にコミットします。

```html
<h1>Hello from Cloud Build!</h1>
```

コミットした時点で、トリガーが起動します。Cloud Shellでビルドの様子を見ます。

```bash
# ビルドの一覧（新しい順）。STATUSが WORKING → SUCCESS に変わる
gcloud builds list --region="$REGION" --limit=5

# いちばん新しいビルドのログを、終わるまで流して見る
BUILD_ID=$(gcloud builds list --region="$REGION" --limit=1 --format='value(id)')
gcloud builds log "$BUILD_ID" --region="$REGION" --stream
```

コンソールでは「Cloud Build」→「履歴」で、リージョンを `us-central1` にすると、ステップごとの進み具合とログを見られます。ログはCloud Loggingにも入るので、[ログを探す](logging-monitoring.md#find-logs)の方法でも探せます。1〜2分で、3つのステップがすべて緑になれば成功です。

## ステップ8：公開して、URLを開く { #verify }

最初のデプロイでは、サービスは**非公開**で作られます（ビルドには公開の設定をさせていないため）。あなたのアカウントで、1回だけ誰でもアクセスできるようにします。

```bash
gcloud run services add-iam-policy-binding hello-cicd \
  --region="$REGION" \
  --member=allUsers \
  --role=roles/run.invoker

URL=$(gcloud run services describe hello-cicd \
  --region="$REGION" \
  --format='value(status.url)')
echo "$URL"
curl "$URL"
```

`<h1>Hello from Cloud Build!</h1>` が返ってくれば成功です。ブラウザでURLを開いても確かめられます。

この設定はサービスに残るので、次からのデプロイで外れることはありません。

## ステップ9：もう一度書き換えて、自動で再デプロイされるのを見る

`index.html` をもう一度書き換えて、`main` にコミットします。

```html
<h1>Hello from CI/CD!</h1>
```

1〜2分待ってから、確かめます。

```bash
# ビルドが SUCCESS になったか
gcloud builds list --region="$REGION" --limit=3

# リビジョンが2つになり、新しいほうがトラフィックを受けている
gcloud run revisions list --service=hello-cicd --region="$REGION"

# イメージも、コミットごとのタグで2つ並ぶ
gcloud artifacts docker images list \
  "${REGION}-docker.pkg.dev/${PROJECT_ID}/hello-cicd-repo/hello" --include-tags

# URLは同じまま、中身が新しくなる
curl "$URL"
```

Cloud Shellで1つもコマンドを実行せずに、ページが新しくなりました。これがCI/CDです。

## ステップ10：片付ける { #cleanup }

作ったものを、すべて削除します。トリガーを先に消すと、片付けの途中でビルドが走りません。

```bash
# 1. トリガー
gcloud builds triggers delete hello-cicd-push --region="$REGION"

# 2. リポジトリのリンク
gcloud builds repositories delete hello-cicd \
  --connection=github-conn --region="$REGION"

# 3. GitHubとの接続
gcloud builds connections delete github-conn --region="$REGION"

# 4. Cloud Runのサービス
gcloud run services delete hello-cicd --region="$REGION"

# 5. Artifact Registryのリポジトリ（中のイメージもすべて消える）
gcloud artifacts repositories delete hello-cicd-repo --location="$REGION"

# 6. プロジェクトに付けたロールを外す
gcloud projects remove-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:${BUILD_SA}" --role="roles/logging.logWriter"
gcloud projects remove-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:${BUILD_SA}" --role="roles/run.developer"

# 7. サービスアカウント（hello-cicd-run に付けたロールは、一緒に消える）
gcloud iam service-accounts delete "$BUILD_SA"
gcloud iam service-accounts delete "$RUN_SA"
```

接続を作ったときに、GitHubのトークンがSecret Managerにシークレットとして保管されています。一覧を見て、`github-conn` で始まるものが残っていれば削除します。

```bash
gcloud secrets list

# 表示された名前に置き換える
gcloud secrets delete github-conn-github-oauthtoken-XXXXXX
```

!!! danger "消すシークレットの名前を必ず確かめる"

    シークレットは、削除すると戻せません。ほかの練習で作ったシークレットを消さないよう、名前をよく確認してから実行してください。

最後に、何も残っていないことを確かめます。

```bash
gcloud builds triggers list --region="$REGION"
gcloud builds connections list --region="$REGION"
gcloud run services list --region="$REGION"
gcloud artifacts repositories list --location="$REGION"
gcloud iam service-accounts list
gcloud secrets list
```

ビルドのログは、Cloud Loggingの保持期間が過ぎると自動で消えます。

GitHub側では、Cloud BuildのGitHubアプリがインストールされたまま残ります。GitHubの「Settings」→「Applications」の「Installed GitHub Apps」で「Google Cloud Build」の「Configure」を開き、「Uninstall」でアンインストールできます（ほかのプロジェクトのCloud Buildで使っていない場合だけにします）。「Authorized GitHub Apps」からも、認可を取り消しておきます。練習用のリポジトリ `hello-cicd` も、不要なら削除します。

プロジェクトごと消す場合は、[Compute Engineのチュートリアル](tutorial.md#cleanup)のステップ7と同じです。

## よくあるつまずき { #troubleshooting }

| 症状 | よくある原因 | 対処 |
| --- | --- | --- |
| トリガーの作成が `INVALID_ARGUMENT` で失敗する | `--service-account` がない、または形式が違う | `projects/PROJECT_ID/serviceAccounts/メールアドレス` の形で指定する |
| トリガーの作成が `PERMISSION_DENIED` で失敗する | あなたにビルド用サービスアカウントの `iam.serviceAccountUser` がない | オーナーで実行するか、そのロールを付けてもらう |
| `connections describe` で `COMPLETE` にならない | GitHubでの認可、またはアプリのインストールが済んでいない | 表示されたリンクを開き、GitHubの画面で承認とインストールを最後まで進める |
| リポジトリをリンクできない、見つからない | GitHubアプリのインストール時に、そのリポジトリを選んでいない | GitHubの「Installed GitHub Apps」→「Google Cloud Build」→「Configure」で `hello-cicd` を追加する |
| pushしてもビルドが始まらない | ブランチ名が違う、トリガーのリージョンが違う | `--branch-pattern` とブランチ名（`main` か `master` か）を確かめる。`gcloud builds list --region=us-central1` のようにリージョンを付けて見る |
| ビルドがすぐ失敗し、ログの置き場所（logs bucket や logging）についてのエラーが出る | 自分で指定したサービスアカウントなのに、ログの指定がない | `cloudbuild.yaml` に `options: logging: CLOUD_LOGGING_ONLY` を入れる |
| pushのステップで `denied` や `Permission "artifactregistry.repositories.uploadArtifacts" denied` | ビルド用サービスアカウントに書き込み権限がない、またはリポジトリ名・リージョンが違う | ステップ2のロールを確認する。イメージ名の `us-central1` と `hello-cicd-repo` を確かめる |
| デプロイのステップで `iam.serviceaccounts.actAs` の権限エラー | 実行用サービスアカウントに対する `iam.serviceAccountUser` がない | ステップ1の3つ目のコマンドを実行する |
| デプロイのステップで `setIamPolicy` の権限エラーや警告 | `--allow-unauthenticated` を付けている | `cloudbuild.yaml` から外し、公開はステップ8で1回だけ行う |
| URLを開くと `403 Forbidden` | まだ公開していない | ステップ8の `add-iam-policy-binding` を実行する。組織のポリシーで禁止されている場合もある |
| `Container failed to start` | コンテナが8080番で待ち受けていない | `nginx.conf` の `listen 8080;` を確認する |
| ロールを付けたのにまだ権限エラーになる | IAMの変更の反映待ち | 数分待ってから、GitHubで空のコミットをするか、`gcloud builds triggers run hello-cicd-push --region=us-central1 --branch=main` で再実行する |

権限エラーの読み方は[IAMとサービスアカウント](iam.md)を、ビルドのログの探し方は[Cloud LoggingとMonitoring](logging-monitoring.md)を見てください。

## この先に進むには

- **Terraformと組み合わせる**：今回コマンドで作ったサービスアカウントやトリガーも、[Terraform](tutorial-terraform.md)でコードにできます。インフラの変更も、レビューしてからpushで反映できるようになります
- **テストを入れる**：`cloudbuild.yaml` のビルドの前に、テストを実行するステップを足します。テストが失敗すると、そこでビルドが止まり、デプロイされません
- **プルリクエストで確かめる**：`gcloud builds triggers create github` の `--pull-request-pattern` で、プルリクエストのたびにビルドだけを行うトリガーも作れます

次は、[よくあるつまずきと次のステップ](troubleshooting.md)で、ほかに学ぶことを選びましょう。
