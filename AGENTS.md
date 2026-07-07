# AGENTS.md

このリポジトリは、Hugo + PaperMod で構成された公開ブログである。GitHub Pages で公開する。

## リポジトリ概要

- サイトジェネレータ: Hugo
- テーマ: PaperMod（`themes/PaperMod` Git submodule）
- サイト設定: `hugo.toml`
- 記事本文: `content/posts/*.md`
- デプロイ: `.github/workflows/hugo.yml`
- 公開URL: `https://nkoguchi-dev.github.io/blog/`

`main` への push をトリガーに GitHub Pages へのデプロイが走る。`draft = false` への変更、commit、push は公開操作として扱う。

## Git 運用

- 記事を追加・編集する時は、作業用ブランチを作成する。
- agent はユーザーの明示許可なく `main` へマージしない。
- agent はユーザーの明示許可なく `main` へ直接 push しない。
- 公開状態を変える変更（`draft = false`、公開済み記事の大幅変更など）は、実行前にユーザーへ確認する。

## 記事作成ルール

- 新規記事は `content/posts/` に作成する。
- ファイル名は小文字ケバブケースにする。
- front matter は TOML `+++` 形式にする。
- 新規記事は、明示的に公開する場合を除き `draft = true` で作成する。
- `date` と `lastmod` は日本時間のオフセット付きで記録する。
- タグは少数に絞る。

標準 front matter:

```toml
+++
title = "記事タイトル"
date = 2026-07-08T00:00:00+09:00
lastmod = 2026-07-08T00:00:00+09:00
tags = ["tag"]
draft = true
+++
```

## 編集対象外

以下は生成物、ローカルファイル、または外部管理のため、原則として source content として編集しない。

- `public/`
- `resources/_gen/`
- `.hugo_build.lock`
- `static/ltximg/`
- `themes/PaperMod/`（submodule 更新を意図する場合を除く）

## 検証

生成物をリポジトリ内に書き込まずにビルド確認する場合:

```sh
hugo --source . \
  --destination /tmp/blog-hugo-check \
  --cacheDir /tmp/blog-hugo-cache \
  --gc \
  --minify \
  --baseURL https://nkoguchi-dev.github.io/blog/ \
  --noBuildLock
```
