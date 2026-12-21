# チュートリアル：BigQueryサンドボックス

クレジットカードを登録せずに、BigQueryでデータを集計します。Googleが公開しているデータにSQLを実行したあと、自分のCSVからテーブルを作り、最後に片付けます。所要時間は30分程度です。

使うのは**BigQueryサンドボックス**という仕組みです。請求先アカウントのないプロジェクトで使うので、**請求は発生しません**。無料の上限を超えたときも、課金されずにエラーになります。BigQueryの仕組みは[BigQuery](bigquery.md)で説明しています。先に読まなくても進められます。

<figure markdown="span">
  ![一般公開データセットはコンソールからクエリする。自分のCSVはCloud Shellから読み込み、sandbox_demo.salesテーブルにして集計する。請求先アカウントは使わない](images/bigquery-sandbox-flow.png){ .diagram }
  <figcaption>このチュートリアルの流れ</figcaption>
</figure>

## サンドボックスでできること { #limits }

| 項目 | サンドボックスでの扱い |
| --- | --- |
| 必要なもの | Googleアカウントだけ。クレジットカードと請求先アカウントは不要 |
| クエリ | 毎月1TiBまで |
| 保存 | 合計10GiBまで。データを消しても、使った分は戻らない |
| テーブルの有効期限 | 作ったテーブルやビューは**60日で自動的に消える** |
| 使えないもの | `INSERT`・`UPDATE`・`DELETE` などのDML文、ストリーミングでの追加、BigQuery Data Transfer Service など |

このチュートリアルで保存するのは1KBに満たないデータです。一般公開データセットは自分の保存量に入りません。

## ステップ1：サンドボックスを始める { #start }

ボタンの名前は、画面の言語や時期によって少し違うことがあります。英語の表示名をかっこに入れました。

