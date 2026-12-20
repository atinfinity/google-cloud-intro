# チュートリアル：起動スクリプトでWebサーバーを自動構築する

[Compute Engineのチュートリアル](tutorial.md)では、SSHでVMに入ってnginxを手作業で入れました。今回は、その手順を**起動スクリプト**にまとめ、VMを作るだけでページが公開される状態にします。所要時間は20〜30分程度です。設定は前回と同じです。VMは常時無料枠のe2-microですが、外部IPには少額の料金がかかります（[料金と無料枠](pricing.md)）。

<figure markdown="span">
  ![setup.shをメタデータに保存し、VMの起動時にrootで実行されてnginxが動く流れ](images/startup-script-flow.png){ .diagram }
  <figcaption>起動スクリプトの流れ：setup.sh → メタデータ → VMの起動 → nginx</figcaption>
</figure>

起動スクリプトは、VMの**メタデータ**に `startup-script` というキーで保存されます。VMは起動するとメタデータサーバーからスクリプトを取り出し、rootユーザーで実行します。手作業と違い、同じ構成のVMを何台でも、同じ手順で作れます。

## 今回作るもの

| 項目 | 設定値 | 理由 |
| --- | --- | --- |
| VM名 | web-auto | 前回の web-server と名前がぶつからないようにする |
| ゾーン | us-central1-a | 無料枠の対象リージョン |
| マシンタイプ | e2-micro | 無料枠の対象 |
| OSイメージ | Debian GNU/Linux 12 (bookworm) | 前回と同じ |
| ブートディスク | 標準永続ディスク（pd-standard）、10GB | 無料枠は標準ディスク30GBまで |
| ネットワークタグ | http-server | ファイアウォールルールの適用先 |
| 起動スクリプト | setup.sh | nginxの導入とページ作成を自動化 |

!!! warning "e2-microの無料枠は1台分"

    無料枠は、e2-micro 1台を1か月動かす分の時間です。前回の web-server が動いたままだと2台分の時間を使い、月の途中で無料分を使い切ります。先に[前回のチュートリアル](tutorial.md)のステップ7で削除するか、停止しておいてください。

## ステップ0：事前準備

[Compute Engineのチュートリアル](tutorial.md)のステップ0〜1と同じです。練習用プロジェクトと予算アラートを用意し、Compute Engine APIを有効にします。前のチュートリアルのプロジェクトを、そのまま使ってかまいません。以降のコマンドはすべて**Cloud Shell**で実行します。

```bash
# 操作対象のプロジェクトを設定（PROJECT_IDは自分のものに置き換える）
gcloud config set project PROJECT_ID

# Compute Engine APIを有効化（前回有効にしていれば不要）
gcloud services enable compute.googleapis.com
```

## ステップ1：起動スクリプトを書く

Cloud Shellで `nano setup.sh` を実行し、次の内容を貼り付けます。Ctrl+O → Enterで保存し、Ctrl+Xで閉じます。

```bash
#!/bin/bash
# 起動のたびに実行されるので、何度動いても同じ結果になるように書く

# nginxが入っていなければインストール（2回目以降の起動ではスキップ）
# 初回起動直後は自動更新がaptを使っていることがあるので、最大120秒待つ
if ! command -v nginx > /dev/null 2>&1; then
  apt-get -o DPkg::Lock::Timeout=120 update
  apt-get -o DPkg::Lock::Timeout=120 install -y nginx
fi

# メタデータサーバーから、VM名とゾーンを取り出す
MD=http://metadata.google.internal/computeMetadata/v1/instance
NAME=$(curl -s -H "Metadata-Flavor: Google" "$MD/name")
ZONE=$(curl -s -H "Metadata-Flavor: Google" "$MD/zone" | awk -F/ '{print $NF}')

# トップページを毎回まるごと書き直す
cat > /var/www/html/index.html <<EOF
<h1>Hello from ${NAME} (${ZONE})!</h1>
<p>Last run: $(date)</p>
EOF
```

