# ROOFLOS (rooflos.com) — improved build, deploy & sale pack

## What was fixed first (most important)
The live domain is **rooflos.com**, but the old file branded the site **ROOFLO** and pointed the canonical URL, Open Graph URL, schema, footer and share links to **rooflo.co**. That tells Google the “real” page is another domain and confuses buyers. This build is consistently **ROOFLOS / https://www.rooflos.com/** everywhere.

Confirmed by owner 2026-12-28: the domain is **.com**, not .co.

## SEO completed in this package
- Specific title: “Best AI Tools Directory 2026: Compare 36 AI Tools | ROOFLOS”
- Meta description written for clicks, one H1, clear H2 structure
- Canonical, robots, Open Graph + Twitter card with a real 1200×630 `og-image.png`
- Schema: Organization, WebSite + SearchAction, CollectionPage, ItemList (12 popular tools), FAQPage matching the visible FAQ
- Static, visible SEO content (not hidden text): “How to choose an AI tool”, coding/research/free-tool guides, and a popular-tools list with real outbound links — because the directory grid itself is JavaScript-rendered
- `robots.txt`, `sitemap.xml`, `site.webmanifest`, `favicon.svg`
- Removed unsourced star ratings/review counts and fake form confirmations (trust/E-E-A-T and buyer due diligence)

## Honest limit: one page cannot “complete” SEO
This package completes the **technical + on-page SEO for the homepage**. Ranking for “best AI tools” against large directories needs, in order:
1. Deploy this package, then Google Search Console → submit `https://www.rooflos.com/sitemap.xml`, request indexing.
2. Replace the Google verification meta + GTM ID with the owner’s/buyer’s own (the old IDs are still in the file).
3. Next phase for real ranking: separate indexable pages per category (e.g. `/ai-coding-tools/`) and per tool, with original comparisons. That is the biggest value-add before/after sale.
4. Earn links (submit to startup/tool directories, Product Hunt-style launches, guest posts). No file can guarantee ranking or traffic.

## Picture list 1 — animation libraries
Loaded for real: **GSAP + ScrollTrigger** (hero/section reveals) and **Lenis** (smooth scroll), both deferred with reduced-motion fallback.
Not loaded as separate libraries: Motion.dev, React Bits, Anime.js, React Spring, AutoAnimate, Rive, Motion Primitives, Magic UI. Those are mostly React component libraries; this site is a single vanilla HTML file. Loading all ten would duplicate the same job, slow the page, and hurt SEO/sale value. Their effects are implemented natively instead (spring-like magnetic/tilt, auto-animating grid/cards, Magic-UI-style polish). A full React rebuild is the only honest way to literally use the React ones — ask if you want that as phase 2.

## Picture list 2 — design rules applied
Mono only for numbers/labels · no filler badges (brand badge, hero eyebrow, section kickers removed) · no repeated labels · no random italics (hero serif italic removed) · one design system · real product first (search + Editor’s Picks, first pick enlarged) · bigger main feature (hero search + first pick) · grouped spacing increased · clear CTAs (“Search tools”, “Submit a tool”, “Compare tools”) · one accent (blue; green/amber badges neutralised) · matching stroke icons · better contrast (muted text darkened) · loading skeletons · useful motion only · specific titles/headings.

## Picture list 3 — micro-interactions applied
Magnetic button (primary CTAs, desktop) · toggle squash (chips/toggles press) · tab pill glide (category bar) · hold-to-confirm (clear saved tools — press and hold) · button-to-progress (Show more / Join the list) · search expand (hero search widens on focus) · skeleton handoff (skeleton cards replaced by real listings) · origin-aware menu (mobile drawer scales from top-right) · velocity tilt (cards tilt with mouse speed) · liquid heart (save heart fills with a spring pop).

## Forms — read before selling
Newsletter and Submit-a-tool have **no backend** in a static file. The old file falsely said “Confirmed/queued”. This build says honestly that signup is not connected and submissions are a local preview only. Before collecting real emails, connect Mailchimp/ConvertKit/Formspree (or similar) and update the privacy text. Disclose this to a buyer; it is a 15-minute connection, hiding it kills trust.

## Deploy (5 minutes)
Upload **all files in this folder** to the rooflos.com web root, keeping names exactly:
`index.html`, `robots.txt`, `sitemap.xml`, `og-image.png`, `favicon.svg`, `site.webmanifest`.
Then check: https://www.rooflos.com/ , /robots.txt , /sitemap.xml , /og-image.png
Force one canonical host (www) with a redirect from the non-www version at your host/DNS.

## Sale listing (ready to paste)
**Title:** ROOFLOS.com — AI Tools Directory Website (36 tools, 10 categories, search + compare)

**Description:** A ready-to-run AI tools directory on a clean .com domain. Visitors can search 36 AI tools across 10 categories, filter by pricing model and platform, save a shortlist, and compare up to three tools side by side. Includes Editor’s Picks, curated tool stacks, dark mode, mobile layout, SEO title/meta/canonical/Open Graph/schema, sitemap and robots file. Built as a fast static site (single HTML file + assets), so hosting is cheap and there is no database to maintain. Ideal for affiliate links, sponsored listings, a newsletter, or expanding into category/tool pages.

**Included:** domain (transfer), full website files, OG image, favicon, sitemap/robots, this handover note.
**Not included / disclose honestly:** no traffic or revenue is claimed; newsletter/submission forms need an email/form provider connected; analytics/Search Console IDs must be replaced with the buyer’s.
**Price note:** it was previously listed at $250 on SICKSAINT. With the domain + SEO fixes, test $250–$490 depending on whether you add category pages first; do not promise income.

## Buyer handover checklist
- [ ] Domain transfer + DNS/hosting access
- [ ] Replace GTM ID and Google site-verification meta
- [ ] Connect newsletter + submission form provider, update privacy text
- [ ] Submit sitemap in Search Console, request indexing
- [ ] Decide affiliate/sponsored-link disclosure before adding paid links
- [ ] Update tool pricing/listings on a schedule (directory value = freshness)
