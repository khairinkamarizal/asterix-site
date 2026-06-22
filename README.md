# Asterix Website

Multi-page, responsive, SEO-optimised marketing site for **Asterix**, built with semantic HTML5 + Tailwind CSS. Dark-first, minimal, editorial. All copy is sourced verbatim from the approved master copy.

## Pages

| File | Page |
|------|------|
| `index.html` | Home (hero, info bento, portfolio brands, capabilities, the Asterix model, why Asterix, broker teaser, about block, live analytics dashboard, FAQ, contact CTA) |
| `how-we-build.html` | The Asterix Model timeline + Why Asterix |
| `broker-partnerships.html` | Broker page + broker enquiry form |
| `about.html` | About, philosophy, brand meaning, who we build with |
| `contact.html` | Contact + dynamic enquiry form |
| `sitemap.xml`, `robots.txt` | Crawl files |

## Preview locally

No build step. Either:

- Open `index.html` directly in a browser, or
- Serve the folder (recommended, keeps relative links + canonical clean):

```bash
# Python
python -m http.server 8080
# then visit http://localhost:8080

# or Node
npx serve .
```

## Production note

This build loads **Tailwind via CDN** (`https://cdn.tailwindcss.com`) for fast preview. **Do not ship the CDN in production.** Compile Tailwind to a static stylesheet:

1. Install Tailwind: `npm install -D tailwindcss`
2. Move the inline `tailwind.config` theme tokens (in each page `<head>`) into `tailwind.config.js`.
3. Build: `npx tailwindcss -i ./src/input.css -o ./dist/styles.css --minify`
4. Replace the CDN `<script>` + inline config in each page with `<link rel="stylesheet" href="styles.css">`.

Also replace the `https://asterix.example/` placeholder domain in canonical/OG/sitemap/robots, add a real `og-image.png`, and fill the TikTok/Telegram `sameAs` URLs in the Organization JSON-LD.

## Tech

- Semantic HTML5: `<header> <nav> <main> <section> <article> <footer>`, one `<h1>` per page.
- Tailwind theme tokens under the `asterix` colour namespace — flat pure-black canvas (`#000`), grayscale only, white inverted CTAs (Vercel/Framer style). No chromatic accent.
- Inter via Google Fonts, system-sans fallback.
- Vanilla JS only: mobile menu toggle, FAQ via native `<details>`, contact form field switching.
- SEO per page: unique title + meta description (≤160 chars), canonical, Open Graph, Twitter card, `theme-color`, Organization JSON-LD (parent: ZFC Management FZCO, areaServed APAC). `FAQPage` schema on home only; `BreadcrumbList` on inner pages.

## Forms

Both forms are **preview-only**: `onsubmit` is prevented, a success note is shown, no data is sent. Search for `TODO: wire to backend` in `broker-partnerships.html` and `contact.html` to connect them.

## Content safety (per master copy §0, §20, §21)

- Copy used verbatim from master copy; no invented stats, testimonials or growth claims.
- No private figures (revenue, deposits, rebates, commissions, conversion rates).
- Legal entity is **ZFC Management FZCO** (not "Asterix FZCO"). Licence No. 55472.
- Versus Trade referred to only as **Preferred Brokerage Platform** — never "Exclusive/Official/Legal Partner".
- Broker page public stats are `[verified metric]` placeholders with a "last updated: Month Year" line — replace with verified numbers before publishing.
- Portfolio stays a single overview page; no individual brand pages.
