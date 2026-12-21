# チュートリアル：TerraformでVMとファイアウォールルールを作る

[Compute Engineのチュートリアル](tutorial.md)では、VMとHTTPのファイアウォールルールをコンソールやgcloudコマンドで1つずつ作りました。今回は同じ構成を**Terraform**のコードに書き、コマンド1つで作って、コマンド1つで消します。所要時間は30〜40分程度です。設定は前回と同じです。VMは常時無料枠のe2-microですが、外部IPには少額の料金がかかります（[料金と無料枠](pricing.md)）。

このように、インフラの構成をコードで定義して作る方法を**Infrastructure as Code（IaC）** と呼びます。コードはファイルとして残るので、同じ構成を何度でも作り直せます。変更の前に差分を確かめたり、Gitで履歴を残してレビューしたりもできます。

<figure markdown="span">
  ![main.tfを書き、init・plan・applyで作成し、curlで確認してからdestroyで削除する流れ。applyとdestroyはtfstateを更新する](images/terraform-flow.png){ .diagram }
  <figcaption>Terraformの基本の流れ：init → plan → apply → 確認 → destroy</figcaption>
</figure>

## 今回作るもの

| 項目 | 設定値 | 理由 |
| --- | --- | --- |
| VM名 | web-tf | 前のチュートリアルの web-server・web-auto と名前がぶつからないようにする |
| ゾーン | us-central1-a | 無料枠の対象リージョン |
| マシンタイプ | e2-micro | 無料枠の対象 |
| OSイメージ | Debian GNU/Linux 12 (bookworm) | 前回と同じ |
| ブートディスク | 標準永続ディスク（pd-standard）、10GB | 無料枠は標準ディスク30GBまで |
| ネットワークタグ | web-tf | このチュートリアル専用のタグ。前回の `http-server` 用のルールとは別にする |
| ファイアウォールルール | allow-http-tf（tcp:80、ターゲットタグ web-tf） | 前回の `allow-http` とぶつからない名前にする |
| 起動スクリプト | setup.sh | nginxの導入とページ作成を自動化（[起動スクリプトのチュートリアル](tutorial-startup-script.md)と同じ考え方） |

タグもルールもこのチュートリアル専用にしておくと、最後の `terraform destroy` で、今回作ったものだけをきれいに消せます。

!!! warning "e2-microの無料枠は1台分"

    無料枠は、e2-micro 1台を1か月動かす分の時間です。前のチュートリアルの web-server や web-auto が動いたままだと、2台分の時間を使います。先に削除するか、停止しておいてください。

## ステップ0：事前準備

[Compute Engineのチュートリアル](tutorial.md)のステップ0〜1と同じです。練習用プロジェクトと予算アラートを用意し、Compute Engine APIを有効にします。前のチュートリアルのプロジェクトを、そのまま使ってかまいません。以降のコマンドはすべて**Cloud Shell**で実行します。

```bash
# 操作対象のプロジェクトを設定（PROJECT_IDは自分のものに置き換える）
gcloud config set project PROJECT_ID

# Compute Engine APIを有効化（前回有効にしていれば不要）
gcloud services enable compute.googleapis.com
```

Terraform自体は、APIを有効にしてくれません。使うサービスのAPIは、先にこのように有効にしておきます。

## ステップ1：Terraformが使えるか確かめる

Cloud Shellで次のコマンドを実行します。

```bash
terraform version
```

`Terraform v1.x.x` のようにバージョンが表示されれば、そのまま使えます。Cloud ShellにはTerraformが入っていることもありますが、公式のインストール手順のページでは、Cloud ShellでもHashiCorpの手順で入れるよう書かれています。`command not found` と出た場合は、次のようにホームディレクトリに入れます。Cloud Shellでは、ホームディレクトリの中身だけがセッションをまたいで残ります。

