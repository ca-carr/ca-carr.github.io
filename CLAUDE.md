# CLAUDE.md for cacarr.com

Personal website of Dr Christopher Carr: Lecturer, Department of Computing, Atlantic Technological University (ATU), Ireland, since 2026. Previously Lecturer at the University of Exeter (2022 to 2026), so Exeter is always past tense. Contact email on the site: christopher [dot] carr [at] atu [dot] ie (kept obfuscated). Served by **GitHub Pages** from the `main` branch at the custom domain in [CNAME](CNAME) (`cacarr.com`).

## Design principles (non-negotiable unless the owner says otherwise)

- Base text size is deliberately small (0.9375rem); owner asked for smaller text and a small photo.
- **Hand-written HTML + one CSS file. No JavaScript. No external resources.** No CDNs, web fonts, trackers, analytics, embeds or iframes.
- Every page carries a Content-Security-Policy meta tag:
  `default-src 'none'; style-src 'self'; img-src 'self'; base-uri 'none'; form-action 'none'`.
  Inline `style="..."` attributes and `<style>` blocks are **blocked** by this; put all styling in [assets/style.css](assets/style.css).
  The only `<script>` allowed is the `application/ld+json` data block on the home page (not executed, so the CSP doesn't affect it).
- No build step, no package manager, no tests, no CI. Edit, commit, push to `main` → live in ~1 minute.
- `.nojekyll` is present, so GitHub Pages serves files verbatim (`_`-prefixed paths would be served too).
- History: this replaced an al-folio/Jekyll export in Dec 2026 (branch `minimal-site`). A `polyfill.io` include was removed earlier (`98b84a1`) after that domain's 2024 supply-chain hijack, which is why external scripts are banned.

## Structure

The site is split into **academic** and **industry** sides. Keep them separate.

| Path | Side | Content |
|---|---|---|
| [index.html](index.html) | Academic | Bio, two "doors" (Academic / Industry), current projects, interests, contact |
| [publications/index.html](publications/index.html) | Academic | Selected publications grouped by year (`ul.pubs`) |
| [teaching/index.html](teaching/index.html) | Academic | Modules by institution, supervision note and sample MSc topics |
| [industry/index.html](industry/index.html) | Industry | Siignd, Lybell Graphchain, Graphchain AS, Deloitte; industry talks/media |
| [summary.html](summary.html) | Both | One-page plain summary (owner's own page; lightly styled) |
| [404.html](404.html) | n/a | Uses **absolute** paths (`/assets/...`) because it is served at arbitrary URLs |
| [blockchainbook/](blockchainbook/index.html), [blockchain-book/](blockchain-book/index.html) | n/a | Meta-refresh redirects to https://blockchainbook.cacarr.com |
| [cv/](cv/index.html) | n/a | Redirect to home. The CV page was dropped by the owner (Dec 2026); its full text is in git history (commit `0f01173`). Don't re-add a CV unless asked. |
| [sitemap.xml](sitemap.xml), [robots.txt](robots.txt) | n/a | SEO. Update `lastmod` and add new pages here. |
| `assets/style.css`, `assets/favicon.svg`, `assets/img/photo.jpg` | n/a | The only assets. Photo is a 320×320 EXIF-stripped headshot, shown as a small round image floated beside the intro. |

## Editing conventions

- **Nav and footer are duplicated in every page** (deliberately; no templating). When changing them, update all pages: `grep -l 'site-header' -r --include=*.html .`
  The nav item for the current page gets `aria-current="page"`. The Industry item has `class="industry"` (visual divider).
- Internal links are **relative** (`../teaching/index.html`) so pages work from disk, except in `404.html`.
- New page checklist: copy an existing page of the same depth, update `<title>`, description, canonical, nav `aria-current`; add to nav on **all** pages and to `sitemap.xml`.
- New images: resize (≤ ~1200px wide), strip EXIF, keep under ~150 KB, add `width`/`height` and `alt`.
- External links: plain `<a href>`; no `target="_blank"` needed.
- Content is British English ("specialising", "organiser"), `lang="en-GB"`. Keep the owner's voice; never invent or embellish publications, roles, dates or awards. Ask.
- Footer year is hard-coded (`© 2026`); bump it across all pages each year.
- Preview: `python3 -m http.server 8000` from the repo root (note: it won't serve the custom 404).
- Commit messages in this repo are short and informal.

## Known open content questions (ask the owner before "fixing")

- CBDC paper: the publications page says "SSRN 4297921, 2022"; the old CV said "Heliyon, Elsevier". The owner is unsure, so it stays as SSRN. Don't change it without checking.
- Graphchain role (settled Dec 2026): the industry heading is just "Graphchain: founder". Graphchain AS (Norway, co-founder and CEO) is still listed separately as a previous role.
- Academic talks and awards lived only on the removed CV page; the owner may want some back (e.g. a short Talks section).

### Questions parked by the owner (Dec 2026): raise these when relevant, one at a time
- ATU title: keep "Lecturer, Department of Computing", or add a specialism (and in what wording)?
- Which ATU campus? The contact line only says "Ireland".
- Graphchain AS (Norway, co-founder and CEO): keep it as a separate previous role or merge it into "Graphchain: founder"?
- The Erdős-number "reach out ;)" line on the home page: keep it?
- Industry in the nav, or only linked from the home page?
- Who maintains the site going forward, and would a yearly (January) reminder be useful? It would cover the © year, module years and a link check.
- Post-launch security steps (owner to do): 2FA/passkey on GitHub; Pages "Enforce HTTPS"; verified domain; branch protection on main; registrar lock, 2FA and DNSSEC; a CAA record for letsencrypt.org; check the blockchainbook subdomain isn't dangling; resubmit the sitemap in Search Console.
