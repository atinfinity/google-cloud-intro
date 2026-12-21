# BigQueryの練習問題

[BigQueryサンドボックスのチュートリアル](tutorial-bigquery-sandbox.md)で作った売上のテーブルを使って、SQLの練習問題を解きます。どれも `SELECT` 文だけで解けるので、クレジットカードを登録していないサンドボックスのままで試せます。問題は全部で12問、所要時間は45〜60分程度です。

<figure markdown="span">
  ![salesテーブルとitemsテーブルの関係。2つはitem列でつながる。itemsにだけあるgrapeは、salesに売上がない](images/bigquery-exercises-tables.png){ .diagram }
  <figcaption>練習に使う2つのテーブル</figcaption>
</figure>

## 準備する { #setup }

チュートリアルの最後で `sandbox_demo` を消した場合や、60日の期限が過ぎた場合は、作り直します。`bq ls sandbox_demo` で `sales` が見えれば、`sales` は作り直さなくてかまいません。

[Cloud Shell](https://shell.cloud.google.com/)を開き、サンドボックスのプロジェクトを設定します。

```bash
# PROJECT_IDは、サンドボックスで使っているプロジェクトのIDに置き換える
gcloud config set project PROJECT_ID

mkdir -p ~/bq-sandbox && cd ~/bq-sandbox
```

売上のCSV（`sales.csv`）は、チュートリアルと同じものです。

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

新しく、品物の日本語名と仕入れ値（1個あたり）を書いた `items.csv` を作ります。`grape`（ぶどう）は、仕入れただけでまだ売れていない品物です。

```bash
cat > items.csv <<'EOF'
item,name_ja,cost
apple,りんご,90
banana,バナナ,60
orange,オレンジ,70
grape,ぶどう,200
EOF
```

テーブルを作ります。`sales` がまだある場合は、最初の2つのコマンドを飛ばしてください。

```bash
bq --location=US mk --dataset sandbox_demo
bq load --source_format=CSV --skip_leading_rows=1 \
  sandbox_demo.sales sales.csv \
  sold_on:DATE,item:STRING,price:INTEGER,quantity:INTEGER

bq load --source_format=CSV --skip_leading_rows=1 \
  sandbox_demo.items items.csv \
  item:STRING,name_ja:STRING,cost:INTEGER
```

60日の期限で消えるのはテーブルだけで、データセットは残ります。`bq mk` で `already exists` と表示された場合は、そのまま次の `bq load` に進んでください。

`bq ls sandbox_demo` で、`items` と `sales` の2つが表示されれば準備完了です。

## 解き方 { #how }

SQLは、[BigQueryのコンソール](https://console.cloud.google.com/bigquery)の「クエリを作成」で開くエディタに貼り付けて、「実行」を押すのがいちばん手軽です。Cloud Shellで解く場合は、次のように `bq query` で囲みます。

```bash
bq query --use_legacy_sql=false 'SELECT COUNT(*) FROM sandbox_demo.items'
```

!!! tip "SQLの中の文字列は、ダブルクォートで書く"

    `bq query` では、SQL全体をシングルクォート（`'`）で囲みます。SQLの中の `"apple"` のような文字列は、ダブルクォート（`"`）で書いておくと、コンソールでも `bq query` でもそのまま使えます。

答えは、問題の下の「答えの例」を開くと見られます。同じ結果になれば、書き方は違っていてもかまいません。

## 基本 { #basic }

### 問題1：何行あるか { #q1 }

`sales` テーブルの行数と、いちばん古い日付、いちばん新しい日付を、1回のクエリで出してください。

??? success "答えの例"

    ```sql
    SELECT COUNT(*) AS row_count, MIN(sold_on) AS first_day, MAX(sold_on) AS last_day
    FROM sandbox_demo.sales
    ```

    | row_count | first_day | last_day |
    | --- | --- | --- |
    | 12 | 2026-04-03 | 2026-06-27 |

    `COUNT(*)` は行数を数えます。`MIN` と `MAX` は、日付にも使えます。

### 問題2：たくさん売れた順 { #q2 }

品物ごとに、売れた個数の合計を出してください。多い順に並べます。

??? success "答えの例"

    ```sql
    SELECT item, SUM(quantity) AS total_quantity
    FROM sandbox_demo.sales
    GROUP BY item
    ORDER BY total_quantity DESC
    ```

    | item | total_quantity |
    | --- | --- |
    | apple | 55 |
    | banana | 50 |
    | orange | 30 |

### 問題3：いちばん大きな売上 { #q3 }

1回の売上（単価×個数）が、いちばん大きかった日と品物を出してください。

??? success "答えの例"

    ```sql
    SELECT sold_on, item, price * quantity AS revenue
    FROM sandbox_demo.sales
    ORDER BY revenue DESC
    LIMIT 1
    ```

    | sold_on | item | revenue |
    | --- | --- | --- |
    | 2026-06-04 | apple | 3200 |

    `ORDER BY` で大きい順に並べ、`LIMIT 1` で先頭の1行だけを出します。BigQueryでは、`LIMIT` を付けても読む量（料金）は減りません。読む量を減らすのは、列を絞ることです。

### 問題4：値上げした品物 { #q4 }

品物ごとに、いちばん安い単価といちばん高い単価を出してください。期間の途中で値段が変わった品物がわかります。

??? success "答えの例"

    ```sql
    SELECT item, MIN(price) AS min_price, MAX(price) AS max_price
    FROM sandbox_demo.sales
    GROUP BY item
    ORDER BY item
    ```

    | item | min_price | max_price |
    | --- | --- | --- |
    | apple | 150 | 160 |
    | banana | 100 | 110 |
    | orange | 120 | 120 |

    appleとbananaは、6月に10円値上がりしています。

### 問題5：売上の合計が5,000円以上の品物 { #q5 }

品物ごとの売上の合計を出し、5,000円以上の品物だけを残してください。

??? success "答えの例"

    ```sql
    SELECT item, SUM(price * quantity) AS revenue
    FROM sandbox_demo.sales
    GROUP BY item
    HAVING revenue >= 5000
    ORDER BY revenue DESC
    ```

    | item | revenue |
    | --- | --- |
    | apple | 8500 |
    | banana | 5100 |

    集計する前の行を絞るのが `WHERE`、集計したあとの結果を絞るのが `HAVING` です。`WHERE SUM(...) >= 5000` とは書けません。

## 集計を分ける { #grouping }

### 問題6：月ごと、品物ごとの売上 { #q6 }

月と品物の組み合わせごとに、売上の合計を出してください。月、品物の順に並べます。

??? success "答えの例"

    ```sql
    SELECT FORMAT_DATE("%Y-%m", sold_on) AS month, item, SUM(price * quantity) AS revenue
    FROM sandbox_demo.sales
    GROUP BY month, item
    ORDER BY month, item
    ```

    | month | item | revenue |
    | --- | --- | --- |
    | 2026-04 | apple | 2700 |
    | 2026-04 | banana | 2000 |
    | 2026-04 | orange | 600 |
    | 2026-05 | apple | 1800 |
    | 2026-05 | banana | 2000 |
    | 2026-05 | orange | 1200 |
    | 2026-06 | apple | 4000 |
    | 2026-06 | banana | 1100 |
    | 2026-06 | orange | 1800 |

    `GROUP BY` に列を2つ並べると、その組み合わせごとに集計します。

### 問題7：大口の取引を数える { #q7 }

1回の売上が2,000円以上なら「大口」、それ以外は「通常」として、それぞれの件数を出してください。

??? success "答えの例"

    ```sql
    SELECT
      CASE WHEN price * quantity >= 2000 THEN "大口" ELSE "通常" END AS size,
      COUNT(*) AS sales_count
    FROM sandbox_demo.sales
    GROUP BY size
    ORDER BY size
    ```

    | size | sales_count |
    | --- | --- |
    | 大口 | 2 |
    | 通常 | 10 |

    `CASE WHEN 条件 THEN 値 ELSE 値 END` で、条件によって値を変えた列を作れます。作った列でも `GROUP BY` できます。

## 2つのテーブルを使う { #join }

### 問題8：品物ごとの利益 { #q8 }

`items` テーブルの仕入れ値を使って、品物ごとの利益（（単価－仕入れ値）×個数の合計）を出してください。日本語名も表示し、利益の大きい順に並べます。

??? success "答えの例"

    ```sql
    SELECT s.item, i.name_ja, SUM((s.price - i.cost) * s.quantity) AS profit
    FROM sandbox_demo.sales AS s
    JOIN sandbox_demo.items AS i ON s.item = i.item
    GROUP BY s.item, i.name_ja
    ORDER BY profit DESC
    ```

    | item | name_ja | profit |
    | --- | --- | --- |
    | apple | りんご | 3550 |
    | banana | バナナ | 2100 |
    | orange | オレンジ | 1500 |

    `JOIN ... ON` で、2つのテーブルを `item` 列でつなげます。`AS s` のように短い別名を付けると、どちらのテーブルの列かを書き分けやすくなります。

### 問題9：売れていない品物も出す { #q9 }

`items` にあるすべての品物について、売れた個数の合計を日本語名で出してください。売れていない品物は `0` と表示します。

??? success "答えの例"

    ```sql
    SELECT i.name_ja, COALESCE(SUM(s.quantity), 0) AS total_quantity
    FROM sandbox_demo.items AS i
    LEFT JOIN sandbox_demo.sales AS s ON i.item = s.item
    GROUP BY i.name_ja
    ORDER BY total_quantity DESC
    ```

    | name_ja | total_quantity |
    | --- | --- |
    | りんご | 55 |
    | バナナ | 50 |
    | オレンジ | 30 |
    | ぶどう | 0 |

    問題8の `JOIN` は、両方のテーブルにある行だけを残します。`LEFT JOIN` は、左（`FROM` に書いた `items`）の行をすべて残し、相手がない列は `NULL` になります。`COALESCE(値, 0)` は、`NULL` を `0` に置き換えます。

## 一歩進んだ集計 { #advanced }

### 問題10：累計 { #q10 }

appleについて、売れた日ごとの個数と、その日までの個数の累計を出してください。

??? success "答えの例"

    ```sql
    SELECT sold_on, quantity,
      SUM(quantity) OVER (ORDER BY sold_on) AS running_total
    FROM sandbox_demo.sales
    WHERE item = "apple"
    ORDER BY sold_on
    ```

    | sold_on | quantity | running_total |
    | --- | --- | --- |
    | 2026-04-03 | 10 | 10 |
    | 2026-04-28 | 8 | 18 |
    | 2026-05-11 | 12 | 30 |
    | 2026-06-04 | 20 | 50 |
    | 2026-06-27 | 5 | 55 |

    `SUM(...) OVER (ORDER BY ...)` は**ウィンドウ関数**です。`GROUP BY` と違って行をまとめず、各行に「その行までの合計」を付けます。

### 問題11：各月でいちばん売れた品物 { #q11 }

月ごとに、売上の合計がいちばん大きかった品物を1つずつ出してください。

??? success "答えの例"

    ```sql
    WITH monthly AS (
      SELECT FORMAT_DATE("%Y-%m", sold_on) AS month, item, SUM(price * quantity) AS revenue
      FROM sandbox_demo.sales
      GROUP BY month, item
    )
    SELECT month, item, revenue
    FROM (
      SELECT *, ROW_NUMBER() OVER (PARTITION BY month ORDER BY revenue DESC) AS rank_in_month
      FROM monthly
    )
    WHERE rank_in_month = 1
    ORDER BY month
    ```

    | month | item | revenue |
    | --- | --- | --- |
    | 2026-04 | apple | 2700 |
    | 2026-05 | banana | 2000 |
    | 2026-06 | apple | 4000 |

    次の3段階で考えます。

    1. `WITH monthly AS (...)` で、問題6の結果に `monthly` という名前を付けます。
    2. `ROW_NUMBER() OVER (PARTITION BY month ORDER BY revenue DESC)` で、月ごとに売上の大きい順の番号を付けます。
    3. 外側の `WHERE` で、1番だけを残します。

    BigQueryには、ウィンドウ関数の結果で絞る `QUALIFY` という書き方もあります。問題6のクエリの `ORDER BY` の前に `QUALIFY ROW_NUMBER() OVER (PARTITION BY month ORDER BY revenue DESC) = 1` と書いても、同じ結果になります。

## 公開データで試す { #public }

### 問題12：テキサス州の人気の名前 { #q12 }

一般公開データセットの `bigquery-public-data.usa_names.usa_1910_2013` を使って、2013年にテキサス州（`TX`）で生まれた赤ちゃんに多い名前の上位5つを出してください。`number` 列が人数です。

実行する前に、読む量を確かめる習慣をつけましょう。コンソールでは、エディタの右上に「このクエリを実行すると、○○ MB が処理されます」のように表示されます。`bq query` なら `--dry_run` を付けます。

??? success "答えの例"

    ```sql
    SELECT name, SUM(number) AS total
    FROM `bigquery-public-data.usa_names.usa_1910_2013`
    WHERE state = "TX" AND year = 2013
    GROUP BY name
    ORDER BY total DESC
    LIMIT 5
    ```

    テーブル名にハイフン（`-`）が入っているので、バッククォート（`` ` ``）で囲みます。同じ名前でも、男女で別の行になっているため、`SUM` でまとめています。

    `WHERE` で2013年とテキサス州に絞っても、読む量は減りません。このテーブルは日付などで分けられて（パーティション分割されて）いないので、使う列（`name`、`number`、`state`、`year`）を丸ごと読みます。結果は、自分で実行して確かめてください。

## 片付ける { #cleanup }

続けてチュートリアルや練習問題を使わないなら、データセットを中のテーブルごと削除します。

```bash
# sandbox_demo と、中のテーブルを削除する（確認が出たら y を入力）
bq rm --recursive=true --dataset sandbox_demo

# 練習用のファイルを消す
cd ~ && rm -r ~/bq-sandbox
```

放っておいても料金はかからず、テーブルは60日で消えます。

## よくあるつまずき { #troubleshooting }

| 症状 | よくある原因 | 対処 |
| --- | --- | --- |
| `Unrecognized name: revenue` のようなエラー | `SELECT` で付けた別名を、`WHERE` で使った | `WHERE price * quantity >= 2000` のように式を書く。集計した値なら `HAVING` を使う |
| `SELECT list expression references column ... which is neither grouped nor aggregated` のようなエラー | `GROUP BY` に書いていない列を、そのまま `SELECT` に書いた | その列を `GROUP BY` に足すか、`SUM` などの集計関数で囲む |
| `Column name item is ambiguous` のようなエラー | 2つのテーブルにある同じ名前の列を、テーブルを指定せずに書いた | `s.item` のように、別名を付けて書く |
| `Not found: Table` | `items` を作っていない、または別のプロジェクトを開いている | `bq ls sandbox_demo` でテーブルを、`gcloud config list` でプロジェクトを確かめる |
| 結果が2倍になった | 同じCSVを2回読み込んだ | `bq load` に `--replace` を付けて読み込み直す |
| `bq query` で `Unrecognized name: apple` や `Syntax error` になる | SQLの中にシングルクォートを使い、`bq query` の囲みと重なった | SQLの中の文字列は、ダブルクォートで書く |
| `INSERT` や `UPDATE` がエラーになる | サンドボックスではDML文が使えない | このページの問題は `SELECT` だけで解ける。データを変えるときは、CSVを直して `--replace` で読み込み直す |

SQLの書き方は、公式の[クエリ構文](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax)と[ウィンドウ関数](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/window-function-calls)で詳しく調べられます。

!!! note "情報の時点"

    このページは、2026年12月時点の情報に基づいています。問題1〜11の答えの表は、BigQueryのエミュレーター（ZetaSQLを使ったもの）で実行した結果と、別のデータベースで計算した結果が一致することを確かめています。エラーメッセージは、表示が少し違うことがあります。
