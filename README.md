# My Discover データ用リポジトリのひな形

[My Discover](https://github.com/mkdr45/my-discover)（ニュースフィードと「あとで読む」本棚の Web アプリ）の、**データ用リポジトリ**のひな形です。
記事・話題・本棚は、このひな形から作った**あなたの非公開リポジトリ**に置かれます。

## 使い方

1. このページのファイル一覧の上にある **Use this template** を押す（メニューが出たら **Create a new repository** を選ぶ）
2. Repository name に `my-discover-data` と入れ、公開範囲を **Private** にして、**Create repository from template** を押す
3. 作ったリポジトリの `sources.json` を開き、`topics`（話題と、検索に使う言葉）を自分好みに書き換えて保存する。作成した直後と、`sources.json` を保存したときに、すぐ記事が集まります（以降は1時間ごとに自動。Actions タブで動きを確かめられます）
4. トークンを作る：GitHub の Settings → Developer settings → Fine-grained tokens。対象は**このデータ用リポジトリだけ**、権限は Contents を Read and write
5. My Discover のアプリを開き、チューニングの「GitHub との連携」に、リポジトリ名（例：`yourname/my-discover-data`）とトークンを入れる

アプリの始め方（このサイトにつなぐだけ／自分のサイトを作る）は、[My Discover の README](https://github.com/mkdr45/my-discover#使い始め方) を見てください。

> 非公開リポジトリの GitHub Actions は、無料プランだと月2,000分までです。1時間ごとの収集で月およそ720分を使います。

## 中身

| ファイル | 役割 |
|---|---|
| `sources.json` | 集める話題・検索の言葉・YouTube チャンネル・RSS |
| `topics.json` | アプリでフォローした話題（アプリが書き込む） |
| `fetch.mjs` | 記事を集めるプログラム（外部ライブラリなし） |
| `.github/workflows/collect.yml` | 1時間ごとに `fetch.mjs` を動かし、`feed` ブランチに `articles.json` を置く |

アプリを使い始めると、本棚（`reading.json`）と郵便受け（`inbox/`）も、このリポジトリに作られます。
