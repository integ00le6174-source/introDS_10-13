# データサイエンス入門 第10〜13回

[資料のトップページ](docs/index.md)から、大学での学びと生成AIについての討議録、研究方針、実験計画を読めます。

公開する原稿は `docs/` に置き、掲載順は [myst.yml](myst.yml) の `project.toc` で指定します。`materials/` には検討段階の原稿、第2回の課題メモ、実験用の配布課題と採点基準を保管しています。このフォルダーは MyST サイトの掲載対象外です。GitHub 上での閲覧範囲はリポジトリの公開設定に従います。

## ローカルで確認する

Node.js と npm が使える環境で、リポジトリのルートから実行します。

```sh
npm install -g mystmd
myst start
```

ターミナルに表示された URL を開いてください。GitHub Pages と同じパスで静的 HTML を生成するコマンドは次のとおりです。

```sh
BASE_URL=/introDS_10-13 myst build --html
```

## GitHub Pages で公開する

リポジトリの **Settings → Pages → Build and deployment → Source** で **GitHub Actions** を選びます。`main` への push をきっかけに[公開ワークフロー](.github/workflows/deploy.yml)が `_build/html/` を配信します。
