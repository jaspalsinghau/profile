# Jaspal Singh — Personal Profile Site

A clean, modern personal profile site for **Jaspal Singh** — technology leadership,
portfolio & delivery. Black / white / grey theme with an amber-gold accent.

🔗 **Live:** https://jaspalsingh.consulting

> **Built entirely with [Claude Code](https://claude.com/claude-code)** by Jaspal Singh —
> backed by this GitHub repository, an automated GitHub Actions pipeline, and GitHub Pages.

## Stack

Plain, dependency-free **static HTML + CSS + vanilla JavaScript** — no framework, no build
step. That keeps it fast, easy to host on GitHub Pages, and simple to extend (thought pieces are
just flat HTML files — no CMS needed).

## Structure

```
.
├── index.html                 # Single-page profile (skills, values, behaviours)
├── thoughts.html              # Thoughts index / listing
├── articles.html              # Redirect stub (old URL) → thoughts.html
├── contact.html               # How to get in touch (email + LinkedIn)
├── 404.html                   # Branded not-found page
├── robots.txt                 # Crawler rules (search + AI) and sitemap pointer
├── sitemap.xml                # Page list for search engines
├── llms.txt                   # Plain-text site summary for AI assistants
├── thoughts/
│   ├── _template.html         # Copy this to create a new piece
│   └── ai-wont-end-work.html
├── assets/
│   ├── css/styles.css         # Design system + all styles
│   ├── js/main.js             # Scroll reveal, stat counters, mobile nav
│   └── favicon.svg
├── CNAME                      # Custom domain (jaspalsingh.consulting)
├── .nojekyll                  # Serve files as-is (no Jekyll processing)
└── .github/workflows/deploy.yml   # CI/CD: deploy to GitHub Pages
```

## Local preview

No build step — just serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Adding a new thought piece

1. Copy the template:
   ```bash
   cp thoughts/_template.html thoughts/my-new-piece.html
   ```
2. Edit the `<title>`, meta description, header (category, title, date) and body
   (use `<h2>`, `<h3>`, `<p>`, `<ul>`, `<blockquote>`, `<a>`).
   The template's head has an SEO block: replace every `SLUG`, `TITLE`, `SUMMARY` and
   `YYYY-MM-DD` (canonical URL, Open Graph, and the JSON-LD `BlogPosting`).
3. Add a card linking to it near the top of the list in **`thoughts.html`**
   (newest first) — copy an existing `<article class="article-card">` block, and add the
   piece to the `blogPost` list in that page's JSON-LD.
4. Add the URL to **`sitemap.xml`** and a one-line summary to **`llms.txt`**.
5. Commit and push to `main` — the pipeline deploys automatically.

## Search & AI discoverability

- Every page has a canonical URL, Open Graph / Twitter tags and schema.org JSON-LD
  (`Person`, `WebSite`, `ProfilePage`, `Blog`, `BlogPosting`, `ContactPage`, `BreadcrumbList`).
- `robots.txt` welcomes search and AI crawlers and points to `sitemap.xml`.
- `llms.txt` is a plain-text site summary for AI assistants (llmstxt.org convention).
  Keep its facts in step with the profile page.
- Key figures (e.g. the stat counters) live in the HTML, not only in JavaScript, so
  crawlers that don't run JS still read them.
- Social preview image: `assets/og-image.png` (1200×630).

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`, which publishes the static
files to GitHub Pages.

### One-time setup

1. **Repo → Settings → Pages → Build and deployment → Source: GitHub Actions.**
2. **Custom domain DNS** for `jaspalsingh.consulting` (apex) — add A records pointing to
   GitHub Pages:
   ```
   185.199.108.153
   185.199.109.153
   185.199.110.153
   185.199.111.153
   ```
   (Optionally add the AAAA records for IPv6.) Then enable **Enforce HTTPS** in
   Settings → Pages once the certificate is issued.

The `CNAME` file in this repo keeps the custom domain configured across deployments.
