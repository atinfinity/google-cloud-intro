# gcloudの出力を整える

[gcloud CLIの基本](gcloud-basics.md#format)で紹介した `--format` と `--filter` を、もう一歩くわしく使えるようにするページです。表の列を選ぶ、並べ替える、条件で絞る、シェルの変数に入れる、といった操作を練習します。

例には、**課金を有効にしていないプロジェクトでも読める**2つのコマンドを使います。

- `gcloud iam roles list`：Google Cloudがあらかじめ用意している[ロール](iam.md)の一覧
- `gcloud projects list`：自分が見られるプロジェクトの一覧

どちらも読むだけのコマンドなので、何度実行しても料金はかからず、何も変わりません。[Cloud Shell](https://shell.cloud.google.com/)で試すのが手軽です。

## どんな項目があるか調べる { #fields }

列を選んだり条件で絞ったりするには、まず**項目の名前（キー）** を知る必要があります。1件だけに絞って、`json` か `flattened` で全項目を表示します。

```bash
gcloud iam roles list --filter="name=roles/viewer" --format=flattened
```

```text
---
description: （ロールの説明文）
etag:        （変更を検出するための値）
name:        roles/viewer
stage:       GA
title:       Viewer
```

`flattened` は、1行に「キー: 値」を1つずつ並べます。入れ子になった項目も `labels.env` のような書き方で表示されるので、おおむねそのまま `--format` や `--filter` に書き写せます（リストの要素を表す `[0]` などは除きます）。構造をつかみたいときは `--format=json` も便利です。

## --format：表示の形を変える { #format }

以降の例では、結果がいつも同じになるよう、`--filter` で基本ロールの3つに絞り、名前順に並べています。

```bash
gcloud iam roles list \
  --filter="name=(roles/viewer,roles/editor,roles/owner)" \
  --sort-by=name \
  --format="table(name,title)"
```

```text
NAME          TITLE
roles/editor  Editor
roles/owner   Owner
roles/viewer  Viewer
```

`--format` の最後の部分を変えると、出力が次のように変わります。

| `--format` | 出力 | 向いている使い方 |
| --- | --- | --- |
| `table(name,title)` | 見出し付きの表（上の例） | 画面で見る |
| `value(name,title)` | 見出しなし。列の間はタブ | シェルの変数やループに渡す |
| `csv(name,title)` | 1行目が `name,title` のCSV | 表計算ソフトに貼る |
| `json(name,title)` | 選んだ項目だけのJSON | プログラムに渡す |
| `yaml`／`json`（括弧なし） | すべての項目 | 項目を調べる |

```text
$ ... --format="csv(name,title)"
name,title
roles/editor,Editor
roles/owner,Owner
roles/viewer,Viewer
```

```text
$ ... --format="json(name,title)"
[
  {
    "name": "roles/editor",
    "title": "Editor"
  },
  ...
]
```

`table` には、`table[box]`（罫線付き）、`csv` には `csv[no-heading]`（見出しなし）のように、`[ ]` で表示の細かい設定を付けられます。

### 列の見出しを変える・値を加工する { #transforms }

列には、`:label=見出し` で見出しを付けられます。また、`.basename()` のような**変換**（transform）で、値を加工してから表示できます。

```bash
gcloud iam roles list \
  --filter="name~^roles/storage\.object" \
  --sort-by=name \
  --format="table(name.basename():label=ROLE,title)"
```

```text
ROLE                   TITLE
storage.objectAdmin    Storage Object Admin
storage.objectCreator  Storage Object Creator
storage.objectUser     Storage Object User
storage.objectViewer   Storage Object Viewer
```

| 変換 | 意味 | 例 |
| --- | --- | --- |
| `.basename()` | 最後の `/` より後ろだけ | `roles/storage.objectViewer` → `storage.objectViewer` |
| `.date("%Y-%m-%d")` | 日時を指定した形に | `2026-09-15T08:30:00.000Z` → `2026-09-15` |
| `.list()` | 辞書やリストを、カンマ区切りの1行に | `{env: dev, team: web}` → `env=dev,team=web` |

日時の変換は、プロジェクトの一覧で使うと便利です。

```bash
gcloud projects list \
  --sort-by=~createTime \
  --format='table(projectId,createTime.date("%Y-%m-%d"):label=CREATED)'
```

```text
PROJECT_ID          CREATED
bq-sandbox-123456   2026-11-02
my-app-prod-345678  2026-10-01
my-app-dev-234567   2026-09-15
```

この出力は例です。表示されるのは、自分のプロジェクトです。`date("%Y-%m-%d")` の中にダブルクォートがあるので、`--format` の値全体はシングルクォートで囲んでいます。

## --sort-by と --limit：並べ替えて、件数を絞る { #sort-limit }

`--sort-by=項目` で昇順に、先頭に `~` を付けた `--sort-by=~項目` で降順に並べます。`--limit=N` は先頭のN件だけを表示します。

```bash
# 名前の降順で、先頭の2件
gcloud iam roles list \
  --filter="name=(roles/viewer,roles/editor,roles/owner)" \
  --sort-by=~name --limit=2 --format="value(name)"
```

```text
roles/owner
roles/editor
```

```bash
# いちばん新しく作ったプロジェクトのID
gcloud projects list --sort-by=~createTime --limit=1 --format="value(projectId)"
```

### フラグが働く順番 { #order }

一覧のフラグは、書いた順ではなく、決まった順番で働きます。`gcloud iam roles list --help` のように一覧のコマンドのヘルプを開くと、`--limit` などの説明に、この順番が書かれています。

<figure markdown="span">
  ![APIの結果に、--flatten、--sort-by、--filter、--limitの順に処理が加わり、最後に--formatで表示の形が決まる](images/gcloud-format-order.png){ .diagram }
  <figcaption>一覧のフラグが働く順番</figcaption>
</figure>

`--limit` は並べ替えと絞り込みのあとに働くので、「条件に合う行を並べ替えた、先頭のN件」になります。

## --filter：表示する行を絞る { #filter }

`--filter` には、「項目 演算子 値」の形で条件を書きます。

| 書き方 | 意味 | 例 |
| --- | --- | --- |
| `項目=値` | 値が等しい | `name=roles/viewer` |
| `項目=(値1,値2)` | どれかに等しい | `name=(roles/viewer,roles/editor)` |
| `項目!=値` | 値が等しくない | `stage!=GA` |
| `項目~正規表現` | 正規表現に一致する（部分一致） | `name~^roles/storage\.` |
| `項目<値`、`項目>=値` | 大小の比較（日時にも使える） | `createTime<2026-10-01` |
| `A AND B`、`A OR B` | 両方／どちらか | `name~^roles/storage\.object AND title~Viewer` |
| `NOT A`（または `-A`） | 否定 | `NOT title~Viewer` |

```bash
# Storageのオブジェクト用のロールのうち、タイトルに Viewer を含まないもの
gcloud iam roles list \
  --filter="name~^roles/storage\.object AND NOT title~Viewer" \
  --format="value(name)"
```

```text
roles/storage.objectAdmin
roles/storage.objectCreator
roles/storage.objectUser
```

```bash
# 2026年10月1日より前に作ったプロジェクト
gcloud projects list --filter="createTime<2026-10-01" --format="value(projectId)"
```

!!! warning "完全一致は =、部分一致は ~ を使う"

    [gcloud CLIの基本](gcloud-basics.md#format)の表にある `:`（あいまいな一致）は、扱いが変わる途中です。たとえば `--filter="name:viewer"` を実行すると、次のような警告が表示されます。

    ```text
    WARNING: --filter : operator evaluation is changing for consistency across Google APIs. name:viewer currently matches but will not match in the near future.
    ```

    「今は一致するが、近いうちに一致しなくなる」という意味です。`=` でも、`name=my-app` のように値の一部だけを書くと、逆向きの警告（今は一致しないが、近いうちに一致する）が出ます。結果が変わらないよう、ぴったり同じ値なら `=` に値全体を、一部で探すなら `~` に正規表現を書きましょう。

!!! tip "~ は大文字と小文字を区別する"

    `--filter="title~viewer"` は、タイトルが `Viewer` のロールには一致しません。小文字の `viewer` を含む `Security Reviewer` には一致します。正規表現は部分一致なので、思わぬ行が混ざることもあります。`^`（先頭）や `$`（末尾）で範囲を決めて書くと安全です。

## シェルで使う { #shell }

### 1つの値を変数に入れる { #variable }

`value(...)` は見出しを付けずに値だけを出すので、そのまま変数に入れられます。1件だけを取り出すなら、一覧ではなく `describe` を使うのが確実です。

```bash
# PROJECT_ID は自分のプロジェクトのIDに置き換える
PROJECT_NUMBER=$(gcloud projects describe PROJECT_ID --format="value(projectNumber)")
echo "$PROJECT_NUMBER"
```

プロジェクト番号は、サービスアカウントのメールアドレスなどに出てくる数字です。

### 複数の行を1行ずつ処理する { #loop }

`value(...)` で複数の列を出すと、列の間がタブになります。`while read` で1行ずつ読むと、列ごとに変数へ入ります。

```bash
gcloud projects list --format='value(projectId,createTime.date("%Y-%m-%d"))' |
  while read -r id created; do
    echo "${id} は ${created} に作成"
  done
```

```text
bq-sandbox-123456 は 2026-11-02 に作成
my-app-dev-234567 は 2026-09-15 に作成
my-app-prod-345678 は 2026-10-01 に作成
```

出力は例です。

### リストを1要素1行に展開する（--flatten） { #flatten }

1つのリソースの中にリストがある場合、`value` で表示するとリストが `;` でつながった1行になります。`--flatten=項目` を付けると、リストの要素ごとに1行になります。

```bash
# roles/storage.objectViewer に含まれる権限を、1行に1つずつ
gcloud iam roles describe roles/storage.objectViewer \
  --flatten=includedPermissions \
  --format="value(includedPermissions)"

# 権限の数を数える
gcloud iam roles describe roles/storage.objectViewer \
  --flatten=includedPermissions \
  --format="value(includedPermissions)" | wc -l
```

```text
resourcemanager.projects.get
...
storage.objects.get
storage.objects.list
```

権限の一覧は、Googleが更新することがあります。上の出力は一部だけを示しています。

## 練習問題 { #exercises }

### 問題1：見出しを付けた表 { #ex1 }

`roles/storage.objectViewer` と `roles/storage.objectAdmin` の2つについて、ロール名の後半（`storage.` で始まる部分）とタイトルを、`ROLE` と `TITLE` という見出しの表で表示してください。

??? success "答えの例"

    ```bash
    gcloud iam roles list \
      --filter="name=(roles/storage.objectViewer,roles/storage.objectAdmin)" \
      --sort-by=name \
      --format="table(name.basename():label=ROLE,title)"
    ```

    ```text
    ROLE                  TITLE
    storage.objectAdmin   Storage Object Admin
    storage.objectViewer  Storage Object Viewer
    ```

### 問題2：BigQueryのロールの数 { #ex2 }

名前が `roles/bigquery.` で始まるロールが、いくつあるか数えてください。

??? success "答えの例"

    ```bash
    gcloud iam roles list --filter="name~^roles/bigquery\." --format="value(name)" | wc -l
    ```

    `value(name)` で1行に1つの名前を出し、`wc -l` で行数を数えます。`.` は正規表現では「任意の1文字」なので、`\.` と書いています。数はロールの追加や廃止で変わります。

### 問題3：古いプロジェクトをCSVで { #ex3 }

自分のプロジェクトを、作成日の古い順に、プロジェクトIDと作成日（`2026-09-15` の形）のCSVで出してください。見出しは付けません。

??? success "答えの例"

    ```bash
    gcloud projects list \
      --sort-by=createTime \
      --format='csv[no-heading](projectId,createTime.date("%Y-%m-%d"))'
    ```

    ```text
    my-app-dev-234567,2026-09-15
    my-app-prod-345678,2026-10-01
    bq-sandbox-123456,2026-11-02
    ```

    出力は例です。`> projects.csv` を付けると、ファイルに保存できます。

## よくあるつまずき { #troubleshooting }

| 症状 | よくある原因 | 対処 |
| --- | --- | --- |
| ``syntax error near unexpected token `('`` （Cloud Shellなどのbash。zshでは `no matches found` など） | `--format=value(name)` を引用符で囲まなかったので、シェルが `(` を解釈した | `--format="value(name)"` のように、値全体を引用符で囲む |
| `Format must be one of config, csv, default, ...; received [tabel]` | 形式の名前のつづりが違う | 表示された一覧から選ぶ（`table`、`value`、`csv`、`json` など） |
| `More tokens expected [... *HERE*]` や `Term expected [... *HERE*]` | 括弧の閉じ忘れや、`AND` のあとの条件の書き忘れ | `*HERE*` の位置を見て、式を直す |
| `Term operand expected [title~ *HERE* (?i)viewer]` | 正規表現に `(?i)` を書いた | 大文字と小文字は区別されるので、`title~Viewer` のように実際の表記で書く |
| `WARNING: The following filter keys were not present in any resource : nme` | `--filter` の項目名のつづりが違う。結果は0件になる | `--format=flattened` で項目名を確かめる |
| `--sort-by` を付けたのに並び順が変わらない | 項目名のつづりが違う。エラーも警告も出ない | `--format=flattened` で項目名を確かめる |
| `WARNING: --filter : operator evaluation is changing ...` | `:` を使った、または `=` に値の一部だけを書いた | 完全一致は `=` に値全体を、部分一致は `~` を使う（[上の注意](#filter)） |
| 思っていない行も表示される | `~` は部分一致。`viewer` は `securityReviewer` にも一致する | `^` や `$` で範囲を決める |
| 変数に複数の値が入った | 一覧のコマンドで、条件に合う行が複数あった | 1件なら `describe` を使う。一覧なら `--filter` を見直すか `--limit=1` を付ける |

!!! tip "詳しいヘルプ"

    `gcloud topic formats`、`gcloud topic filters`、`gcloud topic projections` で、すべての形式・演算子・変換の説明が読めます。同じ内容は、公式リファレンスの[gcloud topic formats](https://docs.cloud.google.com/sdk/gcloud/reference/topic/formats)・[gcloud topic filters](https://docs.cloud.google.com/sdk/gcloud/reference/topic/filters)・[gcloud topic projections](https://docs.cloud.google.com/sdk/gcloud/reference/topic/projections)でも読めます。

!!! note "情報の時点"

    このページは、2026年12月時点の情報に基づいています（Google Cloud SDK 595.0.0で確認）。`gcloud iam roles list` と `gcloud projects list` の出力は、gcloudの表示の仕組みを確かめるために作った例です。実際のロールの説明文や権限の一覧、自分のプロジェクトの内容とは異なります。
