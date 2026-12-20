# Compute Engine

**Compute Engine**は、Googleのデータセンターで仮想マシン（VM）を借りられるサービスです。OSから上を自分で自由に設定でき、手元のLinuxサーバーと同じ感覚で使えます。料金は、VMを動かした時間と、確保したディスクの容量で決まります。

手を動かして試したい場合は、[チュートリアル：Compute EngineでWebサーバーを公開する](tutorial.md)に進んでください。

## VMは部品の組み合わせ

VMを1台作るときは、次の部品を選んで組み合わせます。どの部品も、VMとは別のリソースとして料金や寿命を持ちます。

<figure markdown="span">
  ![VMインスタンスはマシンタイプ・ネットワークインターフェース・サービスアカウントを持ち、ブートディスクと追加ディスクがつながる](images/compute-anatomy.png){ .diagram }
  <figcaption>VMの構成要素：ディスクとIPは、VMとは別に課金される</figcaption>
</figure>

| 部品 | 何を決めるか | 作成後の変更 |
| --- | --- | --- |
| ゾーン | VMを置く場所。ディスクも同じゾーンに作る | できない（作り直しが必要） |
| マシンタイプ | vCPU数とメモリ量 | 停止すれば変えられる |
| イメージ | ブートディスクに入れるOS | できない（ディスクを作り直す） |
| ディスク | 種類と容量 | 容量は増やせるが、減らせない |
| ネットワーク | 内部IP・外部IP・ネットワークタグ | 外部IPやタグは変えられる |
| [サービスアカウント](iam.md#service-account) | VM上のプログラムが使うIDと権限。指定しないと[既定のサービスアカウント](iam.md#default-sa)が付く | 停止すれば変えられる |

## マシンタイプの選び方

マシンタイプの名前は、3つの部分に分けて読めます。

<figure markdown="span">
  ![e2-standard-2 は、シリーズ e2、メモリの比率 standard、vCPU数 2 を表す](images/compute-machine-type.png){ .diagram }
  <figcaption>e2-standard-2 は「E2シリーズ、標準のメモリ比率、2 vCPU」</figcaption>
</figure>

シリーズは用途別に、次のマシンファミリーに分かれています。

| マシンファミリー | 主なシリーズ | 向いている用途 |
| --- | --- | --- |
| 汎用 | E2、N4、N2、C4、C3 | Webサーバー、開発環境、一般的なアプリ。迷ったらここ |
| コンピューティング最適化 | C2、H3 | 計算が重い処理、HPC |
| メモリ最適化 | M3、M4 | 大きなインメモリデータベース |
| アクセラレータ最適化 | A3、G2 | GPUを使う機械学習や描画 |

汎用の中では、**E2**が一番安く、小さなサーバーや練習に向いています。E2には、物理コアを他のVMと分け合う**共有コア**のマシンタイプ（e2-micro、e2-small、e2-medium）もあります。性能が必要になったらN4やC4を検討します。

!!! tip "あとから変えられる"

    マシンタイプは、VMを停止すれば変更できます。まず小さめで作り、足りなければ上げるのが安全です。

## ディスク

VMのディスクは、VMとは別のリソースとしてネットワーク越しにつながります。VMを止めてもデータは残り、確保した容量の分だけ料金がかかります。

| 種類 | 指定名 | 特徴 |
| --- | --- | --- |
| 標準永続ディスク | `pd-standard` | 一番安いHDD相当。**常時無料枠（30GB）の対象** |
| バランス永続ディスク | `pd-balanced` | SSD。コンソールの既定値 |
| SSD永続ディスク | `pd-ssd` | 高速なSSD |
| Hyperdisk | `hyperdisk-balanced` など | 性能を容量と別に決められる新しい種類 |

新しいマシンシリーズ（C4やN4など）では永続ディスクが使えず、**Hyperdisk**を選びます。E2では永続ディスクを使います。

ディスクを守る・増やす仕組みが2つあります。

- **スナップショット**：ディスクのある時点の複製です。誤操作に備えたバックアップや、別のゾーンに同じディスクを作るときに使います。
- **イメージ**：ブートディスクから作るひな形です。設定済みのOSを、何台ものVMに配れます。

## ネットワーク { #network }

VMは、プロジェクトのVPCネットワークにつながります。最初から用意されている `default` ネットワークを使うのが手軽です。VPCやファイアウォールルールの仕組みは、[VPCネットワークの解説](vpc.md)で詳しく説明しています。

### IPアドレス

| 種類 | 届く範囲 | 料金・注意点 |
| --- | --- | --- |
| 内部IP | 同じVPCの中だけ | 無料 |
| エフェメラル外部IP | インターネット | VMに付いている間は課金（[無料枠](pricing.md)のe2-microを除く）。VMを停止して起動し直すと変わることがある |
| 静的外部IP | インターネット | 予約して固定する。VMを消しても残り、**使っていなくても課金** |

外から接続する必要がないVMには、外部IPを付けないのが安全です。外への通信やSSHの入口の用意の仕方は、[外部IPを持たないVM](vpc.md#private-vm)で説明しています。

### ファイアウォール { #firewall }

ファイアウォールには、どのルールにも当てはまらなかったときの**暗黙の動作**があります。**外から入る通信はすべて拒否**し、**中から出る通信はすべて許可**します（[評価の順番](vpc.md#firewall-order)）。そのうえで、`default` ネットワークには次の許可ルールが最初から入っています。

| ルール | 許可する通信 | 送信元 |
| --- | --- | --- |
| `default-allow-internal` | VPC内のすべての通信 | VPC内 |
| `default-allow-ssh` | SSH（tcp:22） | **インターネット全体** |
| `default-allow-rdp` | リモートデスクトップ（tcp:3389） | **インターネット全体** |
| `default-allow-icmp` | ping など | **インターネット全体** |

Webサーバーとして公開するときは、HTTP（tcp:80）を許可するルールを足します。適用先は**ネットワークタグ**で選びます。手順は[チュートリアルのステップ3](tutorial.md#3http)にあります。

!!! warning "SSHが世界中に開いている"

    `default-allow-ssh` は、インターネットのどこからでもSSHを受け付けます。練習が終わったらVMを消すか、[IAP経由のSSH](vpc.md#iapssh)に切り替えてこのルールを削除してください。

## VMの状態と料金

VMは「実行中」「停止」「一時停止」の状態を行き来します。状態によって、料金がかかる部分が変わります。

<figure markdown="span">
  ![実行中はvCPU・メモリ・ディスクに課金、停止中はディスクと静的IPだけ、一時停止中はメモリとディスクに課金](images/compute-lifecycle.png){ .diagram }
  <figcaption>停止してもディスクの料金は続く。止めっぱなしにせず、不要なら削除する</figcaption>
</figure>

vCPUとメモリの料金は1秒単位で、起動するたびに最低1分ぶんかかります。停止しても**ディスクと静的IPの料金は続く**ので、使い終わったVMは削除します。

## 料金を下げる仕組み

| 仕組み | 内容 | 向いている使い方 |
| --- | --- | --- |
| **常時無料枠** | e2-micro 1台分と標準永続ディスク30GBなどが毎月無料（[条件](pricing.md)） | 練習、小さな個人サーバー |
| **継続利用割引** | 1か月のうち長く動かすほど、自動で割引。申し込み不要 | N1・N2・N2D・C2などを常時動かす。**E2は対象外** |
| **確約利用割引** | 1年または3年の利用を約束して割り引く | 何年も動かし続けると決まっているサーバー |
| **Spot VM** | 余っている設備を、最大91%引きで使う。いつでも止められる可能性がある | 途中で止まってもやり直せるバッチ処理 |

!!! danger "Spot VMは突然止まる"

    Spot VMは、Google Cloudの都合でいつでも停止・削除されます。止まる前の通知は既定で約30秒しかないので、Webサーバーやデータベースのように止まると困る用途には使いません。

## よく使うコマンド

`--zone` を毎回書くのが面倒なら、[既定値を設定する](gcloud-basics.md#config)の方法で `compute/zone` を設定すると省略できます。

```bash
# VMの一覧
gcloud compute instances list

# 使えるマシンタイプを調べる（ゾーンとシリーズで絞る）
gcloud compute machine-types list --zones=us-central1-a --filter="name~^e2-"

# 停止・起動・一時停止・再開
gcloud compute instances stop web-server --zone=us-central1-a
gcloud compute instances start web-server --zone=us-central1-a
gcloud compute instances suspend web-server --zone=us-central1-a
gcloud compute instances resume web-server --zone=us-central1-a

# 停止中にマシンタイプを変える
gcloud compute instances set-machine-type web-server \
  --zone=us-central1-a --machine-type=e2-small

# ブートディスクのスナップショットを取る（ディスク名は既定でVM名と同じ）
gcloud compute disks snapshot web-server \
  --zone=us-central1-a --snapshot-names=web-server-snap

# 予約したまま使っていない静的IPがないか確かめる
gcloud compute addresses list
```

VMの作成・SSH接続・削除は、[チュートリアル](tutorial.md)で順に試せます。

## Cloud Runとの使い分け

同じ「アプリを動かす」サービスでも、Cloud Runはサーバーの管理をGoogleに任せるサービスです。

| | Compute Engine | Cloud Run |
| --- | --- | --- |
| 動かすもの | VM。OSから自分で管理 | コンテナ |
| OSの更新・パッチ | 自分で行う | Googleが行う |
| 料金 | 動かしている時間（アクセスがなくても） | リクエストを処理している時間が中心 |
| アクセスが増えたとき | 自分でVMを増やす（または自動スケーリングを設定） | 自動で増える |
| 向いているもの | 常駐するプロセス、特定のOSやソフトが必要なもの、既存サーバーの移行 | Webアプリ、API |

新しくWebアプリを作るならCloud Run、OSから自由に触りたい・既存のサーバーをそのまま移したいならCompute Engine、が目安です。
