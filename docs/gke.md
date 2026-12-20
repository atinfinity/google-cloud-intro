# GKE（Kubernetes）

**GKE**（Google Kubernetes Engine）は、**Kubernetes**をGoogleが管理してくれるサービスです。Kubernetesは、たくさんのコンテナを複数のマシンに配置し、落ちたら作り直し、負荷に合わせて数を増減させる仕組みです。もとはGoogleの社内技術から生まれ、今はオープンソースとして広く使われています。

コンテナを1つ動かすだけなら、まず[Cloud Run](cloud-run.md)で十分です。GKEは、Cloud Runでは足りなくなったとき、またはKubernetesを使うと決まっているときに選ぶ「次の段階」です。

## Kubernetesの登場人物 { #objects }

Kubernetesでは、「Podを3つ動かしておく」「この入口からPodにつなぐ」のように**目標の状態**を宣言します。あとはKubernetesが、その状態を保つように動き続けます。

<figure markdown="span">
  ![kubectlがコントロールプレーンに命令し、DeploymentがノードのうえでPodを決めた数だけ保ち、LoadBalancer型のServiceが利用者からのリクエストをPodに振り分ける](images/gke-objects.png){ .diagram }
  <figcaption>クラスタの中で、DeploymentがPodの数を保ち、Serviceが入口になる</figcaption>
</figure>

| 名前 | 何か | ポイント |
| --- | --- | --- |
| **クラスタ** | Kubernetesの環境1つ分 | コントロールプレーンとノードのまとまり。GKEではクラスタ単位で作り、課金される |
| **コントロールプレーン** | クラスタの頭脳 | 命令を受け付け、Podをどのノードに置くかを決める。GKEではGoogleが管理する |
| **ノード** | コンテナを実際に動かすマシン | 中身はCompute EngineのVM。Autopilotでは、作成や更新をGoogleが行う |
| **Pod** | 動かす単位のいちばん小さいもの | 1個以上のコンテナの組。止まると消えて、別のPodに置き換わる |
| **Deployment** | Podの数と中身を保つ係 | 「このイメージのPodを2つ」と決めると、足りない分を作る。イメージを変えると、順に入れ替える |
| **Service** | Podへの入口 | Podは入れ替わるので、固定の入口を用意する。`type: LoadBalancer` にすると、インターネットから届く外部IPが付く |

これらは**kubectl**（キューブコントロール）というコマンドで操作します。`kubectl` はコントロールプレーンに命令を送るだけで、ノードに直接ログインはしません。

## AutopilotとStandard { #modes }

GKEのクラスタには、2つのモードがあります。初めてなら**Autopilot**がおすすめです。

| | Autopilot | Standard |
| --- | --- | --- |
| ノードの管理 | Googleが行う。マシンの種類や台数を考えなくてよい | 自分で**ノードプール**（同じ設定のノードの組）を作り、マシンの種類と台数を決める |
| 課金の単位 | Podが要求（リクエスト）したCPU・メモリ・ディスク | ノード（Compute EngineのVM）が動いている時間 |
| 自由度 | 低め。ノードへのSSHや一部の設定はできない | 高い。ノードのOSや特殊なマシン（GPUなど）を細かく選べる |
| 向いている人 | Kubernetesは使いたいが、マシンの管理はしたくない | ノードの構成まで自分で最適化したい |

どちらのモードでも、後述の**クラスタ管理手数料**がかかります。

## Cloud Run・Compute Engineとの使い分け { #choose }

3つとも「アプリを動かす」サービスですが、自分で管理する範囲が違います。

<figure markdown="span">
  ![Compute Engine、GKE Standard、GKE Autopilot、Cloud Runの4つで、アプリ・Kubernetesの構成・スケーリング・ノードとOS・コントロールプレーン・設備を誰が管理するかと、主な課金の単位を比べた図](images/gke-compare.png){ .diagram }
  <figcaption>左ほど自分で管理する範囲が広く、右ほどGoogleに任せられる</figcaption>
</figure>

