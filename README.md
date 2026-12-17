# mmq_portfolio

Personal portfolio of Miguel Quinteiros, built with [Hugo](https://gohugo.io/) and deployed to GitHub Pages.

## Structure

| Path | Content |
| --- | --- |
| `data/homepage.yml` | All page content (texts, education, experience, projects, contact) |
| `hugo.toml` | Site config: menu, sections, SEO description, analytics |
| `static/` | Own files served as-is: `img/`, `documents/` (CVs, reports) |
| `layouts/partials/` | Overrides of the theme's partials (portfolio section, SEO tags) |
| `themes/raditian-free-hugo-theme/` | Vendored copy of the Raditian theme, adapted for recent Hugo |

## Local development

Requires Hugo ≥ 0.158 (the CI uses the version set in `.github/workflows/hugo.yaml`).

```bash
hugo server
```

## Deployment

Every push to `master` builds the site and publishes it to GitHub Pages (`.github/workflows/hugo.yaml`).
The `public/` folder is build output and is not committed.
