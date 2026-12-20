# IAMとサービスアカウント

**IAM（Identity and Access Management）**は、「誰が」「どのリソースに」「何をしてよいか」を決める仕組みです。Google Cloudのすべてのサービスが、IAMで権限を確かめてから操作を受け付けます。プロジェクトとの関係は[リソース階層とプロジェクト](resource-hierarchy.md)で簡単に紹介しました。このページでは、ロールの選び方と、プログラムが使う**サービスアカウント**を詳しく見ていきます。

## 許可ポリシーの考え方 { #allow-policy }

IAMの登場人物は3つです。

| 登場人物 | 意味 | 例 |
| --- | --- | --- |
| **プリンシパル** | 権限を与える相手 | Googleアカウント、Googleグループ、サービスアカウント |
| **ロール** | 権限（パーミッション）のセット | Storage オブジェクト閲覧者（`roles/storage.objectViewer`） |
| **リソース** | 権限の対象 | プロジェクト、バケット、VM |

「プリンシパル」と「ロール」の組を**ロールバインディング**と呼びます。ロールバインディングを並べたものが**許可ポリシー**（以前の名前はIAMポリシー）で、リソースに付けて使います。誰かが操作しようとすると、IAMはそのリソースの許可ポリシーを見て、必要な権限を持つロールが付いているかを確かめます。

<figure markdown="span">
  ![プリンシパルとロールの組をロールバインディングと呼び、それを並べた許可ポリシーをプロジェクトに付けると、中のバケットすべてに継承される](images/iam-policy.png){ .diagram }
  <figcaption>許可ポリシーは上の階層から下へ継承される</figcaption>
</figure>

許可ポリシーは、**上の階層から下へ継承**されます。プロジェクトに付けたロールは、その中のすべてのリソースに効きます。これから作るリソースにも効くので、手軽な反面、思ったより広い範囲に権限が及びます。特定のバケットだけ使わせたいなら、プロジェクトではなくバケットにロールを付けます。

プリンシパルは、許可ポリシーの中で次のように書きます。

| 種類 | 書き方 |
| --- | --- |
| Googleアカウント（人） | `user:alice@example.com` |
| Googleグループ | `group:dev@example.com` |
| サービスアカウント | `serviceAccount:web-app@PROJECT_ID.iam.gserviceaccount.com` |

!!! tip "人にはグループ単位で付ける"

    チームで使うなら、一人ひとりではなくGoogleグループにロールを付けます。メンバーの出入りはグループ側で管理でき、許可ポリシーが散らかりません。

## ロールの3種類

ロールには、基本ロール・事前定義ロール・カスタムロールの3種類があります。

<figure markdown="span">
  ![基本ロールは全サービスにまたがり広すぎる、事前定義ロールはサービスごとに細かくまずここから選ぶ、カスタムロールは合うものがないときだけ](images/iam-roles.png){ .diagram }
  <figcaption>迷ったら事前定義ロールから選ぶ</figcaption>
</figure>

| 種類 | 内容 | 例 |
| --- | --- | --- |
| **基本ロール** | 全サービスにまたがる、とても広いロール | オーナー、編集者、閲覧者 |
| **事前定義ロール** | サービスごとに細かく分かれたロール。Googleが作って管理し、新機能に合わせて権限を自動で更新する | `roles/storage.objectViewer`、`roles/compute.instanceAdmin.v1` |
| **カスタムロール** | 必要な権限だけを自分で選んで、プロジェクトか組織に作るロール。中身の保守は自分で行う | `projects/PROJECT_ID/roles/myRole` |

### 基本ロールが広すぎる理由 { #basic-roles }

基本ロールには、昔からある**オーナー**（`roles/owner`）・**編集者**（`roles/editor`）・**閲覧者**（`roles/viewer`）があります。

| 基本ロール | できること |
| --- | --- |
| 閲覧者 | 状態を変えない読み取り操作 |
| 編集者 | 閲覧者に加えて、ほとんどのサービスでリソースの作成・変更・削除 |
| オーナー | 編集者に加えて、ロールの付与や請求先の設定など |

