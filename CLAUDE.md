# CLAUDE.md

Project context for Claude Code working in this repository.

## What this is
Personal profile website for **Jaspal Singh** — a clean, modern static site
(technology leadership / portfolio & delivery). Plain HTML + CSS + vanilla JS,
no build step. The writing section is called **Thoughts** (`thoughts.html`); pieces
are flat HTML files in `thoughts/` (no CMS), made by copying
`thoughts/_template.html`. `articles.html` is only a redirect stub for the old URL.

## Important facts to remember
- **Contact email `email@jaspalsingh.consulting` is Jaspal's REAL address — not a
  placeholder.** Do not flag it as a placeholder or change it.
- **LinkedIn:** https://www.linkedin.com/in/jaspalsinghau
- **Custom domain:** `jaspalsingh.consulting` (apex), set via the `CNAME` file and
  hosted at Namecheap. Leave `CNAME` in place on every deploy.
- The GitHub repository is named `profile` (it was renamed from `personal_site`).
- The nav link "Experiments with AI ↗" points to the separate experiments site,
  repo `jaspalsinghau/experiments-with-ai` (renamed from `experiments-with-claude`),
  served at https://experiments.jaspalsingh.consulting/ (the old
  https://jaspalsinghau.github.io/experiments-with-ai/ address redirects there; always link the
  subdomain directly). AI experiments,
  including pieces written by other models such as Gemini, go there, not in Thoughts.

## SEO / AI search
- Every page carries canonical, Open Graph, Twitter and schema.org JSON-LD in `<head>`.
  The full `Person` entity (`https://jaspalsingh.consulting/#person`) lives on `index.html`;
  other pages reference it by `@id`. Keep career facts there, in `llms.txt` and on the
  page in sync.
- New thought pieces: fill the template's SEO block, then update `thoughts.html` JSON-LD,
  `sitemap.xml` and `llms.txt`.
- Keep important facts in static HTML (not JS-only) so non-JS AI crawlers can read them.

## Deployment
- Single pipeline: `.github/workflows/deploy.yml` deploys to GitHub Pages on every
  push to `main` (and via manual `workflow_dispatch`). It auto-enables Pages
  (`enablement: true`) and publishes the repo root.
- Do not add a second Pages workflow — duplicates race and fail.

## Theme
Black / white / grey with an amber-gold accent (`--accent: #f5a623`). Restrained,
accessible animation that honours `prefers-reduced-motion`. Keep the "built
entirely with Claude Code" messaging prominent.

## Local preview
`python3 -m http.server 8000` then open http://localhost:8000
