# KIM'S THOUGHTS (`kimnguyen.nyc`)

Static blog built with **Hugo** and hosted on **GitHub Pages**.

## Local Development

```bash
hugo server -D
```

Then open `http://localhost:1313`.

## Writing a New Post

Create a Markdown file in `content/posts/my-post.md`:

```markdown
---
title: "My New Post"
date: 2026-12-03
tags: ["Musing"]
---

Your content here.
```

## GitHub Pages Setup

1. Push this repo to GitHub on the `main` branch.
2. In your GitHub repo, go to **Settings → Pages → Build and deployment → Source** and select **GitHub Actions**.
3. Configure DNS for `kimnguyen.nyc` at your domain registrar:
   - **Apex (`@` / `kimnguyen.nyc`) `A` records:**
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - **`www` `CNAME` record:** `kimpucky.github.io`
4. Once DNS propagates, enable **Enforce HTTPS** in **Settings → Pages** (`static/CNAME` is already configured for `kimnguyen.nyc`).