| 部分 | 意味 |
| --- | --- |
| `#!/bin/bash` | bashで実行する指定。1行目に書く |
| `command -v nginx` | nginxが入っているかを調べる。入っていればインストールを飛ばす |
| `-o DPkg::Lock::Timeout=120` | ほかの処理がaptを使っている間、最大120秒待つ |
| `metadata.google.internal` | VMの中からだけ使える**メタデータサーバー**。VM自身の情報を返す |
| `Metadata-Flavor: Google` | メタデータサーバーへの問い合わせに必須のヘッダー。ないと拒否される |
| `$MD/zone` | `projects/番号/zones/us-central1-a` の形で返るので、最後の部分だけ取り出す |
| `Last run` | スクリプトが最後に動いた時刻。再実行されたことを確かめるのに使う |

起動スクリプトはrootで実行されるので、`sudo` は要りません。VM名とゾーンはスクリプトに書いていません。どのVMで動いても、そのVMの情報が自動で入ります。

!!! tip "メタデータに直接渡せるのは256KBまで"

    `startup-script` キーに入れられるのは256KBまでです。それより大きいスクリプトは、Cloud Storageに置いて `startup-script-url` キーで場所を指定します。

!!! danger "パスワードやAPIキーをスクリプトに書かない"

    メタデータは、プロジェクトでVMを閲覧できる人や、VMの中のプログラムから読めます。秘密情報はスクリプトに書かず、Secret Managerに置いて実行時に取り出します。考え方は[セキュリティの基本](security.md#secrets)を見てください。

## ステップ2：HTTPのファイアウォールルールを確認する

前回のチュートリアルで作ったルールが残っていれば、そのまま使えます。まず一覧を見ます。

```bash
gcloud compute firewall-rules list
```

| 一覧の状態 | すること |
| --- | --- |
| `allow-http` がある（前回CLIで作成） | 何もしない |
| `default-allow-http` がある（前回GUIで作成） | 何もしない |
| どちらもない | 次のコマンドで作る |

```bash
gcloud compute firewall-rules create allow-http \
  --network=default \
  --direction=INGRESS \
  --allow=tcp:80 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=http-server
```

どちらのルールも、`http-server` タグの付いたVMのポート80を開けます。すでにあるのに作ろうとすると「already exists」と出ますが、害はありません。

## ステップ3：起動スクリプト付きでVMを作る

前回のコマンドに、最後の1行を足しただけです。

```bash
gcloud compute instances create web-auto \
  --zone=us-central1-a \
  --machine-type=e2-micro \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=10GB \
  --boot-disk-type=pd-standard \
  --tags=http-server \
  --metadata-from-file=startup-script=setup.sh
```

`--metadata-from-file=startup-script=setup.sh` は「手元の setup.sh の中身を、メタデータの `startup-script` キーに入れる」という意味です。`=` が2つ並ぶので、書き間違いに注意してください。

## ステップ4：動作を確認する

VMの作成が終わっても、起動スクリプトはまだ実行中のことがあります。nginxのインストールがあるので、終わるまで1〜2分ほどかかることがあります。少し待ってから確かめます。

```bash
EXTERNAL_IP=$(gcloud compute instances describe web-auto \
  --zone=us-central1-a \
  --format='get(networkInterfaces[0].accessConfigs[0].natIP)')
echo "http://${EXTERNAL_IP}"
curl "http://${EXTERNAL_IP}"
```

`Hello from web-auto (us-central1-a)!` と表示されれば成功です。SSHで一度も入らずに、Webサーバーができました。ブラウザでは **http://** で開きます。

## ステップ5：実行ログを見る

うまく動かないときは、起動スクリプトのログを見ます。見る場所は2つです。

| 見る場所 | 方法 | 向いている場面 |
| --- | --- | --- |
| シリアルポート1の出力 | VMの外から `get-serial-port-output` | SSHできないとき。起動の様子を丸ごと見たいとき |
| journal（システムログ） | VMの中で `journalctl` | SSHできるとき。起動スクリプトの行だけ見たいとき |

**VMの外から**：シリアルポート出力には、OSの起動メッセージ全体が流れます。起動スクリプトの行は `google_metadata_script_runner` という名前で出るので、grepで絞り込みます。

```bash
gcloud compute instances get-serial-port-output web-auto \
  --zone=us-central1-a | grep google_metadata_script_runner
```

**VMの中から**：

```bash
gcloud compute ssh web-auto --zone=us-central1-a
# default-allow-ssh を消してIAP経由にした場合は --tunnel-through-iap を付ける（以下同じ）

# 起動スクリプトを実行するサービスのログを表示
sudo journalctl -u google-startup-scripts.service
```

apt-getの出力などが並びます。スクリプトの途中でエラーが出ていれば、ここに表示されます。

## ステップ6：再実行の仕組みを確かめる

起動スクリプトは、**VMが起動するたびに毎回**実行されます。最初の1回だけではありません。ステップ5でSSHしたまま、スクリプトを手動でもう一度動かしてみます。SSHを抜けていたら、先に `gcloud compute ssh web-auto --zone=us-central1-a` で接続し直してください（IAP経由なら `--tunnel-through-iap` を付ける）。

```bash
# 起動スクリプトを再実行（再起動しなくてよい）
sudo google_metadata_script_runner startup

# ページを確認。Last run の時刻が新しくなっている
curl http://localhost
```

nginxはもう入っているので、インストールは飛ばされます。ページだけが書き直され、`Last run` の時刻が変わります。確認したら `exit` でSSHを抜けます。

!!! warning "何度実行しても壊れないように書く"

    再起動のたびに同じスクリプトがもう一度動きます。たとえば `echo ... >> ファイル` で追記すると、起動のたびに行が増えていきます。「入っていなければ入れる」「ファイルは毎回まるごと書き直す」のように、何回実行しても同じ結果になる（**冪等**な）書き方にしておきます。

## ステップ7：スクリプトを差し替える

起動スクリプトは、VMを作り直さなくても差し替えられます。手元の setup.sh で、`<h1>` の行を次のように書き換えます。

```html
<h1>Updated! ${NAME} (${ZONE})</h1>
```

書き換えたら、メタデータを更新して、VMの中で再実行します。

```bash
# メタデータの startup-script を新しい setup.sh で上書き
gcloud compute instances add-metadata web-auto \
  --zone=us-central1-a \
  --metadata-from-file=startup-script=setup.sh

# 再起動せずに、VMの中で新しいスクリプトを実行
# IAP経由なら --tunnel-through-iap も付ける
gcloud compute ssh web-auto --zone=us-central1-a \
  --command='sudo google_metadata_script_runner startup'

curl "http://${EXTERNAL_IP}"
```

!!! tip "`http://` しか表示されないとき"

    Cloud Shellを開き直すと、ステップ4で入れた変数 `EXTERNAL_IP` は消えています。ステップ4の `EXTERNAL_IP=$(...)` の行をもう一度実行してから、`curl` を試してください。

`Updated!` と表示されれば成功です。メタデータを更新しただけでは、動いているVMの中身は変わりません。次の起動か、手動での再実行で反映されます。

## ステップ8：片付ける

```bash
# VMを削除（ブートディスクも既定で一緒に消える）
gcloud compute instances delete web-auto --zone=us-central1-a

# ファイアウォールルールを削除（ほかに使わなければ）
gcloud compute firewall-rules delete allow-http
```

GUIで作った `default-allow-http` を使った場合は、`allow-http` の代わりにその名前を指定します。プロジェクトごと消す場合は、[Compute Engineのチュートリアル](tutorial.md)のステップ7と同じです。

## よくあるつまずき { #troubleshooting }

| 症状 | よくある原因 | 対処 |
| --- | --- | --- |
| curlがつながらない（作成直後） | 起動スクリプトがまだ実行中 | 1〜2分待ってから再度試す |
| curlがつながらない（待っても） | ファイアウォールルールがない、またはタグがずれている | ステップ2の一覧と、VMの `--tags=http-server` を確認する |
| nginxの初期ページが表示される | スクリプトが途中で失敗し、index.htmlが書かれていない | ステップ5のログでエラーを探す |
| ログに何も出ない | `--metadata-from-file` のキー名を間違えた | `startup-script` と正確に書く。`gcloud compute instances describe web-auto --zone=us-central1-a` でmetadataを確認する |
| 1行目のエラーで動かない | Windowsで作ったファイルで改行コードがCRLFになっている | Cloud Shellのnanoやエディタで作り直す |
| 再起動のたびにファイルの行が増える | `>>` で追記している | 毎回まるごと書き直す形にする |

次は、同じページをコンテナとして動かす[チュートリアル：Cloud Run](tutorial-cloud-run.md)に進みましょう。VMとの違いがよくわかります。
