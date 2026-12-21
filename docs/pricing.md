# 料金と無料枠

個人のGoogleアカウントでも、このサイトのチュートリアルは、無料トライアルのクレジットの範囲で実施できます（常時無料枠だけで動かすと、VMの外部IPなどに少額の料金がかかります）。ただし登録時には、本人確認用のクレジットカードなどが必要です。カードを登録せずに始めたい場合は、[BigQueryサンドボックス](tutorial-bigquery-sandbox.md)から試せます。無料の仕組みは次の2つで、並行して使えます。

| 仕組み | 内容 | 期間 | 注意点 |
| --- | --- | --- | --- |
| **無料トライアル** | $300分のクレジット | 登録から90日 | 延長・一時停止は不可。GPU追加やWindows ServerのVMは不可 |
| **常時無料枠（Free Tier）** | 20以上のサービスに毎月の無料使用量 | 無期限 | 上限を超えた分は課金対象 |

無料トライアル中は請求が発生しません。自分で「有料アカウントへのアップグレード」をしない限り、90日経過か$300を使い切った時点でリソースが止まるだけです。詳細は[公式の無料プログラムの説明](https://docs.cloud.google.com/free)を参照してください。

## サービスごとの常時無料枠

チュートリアルで使うサービスの常時無料枠を、ひとまとめにしました。詳しい条件は、各サービスのページを見てください。

| サービス | 毎月の無料の範囲（主なもの） | 詳しく |
| --- | --- | --- |
| Compute Engine | e2-micro 1台分、標準永続ディスク30GB（米国の3リージョン） | [次の節](#compute-engine-free) |
| Cloud Run | 180,000 vCPU秒、360,000 GiB秒、200万リクエスト（リクエストベースの課金） | [Cloud Runの料金](cloud-run.md#pricing) |
| GKE | クラスタ管理手数料のクレジット74.40ドル（Autopilotかゾーンクラスタ1つ分）。PodやノードのCPU・メモリは対象外 | [GKEの料金](gke.md#pricing) |
| Cloud Storage | Standardクラス5GB（us-west1 / us-central1 / us-east1） | [Cloud Storageの料金](cloud-storage.md#pricing) |
| Secret Manager | 有効なシークレットバージョン6個、アクセス操作1万回 | [セキュリティの基本](security.md#secrets) |
| BigQuery | クエリ1TiB、保存10GiB。クレジットカードなしで試せる[サンドボックス](tutorial-bigquery-sandbox.md)もある | [BigQueryの料金](bigquery.md#pricing) |
| Pub/Sub | 送受信したデータ10GiB（請求先アカウントごと） | [Pub/SubとCloud Run functionsの料金](pubsub-functions.md#pricing) |
| Cloud Run functions | Cloud Runと共通の無料枠。Cloud StorageやPub/Subからのイベントは、Eventarcの料金がかからない | [Pub/SubとCloud Run functionsの料金](pubsub-functions.md#pricing) |
| Cloud Logging | ログの取り込み50GiB（プロジェクトごと）。保持30日まで追加料金なし | [Cloud Loggingの料金](logging-monitoring.md#pricing) |
| Cloud SQL | **常時無料枠なし**。作った時点から課金される | [Cloud SQLの料金](cloud-sql.md#pricing) |

## Compute Engineの常時無料枠（チュートリアルで使う） { #compute-engine-free }

[公式ドキュメント](https://docs.cloud.google.com/free/docs/free-cloud-features)によると、毎月次の範囲が無料です。

| 項目 | 無料の条件 |
| --- | --- |
| マシンタイプ | **e2-micro** を月間の総時間分（常時1台分） |
| リージョン | **us-west1（オレゴン）/ us-central1（アイオワ）/ us-east1（サウスカロライナ）** のいずれか |
| ディスク | **標準永続ディスク**、30GBまで |
| 通信 | 北米からの下り通信 1GB（中国・豪州向けを除く） |
| 外部IP | 無料枠の一覧には含まれていない（下の「うっかり課金」を参照） |

この条件は「1台ごと」ではなく「時間の合計」で数えます。e2-microを2台同時に動かすと、月の半ばで無料分を使い切ります。

## うっかり課金のよくある原因

- **リージョン違い**：東京や大阪のe2-microは無料枠の対象外です。
- **ディスクの種類**：コンソールの既定値は「バランス永続ディスク」で、無料枠の対象外です。必ず「標準永続ディスク」に変更します。
- **マシンタイプ**：既定値のe2-mediumなどは有料です。
- **外部IP**：常時無料枠の一覧に、外部IPアドレスは入っていません。[ネットワークの料金](https://cloud.google.com/vpc/network-pricing)では、VMで使っている外部IPv4アドレスは1時間あたり0.005ドルで、無料なのは月1時間分です。外部IPを付けたVMを動かし続けると、少額の料金がかかることがあります。請求レポートで確かめてください。
- **消し忘れ**：VMを削除しても、予約した静的IPやスナップショットは残り、課金が続きます。
- **バケットの場所**：`gcloud storage buckets create` で `--location` を省略すると、マルチリージョンの `us` に作られ、無料枠の対象外です（[Cloud Storageの場所](cloud-storage.md#location)）。
- **コンテナイメージ**：Cloud Runにソースからデプロイすると、イメージがArtifact Registryに残ります。無料枠は0.5GBまでで、サービスを消してもイメージは消えません。
- **GKE**：クラスタがある限り、アクセスがなくてもPodとロードバランサの料金がかかります。ServiceをLoadBalancerにした場合は、**Serviceを消してからクラスタを消します**。先にクラスタを消すと、ロードバランサの転送ルールが残ることがあります（[GKEの片付け](gke.md#cleanup)）。
- **Cloud SQL**：使っていなくても、インスタンスがある限り課金されます。停止してもストレージ料金は続くので、練習が終わったら削除します（[Cloud SQLの片付け](cloud-sql.md#cleanup)）。
- **論理削除**：Cloud Storageで消したオブジェクトは、論理削除の期間（既定7日）残り、その間も保管料金がかかります。

!!! note "情報の時点"

    このページの無料枠と料金は、2026年11月時点の公式ドキュメントに基づいています。変わることがあるので、使う前に[公式の無料プログラムの説明](https://docs.cloud.google.com/free)で確認してください。

## 最初に「予算アラート」を設定する { #budget-alert }

課金の不安を消すには、何かを作る前に**予算アラート**を設定します。コンソールで **お支払い → 予算とアラート → 予算を作成** と進み、次のように設定します。

1. 対象：練習用プロジェクト
2. 金額：少額（例：月500円）
3. しきい値：既定の50%・90%・100%のままでOK
4. 通知：請求先アカウントの管理者にメールで届く（既定）

注意点が1つあります。予算アラートは[通知するだけで、利用を自動で止めるものではありません](https://cloud.google.com/blog/topics/developers-practitioners/protect-your-google-cloud-spending-budgets)。メールが届いたら、自分でリソースを確認して削除します。
