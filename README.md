# Google Cloud入門

クラウド未経験の開発者向けに、Google Cloudの全体像・用語集・主要サービスの解説（Compute Engine、Cloud Run、Cloud Storage、Cloud SQL、VPC、IAM、セキュリティ）と、gcloud CLIを使ったチュートリアルをまとめたサイトです。[Zensical](https://zensical.org/)で管理し、GitHub Pagesで公開しています。

公開URL: https://atinfinity.github.io/google-cloud-intro/

## ローカルでプレビュー

```bash
pip install zensical
zensical serve
```

ブラウザで http://localhost:8000 を開くと、編集内容がその場で反映されます。

## 構成

- `docs/` … ページのMarkdownと画像
- `zensical.toml` … サイト設定とナビゲーション
- `.github/workflows/docs.yml` … `main` へのpushでGitHub Pagesへ自動デプロイ
