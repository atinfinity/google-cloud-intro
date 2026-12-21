# Google Cloud入門：用語集・サービス解説・チュートリアル

このサイトを読み終えると、Google Cloud（GCP）の全体像と頻出用語がわかり、自分の手で仮想マシン（VM）やコンテナを動かしてWebページを公開できるようになります。想定読者は「コードは書けるけれど、クラウドは触ったことがない」開発者です。

クラウドの解説は用語の多さで挫折しがちです。そこでこのサイトは、次の順番で進めます。

1. **[全体像をつかむ](overview.md)**：Google Cloudとは何か、どんな部品でできているか（図解）。[主要サービス早見表](services.md)もあります
2. **3つの土台を押さえる**（[リソース階層](resource-hierarchy.md)・[リージョンとゾーン](regions-zones.md)・[料金と無料枠](pricing.md)）
3. **[用語集](glossary.md)で辞書を作る**：記事に出てくる主な用語を193個、用語集にまとめています
4. **[gcloud CLIの基本](gcloud-basics.md)を知る**：コマンドの形、既定値の設定、認証。チュートリアルの前に一読しておくと迷いません。慣れてきたら[出力を整える](gcloud-format.md)方法も練習する
5. **[手を動かす](tutorial.md)**：Compute EngineでVMを作り、Webサーバーを公開し、最後に片付ける（仕組みは[Compute Engineの解説](compute-engine.md)）。続けて[起動スクリプト](tutorial-startup-script.md)で自動化する
6. **[コンテナで動かす](tutorial-cloud-run.md)**：同じページをCloud Runにデプロイし、VMとの違いを体感する（仕組みは[Cloud Runの解説](cloud-run.md)）
7. **[ファイルを置く](cloud-storage.md)**：Cloud Storageの仕組みを知り、[CLIでバケットを操作する](tutorial-storage.md)。[静的サイトの公開](tutorial-static-site.md)にも挑戦する
8. **[データを集計する](tutorial-bigquery-sandbox.md)**：BigQueryサンドボックスで、公開データと自分のCSVをSQLで集計する。クレジットカードの登録がいらないので、最初に試してもかまいません。続けて[練習問題](bigquery-exercises.md)でSQLを練習する（仕組みは[BigQueryの解説](bigquery.md)）
9. **[コードで作る](tutorial-terraform.md)**：Terraformで、最初のチュートリアルと同じVMとファイアウォールルールをコードから作り、まとめて片付ける。続けて[Cloud BuildでCI/CD](tutorial-cicd.md)を組み、GitHubへのpushでCloud Runまで自動でデプロイする
10. **もう一歩深く**：必要に応じて[GKE（Kubernetes）](gke.md)・[Cloud SQL](cloud-sql.md)・[Pub/SubとCloud Run functions](pubsub-functions.md)・[VPCネットワーク](vpc.md)・[IAMとサービスアカウント](iam.md)・[セキュリティの基本](security.md)・[Cloud LoggingとMonitoring](logging-monitoring.md)を読む

詰まったときは[よくあるつまずきと次のステップ](troubleshooting.md)を、公式ドキュメントをたどりたいときは[参考リンク](references.md)を見てください。

最初の[Compute Engineのチュートリアル](tutorial.md)は、ブラウザで操作する**コンソール**（GUI）と、コマンドで操作する**gcloud CLI**の両方を併記しています。最初はGUIで流れをつかみ、2周目にCLIで同じことを試すのがおすすめです。2つ目以降のチュートリアルは、Cloud Shellで実行する**gcloud CLI**を中心に進めます。

!!! note "情報の時点"

    料金や無料枠の条件は変わることがあります。このサイトの情報は2026年11月時点のものです。実際に操作する前に、公式の料金ページも確認してください。
