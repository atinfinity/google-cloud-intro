# VPCネットワーク

**VPC（Virtual Private Cloud）ネットワーク**は、プロジェクトの中に作る仮想のネットワークです。Compute EngineのVMは、必ずどこかのVPCネットワークにつながります。どの通信を通すかは、VPCに付けた**ファイアウォールルール**で決めます。

VMのIPアドレスや、`default` ネットワークに最初から入っているルールは、[Compute Engineの解説](compute-engine.md#network)にまとめています。このページでは、その背後にある仕組みを説明します。

## VPCはグローバル、サブネットはリージョン

VPCネットワーク自体は、特定のリージョンに属さない**グローバル**なリソースです。その中に、リージョンごとの**サブネット**（IPアドレスの範囲）を作ります。

<figure markdown="span">
  ![1つのVPCの中に、us-central1とasia-northeast1のサブネットがあり、それぞれのVMが内部IPで通信する](images/vpc-structure.png){ .diagram }
  <figcaption>VPCは全リージョンにまたがる1つのリソース、サブネットはリージョンごと</figcaption>
</figure>

| リソース | 範囲 | ポイント |
| --- | --- | --- |
| VPCネットワーク | グローバル | ファイアウォールルールとルートも、VPC単位で持つ |
| サブネット | リージョン | 同じリージョンなら、どのゾーンのVMでも使える |
| VM | ゾーン | 自分のゾーンがあるリージョンのサブネットから、内部IPを受け取る |

同じVPCの中なら、リージョンが違っても内部IPで直接通信できます。ただし、ファイアウォールで許可されている必要があります。

!!! tip "サブネットの範囲は重ねない"

    1つのVPCの中で、サブネットのIPアドレス範囲は重複できません。また、各サブネットには、VMに使えないアドレスが4つあります。

## 自動モードとカスタムモード

VPCネットワークには、サブネットの作り方で2つのモードがあります。

| | 自動モード | カスタムモード |
| --- | --- | --- |
| サブネット | 全リージョンに1つずつ自動で作られる | 自分で、必要なリージョンにだけ作る |
| IPアドレス範囲 | `10.128.0.0/9` の中から決まった範囲 | 自分で決める |
| 新しいリージョンができたとき | サブネットが自動で増える | 何も起きない |
| 向いている用途 | 練習、お試し | 本番、他のネットワークとつなぐ環境 |

新しいプロジェクトには、最初から **`default` ネットワーク**があります（組織のポリシーで作られない設定になっている場合を除きます）。これは自動モードのVPCに、いくつかの許可ルールを足したものです。練習ではそのまま使えます。

本番では、Googleも**カスタムモード**を勧めています。理由は次のとおりです。

- 自動モードのVPCはどれも同じIP範囲を使うので、**自動モード同士はVPCネットワークピアリングやCloud VPNでつなげない**
- `10.128.0.0/9` はよく使われるプライベートアドレスの一部なので、社内ネットワークなどと**範囲がぶつかりやすい**
- 使わないリージョンにもサブネットができ、ネットワーク設計の見通しが悪くなる

!!! warning "カスタムから自動には戻せない"

    自動モードのVPCは、あとからカスタムモードに切り替えられます。ただし一方通行で、カスタムモードを自動モードに戻すことはできません。

!!! danger "新しいVPCには許可ルールが1つもない"

    自分で作ったVPCには、`default` のような許可ルールがありません。暗黙の動作で上りはすべて拒否されるので、VM同士の通信もSSHも、必要なものを自分で許可します。

## ファイアウォールルール

ファイアウォールルールは、VPCごとに作ります。設定はVPC単位ですが、実際のチェックは**VMごと**に行われます。そのため、同じVPC内のVM同士の通信もルールの対象です。

`default` ネットワークに最初から入っている許可ルール（`default-allow-ssh` など）の一覧は、[Compute Engineの解説のファイアウォール](compute-engine.md#firewall)にあります。どれも優先度は65534です。

### ルールの部品

| 部品 | 内容 | 既定値・注意点 |
| --- | --- | --- |
| 向き | 上り（ingress：VMに入る）か下り（egress：VMから出る） | 1つのルールはどちらか一方だけ |
| 優先度 | 0〜65535の整数。**小さいほど優先** | 作成時の既定は1000 |
| 動作 | 許可（allow）か拒否（deny） | |
| 適用先 | ルールを適用するVM | 省略すると、VPC内のすべてのVM |
| 送信元／送信先 | 上りなら送信元、下りなら送信先 | 上りで送信元を省略すると `0.0.0.0/0`（すべてのIPv4） |
| プロトコルとポート | 例：`tcp:22`、`tcp:80,443`、`icmp` | すべてを対象にするときは `all` |

ルールは**ステートフル**です。許可した通信の戻りパケットは、反対向きのルールがなくても自動で通ります。

### 評価の順番 { #firewall-order }

1つの通信に対して、ルールは次の順で調べられます。

<figure markdown="span">
  ![適用先と向きでルールを絞り、優先度の数字が小さい順に調べ、最初に当てはまったルールで許可か拒否が決まる。どれにも当てはまらなければ、上りは拒否、下りは許可](images/vpc-firewall-eval.png){ .diagram }
  <figcaption>最初に当てはまったルールで決まる。どれにも当てはまらなければ暗黙の動作</figcaption>
</figure>

1. そのVMが適用先で、向きが合うルールだけを残します。
2. 優先度の数字が小さいものから順に調べ、**最初に当てはまったルール**の動作（許可か拒否）で決まります。それより後のルールは見ません。
3. どのルールにも当てはまらなければ、**暗黙の動作**になります。上り（VMに入る通信）は**拒否**、下り（VMから出る通信）は**許可**です。

同じ優先度の許可ルールと拒否ルールが両方当てはまったときは、**拒否が勝ちます**。

優先度の順番を使うと、「優先度1000ですべて拒否し、特定の送信元だけ優先度900で許可する」のような組み方ができます。

!!! tip "暗黙の動作を変えたいとき"

    暗黙の動作は、どのルールにも当てはまらなかったときの最後の決まりです。上りを開けたいときは許可ルールを、下りを絞りたいときは拒否ルールを、自分で追加します。

### 適用先の指定：ネットワークタグかサービスアカウントか

ルールを一部のVMだけに適用するには、次のどちらかで指定します。

| 方法 | 指定の仕方 | 向いている場面 |
| --- | --- | --- |
| ネットワークタグ | VMに付けた文字列（例：`http-server`） | 練習や小さな構成。VMを動かしたまま付け外しできる |
| サービスアカウント | VMに割り当てたサービスアカウント | 本番。変更にはVMの停止が必要で、誤って付け替えにくい |

ネットワークタグは、VMを編集できる人なら誰でも付けられます。そのため、意図しないVMにルールが適用されることがあります。Googleは、許可ルールを特定のVMに絞るときはサービスアカウントで指定することを勧めています。

!!! warning "タグとサービスアカウントは混ぜられない"

    1つのルールの中で、適用先にネットワークタグとサービスアカウントを同時に指定することはできません。

### 送信元の指定

上りのルールでは、送信元を次の方法で指定します。

- **IPアドレス範囲**：`203.0.113.0/24` のようなCIDR表記。インターネット全体は `0.0.0.0/0`
- **ネットワークタグ**／**サービスアカウント**：同じVPC内の、そのタグやサービスアカウントを持つVMから来た通信

SSHのように管理用のポートを開けるときは、`0.0.0.0/0` ではなく、自分のIPアドレスや後述のIAPの範囲に絞るのが基本です。

## 外部IPを持たないVM { #private-vm }

VMに外部IPを付けなければ、インターネットから直接届く道がなくなり、安全になります。その代わり、外への通信とSSHの入口を別に用意します。

<figure markdown="span">
  ![自分のPCからIAPを経由してVMにSSHし、VMはCloud NATでインターネットへ、限定公開のGoogleアクセスでGoogle APIへ出ていく](images/vpc-private-vm.png){ .diagram }
  <figcaption>外部IPなしのVMは、IAPで入り、Cloud NATで出る</figcaption>
</figure>

| やりたいこと | 使う仕組み | ポイント |
| --- | --- | --- |
| VMからインターネットへ出る（`apt update` など） | **Cloud NAT** | リージョンごとに、Cloud Router上にNATゲートウェイを作る。外から始まる接続は通さない |
| 自分のPCからVMにSSHする | **IAP（Identity-Aware Proxy）のTCP転送** | IAMで本人を確認してから、VMの内部IPへ中継する |
| VMからCloud StorageなどのGoogle APIを使う | **限定公開のGoogleアクセス** | サブネットごとの設定。NATがなくてもGoogle APIに届く |

!!! warning "Cloud NATは有料"

    Cloud NATは、ゲートウェイを使うVMの台数に応じた時間料金、NATが使う外部IPアドレスの時間料金、通過したデータ量に応じた料金がかかります。練習が終わったら削除してください。料金は[ネットワークの料金](https://cloud.google.com/vpc/network-pricing)を確認してください。

### IAPでSSHする { #iapssh }

IAPのTCP転送を使うと、外部IPのないVMにもSSHできます。外部IPのあるVMでも使えるので、`default-allow-ssh` を消したあとのSSHの入口にもなります。

`default` ネットワークの `default-allow-ssh` は、インターネットのどこからでもSSHを受け付けます。Googleも、外部IPのあるVMがこのルールでSSHを受け付ける状態は推奨していません。次の順でIAP経由に切り替えます。

1. IAPが使う送信元範囲 **`35.235.240.0/20`** からの `tcp:22` を許可するファイアウォールルールを作る
2. SSHする人に、**IAP で保護されたトンネル ユーザー**（`roles/iap.tunnelResourceAccessor`）のロールを付ける。自分で作ったプロジェクトのオーナーなら、すでに権限を持っている
3. `--tunnel-through-iap` を付けてSSHできることを確かめてから、`default-allow-ssh` を削除する

```bash
# 1. IAPからのSSHだけを許可するルール（defaultネットワークの場合）
gcloud compute firewall-rules create allow-ssh-from-iap \
  --network=default \
  --direction=INGRESS \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=35.235.240.0/20

# 3. IAP経由でSSHできることを確かめる
gcloud compute ssh web-server --zone=us-central1-a --tunnel-through-iap

# 3.（続き）確かめられたら、どこからでもSSHできるルールを削除する
gcloud compute firewall-rules delete default-allow-ssh
```

!!! warning "削除したあとは `--tunnel-through-iap` を付ける"

    `default-allow-ssh` を消すと、外部IPのあるVMに `gcloud compute ssh` をフラグなしで実行しても、つながらなくなります。以後は、チュートリアルのSSHコマンドにも `--tunnel-through-iap` を付けてください。手順1のルールを作る前に削除すると、どちらの方法でもSSHできなくなります。

## よく使うコマンド

```bash
# VPCネットワークの一覧
gcloud compute networks list

# サブネットの一覧（ネットワークで絞る）
gcloud compute networks subnets list --network=default

# ファイアウォールルールを、優先度順に見やすい表で表示する
gcloud compute firewall-rules list --filter="network=default" \
  --sort-by=priority \
  --format="table(
    name,
    direction,
    priority,
    sourceRanges.list():label=SRC_RANGES,
    allowed[].map().firewall_rule().list():label=ALLOW,
    denied[].map().firewall_rule().list():label=DENY,
    targetTags.list():label=TARGET_TAGS
  )"

# カスタムモードのVPCと、サブネットを作る
gcloud compute networks create my-vpc --subnet-mode=custom
gcloud compute networks subnets create my-subnet \
  --network=my-vpc --region=us-central1 --range=10.0.1.0/24

# サブネットで限定公開のGoogleアクセスをオンにする
gcloud compute networks subnets update my-subnet \
  --region=us-central1 --enable-private-ip-google-access
```