```bash
# 2026年12月時点の最新版。新しい版は https://releases.hashicorp.com/terraform/ で確認する
TF_VERSION=1.17.3
TF_URL="https://releases.hashicorp.com/terraform/${TF_VERSION}"
mkdir -p ~/bin
cd /tmp
curl -fsSLO "${TF_URL}/terraform_${TF_VERSION}_linux_amd64.zip"
curl -fsSLO "${TF_URL}/terraform_${TF_VERSION}_SHA256SUMS"
# zipが正しくダウンロードできたか確かめてから展開する（「OK」と出ればよい。FAILEDと出たらダウンロードからやり直す）
sha256sum --ignore-missing -c "terraform_${TF_VERSION}_SHA256SUMS" && \
  unzip -o "terraform_${TF_VERSION}_linux_amd64.zip" terraform -d ~/bin
cd ~
export PATH="$HOME/bin:$PATH"
terraform version
```

Cloud Shellでは、ログインしたときの認証情報がTerraformからもそのまま使われます。`gcloud auth application-default login` を実行する必要はありません。

手元のPCで試す場合は、[Terraformを入れる](gcloud-basics.md#install-terraform)の手順でTerraformを入れ、`gcloud auth application-default login` を実行しておきます。

## ステップ2：作業用のフォルダとファイルを用意する

Terraformは、1つのフォルダの中にある `.tf` ファイルをまとめて読み込みます。チュートリアル用のフォルダを作り、その中で作業します。

```bash
mkdir -p ~/tf-web && cd ~/tf-web
```

まず起動スクリプトを用意します。`nano setup.sh` を実行し、次の内容を貼り付けて保存します（Ctrl+O → Enter → Ctrl+X）。[起動スクリプトのチュートリアル](tutorial-startup-script.md)の setup.sh を短くしたものです。

```bash
#!/bin/bash
# nginxが入っていなければインストール（2回目以降の起動ではスキップ）
if ! command -v nginx > /dev/null 2>&1; then
  apt-get -o DPkg::Lock::Timeout=120 update
  apt-get -o DPkg::Lock::Timeout=120 install -y nginx
fi

# メタデータサーバーからVM名を取り出し、トップページを毎回まるごと書き直す
NAME=$(curl -s -H "Metadata-Flavor: Google" \
  http://metadata.google.internal/computeMetadata/v1/instance/name)
echo "<h1>Hello from ${NAME} (Terraform)!</h1>" > /var/www/html/index.html
```

## ステップ3：main.tf を書く { #main-tf }

`nano main.tf` を実行し、次の内容を貼り付けて保存します。Terraformの設定ファイルは**HCL**（HashiCorp Configuration Language）という書式で書きます。

```hcl
# ---- Terraformと、使うプロバイダの指定 ----
terraform {
  required_version = ">= 1.0" # Terraform本体のバージョン

  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 8.0" # 8.x の最新を使い、9.0 には上げない
    }
  }
}

# ---- 入力：プロジェクトIDは変数で受け取る ----
variable "project_id" {
  description = "リソースを作るプロジェクトのID"
  type        = string
}

# ---- プロバイダの設定：どのプロジェクト・リージョンを操作するか ----
provider "google" {
  project = var.project_id
  region  = "us-central1"
  zone    = "us-central1-a"
}

# ---- リソース1：HTTPを許可するファイアウォールルール ----
resource "google_compute_firewall" "allow_http" {
  name          = "allow-http-tf"
  network       = "default"
  direction     = "INGRESS"
  source_ranges = ["0.0.0.0/0"]
  target_tags   = ["web-tf"]

  allow {
    protocol = "tcp"
    ports    = ["80"]
  }
}

# ---- リソース2：VM ----
resource "google_compute_instance" "web" {
  name         = "web-tf"
  machine_type = "e2-micro"
  zone         = "us-central1-a"
  tags         = ["web-tf"]

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-12"
      size  = 10
      type  = "pd-standard"
    }
  }

  network_interface {
    network = "default"
    access_config {} # 空のブロックで、外部IP（エフェメラル）を付ける
  }

  metadata = {
    startup-script = file("${path.module}/setup.sh")
  }
}

# ---- 出力：作ったあとに知りたい値 ----
output "external_ip" {
  value = google_compute_instance.web.network_interface[0].access_config[0].nat_ip
}

output "url" {
  value = "http://${google_compute_instance.web.network_interface[0].access_config[0].nat_ip}"
}
```

<figure markdown="span">
  ![main.tfのproviderブロックがプロジェクトを、google_compute_firewallブロックがファイアウォールルールallow-http-tfを、google_compute_instanceブロックがVM web-tfを、outputブロックが外部IPとURLの表示を受け持つ対応図](images/terraform-code-resources.png){ .diagram }
  <figcaption>main.tfのブロックと、Google Cloud上にできるものの対応</figcaption>
</figure>

| ブロック | 意味 | gcloudでいうと |
| --- | --- | --- |
| `terraform { required_version, required_providers }` | 使うTerraform本体とプロバイダの、許すバージョンの範囲 | （gcloudのインストールにあたる） |
| `variable "project_id"` | 外から受け取る値。コードにプロジェクトIDを書かずに済む | — |
| `provider "google"` | 操作するプロジェクト・リージョン・ゾーンの既定値 | `gcloud config set project` |
| `resource "google_compute_firewall"` | ファイアウォールルール | `gcloud compute firewall-rules create` |
| `resource "google_compute_instance"` | VM | `gcloud compute instances create` |
| `output` | 作成後に表示する値 | `gcloud compute instances describe --format=...` |

`resource` の後ろの2つの文字列は「リソースの種類」と「コードの中での名前」です。`google_compute_instance.web` のように、この2つをつないで別の場所から参照します。`name = "web-tf"` は、Google Cloud上での実際の名前です。

| 書き方 | 意味 |
| --- | --- |
| `required_version = ">= 1.0"` | Terraform本体が1.0以上でないと、`terraform init` の時点で止める。古いTerraformで思わぬ動きをするのを防ぐ |
| `version = "~> 8.0"` | 8.0以上9.0未満。2026年12月時点の最新は8.12。メジャーバージョンが上がると書き方が変わることがあるので、上限を付けておく |
| `image = "debian-cloud/debian-12"` | `--image-project=debian-cloud --image-family=debian-12` と同じ。そのファミリーの最新イメージを使う |
| `type = "pd-standard"` | 標準永続ディスク。無料枠に収めるための大事な指定 |
| `access_config {}` | 中身は空でよい。書かないと外部IPが付かず、インターネットから届かない |
| `file("${path.module}/setup.sh")` | 同じフォルダの setup.sh の中身を読み込み、メタデータ `startup-script` に入れる |
| `target_tags` と `tags` | どちらも `web-tf`。ここがずれると、ルールがVMに適用されない |

!!! note "プロジェクトIDをコードに書かない理由"

    プロジェクトIDを `main.tf` に直接書くと、別のプロジェクトで使うたびに書き換えが必要です。変数にしておけば、同じコードを練習用・本番用などに使い回せます。

## ステップ4：terraform init で準備する

```bash
terraform init
```

`main.tf` に書いたプロバイダ（hashicorp/google）が、Terraform Registryからダウンロードされます。`Terraform has been successfully initialized!` と出れば成功です。フォルダには次のものが増えます。

| できるもの | 中身 | Gitに入れるか |
| --- | --- | --- |
| `.terraform/` | ダウンロードしたプロバイダ本体 | 入れない（`init` で作り直せる） |
| `.terraform.lock.hcl` | 実際に選ばれたプロバイダのバージョン | 入れる（次回も同じバージョンを使うため） |

`init` は、フォルダごとに最初に1回実行します。プロバイダのバージョン指定を変えたときは、もう一度実行します。

## ステップ5：fmt と validate で書式と文法を確かめる

```bash
# インデントや = の位置を標準の書式にそろえる（直したファイル名が表示される）
terraform fmt

# 文法と、必須の項目が揃っているかを確かめる
terraform validate
```

`Success! The configuration is valid.` と出れば、書き方に問題はありません。`validate` はGoogle Cloudに問い合わせないので、名前の重複や権限不足まではわかりません。それは次の `plan` や `apply` でわかります。

## ステップ6：terraform plan で差分を確かめる

プロジェクトIDを変数に渡してから、`plan` を実行します。`TF_VAR_` で始まる環境変数は、同じ名前の変数（ここでは `project_id`）の値として使われます。

```bash
# gcloudに設定したプロジェクトIDを、Terraformの変数 project_id に渡す
export TF_VAR_project_id=$(gcloud config get project)
echo $TF_VAR_project_id

terraform plan
```

`plan` は、コードと**今の状態**を比べ、何を作る・変える・消すかを表示します。この時点では、まだ何も作られません。

```text
  # google_compute_firewall.allow_http will be created
  + resource "google_compute_firewall" "allow_http" {
  ...
  # google_compute_instance.web will be created
  + resource "google_compute_instance" "web" {
  ...
Plan: 2 to add, 0 to change, 0 to destroy.
```

| 記号 | 意味 |
| --- | --- |
| `+` | 新しく作る |
| `~` | その場で変更する |
| `-/+` | 一度消して作り直す（VMなら中身が消えるので要注意） |
| `-` | 削除する |

`(known after apply)` と表示される項目は、作ってみるまで決まらない値です。外部IPもその1つです。

## ステップ7：terraform apply で作る

```bash
terraform apply
```

もう一度同じ差分が表示され、`Enter a value:` と聞かれます。内容を確かめて `yes` と入力します。`yes` 以外を入力すると、何もせずに終わります。

```text
Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

Outputs:

external_ip = "203.0.113.10"
url = "http://203.0.113.10"
```

IPアドレスは例です。`output` に書いた外部IPとURLが、最後に表示されます。あとから見直したいときは、`terraform output` で表示できます。

## ステップ8：動作を確かめる

起動スクリプトでnginxを入れるのに1〜2分かかるので、少し待ってから確かめます。

```bash
# output の値を取り出して curl に渡す（-raw は引用符なしで値だけを出す）
curl "$(terraform output -raw url)"
```

`<h1>Hello from web-tf (Terraform)!</h1>` と表示されれば成功です。ブラウザで開く場合は、`terraform output url` で表示したURLを **http://** のまま開きます。

コンソールの「VMインスタンス」や「VPCネットワーク」→「ファイアウォール」を開くと、`web-tf` と `allow-http-tf` ができています。Terraformで作ったものも、見た目は手で作ったものと同じです。

## ステップ9：コードを変えて差分を見る

Terraformは「コードに書いた状態」に実物を合わせます。試しに、VMにラベルを1つ足してみます。`main.tf` の `google_compute_instance` の中、`tags` の次の行に追加します。

```hcl
  labels = {
    env = "tutorial"
  }
```

```bash
terraform plan
```

今度は `~ update in-place` と `Plan: 0 to add, 1 to change, 0 to destroy.` が表示されます。VMを作り直さずにラベルだけ変えられる、という意味です。`terraform apply` で反映します。

!!! warning "コンソールで直接変えない"

    Terraformで作ったリソースをコンソールやgcloudで変更すると、コードと実物がずれます（**ドリフト**）。次の `plan` で「コードの状態に戻す」差分が出て、`apply` すると手での変更は打ち消されます。Terraformで管理すると決めたリソースは、コードを直して `apply` で変えます。

## 状態ファイル（tfstate）の扱い { #tfstate }

`apply` のあと、フォルダに `terraform.tfstate` というファイルができています。Terraformが「自分が作ったもの」を覚えておくための**状態ファイル**です。

```bash
# 状態ファイルに記録されたリソースの一覧
terraform state list
```

`google_compute_firewall.allow_http` と `google_compute_instance.web` の2行が表示されます。`plan` は、コード・tfstate・実物の3つを見比べて差分を出しています。tfstateを失うと、Terraformは作ったリソースを「知らないもの」として扱い、`destroy` でも消せなくなります。

| 注意すること | 理由 | 対策 |
| --- | --- | --- |
| Gitにコミットしない | tfstateは平文のJSONで、パスワードなどの秘密情報が入ることがある | `.gitignore` に `*.tfstate` と `*.tfstate.*` を入れる |
| 消さない・手で書き換えない | 消すと、作ったリソースをTerraformで管理できなくなる | 操作は `terraform` コマンドで行う |
| 1人・1か所で使う | 今回は**ローカルの状態ファイル**。Cloud Shellのホームにしかなく、ほかの人と共有できない | チームで使うなら、次に説明するリモートの状態に移す |

今回のVMとルールには秘密情報はありません。ただ、データベースのパスワードなどをTerraformで扱うと、その値がtfstateにそのまま書かれます。tfstateは**秘密情報と同じように扱う**、と覚えておいてください。

Gitで管理する場合は、フォルダに次の `.gitignore` を置きます。

```text
.terraform/
*.tfstate
*.tfstate.*
```

!!! tip "次の一歩：状態ファイルをCloud Storageに置く"

    チームで同じ構成を扱うときは、tfstateを手元ではなく[Cloud Storage](cloud-storage.md)のバケットに置きます（**リモートの状態**、`backend "gcs"`）。複数人が同時に `apply` しないようにロックがかかり、バケットのオブジェクトのバージョニングで過去の状態も残せます。バケットは非公開にし、読み書きできる人をIAMで絞ります。手順は公式の[Cloud Storageに状態を保存する](https://docs.cloud.google.com/docs/terraform/resource-management/store-state)を見てください。

## ステップ10：terraform destroy で片付ける { #cleanup }

```bash
terraform destroy
```

削除される2つのリソースが `-` 付きで表示されるので、確かめてから `yes` と入力します。

```text
Destroy complete! Resources: 2 destroyed.
```

VMとファイアウォールルールが、まとめて削除されます。コンソールで `web-tf` と `allow-http-tf` が消えたことも確かめておくと安心です。tfstateが残っていれば、もう一度 `terraform apply` するだけで同じ構成を作り直せます。

```bash
# 手元のファイルも消す場合（リソースを destroy したあとに実行する）
cd ~ && rm -rf ~/tf-web
```

!!! danger "destroyの前にフォルダを消さない"

    先にフォルダを消すと、tfstateも一緒に消えて、Terraformではリソースを消せなくなります。その場合は、`gcloud compute instances delete web-tf --zone=us-central1-a` と `gcloud compute firewall-rules delete allow-http-tf` で手で削除します。

プロジェクトごと消す場合は、[Compute Engineのチュートリアル](tutorial.md#cleanup)のステップ7と同じです。

## よくあるつまずき { #troubleshooting }

| 症状 | よくある原因 | 対処 |
| --- | --- | --- |
| `terraform: command not found` | Terraformが入っていない、またはPATHが通っていない | ステップ1の手順で入れる。Cloud Shellを開き直したら `export PATH="$HOME/bin:$PATH"` を再実行する |
| `plan` で `var.project_id` の入力を求められる | 環境変数 `TF_VAR_project_id` が未設定。Cloud Shellを開き直すと消える | ステップ6の `export TF_VAR_project_id=...` を再実行する。空なら先に `gcloud config set project PROJECT_ID` |
| `Error 403: Compute Engine API has not been used in project ... or it is disabled` | Compute Engine APIが無効 | `gcloud services enable compute.googleapis.com` を実行し、数分待ってから `apply` し直す |
| `Error 403` で `Required 'compute.instances.create' permission` などと出る | 自分のアカウントに必要なロールがない、または別のプロジェクトを指している | `echo $TF_VAR_project_id` でプロジェクトを確認する。権限は[IAMとサービスアカウント](iam.md)を参照 |
| `Error 409` や `already exists` | 同じ名前のVMやルールが、手作業などですでにある | 今回の名前（web-tf、allow-http-tf）が使われていないか確かめる。使われていれば `name` を変える |
| `Quota ... exceeded` や `ZONE_RESOURCE_POOL_EXHAUSTED` | 割り当て（クォータ）の上限、またはそのゾーンの空き不足 | 使っていないVMを消す。空き不足なら `zone` を us-central1-b などに変えて `apply` し直す |
| `could not find default credentials` | 手元のPCで実行していて、認証情報がない | Cloud Shellで実行する。手元なら `gcloud auth application-default login` を実行する（[gcloud CLIの基本](gcloud-basics.md#auth)） |
| `Error acquiring the state lock` | 別のターミナルで `terraform` が動いている | 先の処理が終わるのを待つ |
| curlがつながらない（作成直後） | 起動スクリプトがまだ実行中 | 1〜2分待ってから再度試す。ログの見方は[起動スクリプトのチュートリアル](tutorial-startup-script.md)のステップ5 |
| curlがつながらない（待っても） | `tags` と `target_tags` がずれている、または https:// で開いている | 両方が `web-tf` か確かめる。http:// で開く |

次は、GitHubへのpushでCloud Runまで自動でデプロイする[チュートリアル：Cloud BuildでCI/CD](tutorial-cicd.md)に進みましょう。
