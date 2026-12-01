# AAPHD Website

This repository holds the source files for the AAPHD website.

## Live site

**Live:** https://aaphd.org (from December 8, 2026), hosted on **Cloudflare Pages**.
**Test address:** https://aaphd-website.pages.dev (the same site, hidden from search engines).

## Where the source files live

**This GitHub repository is the source of truth. There is no other copy that matters.**

Any file changes committed to the `main` branch auto-deploy to the live site within about a minute. There is no manual publish step.

### What is *not* the website source

- **The AAPHD Google Shared Drive** is for board materials, financial records, meeting notes, and other organizational documents. **Editing files in the Shared Drive will not change the website.** Please do not copy website files into the Shared Drive — a stale duplicate creates confusion and drifts out of sync with what's actually live.
- **Any downloaded copy** of the site on someone's local computer is a snapshot in time and should be treated as read-only.
- **The WordPress site currently at aaphd.org** is a separate legacy site being replaced by this one during the migration.

## How changes reach the live site

1. A developer (or Claude, working with a developer) edits the files in a local working copy of this repository.
2. The changes are committed and pushed to the `main` branch on GitHub.
3. Cloudflare Pages deploys automatically within about a minute. There is no build step.

Any commit to `main` is live. Check changes in a local preview first.

### A note for non-developers

The GitHub website has an edit button (pencil icon) on every file. Clicking it and then "Commit changes" publishes the edit to the live site immediately. Please do not use this unless you know exactly what you are changing.

## Hosting notes

- **Hosting:** Cloudflare Pages, connected to this repository's `main` branch (no build command, output folder `/`).
- **Headers and redirects:** `_headers` (security headers, noindex on the test address) and `_redirects` (old addresses to new pages) are read by Cloudflare Pages.
- **Search:** `robots.txt` and `sitemap.xml` are at the site root. The sitemap lists every page; regenerate it when pages are added.
- **Analytics:** Cloudflare Web Analytics, switched on in the Cloudflare dashboard (no code on the pages).

## Who to contact

- **For content questions and priorities:** Julie Reynolds (AAPHD President, through April 2027), then AAPHD's Executive Director office.
- **For technical/code changes:** FactorUp (the current developer) until handoff is complete, then whoever AAPHD engages as the successor developer.

## Technical notes for developers

This is a **static HTML site** — no build tool, no framework, no server-side code. Any text editor works. Every page is standalone HTML that references shared CSS (`css/styles.css`) and JS (`js/main.js`).

**Structure:**
- ~50 top-level pages at the repository root
- 21 additional pages for EDI Hub articles (`learn-edi-*.html`)
- Every page carries its own copy of the nav, footer, favicon link, and head metadata — there is no shared template. Global changes (nav, footer, favicon) must be applied to every HTML file. Use `grep -L "<new-thing>" *.html` after any global change to confirm zero misses.

**Fonts:**
- Inter (via Google Fonts) — body, UI, and H2/H3/H4
- Fraunces (via Google Fonts) — H1 headings only

**Colors:**
- Defined once as CSS custom properties at the top of `css/styles.css`. Any palette change is a one-place edit that cascades to every element.

**Cache-busting:**
- CSS, JS, and the favicon are referenced with a `?v=YYYYMMDDHHMM` query string on every page (68 total references).
- Any commit that modifies `css/styles.css`, `js/main.js`, or `assets/logo.svg` should bump this version across all HTML pages in one pass. Browsers cache assets, and mobile browsers cache more aggressively; without the version bump, users see stale content until their cache expires.
- Bump script (from repository root):
  ```bash
  python3 -c "
  import re, glob, time
  v = time.strftime('%Y%m%d%H%M')
  for f in glob.glob('*.html'):
      c = open(f).read()
      c = re.sub(r'styles\.css\?v=[^\"]*', f'styles.css?v={v}', c)
      c = re.sub(r'main\.js\?v=[^\"]*',    f'main.js?v={v}',    c)
      c = re.sub(r'logo\.svg\?v=[^\"]*',   f'logo.svg?v={v}',   c)
      open(f, 'w').write(c)
  "
  ```
- A `Cache-Control` header in `_headers` could replace this system later. It's fine to leave as is.

**Deploy:**
- Cloudflare Pages watches the `main` branch. There is no `.github/workflows/` folder and no build step. Push to `main`, done.

**Design reference:**
- See `docs/design-standards.md` for the colors, components and layout rules.
