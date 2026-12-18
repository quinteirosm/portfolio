# mmq_portfolio

Personal portfolio of Miguel Quinteiros, built with [Hugo](https://gohugo.io/) and deployed to GitHub Pages.

## Structure

| Path | Content |
| --- | --- |
| `data/en/homepage.yml`, `data/fr/homepage.yml` | All page content, one file per language (texts, education, experience, projects, contact) |
| `assets/icons/` | SVG icons for project buttons ([Remix Icon](https://remixicon.com), Apache-2.0). In `homepage.yml`, write `icon: "ri:<file name>"`, e.g. `ri:file-text-line` |
| `i18n/` | Interface strings (theme toggle, language menu, 404 page) |
| `hugo.toml` | Site config: languages (EN at `/`, FR at `/fr/`), menus, SEO description, analytics |
| `static/` | Own files served as-is: `img/`, `documents/` (CVs, reports), `css/site.css` (header switches, dark mode, image reveal), `js/site.js` |
| `layouts/partials/` | Overrides of the theme's partials (header, footer, portfolio section, SEO tags, language and colour-mode detection) |
| `themes/raditian-free-hugo-theme/` | Vendored copy of the Raditian theme, adapted for recent Hugo |

## Language and colour mode

- On a first visit to `/`, a browser whose preferred languages put French before English is sent to `/fr/`; every other language gets English. An explicit choice in the EN | FR switch is remembered.
- The colour mode follows the system setting until the visitor uses the toggle, which is remembered.

## Contact form

Set `web3formsKey` in `[params.contactForm]` of `hugo.toml` to send the form through
[Web3Forms](https://web3forms.com) (free; the key is public by design, the e-mail address never appears in the page).
Left empty, the form uses the FormSubmit address from `data/*/homepage.yml`.
After sending, the visitor comes back to the page with `?sent=1` and sees a confirmation.

## Scraping protection

Switches in `[params.protection]` of `hugo.toml`:

- `blockAI`: `robots.txt` rules for AI crawlers, plus `noai` and `tdm-reservation` tags in every page.
- `blockScrapers`: `robots.txt` rules for SEO and data-mining crawlers (search engines stay allowed).
- `hideEmail`: the e-mail address and form endpoint are stored encoded and assembled by `js/site.js`.

These are requests that well-behaved crawlers follow; nothing on a public static site stops one that ignores them.
Crawlers only read `robots.txt` at the root of the domain, and GitHub Pages serves this project under `/portfolio/`:
the file that counts is the one in [quinteirosm.github.io](https://github.com/quinteirosm/quinteirosm.github.io).
When the crawler lists here change, update that file too.

## Local development

Requires Hugo ≥ 0.158 (the CI uses the version set in `.github/workflows/hugo.yaml`).

```bash
hugo server
```

## Deployment

Every push to `master` builds the site and publishes it to GitHub Pages (`.github/workflows/hugo.yaml`).
The `public/` folder is build output and is not committed.
