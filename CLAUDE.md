# Project: aadhilanwar.dev

Personal site of Aadhil Anwar, network security engineer at GoDaddy.

## Stack

- Jekyll 3.10 through the `github-pages` gem, built with Ruby 3.1 in GitHub Actions
- GitHub Pages (repo `aadhil-anwer/port-new`, branch `main`), behind Cloudflare
- Fonts: Inter and JetBrains Mono, self-hosted in `assets/fonts/`. No third-party requests.
- Dark theme only. `js/main.js` runs the phone menu.

## Structure

```
_data/profile.yml       Name, description, about paragraph, links
_data/experience.yml    Current job, for llms.txt
_data/projects.yml      Projects page
_data/research.yml      Independent research
_data/credentials.yml   Certifications and other credentials
_data/books.yml         Bookshelf entries
_includes/icons.html    Icon sprite
_includes/entry.html    One titled entry with an optional status
_layouts/               default.html, post.html, redirect.html (old URLs)
_posts/                 Posts.
index.html              Home: about, research, credentials
projects.html           Project cards, at /projects/
blog.html               All posts, at /blog/
bookshelf.html          Reading list, not linked from the navigation
js/main.js              Phone menu
css/style.css           All styles
assets/resume.pdf       Built from tools/resume.tex
llms.txt, humans.txt    Text summaries, built from the same data where possible
```

`/about/` and `/contact/` redirect to the home page.

## Rules

- Facts live in `_data/`. Do not repeat them in templates.
- The resume does not read `_data/`. When facts change, edit `tools/resume.tex` too, rebuild (see README) and commit the PDF.
- Every claim on the site needs a source Aadhil can point to. Do not invent any.
- Voice: see `PRODUCT.md`.
- A push to `main` deploys. Ask first.

## Design

See `DESIGN.md`.