基本ロールは、全サービスにまたがる**数千の権限**を含みます。たとえば「Cloud Storageのファイルを読むだけ」のプログラムに編集者を付けると、VMの削除までできてしまいます。Googleも、本番環境では他に手段がない場合を除き、基本ロールを付けないよう勧めています。

!!! note "新しい基本ロール"

    基本ロールには、新しく**管理者**（`roles/admin`）・**書き込み**（`roles/writer`）・**読み取り**（`roles/reader`）も加わりました。オーナー・編集者・閲覧者は「従来の基本ロール」という扱いです。テスト環境で基本ロールを使うなら、新しいほうが勧められています。どちらにしても広いロールであることは変わりません。

プロジェクトを作った人には、オーナーが自動で付きます。自分一人の練習用プロジェクトならそれで構いませんが、他の人やプログラムに権限を渡すときは、次の**最小権限**を意識します。

### 最小権限の原則 { #least-privilege }

**最小権限**とは、「必要な操作だけを、必要なリソースにだけ」許可する考え方です。

1. やりたい操作を書き出す（例：バケットのファイルを読む）
2. その操作を含む、一番狭い**事前定義ロール**を探す（例：Storage オブジェクト閲覧者（`roles/storage.objectViewer`））
3. できるだけ狭い**リソース**に付ける（プロジェクトよりバケット）
4. 合う事前定義ロールがないときだけ、カスタムロールを作る

