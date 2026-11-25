# codejourney-blog

Content for the codejourney site. The site (`codejourney` repo) reads Markdown from `content/blog/` with Nuxt Content.

## Writing a post

Add `content/blog/<slug>.md`:

```md
---
title: My post
description: One-sentence summary (used for SEO and cards).
date: 2026-11-03
updated: 2026-11-10        # optional, boosts freshness ranking
category: DevOps
tags: [kubernetes, docker]
image: /images/my-post/cover/cover.png # optional, see "Images" below
featured: false            # featured posts rank higher on the home page
draft: false               # drafts are hidden in production
minRead: 6
author:
  name: Boluwatife Morawo
  avatar: https://github.com/<you>.png
---
```

Body supports Markdown plus Nuxt UI prose components (`::callout`, `::tip`, `::code-group`, etc.).

## Images

Images live in `public/images/`. Each post has its own folder with the same name as the post file (`<slug>`):

```text
public/images/
  common/                  # images that several posts share
  <slug>/
    cover/cover.png        # the `image` in the front matter
    diagrams/              # draw.io diagrams (*.drawio.svg) and their PNG copies for dev.to
    screenshots/
```

A post refers to an image by its path from the site root, for example `/images/<slug>/screenshots/save-dashboard.png`. The dev.to copy uses `https://raw.githubusercontent.com/hayone1/codejourney-blog/main/public/images/<slug>/...` instead.

## Publishing flows

1. **Git:** merge to `main`. The site rebuilds and pulls the new content.
2. **Nuxt Studio:** edit visually at `https://<site>/_studio`. Studio commits to the `studio` branch, and the `studio-pr` workflow opens (or updates) a pull request into `main`.
