# よくあるつまずきと次のステップ

チュートリアルで詰まりやすいのは、ほとんどが「プロジェクト」「ゾーン」「ファイアウォール」のどれかの指定もれです。

| 症状 | よくある原因 | 対処 |
| --- | --- | --- |
| `API has not been used in project ...` と出る | Compute Engine APIが未有効 | ステップ1を実行し、数分待つ |
| コマンドで「リソースが見つからない」 | 別のプロジェクトやゾーンを操作している | `gcloud config list` で設定を確認し、`--zone` を付ける |
| ブラウザでページが開かない | https:// で開いている、またはタグとルールが不一致 | http:// で開く。VMのタグとルールのターゲットタグを揃える |
| `ZONE_RESOURCE_POOL_EXHAUSTED` | そのゾーンの空きが一時的に不足 | 同じリージョンの別ゾーン（us-central1-bなど）で作り直す |
| SSHがつながらない | VMの起動直後、またはSSHのルールを削除した | 1〜2分待つ。`default-allow-ssh` があるか確認 |
| 無料のはずが少額請求された | ディスクが「バランス」、リージョンが米国3か所以外、e2-micro以外 | 請求レポートをSKU別に見て原因を特定し、条件を満たすVMに作り直す |

## 次のステップ

- **起動スクリプトで自動化する**：`--metadata-from-file=startup-script=setup.sh` を付けてVMを作ると、nginxの導入までを起動時に自動実行できます。「手作業をコードにする」第一歩です。
- **Cloud Runを試す**：同じWebページをコンテナとしてデプロイすると、OS管理もHTTPS設定も不要になります。VMとの違いを体感するのに最適です。
- **Infrastructure as Code**：Terraformなどで、今回のVMとファイアウォールルールをコードで定義してみましょう。
- **体系的に学ぶ**：Google公式のハンズオンラボ（Google Skills）や、入門資格「Cloud Digital Leader」「Associate Cloud Engineer」が学習の道しるべになります。