ロールにどの権限が入っているかは、`gcloud iam roles describe` で確かめられます（[よく使うコマンド](#commands)）。

## サービスアカウント { #service-account }

**サービスアカウント**は、人ではなくプログラムのためのアカウントです。VMやCloud Runで動くアプリが、Cloud StorageやBigQueryなど他のサービスを呼ぶときに、このIDを使います。

<figure markdown="span">
  ![VMやCloud Runに専用のサービスアカウントをアタッチすると、アプリは短期のトークンでCloud Storageを呼び出せる。サービスアカウントキーのJSONファイルは避ける](images/iam-service-account.png){ .diagram }
  <figcaption>サービスアカウントをアタッチすれば、キーを持ち歩かなくて済む</figcaption>
</figure>

サービスアカウントは、2つの顔を持ちます。

| 見方 | 意味 |
| --- | --- |
| **プリンシパル**として | ロールを付けてもらい、リソースを操作する側 |
| **リソース**として | 「誰がこのサービスアカウントを使ってよいか」を許可ポリシーで決められる側 |

アドレスは `名前@PROJECT_ID.iam.gserviceaccount.com` の形です。

### VMやCloud Runにアタッチする

VMやCloud Runのサービスにサービスアカウントを**アタッチ**すると、中のアプリはそのサービスアカウントとして認証されます。認証に使うのは短期のトークンで、Google Cloudが自動で用意します。アプリにキーやパスワードを持たせる必要はありません。

VMにアタッチするときは、**アクセススコープ**も設定します。アクセススコープは、VMから呼べるAPIの範囲をさらに絞る古い仕組みです。Googleは、スコープは全体（`cloud-platform`）にして、実際の権限はサービスアカウントのIAMロールで絞る方法を勧めています。

!!! tip "アタッチするにも権限がいる"

    サービスアカウントをVMなどにアタッチするには、そのサービスアカウントに対する**サービス アカウント ユーザー**ロール（`roles/iam.serviceAccountUser`）が必要です。強いサービスアカウントを誰でも使えないようにするための仕組みです。プロジェクトのオーナーは、この権限を最初から持っています。

### 既定のサービスアカウントに注意 { #default-sa }

Compute Engine APIを有効にすると、**Compute Engineの既定のサービスアカウント**（`PROJECT_NUMBER-compute@developer.gserviceaccount.com`）が自動で作られます。gcloudやコンソールでVMを作るときに何も指定しないと、これがアタッチされます。Cloud Runも、何も指定しなければこのサービスアカウントを使います。

!!! warning "既定のサービスアカウントは編集者を持っていることがある"

    組織ポリシーの設定によっては、既定のサービスアカウントにプロジェクトの**編集者**ロールが自動で付きます（2024年5月3日より後に作られた組織では、既定で付かない設定です）。組織のない個人アカウントのプロジェクトでは、付いているものと思って確かめてください。この場合、VM上のプログラムが乗っ取られると、プロジェクトのほとんどのリソースを消せてしまいます。

練習ではそのままでも動きますが、アプリを本格的に動かすなら次の手順にします。

1. アプリ専用のサービスアカウントを作る
2. 必要な事前定義ロールだけを、必要なリソースに付ける
3. VMやCloud Runに、そのサービスアカウントをアタッチする

### サービスアカウントキーは作らない { #no-keys }

サービスアカウントには、**キー**（JSONファイル）を作る機能もあります。キーを持っていれば、どこからでもそのサービスアカウントとして操作できます。そのため、キーがGitにコミットされたり、共有フォルダに置かれたりして漏れると、そのまま悪用されます。

| やりたいこと | キーの代わりに |
| --- | --- |
| VMやCloud Runのアプリから他のサービスを呼ぶ | サービスアカウントを**アタッチ**する |
| 手元のPCで、サービスアカウントの権限を試す | サービスアカウントの**権限借用**を使う |
| 手元のPCで、自分の権限でアプリを動かす | `gcloud auth application-default login` で自分のアカウントを使う |

!!! danger "キーをリポジトリに入れない"

    どうしてもキーが必要な場合でも、ソースコードやGitリポジトリには絶対に入れないでください。漏れたキーは、削除するまで誰でも使えます。

### 権限借用（インパーソネーション） { #impersonation }

**権限借用**は、自分のアカウントで認証したうえで、一時的にサービスアカウントとして振る舞う仕組みです。gcloudでは `--impersonate-service-account` フラグを付けると、短期の認証情報を作ってコマンドを実行します。キーを作らずに、「このサービスアカウントで本当に読めるか」を確かめられます。

権限借用には、そのサービスアカウントに対する**サービス アカウント トークン作成者**ロール（`roles/iam.serviceAccountTokenCreator`）が必要です。

## よく使うコマンド { #commands }

`PROJECT_ID` は自分のプロジェクトIDに置き換えてください。

```bash
# プロジェクトの許可ポリシーを見る（誰にどのロールが付いているか）
gcloud projects get-iam-policy PROJECT_ID

# プロジェクトでロールを付ける・外す
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="user:alice@example.com" --role="roles/viewer"
gcloud projects remove-iam-policy-binding PROJECT_ID \
  --member="user:alice@example.com" --role="roles/viewer"

# ロールにどの権限が入っているかを見る
gcloud iam roles describe roles/storage.objectViewer

# アプリ専用のサービスアカウントを作る
gcloud iam service-accounts create web-app --display-name="Web app"

# 1つのバケットだけ読めるようにする（プロジェクトではなくバケットに付ける）
gcloud storage buckets add-iam-policy-binding gs://BUCKET_NAME \
  --member="serviceAccount:web-app@PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"

# VMを作るときにサービスアカウントをアタッチする
gcloud compute instances create web-server --zone=us-central1-a \
  --service-account=web-app@PROJECT_ID.iam.gserviceaccount.com \
  --scopes=cloud-platform

# Cloud Runにデプロイするときにサービスアカウントを指定する
gcloud run deploy my-service --image=IMAGE_URL --region=us-central1 \
  --service-account=web-app@PROJECT_ID.iam.gserviceaccount.com

# 権限借用：サービスアカウントとしてバケットの中身を見てみる
gcloud storage ls gs://BUCKET_NAME \
  --impersonate-service-account=web-app@PROJECT_ID.iam.gserviceaccount.com
```

!!! tip "あわせて読む"

    権限やサービスアカウント以外も含めた、最初に押さえておきたい設定は[セキュリティの基本](security.md)にまとめています。