| こんなとき | 選ぶもの |
| --- | --- |
| HTTPで応答するWebアプリやAPIを、手間をかけずに公開したい | [Cloud Run](cloud-run.md) |
| アクセスがない時間は料金を0にしたい | [Cloud Run](cloud-run.md) |
| たくさんのサービス（マイクロサービス）を、同じ仕組みでまとめて運用したい | GKE |
| HTTP以外の常駐プロセスや、Kubernetesのエコシステム（Helmなど）を使いたい | GKE |
| すでにKubernetesで動いているものを移したい、ほかのクラウドと同じ仕組みで動かしたい | GKE |
| OSの設定を自由に変えたい、既存のサーバーを構成を変えずに移したい | [Compute Engine](compute-engine.md) |

迷ったらCloud Runから始め、足りなくなったらGKEを検討する、という順番で十分です。GKEはクラスタがある限り料金がかかり、覚えることも多いからです。

## 料金と無料枠 { #pricing }

[公式の料金ページ](https://cloud.google.com/kubernetes-engine/pricing)によると、GKEの料金は次の組み合わせです。

| 項目 | 料金 | ポイント |
| --- | --- | --- |
| **クラスタ管理手数料** | 1クラスタあたり**1時間0.10ドル**（1秒単位） | モードや大きさに関係なく、クラスタがある限りかかる。Podが0個でもかかる |
| Autopilotのリソース | Podが要求したCPU・メモリ・一時ストレージの量 × 時間（1秒単位、最低時間なし） | us-central1では、1 vCPUが1時間0.0445ドル、メモリ1GiBが1時間約0.0049ドル |
| Standardのノード | ノードのVMの料金（Compute Engineと同じ） | Podが少なくても、ノードが動いている限りかかる |
| ロードバランサ | 転送ルールの時間と、処理したデータ量 | `type: LoadBalancer` のServiceを作るとかかる（[ハンズオン](#cost)で説明） |

### 無料枠：毎月74.40ドルのクレジット { #free-tier }

GKEの無料枠は、**請求先アカウントごとに毎月74.40ドル分のクレジット**です。これはクラスタ管理手数料のちょうど1か月分（0.10ドル × 744時間）で、**Autopilotクラスタかゾーンクラスタ（Standard）1つ分の管理手数料が無料**になる計算です。

- クレジットが使えるのは、Autopilotクラスタとゾーンクラスタの**管理手数料だけ**です。PodやノードのCPU・メモリの料金には使えません。
- 余った分は翌月に繰り越せません。
- クラスタを2つ同時に動かすと、2つ目の管理手数料はかかります。

つまり「クラスタは無料」ではなく、**クラスタの入れ物代が1つ分無料になるだけ**です。中で動かすPodの料金は別にかかります。

### Autopilotの課金単位と最小リソース { #autopilot-billing }

Autopilotでは、ノードの大きさではなく、**Podが要求したリソースの量**に課金されます。実行中のPodのほか、エラーで再起動を繰り返しているPodも課金されます。配置を待っているPodや、正常に終わったPodは課金されません。

Podに要求を書かないと、[既定値](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/autopilot-resource-requests)が使われます。小さく書いても、最小値より小さくはなりません。

| 項目 | 何も書かないときの既定値 | 最小値（バースト対応のクラスタ） |
| --- | --- | --- |
| CPU | 0.5 vCPU | 0.05 vCPU（50m） |
| メモリ | 2 GiB | 52 MiB |
| 一時ストレージ | 1 GiB | 10 MiB |

バーストに対応していない古いクラスタでは、最小値がCPU 0.25 vCPU・メモリ512 MiBになります。

!!! warning "消し忘れに注意"

    GKEは、Cloud Runと違って**アクセスがなくても料金がかかります**。Podが動いている限りリソースの料金が、クラスタがある限り管理手数料（2つ目以降のクラスタ）が、Serviceがある限りロードバランサの料金がかかり続けます。練習が終わったら、[片付け](#cleanup)まで必ず行ってください。

## 小さなハンズオン：nginxを公開する { #try }

Autopilotクラスタを1つ作り、nginxのコンテナを動かして、インターネットから見られるようにします。最後に、すべて削除します。所要時間は30分ほどで、多くはクラスタの作成と削除の待ち時間です。

| 項目 | 設定値 |
| --- | --- |
| クラスタ名 | hello-cluster（Autopilot） |
| リージョン | us-central1 |
| Deployment名 | hello-nginx |
| コンテナイメージ | `nginx:alpine` |
| Service | `type: LoadBalancer`、ポート80 |

### 料金の目安 { #cost }

1時間動かした場合の目安です（us-central1、2026年12月時点）。

| 項目 | 1時間あたり | 説明 |
| --- | --- | --- |
| クラスタ管理手数料 | 0.10ドル | ほかにクラスタがなければ、無料枠のクレジットで相殺される |
| Pod 1つ | 約0.032ドル | 要求を書かないので既定値（0.5 vCPU・2 GiB・一時ストレージ1 GiB）で課金される |
| ロードバランサの転送ルール | 0.025ドル | 最初の5つまでは、いくつあっても1時間0.025ドル。データ処理は1GiBあたり0.008ドルで、試す程度ならほぼ0 |
| 外部IPアドレス | 0ドル | 転送ルールに付いた外部IPは無料 |

1時間で、実際に払うのは**約0.06ドル**（無料枠のクレジットが使えない場合でも約0.16ドル）です。無料トライアルのクレジットの範囲で収まります。ただし、**片付けを忘れて1か月放置すると、Podとロードバランサだけで約42ドル**かかります。

### ステップ0：事前準備

[Compute Engineのチュートリアル](tutorial.md)のステップ0と同じです。練習用プロジェクトを作り、予算アラートを設定し、**Cloud Shell**を開きます。前のチュートリアルのプロジェクトをそのまま使ってかまいません。

Cloud Shellには、gcloud CLIと `kubectl` が最初から入っています。手元のPCで試す場合は、次の「手元のPCで使う場合」を見てください。

```bash
# 操作対象のプロジェクトを設定（PROJECT_IDは自分のものに置き換える）
gcloud config set project PROJECT_ID

# GKEのAPIを有効にする（有効になっていれば何も起きない）
gcloud services enable container.googleapis.com
```

!!! note "手元のPCで使う場合"

    手元のPCには、`kubectl` と、GKEへの認証に使う **gke-gcloud-auth-plugin** の2つを追加で入れます。プラグインがないと、`kubectl` がクラスタに接続できません。入れ方はgcloud CLIをどう入れたかで変わります（[一緒に入るツールと、あとから足すツール](gcloud-basics.md#components)）。

    ```bash
    # アーカイブ、Windowsのインストーラー、Homebrewで入れた場合
    gcloud components install kubectl gke-gcloud-auth-plugin

    # APT（Debian・Ubuntu）で入れた場合
    sudo apt-get install kubectl google-cloud-cli-gke-gcloud-auth-plugin
    ```

    yum（DNF）で入れた場合も、パッケージ名は同じです。入ったかどうかは `kubectl version --client` で確かめられます。

### ステップ1：Autopilotクラスタを作る

```bash
gcloud container clusters create-auto hello-cluster \
  --location=us-central1
```

数分かかります。終わると、クラスタの名前・場所・状態（`RUNNING`）が表示されます。この時点から、クラスタ管理手数料がかかり始めます。

### ステップ2：kubectlをクラスタにつなぐ

`kubectl` が、どのクラスタに命令を送るかを設定します。認証情報は、ホームディレクトリの `~/.kube/config` に書き込まれます。

```bash
gcloud container clusters get-credentials hello-cluster \
  --location=us-central1

# つながったか確かめる（エラーが出なければOK）
kubectl get namespaces
```

### ステップ3：nginxをデプロイする

Deploymentを作ると、Podが1つ作られます。

```bash
kubectl create deployment hello-nginx --image=nginx:alpine

# Podの様子を見る
kubectl get pods
```

最初は `STATUS` が `Pending` や `ContainerCreating` です。Autopilotが、Podを置くためのノードを用意しているので、数分待ってからもう一度 `kubectl get pods` を実行します。`Running` になれば起動しています。

### ステップ4：Serviceで公開する

`type: LoadBalancer` のServiceを作ると、Google Cloudに**ロードバランサ**（外部パススルー ネットワーク ロードバランサ）と、その入口になる**転送ルール**が作られます。ここから、転送ルールの料金がかかり始めます。

```bash
kubectl expose deployment hello-nginx --type=LoadBalancer --port=80

# 外部IPを確かめる
kubectl get service hello-nginx
```

`EXTERNAL-IP` が `<pending>` の間は、ロードバランサを準備中です。1〜2分待って、もう一度実行します。IPアドレスが表示されたら、ブラウザで `http://EXTERNAL-IP` を開くか、次のコマンドで確かめます。

```bash
curl http://EXTERNAL-IP
```

`Welcome to nginx!` を含むHTMLが返れば成功です。

Google Cloud側にも、転送ルールができていることを確かめておきます。

```bash
gcloud compute forwarding-rules list
```

### よくあるつまずき { #troubleshooting }

| 症状 | よくある原因 | 対処 |
| --- | --- | --- |
| `kubectl` で `gke-gcloud-auth-plugin` が見つからないというエラー | 手元のPCにプラグインが入っていない | 「手元のPCで使う場合」の手順で入れ、`get-credentials` をやり直す |
| `kubectl` がクラスタにつながらない | `get-credentials` をしていない、または別のプロジェクトを操作している | `gcloud config list` でプロジェクトを確かめ、ステップ2をやり直す |
| Podが `Pending` のまま | Autopilotがノードを用意している途中 | 数分待つ。`kubectl describe pod` で理由を見られる |
| Podが `ImagePullBackOff` | イメージ名の書き間違い | `kubectl get deployment hello-nginx -o yaml` でイメージ名を確かめる。この状態でもPodは課金される |
| `EXTERNAL-IP` が `<pending>` のまま | ロードバランサを作成中 | 数分待つ。`kubectl describe service hello-nginx` でイベントを見られる |

### 片付け { #cleanup }

**必ずServiceを先に消してから、クラスタを消します。** Serviceが作ったロードバランサは、クラスタの作成時にはなかったリソースです。そのため、クラスタを先に消すと、転送ルールなどが削除されずに残り、課金が続くことがあります。

```bash
# 1. Serviceを削除する（ロードバランサと転送ルールが消える）
kubectl delete service hello-nginx

# 2. 転送ルールが消えたことを確かめる（何も表示されなければOK）
gcloud compute forwarding-rules list
```

転送ルールがまだ表示される場合は、1〜2分待ってからもう一度確かめます。消えたのを確かめてから、クラスタを削除します。Deploymentやノードは、クラスタと一緒に消えます。

```bash
# 3. クラスタを削除する（確認に Y と答える。数分かかる）
gcloud container clusters delete hello-cluster \
  --location=us-central1

# 4. クラスタが消えたことを確かめる（何も表示されなければOK）
gcloud container clusters list
gcloud compute forwarding-rules list
```

!!! tip "あとから転送ルールが残っているのに気づいたら"

    クラスタを先に消してしまい、`gcloud compute forwarding-rules list` に転送ルールが残っている場合は、表示された名前とリージョンを指定して削除します。

    ```bash
    gcloud compute forwarding-rules delete RULE_NAME --region=us-central1
    ```

    確実に何も残さないなら、練習用プロジェクトごと削除する方法もあります（[セキュリティの基本の片付け](security.md#cleanup)）。

## あわせて読む

- [Cloud Run](cloud-run.md)：コンテナを1つ動かすなら、まずこちら
- [Compute Engine](compute-engine.md)：GKEのノードの中身はCompute EngineのVM
- [料金と無料枠](pricing.md)：予算アラートの設定
- [GKEの概要（公式）](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/kubernetes-engine-overview)

!!! note "情報の時点"

    このページの料金と無料枠は、2026年12月時点の公式ドキュメントに基づいています。
