# gcloud CLIの基本

**gcloud CLI**は、Google Cloudをコマンドで操作するための公式ツールです。コンソールでできる操作の多くを、コマンド1行で実行できます。手順をそのままスクリプトにできるので、同じ作業を何度も繰り返すときに便利です。

このページでは、チュートリアルを進めるうえで知っておくと迷わない、gcloudの読み方と使い方をまとめます。

## どこで動かすか

| 場所 | 準備 | 向いている使い方 |
| --- | --- | --- |
| **Cloud Shell** | 不要。コンソール右上のアイコンで開く | 練習、ちょっとした操作。このサイトのチュートリアルはこちらが前提 |
| 手元のPC | [gcloud CLIをインストール](#install)して `gcloud init` を実行 | 普段のエディタやスクリプトと組み合わせたいとき |

Cloud Shellには、gcloudが最初から入っていて、コンソールにログインしたアカウントで認証も済んでいます。新しいセッションで初めてgcloudを実行したときは、そのアカウントでの承認を求められます。

## 手元のPCに入れる { #install }

Cloud Shellだけを使うなら、この節は読み飛ばしてかまいません。ここでは、手元のPCにgcloud CLIとTerraformを入れて、使える状態にするまでの流れをまとめます。インストール手順はときどき変わるので、細かい点は公式の[gcloud CLIのインストール](https://docs.cloud.google.com/sdk/docs/install)を見てください。

### gcloud CLIを入れる { #install-gcloud }

| OS | 方法 | 手順の概要 |
| --- | --- | --- |
| macOS | 公式のアーカイブ | チップに合うファイルを公式ページからダウンロードし、展開して `./google-cloud-sdk/install.sh` を実行する |
| macOS | Homebrew | `brew install --cask gcloud-cli` |
| Windows | 公式のインストーラー | `GoogleCloudSDKInstaller.exe` をダウンロードして実行する |
| Debian・Ubuntu | APT | Googleのパッケージリポジトリを登録して `sudo apt-get install google-cloud-cli` |
| RHEL・Fedora・CentOS | DNF | Googleのリポジトリを登録して `sudo dnf install google-cloud-cli` |
| その他のLinux | 公式のアーカイブ | macOSと同じく、展開して `./google-cloud-sdk/install.sh` を実行する |

**macOS（公式のアーカイブ）**：Apple siliconのMacなら `google-cloud-cli-darwin-arm.tar.gz`、IntelのMacなら `google-cloud-cli-darwin-x86_64.tar.gz` を使います。どちらかわからなければ、ターミナルで `uname -m` を実行します（`arm64` ならApple silicon）。gcloudにはPython 3.11〜3.15が必要です。`install.sh` は、必要ならPythonのインストールを提案し、PATHの追加とコマンドの補完の設定も聞いてきます。終わったら、新しいターミナルを開きます。

```bash
# ダウンロードしたフォルダで（Apple siliconの場合）
tar -xf google-cloud-cli-darwin-arm.tar.gz
./google-cloud-sdk/install.sh
```

**macOS（Homebrew）**：Homebrewを使っているなら、`brew install --cask gcloud-cli` の1行で入ります（以前は `google-cloud-sdk` という名前でした）。Googleの公式手順ではなく、Homebrewのコミュニティが管理している方法です。`gcloud components install` で追加したコマンド（後述）を使うには、`brew info --cask gcloud-cli` に表示される案内のとおりにPATHを追加します。

**Windows**：公式ページから `GoogleCloudSDKInstaller.exe` をダウンロードして実行し、画面の案内に従います。Pythonは同梱されているので、別に入れる必要はありません。Windows 8.1以降が対象です。

**Debian・Ubuntu**：Googleのリポジトリの鍵と場所を登録してから、APTで入れます。

```bash
# 必要なツール
sudo apt-get update
sudo apt-get install -y ca-certificates gnupg curl

# Googleのパッケージの署名鍵を保存する
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg

# リポジトリを登録する（signed-by で、上の鍵で署名を確かめるように指定）
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list

# インストール
sudo apt-get update && sudo apt-get install -y google-cloud-cli
```

**RHEL・Fedora・CentOS**：`/etc/yum.repos.d/google-cloud-sdk.repo` にリポジトリの設定を書いてから、DNFで入れます。設定の中身はOSのバージョンとCPUの種類で変わるので、公式ページからコピーしてください。

```bash
# リポジトリの設定を書いたあとで（x86_64の場合）
sudo dnf install libxcrypt-compat.x86_64
sudo dnf install google-cloud-cli
```

!!! note "どの方法で入れたかを覚えておく"

    APTやDNFで入れたgcloudは、更新も追加のツールもパッケージマネージャーで扱います。アーカイブやインストーラー、Homebrewで入れたgcloudは、`gcloud components` で扱います。違いは[あとの表](#components)にまとめています。

### 入ったことを確かめて、初期設定する { #install-init }

```bash
# インストールされているバージョンと、入っているコンポーネントを確認
gcloud version

# 初期設定（2回目以降は、設定の変更や構成の追加ができる）
gcloud init
```

`gcloud version` で `Google Cloud SDK 番号` と表示されれば、インストールできています。`command not found` と出る場合は、新しいターミナルを開き直すか、PATHの設定を確かめてください。

続けて `gcloud init` を実行すると、次の3つをまとめて設定できます。

1. ブラウザでGoogleアカウントにログインし、gcloudに操作を許可する（ブラウザのない環境では `--console-only` を付ける）
2. 構成（後述）を作る。初めてなら `default` という名前になる
3. 使うプロジェクトと、必要ならCompute Engineの既定のリージョン・ゾーンを選ぶ

最後に `gcloud config list` で、アカウントとプロジェクトが正しく設定されたかを確かめます。

手元で[Terraform](tutorial-terraform.md)や自分で書いたプログラムを動かすなら、`gcloud auth application-default login` も実行しておきます。`gcloud init` のログインとは別物です。違いは[認証（gcloud auth）](#auth)で説明しています。

### 一緒に入るツールと、あとから足すツール { #components }

gcloud CLIには、`gcloud` のほかに、`bq`（[BigQuery](bigquery.md)を操作する）と `gsutil`（Cloud Storageを操作する古いコマンド）が最初から入っています。`gsutil` は今は推奨されていないので、代わりに[gcloud storage](#gcloud-storage)を使います。

GKE（Kubernetes）で使う `kubectl` のように、最初は入っていないツールもあります。こうした追加の機能は**コンポーネント**という単位で配られていて、入れ方はgcloudをどう入れたかで変わります。

| gcloudの入れ方 | 一覧・追加・更新 | `kubectl` を入れる例 |
| --- | --- | --- |
| アーカイブ、Windowsのインストーラー、Homebrew | `gcloud components list` / `install` / `update` | `gcloud components install kubectl` |
| APT（Debian・Ubuntu） | `apt-get` で追加のパッケージを入れる。`gcloud components` は使えない | `sudo apt-get install kubectl` |
| DNF（RHEL・Fedora・CentOS） | `dnf` で追加のパッケージを入れる。`gcloud components` は使えない | `sudo dnf install kubectl` |

APTやDNFの追加パッケージは、`google-cloud-cli-` で始まる名前が中心です（例：`google-cloud-cli-pubsub-emulator`）。`kubectl` だけは、そのまま `kubectl` という名前です。対応表は公式の[コンポーネントの管理](https://docs.cloud.google.com/sdk/docs/components)にあります。

### Terraformを入れる { #install-terraform }

Terraformは、HashiCorpが配っている別のツールです。gcloud CLIには含まれません。macOSでHomebrewを使っているなら、HashiCorpの公式の手順どおり次のように入れます。

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# 入ったことを確かめる
terraform version
```

WindowsやLinuxは、[HashiCorpのインストール手順](https://developer.hashicorp.com/terraform/install)を見てください。Linuxならパッケージマネージャー用のリポジトリが、Windowsなら実行ファイルのZIPが用意されています。どの方法でも、最後に `terraform version` でバージョンが表示されれば完了です。

手元のPCのTerraformは、ADC（[認証の2つの種類](#auth)）を使います。先に `gcloud auth application-default login` を実行しておかないと、`could not find default credentials` というエラーになります。

## コマンドの形

gcloudのコマンドは、大きなまとまりから順に、木のようにたどる形になっています。

<figure markdown="span">
  ![gcloud compute instances create web-server --zone=us-central1-a を、本体・グループ・サブグループ・コマンド・位置引数・フラグに分けた図](images/gcloud-anatomy.png){ .diagram }
  <figcaption>左から順に「どのサービスの」「何に」「何をするか」を並べる</figcaption>
</figure>

| 部分 | 例 | 意味 |
| --- | --- | --- |
| グループ | `compute`、`storage`、`config` | サービスや機能のまとまり |
| サブグループ | `instances`、`disks`、`firewall-rules` | 操作するリソースの種類。複数形の名前が多い |
| コマンド | `create`、`list`、`describe`、`delete` | 実行する操作 |
| 位置引数 | `web-server` | 操作する対象。VM名やバケット名など |
| フラグ | `--zone=us-central1-a` | 操作の細かい指定。`--` で始まる |

`list`（一覧）、`describe`（詳細）、`create`（作成）、`delete`（削除）は、ほとんどのリソースで共通です。たとえばディスクの一覧なら `gcloud compute disks list`、ファイアウォールルールの一覧なら `gcloud compute firewall-rules list` と、形から推測できます。

## コマンドを調べる

```bash
# そのコマンドの詳しいヘルプ（フラグの一覧と例つき）
gcloud compute instances create --help

# グループの下にどんなコマンドがあるかを見る
gcloud compute instances --help

# キーワードでコマンドを探す（ヘルプ本文を検索）
gcloud help -- snapshot

# 入っているコンポーネントと、追加できるコンポーネントの一覧
gcloud components list
```

`gcloud help` のあとに完全なコマンドを書くと、そのコマンドのヘルプが出ます。`--` のあとに単語を書くと、その単語を含むコマンドを探します。同じ内容は[gcloud CLIリファレンス](https://cloud.google.com/sdk/gcloud/reference)でも読めます。

!!! tip "コンポーネントの追加"

    `kubectl` などの追加ツールは、`gcloud components install` かパッケージマネージャーで入れます。入れ方は[一緒に入るツールと、あとから足すツール](#components)を見てください。

## 既定値を設定する（gcloud config） { #config }

毎回 `--project` や `--zone` を書くのは面倒です。よく使う値は**プロパティ**として保存しておくと、省略できます。

```bash
# 操作対象のプロジェクトを設定（PROJECT_IDは自分のものに置き換える）
gcloud config set project PROJECT_ID

# Compute Engineの既定のリージョンとゾーン
gcloud config set compute/region us-central1
gcloud config set compute/zone us-central1-a

# 1つの値を確認
gcloud config get project
gcloud config get compute/zone
# 古い記事の gcloud config get-value project も同じ意味で、今も動く

# いまの設定をまとめて確認
gcloud config list

# 設定を消す
gcloud config unset compute/zone
```

プロパティ名は「セクション/名前」の形です。`project` や `account` は `core` セクションに属し、セクション名を省略できます。

!!! tip "迷ったら gcloud config list"

    「権限がない」「リソースが見つからない」といったエラーの多くは、別のプロジェクトを操作していることが原因です。まず `gcloud config list` で、プロジェクトとアカウントを確かめてください。

### 構成（configuration）を切り替える

**構成**は、プロパティをまとめたセットです。最初は `default` という構成が1つだけあり、`gcloud config set` はその中身を書き換えています。練習用と仕事用のように、プロジェクトやアカウントを使い分けたいときは、構成を分けておくと切り替えが楽です。

<figure markdown="span">
  ![default と work の2つの構成があり、有効な構成の値がgcloudコマンドに使われる。activateで切り替え、--projectなどのフラグは構成より優先される](images/gcloud-config.png){ .diagram }
  <figcaption>有効な構成は常に1つだけ。フラグを付けると、そのコマンドだけ値を上書きできる</figcaption>
</figure>

```bash
# 構成を作る（作ると同時に有効になる）
gcloud config configurations create work

# 作った構成に値を入れる
gcloud config set project WORK_PROJECT_ID
gcloud config set account you@example.com

# 構成の一覧（IS_ACTIVE が True のものが有効）
gcloud config configurations list

# default に戻す
gcloud config configurations activate default
```

| やりたいこと | 方法 |
| --- | --- |
| 以後のコマンドすべてで切り替える | `gcloud config configurations activate 名前` |
| 1回のコマンドだけ別の構成を使う | `--configuration=名前` を付ける |
| 1回のコマンドだけ別のプロジェクトを使う | `--project=PROJECT_ID` を付ける |

!!! warning "本番と練習を取り違えない"

    構成を切り替えたことを忘れて、練習のつもりで本番のプロジェクトのリソースを消してしまう事故はよくあります。削除の前には、`gcloud config list` で有効な構成とプロジェクトを確認してください。

## 認証（gcloud auth） { #auth }

gcloudの認証には、似た名前のコマンドが2つあります。**どちらの認証情報を誰が使うか**が違います。

| コマンド | 使うのは | 用途 |
| --- | --- | --- |
| `gcloud auth login` | **gcloud自身** | 自分のアカウントでgcloudコマンドを実行する |
| `gcloud auth application-default login` | **自分で書いたプログラム**（Googleのクライアントライブラリ） | 手元で開発中のアプリから、自分の権限でGoogle CloudのAPIを呼ぶ |

後者で作られる認証情報を、**ADC（アプリケーションのデフォルト認証情報）** と呼びます。クライアントライブラリは、ADCを決まった場所から自動で探して使います。VMやCloud Runの上では、アタッチした[サービスアカウント](iam.md#service-account)がADCとして使われます。2つは独立していて、`gcloud auth application-default login` を実行しても、gcloudが使うアカウントは変わりません。

```bash
# gcloudにログイン（ブラウザが開く。ブラウザのない環境では --no-browser）
gcloud auth login

# ログイン済みのアカウント一覧（どれが有効かも表示される）
gcloud auth list

# 手元のプログラム用に、ADCを作る
gcloud auth application-default login
```

!!! tip "Cloud Shellではログイン不要"

    Cloud Shellでは、コンソールにログインしたアカウントでgcloudが使えます。`gcloud auth login` は、手元のPCで使うときや、別のアカウントに切り替えたいときに実行します。

## 出力を整える（--format と --filter） { #format }

gcloudの一覧は、見やすい表で表示されます。`--format` で表示の形を、`--filter` で表示する行を変えられます。

### --format：表示の形を変える

| 書き方 | 出力 | 向いている使い方 |
| --- | --- | --- |
| `--format=json` / `--format=yaml` | すべての項目をJSON／YAMLで | どんな項目があるか調べる。プログラムで読む |
| `--format="table(name,zone,status)"` | 選んだ列だけの表 | 画面で見やすくする |
| `--format="value(name)"` | 見出しなし、タブ区切りの値だけ | シェル変数に入れる |
| `--format="get(name)"` | `value` とほぼ同じ。値を加工せずにそのまま出す | `value` で日時などが変換されて困るとき |

```bash
# まずJSONで全項目を見て、欲しい項目の場所（キー）を探す
gcloud compute instances describe web-server --zone=us-central1-a --format=json

# 名前・ゾーン・状態だけの表にする
gcloud compute instances list --format="table(name,zone,status)"

# 外部IPだけを取り出して変数に入れる（Compute Engineのチュートリアルのステップ6と同じ）
EXTERNAL_IP=$(gcloud compute instances describe web-server \
  --zone=us-central1-a \
  --format='get(networkInterfaces[0].accessConfigs[0].natIP)')
```

`networkInterfaces[0].accessConfigs[0].natIP` は、JSONの中の位置を表しています。「1つ目のネットワークインターフェースの、1つ目のアクセス設定の、natIP」という意味です。JSONで見た構造を、`.` と `[番号]` でたどって書きます。

### --filter：表示する行を絞る

```bash
# 実行中のVMだけ
gcloud compute instances list --filter="status=RUNNING"

# 名前が e2- で始まるマシンタイプだけ（~ は正規表現）
gcloud compute machine-types list --zones=us-central1-a --filter="name~^e2-"

# 条件の組み合わせ（AND / OR、先頭の - は否定）
gcloud compute instances list --filter="zone~us-central1 AND -status=TERMINATED"

# 有効なアカウントだけを表示
gcloud auth list --filter=status:ACTIVE --format="value(account)"
```

| 演算子 | 意味 |
| --- | --- |
| `=` | 値が等しい |
| `~` | 正規表現に一致する |
| `:` | 値に単語が含まれる（あいまいな一致）。扱いが変わる途中なので、`=` か `~` を使うのがおすすめ（[gcloudの出力を整える](gcloud-format.md#filter)） |
| `AND` / `OR` / `NOT`（または先頭の `-`） | 条件の組み合わせと否定 |

!!! tip "詳しい書き方"

    `gcloud topic formats`、`gcloud topic filters`、`gcloud topic projections` で、それぞれの詳しいヘルプが読めます。並べ替え、値の加工、シェルでの使い方は、[gcloudの出力を整える](gcloud-format.md)で練習できます。

## よく使うグローバルフラグ

どのコマンドにも付けられるフラグです。プロパティより優先されます。

| フラグ | 意味 |
| --- | --- |
| `--project=PROJECT_ID` | このコマンドだけ、別のプロジェクトを操作する |
| `--configuration=名前` | このコマンドだけ、別の構成を使う |
| `--quiet`（`-q`） | 確認の質問をすべて省く。答えが必要なときは既定値を使い、既定値がなければエラーになる |
| `--verbosity=debug` | ログの量を変える。`debug`、`info`、`warning`（既定）、`error`、`critical`、`none` |
| `--format`、`--filter` | 出力の形と、表示する行（前の節） |
| `--impersonate-service-account=メールアドレス` | 自分のアカウントではなく、指定したサービスアカウントとしてAPIを呼ぶ（[権限借用](iam.md#impersonation)） |

!!! danger "--quiet は削除の確認も飛ばす"

    `gcloud projects delete` などの削除コマンドは、実行前に確認を求めます。`--quiet` を付けると、この確認なしで実行されます。スクリプトで使うときは、対象を指定し間違えていないかを特に注意してください。

## alpha・beta・preview

一部のコマンドは、`gcloud` の直後に**リリースレベル**を入れて呼びます。

| リリースレベル | 書き方の例 | 状態 |
| --- | --- | --- |
| 一般提供（GA） | `gcloud compute ...` | 安定版。本番で使ってよい |
| ベータ | `gcloud beta compute ...` | 機能はそろっているが、まだ問題が残っていることがある |
| アルファ | `gcloud alpha compute ...` | 初期段階。予告なく変わることがある |
| プレビュー | `gcloud preview ...` | フィードバック収集用。テスト環境向け |

ベータとアルファのコマンドは、別のコンポーネントです。公式のインストーラーやアーカイブ、Homebrewで入れた場合は、初めて実行したときにインストールするかを聞かれます（Cloud Shellと、APTやDNFで入れたgcloudには、最初から入っています）。Web上の記事のコマンドに `beta` が付いていたら、今はGA版に同じものがないか、まず `--help` で確かめてみてください。

## gsutil ではなく gcloud storage { #gcloud-storage }

Cloud Storageの操作には、古くから `gsutil` というコマンドが使われてきました。現在は `gsutil` は推奨されておらず、`gcloud storage` を使います。対応表は[Cloud Storageのチュートリアルのコマンド早見表](tutorial-storage.md#cheatsheet)にあります。

## このサイトで使うコマンド早見表

| したいこと | コマンド | 使っているページ |
| --- | --- | --- |
| プロジェクトを設定 | `gcloud config set project PROJECT_ID` | すべてのチュートリアル |
| APIを有効化 | `gcloud services enable compute.googleapis.com` | [チュートリアル：Compute Engine](tutorial.md)、[起動スクリプト](tutorial-startup-script.md)、[チュートリアル：Cloud Run](tutorial-cloud-run.md)、[チュートリアル：Cloud Storage](tutorial-storage.md) |
| VMを作る | `gcloud compute instances create 名前 --zone=ZONE ...` | [チュートリアル：Compute Engine](tutorial.md) |
| 起動スクリプト付きでVMを作る | `gcloud compute instances create 名前 --metadata-from-file=startup-script=FILE ...` | [起動スクリプト](tutorial-startup-script.md) |
| 起動スクリプトを差し替える | `gcloud compute instances add-metadata 名前 --metadata-from-file=startup-script=FILE` | [起動スクリプト](tutorial-startup-script.md) |
| 起動の様子を外から見る | `gcloud compute instances get-serial-port-output 名前 --zone=ZONE` | [起動スクリプト](tutorial-startup-script.md) |
| VMの一覧 | `gcloud compute instances list` | [Compute Engine](compute-engine.md) |
| VMにSSH接続 | `gcloud compute ssh 名前 --zone=ZONE`（IAP経由なら `--tunnel-through-iap`） | [チュートリアル：Compute Engine](tutorial.md)、[起動スクリプト](tutorial-startup-script.md)、[VPCネットワーク](vpc.md#iapssh) |
| VMの停止・起動 | `gcloud compute instances stop` / `start` | [Compute Engine](compute-engine.md) |
| ファイアウォールルールを作る | `gcloud compute firewall-rules create` | [チュートリアル：Compute Engine](tutorial.md)、[起動スクリプト](tutorial-startup-script.md) |
| VMの外部IPを取り出す | `gcloud compute instances describe 名前 --format='get(...natIP)'` | [チュートリアル：Compute Engine](tutorial.md)、[起動スクリプト](tutorial-startup-script.md) |
| VMを削除 | `gcloud compute instances delete 名前 --zone=ZONE` | [チュートリアル：Compute Engine](tutorial.md)、[起動スクリプト](tutorial-startup-script.md) |
| ソースからCloud Runにデプロイ | `gcloud run deploy 名前 --source . --region=R --allow-unauthenticated` | [チュートリアル：Cloud Run](tutorial-cloud-run.md) |
| Cloud RunのURLを取り出す | `gcloud run services describe 名前 --region=R --format='value(status.url)'` | [チュートリアル：Cloud Run](tutorial-cloud-run.md) |
| Cloud Runのサービスを削除 | `gcloud run services delete 名前 --region=R` | [チュートリアル：Cloud Run](tutorial-cloud-run.md) |
| イメージのリポジトリを削除 | `gcloud artifacts repositories delete 名前 --location=R` | [チュートリアル：Cloud Run](tutorial-cloud-run.md) |
| バケットを作る | `gcloud storage buckets create gs://B --location=L` | [チュートリアル：Cloud Storage](tutorial-storage.md)、[静的サイト公開](tutorial-static-site.md) |
| ファイルを出し入れ | `gcloud storage cp SRC DST` | [チュートリアル：Cloud Storage](tutorial-storage.md)、[静的サイト公開](tutorial-static-site.md) |
| フォルダを同期 | `gcloud storage rsync SRC DST --recursive` | [チュートリアル：Cloud Storage](tutorial-storage.md) |
| バケットを公開する | `gcloud storage buckets add-iam-policy-binding gs://B --member=allUsers --role=roles/storage.objectViewer` | [静的サイト公開](tutorial-static-site.md) |
| メインページを設定 | `gcloud storage buckets update gs://B --web-main-page-suffix=index.html` | [静的サイト公開](tutorial-static-site.md) |
| バケットを中身ごと削除 | `gcloud storage rm --recursive gs://B` | [チュートリアル：Cloud Storage](tutorial-storage.md)、[静的サイト公開](tutorial-static-site.md) |
| プロジェクトを削除 | `gcloud projects delete PROJECT_ID` | [チュートリアル：Compute Engine](tutorial.md) |
