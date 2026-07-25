# My Blogsite (Jekyll + GitHub Pages)

Ek simple blogsite jo **Jekyll** se generate hota hai aur **GitHub Pages** par
deploy hota hai. Har `git push` par GitHub Actions automatically build + publish
karta hai.

## Local par run karna (preview)
```bash
cd myblog
bundle install
bundle exec jekyll serve      # http://localhost:4000 par khulega
```
Sirf build chahiye to: `bundle exec jekyll build` (output `_site/` me aata hai).

## Naya post add karna
`_posts/` folder me naya file banao: `YYYY-MM-DD-title.md`
```markdown
---
layout: post
title:  "Post ka title"
date:   2026-07-26 12:00:00 +0530
categories: jekyll update
---

Markdown content...
```

## GitHub par deploy karna (pehli baar)
1. GitHub par naya repo banao (e.g. `myblog`).
2. Local me git init karo aur push karo:
   ```bash
   cd myblog
   git init
   git add .
   git commit -m "initial blog"
   git branch -M main
   git remote add origin https://github.com/<username>/myblog.git
   git push -u origin main
   ```
3. Repo **Settings → Pages** me: Source = **GitHub Actions**.
4. Push karte hi workflow automatically site publish karega.
   URL: `https://<username>.github.io/myblog/` (project page) ya
   `https://<username>.github.io/` (user/org page).

Agar **project page** hai to `_config.yml` me `baseurl: "/myblog"` set karo.

## Files
- `Gemfile` — Jekyll + minima theme + feed plugin
- `_config.yml` — site config
- `_posts/` — blog posts (Markdown)
- `.github/workflows/pages.yml` — auto deploy to GitHub Pages
