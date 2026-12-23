# aadhilanwar.dev

Personal site of Aadhil Anwar. Built with Jekyll, hosted on GitHub Pages.

## Run locally

```bash
bundle install
bundle exec jekyll serve
```

Then open `http://localhost:4000`. The deploy workflow builds with Ruby 3.1.

## Edit the content

| What | Where |
|---|---|
| Name, description, about paragraph, links | `_data/profile.yml` |
| Current job | `_data/experience.yml` |
| Projects | `_data/projects.yml` |
| Research | `_data/research.yml` |
| Certifications and other credentials | `_data/credentials.yml` |
| Posts | `_posts/YYYY-MM-DD-slug.md` |

## Rebuild the resume

The source is `tools/resume.tex`. Compile it with [Tectonic](https://tectonic-typesetting.github.io):

```bash
tectonic --outdir assets tools/resume.tex
```

## Deploy

A push to `main` builds the site, deploys it to GitHub Pages and purges the Cloudflare cache.

## Licence

[MIT NON-AI](LICENSE): use the code, but not to train AI models. Posts, images and the resume are not
part of the licence: all rights reserved. The fonts in `assets/fonts/` are under the SIL Open Font
License. The `impeccable` skill in `.agents/`, `.claude/` and `.github/` is Apache 2.0.
