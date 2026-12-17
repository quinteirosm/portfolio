# mmq_portfolio

Personal portfolio of Miguel Quinteiros, built with [Hugo](https://gohugo.io/) and deployed to GitHub Pages.

## Structure

| Path | Content |
| --- | --- |
| `data/en/homepage.yml`, `data/fr/homepage.yml` | All page content, one file per language (texts, education, experience, projects, contact) |
| `i18n/` | Interface strings (theme toggle, language menu, 404 page) |
| `hugo.toml` | Site config: languages (EN at `/`, FR at `/fr/`), menus, SEO description, analytics |
| `static/` | Own files served as-is: `img/`, `documents/` (CVs, reports), `css/site.css` (header switches, dark mode, image reveal), `js/site.js` |
| `layouts/partials/` | Overrides of the theme's partials (header, footer, portfolio section, SEO tags, language and colour-mode detection) |
| `themes/raditian-free-hugo-theme/` | Vendored copy of the Raditian theme, adapted for recent Hugo |

## Language and colour mode

- On a first visit to `/`, a browser whose preferred languages put French before English is sent to `/fr/`; every other language gets English. An explicit choice in the EN | FR switch is remembered.
- The colour mode follows the system setting until the visitor uses the toggle, which is remembered.

## Local development

Requires Hugo ≥ 0.158 (the CI uses the version set in `.github/workflows/hugo.yaml`).

```bash
hugo server
```

## Deployment

Every push to `master` builds the site and publishes it to GitHub Pages (`.github/workflows/hugo.yaml`).
The `public/` folder is build output and is not committed.
