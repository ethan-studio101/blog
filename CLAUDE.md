# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 專案說明

這是一個使用 [Hugo](https://gohugo.io/) 搭配 [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 主題建立的個人部落格（Ethan's Studio101）。內容以繁體中文撰寫，推送至 `main` 分支後會自動部署到 GitHub Pages。

網站網址：`https://ethan-studio101.github.io/blog/`

## 常用指令

```bash
# 本地開發（含草稿）
hugo server -D

# 正式建置（壓縮）
hugo --minify

# 建立新文章
hugo new post/your-post-title.md
```

CI 使用的 Hugo 版本：**0.157.0 extended**。主題以 git submodule 管理，clone 後需執行：

```bash
git submodule update --init --recursive
```

## 架構

```
hugo.yaml          # 網站設定：baseURL、主題、params、選單、社群連結
archetypes/        # 文章範本（default.md 預設 draft:true 並自動生成標題）
content/post/      # 所有部落格文章（Markdown）
assets/css/extended/custom.css  # 主題樣式覆寫（文章標題間距、分頁字體大小）
themes/PaperMod/   # git submodule — 請勿直接修改
public/            # 建置輸出，不提交至版本控制
.github/workflows/hugo.yaml  # CI/CD：推送至 main 時自動建置並部署至 GitHub Pages
```

## 文章 frontmatter

文章放在 `content/post/` 目錄下，常用 frontmatter 格式：

```yaml
---
title: ""
date: ""
author: "Ethan"
showToc: true
TocOpen: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
description: ""
tags: []
categories: []
cover:
    image: ""
    alt: ""
    caption: ""
draft: true   # 改為 false 才會公開發布
---
```

## 部署

推送至 `main` 分支會觸發 GitHub Actions 工作流程（`.github/workflows/hugo.yaml`），使用 Hugo 0.157.0 extended 建置後部署至 GitHub Pages。`public/` 目錄為建置產物，不提交至版本控制。
