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

## CoderLegion copies

The folder `coderlegion/` holds a copy of each post for [CoderLegion](https://coderlegion.com), with the same file name as the post. Nuxt Content does not read it, and no workflow publishes it: you post each copy by hand. The copies follow the [CoderLegion guest blog checklist](https://coderlegion.com/guest-blog-checklists).

A copy has no front matter, because CoderLegion shows a pasted front matter as text. Paste the whole file into the editor, and fill in the form with the values below. The source URL marks the post as published first on codejourney.io.

| File | Title | Tags | Source URL |
|------|-------|------|------------|
| `affordable-kubernetes-the-best-options.md` | Affordable Kubernetes: The best options | kubernetes, devops, terraform, linux | https://codejourney.io/blog/affordable-kubernetes-the-best-options |
| `grafana-gitsync-on-azure-devops.md` | Grafana GitSync on Azure DevOps | azuredevops, monitoring, observability, kubernetes | https://codejourney.io/blog/grafana-gitsync-on-azure-devops |
| `migrate-nexus-to-azure-artifacts.md` | Migrate Nexus to Azure Artifacts | azuredevops, devops, python, migration | https://codejourney.io/blog/migrate-nexus-to-azure-artifacts |

Upload the cover from `public/images/<slug>/cover/cover-coderlegion.png` (1000x420 pixels; CoderLegion wants JPG or PNG). Preview the post before you submit it.

How a CoderLegion copy differs from the dev.to copy:

- No `<details>` or `{% details %}`: CoderLegion does not document either, so collapsed parts became normal headings.
- Boxes are CoderLegion "markdown divs": `div-green` (Tip), `div-blue` (Note), `div-red` (Caution). Markdown is not read inside a div, so the text in a box uses HTML (`<code>`, `<a>`, `<strong>`).
- Only `##` and `###` headings, with words a reader would search for.
- In a code block, a comment line starts with a space (` # comment`). CoderLegion turns every line that starts with `# ` into an `<h2>` heading, even inside a code block.
- In a code block, a YAML document separator is `--- # next document`. CoderLegion turns a line followed by a bare `---` into a heading, even inside a code block.
- A table cell with `<br>` uses HTML only (`<strong>`, `<code>`): CoderLegion does not read Markdown in such a cell.
- Each outside link appears once.
- The conclusion has 6 to 8 lines with the key terms in bold.
- Image URLs point at `https://raw.githubusercontent.com/hayone1/codejourney-blog/main/public/images/...`, like the dev.to copy, and use the PNG copies of the diagrams.
