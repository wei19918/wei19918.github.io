# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Start local dev server
hugo server

# Build the site
hugo

# Build including draft posts
hugo server -D
```

## Architecture

This is a Hugo blog using the [hugo-theme-stack](https://stack.jimmycai.com) theme (located in `themes/hugo-theme-stack/`).

**Site configuration:** `hugo.yaml` — contains languages, params, menus, permalink structure, and markup settings.

**Languages:** Bilingual site — English (`en`, default) and Traditional Chinese (`zh-tw`). Every content file should have a pair: `index.md` and `index.zh-tw.md`.

**Content structure:**
- `content/post/photography/` — Photography posts (travel/nature photo essays)
- `content/post/tech-sharing/` — Tech articles (category: `Tech-Notes`)
- `content/page/` — Static pages (about, archives, search, links, photography index)
- `_photo_md_template/` — Template files for new photography posts
- `_post_archive/` — Archived/unused posts

**Post front matter (TOML format):**
```toml
+++
author = "CY Chang"
title = "Title, Location"
date = "YYYY-MM-DD"
description = ""
tags = ["photography", "RegionTag"]
categories = ["photography"]
category_group = "photography"   # required to separate photography from tech in archives
series = ["RegionName"]
image = "image_1.jpeg"
+++
```

Tech posts use `categories = ["Tech-Notes"]` and omit `category_group`.

**Custom layouts** (in `layouts/_default/`):
- `archives.html` — Excludes photography posts (filters by `category_group != "photography"`)
- `photography.html` — Shows only photography posts (filters by `category_group == "photography"`)

**Images:** Stored alongside the `index.md` in each post directory, named `image_1.jpeg`, `image_2.jpeg`, etc. Referenced in markdown as `![](image_N.jpeg)`.

**i18n:** Custom translation strings live in `i18n/`. Theme translations are in `themes/hugo-theme-stack/i18n/`.
