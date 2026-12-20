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
- `diagrams/` … 図のSVGソース（PNGの作り方は下記）
- `zensical.toml` … サイト設定とナビゲーション
- `.github/workflows/docs.yml` … `main` へのpushでGitHub Pagesへ自動デプロイ

## 図の作り方

`docs/images/` の図（PNG）は、`diagrams/` にあるSVGから作ります。SVGを編集したら、同じ名前でPNGを書き出します。

```bash
rsvg-convert diagrams/x.svg -o docs/images/x.png
```

`rsvg-convert` はlibrsvgに含まれています（macOSなら `brew install librsvg`）。文字は「Hiragino Sans」（コードはMenlo）で描いているので、ほかの環境では字形や幅が変わることがあります。
