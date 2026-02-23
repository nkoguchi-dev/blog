+++
title = 'Hello World'
date = 2026-02-23
tags = ['hugo', 'emacs']
draft = false
+++

ox-hugo + Hugo + GitHub Pages でブログを始めました。

Emacs の Org mode で記事を書いて、ox-hugo で Markdown にエクスポートし、
Hugo でビルドして GitHub Pages にデプロイする構成です。

## 構成

- エディタ: Emacs + Org mode
- エクスポーター: ox-hugo
- 静的サイトジェネレーター: Hugo + PaperMod テーマ
- ホスティング: GitHub Pages
- CI/CD: GitHub Actions