1. [BigQueryのコンソール](https://console.cloud.google.com/bigquery)を開き、Googleアカウントでログインします。
2. Google Cloudを初めて使う場合は、国を選び、利用規約を読んで、「同意して続行」（Agree and continue）を押します。
3. 「プロジェクトの作成」（Create project）を押し、名前に `bq-sandbox` などを入れて作成します。組織に入っていない個人のアカウントなら、組織は「組織なし」（No organization）のままにします。
4. BigQueryの画面に戻り、**サンドボックスについての通知**が表示されていれば準備完了です。

すでにGoogle Cloudを使っている場合も、**練習用に新しいプロジェクトを作ってください**。サンドボックスになるのは、請求先アカウントにリンクされていないプロジェクトだけです。

!!! warning "請求先アカウントがないことを確かめる"

    画面上部で今のプロジェクトを選び、メニューの「お支払い」（Billing）を開きます。このプロジェクトに請求先アカウントがない、という表示なら、課金されません。

    すでに請求先アカウントを持っている人は、新しいプロジェクトが自動でリンクされることがあります。そのときは「お支払い」のプロジェクトの管理から、**この練習用プロジェクトだけ**課金を無効にします。ほかのプロジェクトの課金を無効にすると、動いているサービスが止まり、データが消えて戻せなくなることもあります。名前をよく確かめてください。

途中で「無料トライアルを開始」と案内されることがあります。そちらはクレジットカードなどの登録が必要な別の仕組みで、このチュートリアルでは使いません。

## ステップ2：一般公開データセットにクエリする { #public }

米国で生まれた子どもの名前を集めた、Googleの一般公開データセットを使います。

1. BigQueryの画面で「SQLクエリ」（SQL query）を押し、エディタを開きます。
2. 次のSQLを貼り付けます。**まだ実行しません**。

    ```sql
    SELECT name, SUM(number) AS total
    FROM `bigquery-public-data.usa_names.usa_1910_2013`
    WHERE state = 'TX'
    GROUP BY name
    ORDER BY total DESC
    LIMIT 10
    ```

3. エディタに、このクエリで**処理されるデータの量**が表示されます。これから読む量の見積もりです。数百MB以下なら、毎月の1TiBに対してごくわずかです。GB単位になっていたら、テーブル名の写し間違いを確かめてください。
4. 「実行」（Run）を押します。テキサス州（`TX`）で多かった名前が10行表示されます。
5. 「ジョブ情報」（Job information）タブを開き、実際に処理したバイト数を見ます。

次に、SQLの `LIMIT 10` を `LIMIT 1` に変えて、実行せずに見積もりだけを見ます。**量は変わりません**。続けて、`SELECT` の行に `, MIN(year) AS first_year` を足してみてください。今度は `year` の列も読むので、量が増えます。

BigQueryの無料枠は、結果の行数ではなく、**読んだ列の量**で減っていきます。

## ステップ3：Cloud ShellでCSVを用意する { #csv }

ここからは自分のデータを使います。コンソール右上のアイコンから**Cloud Shell**を開きます。`bq` コマンドは最初から入っています。途中で承認を求められたら、「承認」を押します。

```bash
# 操作対象のプロジェクトを設定（PROJECT_IDはステップ1で作ったプロジェクトのIDに置き換える）
gcloud config set project PROJECT_ID

mkdir -p ~/bq-sandbox && cd ~/bq-sandbox
```

プロジェクトIDは、付けた名前の後ろに数字が付いていることがあります。コンソール上部のプロジェクト名を押すと確かめられます。

果物の売上を書いた、小さなCSVを作ります。左から、売れた日、品物、単価、個数です。

```bash
cat > sales.csv <<'EOF'
sold_on,item,price,quantity
2026-04-03,apple,150,10
2026-04-10,banana,100,20
2026-04-21,orange,120,5
2026-04-28,apple,150,8
2026-05-02,banana,100,15
2026-05-11,apple,150,12
2026-05-19,orange,120,10
2026-05-30,banana,100,5
2026-06-04,apple,160,20
2026-06-13,orange,120,15
2026-06-20,banana,110,10
2026-06-27,apple,160,5
EOF
```

## ステップ4：テーブルを作る { #load }

テーブルを入れる**データセット**を作り、CSVを読み込みます。

```bash
# データセットを米国（US）に作る
bq --location=US mk --dataset sandbox_demo

# CSVを読み込んで、salesテーブルを作る
bq load --source_format=CSV --skip_leading_rows=1 \
  sandbox_demo.sales sales.csv \
  sold_on:DATE,item:STRING,price:INTEGER,quantity:INTEGER
```

| 書いたもの | 意味 |
| --- | --- |
| `--location=US` | データセットの場所。あとから変えられない |
| `--skip_leading_rows=1` | CSVの1行目は列の名前なので、読み飛ばす |
| `sandbox_demo.sales` | 作るテーブル（データセット.テーブル） |
| `sold_on:DATE,...` | **スキーマ**。列の名前と型を、CSVの列の順に並べる |

できたテーブルを確かめます。

```bash
bq show sandbox_demo.sales
```

行数（Total Rows）が `12`、有効期限（Expiration）が**約60日後**になっています。サンドボックスで作ったテーブルには、この期限が自動で付きます。

## ステップ5：集計する { #query }

品物ごとの売上を計算します。まずドライランで、読む量を確かめます。

```bash
bq query --use_legacy_sql=false --dry_run \
  'SELECT item, SUM(price * quantity) AS revenue
   FROM sandbox_demo.sales
   GROUP BY item ORDER BY revenue DESC'
```

`running this query will process 283 bytes of data.` のように表示されます。読むのは `item`、`price`、`quantity` の3列だけです。`sold_on` は使っていないので、量に入りません。同じテーブルを `SELECT *` で読むと、4列分の379バイトになります。

`--dry_run` を外して実行します。

```bash
bq query --use_legacy_sql=false \
  'SELECT item, SUM(price * quantity) AS revenue
   FROM sandbox_demo.sales
   GROUP BY item ORDER BY revenue DESC'
```

| item | revenue |
| --- | --- |
| apple | 8500 |
| banana | 5100 |
| orange | 3600 |

月ごとの売上も出してみます。`FORMAT_DATE` で、日付を「年-月」の文字に変えています。

```bash
bq query --use_legacy_sql=false \
  'SELECT FORMAT_DATE("%Y-%m", sold_on) AS month, SUM(price * quantity) AS revenue
   FROM sandbox_demo.sales
   GROUP BY month ORDER BY month'
```

| month | revenue |
| --- | --- |
| 2026-04 | 5300 |
| 2026-05 | 5000 |
| 2026-06 | 6900 |

??? question "練習：1回の売上が2,000円以上の日だけを出すには？"

    `WHERE` で行を絞ります。

    ```bash
    bq query --use_legacy_sql=false \
      'SELECT sold_on, item, price * quantity AS revenue
       FROM sandbox_demo.sales
       WHERE price * quantity >= 2000
       ORDER BY sold_on'
    ```

    4月10日のbanana（2000）と、6月4日のapple（3200）の2行が出ます。

## ステップ6：できないことを確かめる { #dml }

1行だけ追加しようとしてみます。

```bash
bq query --use_legacy_sql=false \
  'INSERT INTO sandbox_demo.sales (sold_on, item, price, quantity)
   VALUES (DATE "2026-07-01", "apple", 160, 3)'
```

`Billing has not been enabled for this project.` や `DML queries are not allowed in the free tier.` のようなエラーになります。行を書き換えるDML文は、サンドボックスでは使えないためです。**エラーになるのが正しい結果です**。請求先アカウントは登録しないでください。

もし成功したら、そのプロジェクトはサンドボックスではありません。[ステップ1](#start)に戻って、プロジェクトを確かめてください。

### データを直すには、読み込み直す

サンドボックスでも、CSVの読み込みはできます。ファイルを直し、`--replace` を付けてテーブルの中身を丸ごと置き換えます。

```bash
echo '2026-07-01,apple,160,3' >> sales.csv

bq load --replace --source_format=CSV --skip_leading_rows=1 \
  sandbox_demo.sales sales.csv \
  sold_on:DATE,item:STRING,price:INTEGER,quantity:INTEGER

bq query --use_legacy_sql=false 'SELECT COUNT(*) AS row_count FROM sandbox_demo.sales'
```

`row_count` が `13` になれば成功です。

!!! warning "`--replace` を忘れると、行が二重になる"

    `bq load` は、何も付けないと今ある行の後ろに**追加**します。同じファイルを2回読み込むと、同じ売上が2回ずつ入り、集計の結果も2倍になります。

## ステップ7：片付ける { #cleanup }

!!! tip "続けて練習問題を解くなら"

    [BigQueryの練習問題](bigquery-exercises.md)では、ここで作った `sales` テーブルをそのまま使います。続けて解く場合は、片付けを後回しにしてかまいません。

放っておいても料金はかからず、テーブルは60日で消えます。すぐに消す場合は、データセットを中のテーブルごと削除します。

```bash
# sandbox_demo と、中のテーブルを削除する（確認が出たら y を入力）
bq rm --recursive=true --dataset sandbox_demo

# 一覧に sandbox_demo が出なければOK
bq ls

# 練習用のファイルを消す
cd ~ && rm -r ~/bq-sandbox
```

この練習用に作ったプロジェクトなら、プロジェクトごと削除してもかまいません（中のものはすべて消えます）。

## 続けて使うとき { #upgrade }

プロジェクトを請求先アカウントにリンクすると、サンドボックスではなくなり、DML文なども使えるようになります。毎月1TiBのクエリと10GiBの保存は引き続き無料ですが、**超えた分は課金されます**。次の2つを忘れずに行ってください。

- **切り替える前に、予算アラートを設定する**：[設定のしかた](pricing.md#budget-alert)を見て、少額で通知が届くようにします。
- **切り替えたあとに、有効期限を外す**：切り替えても、60日の期限は残ったままです。残したいテーブルは、自分で期限を外します。データセットの設定は、これから作るテーブルにだけ効くので、今あるテーブルには別に設定します。

```bash
# これから作るテーブルの期限をなくす
bq update --default_table_expiration 0 sandbox_demo

# 今あるテーブルの期限をなくす
bq update --expiration 0 sandbox_demo.sales
```

## よくあるつまずき { #troubleshooting }

| 症状 | よくある原因 | 対処 |
| --- | --- | --- |
| `Billing has not been enabled for this project` | DML文など、サンドボックスで使えない機能を使った | 意図どおりの動作。`bq load --replace` で読み込み直す |
| クレジットカードの登録を求められる | 無料トライアルの申し込み画面に進んでいる | その画面を閉じ、[BigQueryのコンソール](https://console.cloud.google.com/bigquery)を開き直す |
| 作ったテーブルがなくなった | 60日の有効期限が過ぎた | CSVから読み込み直す。元のCSVは手元に残しておく |
| `Not found: Dataset` | 別のプロジェクトを操作している、または名前が違う | `gcloud config list` でプロジェクトを、`bq ls` でデータセットを確認する |
| 読み込みで日付や数値のエラーになる | 1行目の列名をデータとして読んでいる、または列の順番が違う | `--skip_leading_rows=1` を付け、スキーマの順番をCSVに合わせる |
| 集計の結果が2倍になった | 同じCSVを2回読み込んだ | `--replace` を付けて読み込み直す |
| `Syntax error` やテーブル名のエラーになる | `--use_legacy_sql=false` がなく、古い形式のSQLとして読まれている | `--use_legacy_sql=false` を付ける |

料金の決まり方と、読む量を減らすコツは[BigQuery](bigquery.md)で詳しく説明しています。

!!! note "情報の時点"

    このページの制限と手順は、2026年12月時点の[公式ドキュメント](https://docs.cloud.google.com/bigquery/docs/sandbox)に基づいています。バイト数は、公式の[データ型ごとのサイズ](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-types#data_type_sizes)から計算した値です。
