# hotatecorgi

「投資家コーギー ほたて」のブログ（https://hotatecorgi.com/）です。
Hugo + PaperMod テーマで、Cloudflare Pages へデプロイします（ビルドコマンド: `hugo --minify`、出力ディレクトリ: `public`、環境変数 `HUGO_VERSION` に使用バージョンを指定）。

## 構成

- `content/posts/` … 記事（Markdown）
- `content/about.md` … プロフィール
- `content/search.md` … サイト内検索
- `hugo.toml` … サイト設定
- `assets/css/extended/custom.css` … カスタムCSS

## 記事の追加

1. `content/posts/` に `slug.md` を作る（`hugo new posts/slug.md` でも可）
2. front matter の `title` / `date` / `description` / `categories` / `tags` を埋める
3. アフィリエイトリンクを含む記事は、冒頭に「この記事にはアフィリエイトリンクが含まれています。」と明記する
4. 画像はリポジトリ内の `static/images/` に置いて `/images/ファイル名` で参照する（外部ホストの画像URLは使わない）
5. `draft: false` にして main へマージすると公開される

## ローカル確認

```bash
git submodule update --init --recursive
hugo server -D
```

## 注意

- 投資記事は情報が古くなりやすいので、数字・制度・銘柄情報は更新日を確認してリライトする
- 特定銘柄の購入をすすめる表現は避け、個人の経験・考え方として書く
