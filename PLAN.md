# Wonderkin Shop: Shopify Portfolio Build Plan

Goal: close the Shopify gap with public proof built to senior standards. The product line, the brand-level web design, a custom Liquid theme on a token-driven design system, an order webhook integration, and a WooCommerce to Shopify migration tool. Live at `shop.wonderkin.net`.

Proof a reviewer sees: the live public store, the public GitHub repo (commit history, CI, architecture decisions), and the README with design and performance evidence.

## Fast track: what to show before applying (target 3 days)

I am applying to Shopify roles now, so the first milestone is a small but real, public, senior-quality slice. Everything here is a thin version of a later phase, built to the same standards, and later phases extend it rather than redo it.

**Day 1: foundation and products**
1. Phase 0 in full: client transfer store (created in the Dev Dashboard), Skeleton scaffold, monorepo, CI with Theme Check, typecheck and Vitest.
2. Phase 1 slim: `wonderkin.tokens.json` with color, type, spacing and radius; the token build to CSS variables with tests; contrast tests in CI; a one-page style guide.
3. Phase 2 slim: 4 products only (2 learning packs, 1 sticker set, 1 gift card). Each pack gets a print-ready cover and 2 sample worksheets as PDF. The render script produces all store images in one command.

**Day 2: design and theme**
4. Phase 3 slim: home and product page designed as static HTML at desktop and phone width. I approve them.
5. Phase 4 slim: metafields for age range, what's inside and page count; catalog CSV generated from source; age collections.
6. Phase 5 slim: home, collection, product and cart templates matching the approved designs, with proper responsive images and self-hosted fonts.
7. Phase 6 slim: two custom sections, the age picker and the metafield-driven "What's inside".

**Day 3: checkout and go public**
8. Phase 7 slim: variant picker without page reload, cart with discount code, Bogus Gateway test orders.
9. Lighthouse run on home and product (mobile), scores into the README. Fix anything under 90.
10. Phase 11: Basic plan (check the current intro offer), `shop.wonderkin.net` connected, password removed, demo banner on.
11. README: what it is, architecture summary, style guide and design screenshots next to the live store, Lighthouse scores, and a short "In progress" list (order webhook app, migration tool, full CI quality gates).

**Ready to apply when:** the store is live and public, the repo is public with green CI, and the README shows the design and the scores. Applications describe it honestly as a Shopify store I am building, with the webhook app and migration tool still in progress.

**After applying:** finish the full phases in order, starting with Phase 8 (order webhook) and Phase 9 (migration tool), since those match the integration and migration requirements in most Shopify job posts.

## Ground rules

- Test-first wherever code can be tested: token build, render pipeline, converter, webhook, visual regression, accessibility, performance.
- Discuss each phase and write its detailed plan in `docs/phase-N.md` before building. Build step by step, I review every change.
- Check current shopify.dev docs before using any CLI command, API version, theme feature or webhook detail. Shopify changes often. Do not rely on memory.
- Record every real decision as a short ADR in `docs/adr/` (context, options, decision, trade-off).
- Fully separate from Wonderkin production: own repo, own Vercel project, own Supabase project.
- Original names and artwork only. No customer personal data stored.
- No real payments. The test payment gateway (Bogus) on the client transfer store. After going public, a demo banner and no live payment provider.

## Architecture overview

- **Monorepo** (pnpm workspaces): `theme/` (Liquid theme), `design/` (tokens, product sources, static web designs), `tools/` (render pipeline, converter), `hooks/` (Next.js webhook receiver).
- **Single source of truth for design:** `design/tokens/wonderkin.tokens.json` (W3C Design Tokens Format Module 2025.10, using the spec's recommended `.tokens.json` extension). A build step generates `theme/assets/tokens.css` (CSS custom properties) and the defaults in `theme/config/settings_schema.json`. The static web designs, the product renders and the live theme all read the same tokens, so the brand cannot drift.
- **Theme stack:** Liquid, vanilla JS as small custom elements (Web Components), no jQuery, no front-end framework. Progressive enhancement: every core flow works without JavaScript.
- **CI gates:** Theme Check, token build and contrast tests, Vitest, Playwright (functional, visual regression, axe accessibility), Lighthouse CI with a performance budget. A failing gate blocks the merge.

## Phase 0: Setup and CI

1. Free Shopify developer account with the Dev Dashboard (dev.shopify.com). In the Dev Dashboard: Stores, Create store, **Client transfer store**, named `wonderkin-shop` (the name sets the myshopify.com address and can't be changed). Not a plain dev store: dev stores can never become production stores and always keep the password page. Not a feature-preview store: those have no access to domains.
2. Shopify CLI (needs Node 22.12+ and Git 2.28+, no Ruby), pinned as a dev dependency so CI and local use the same version, with analytics off. Scaffold the theme with `shopify theme init`, which clones Shopify's Skeleton theme by default. The untouched scaffold gets its own commit, so every later theme change shows as a diff against Shopify's original.
3. pnpm monorepo layout as above. TypeScript strict in `tools/` and `hooks/`.
4. GitHub Actions: Theme Check (`shopify theme check --fail-level error` through the pinned CLI), typecheck, Vitest on every PR. Branch protection on `main`.
5. `shopify theme dev` preview confirmed.
6. ADR-001: why Skeleton over Dawn (own every line, no inherited weight).

Done when: CI is green and the preview loads.

## Phase 1: Brand and design system

The foundation for both product design and web design.

1. **Design brief** (`design/brief.md`): audience (parents of 4 to 12 year olds buying for learning), positioning, mood, three adjectives the brand must feel like, three it must never feel like. Study 3 or 4 strong kids' learning and toy brands and note what to borrow and what to avoid. Stays in the Wonderkin brand family.
2. **Color system:** brand, neutral and semantic scales (success, warning, error, info), each with steps for surface, border, text. Every text and background pair used in the UI is listed and tested in CI for WCAG 2.2 AA contrast (4.5:1 body text, 3:1 large text and UI parts). A pair that fails breaks the build.
3. **Typography:** a display and body pairing (self-hosted, subset, WOFF2). Fluid type scale with `clamp()` on a modular ratio, so sizes scale smoothly from phone to desktop with no breakpoint jumps. Line height and measure (45 to 75 characters) defined per step.
4. **Spacing and layout:** 4px base spacing scale, fluid section spacing, a content grid with named widths. Container queries for components, so a card adapts to its slot, not just the viewport.
5. **Shape, depth and motion:** radius scale, elevation scale, motion tokens (durations and easing). All motion respects `prefers-reduced-motion`.
6. **Illustration and iconography system:** one consistent illustration style (shape language, stroke, palette limits) and an SVG icon set on a shared grid. Written rules so every future asset matches.
7. **Token pipeline:** the tokens file to CSS custom properties and Shopify setting defaults, with unit tests on the generated output.
8. **Living style guide:** a static page in `design/web/` that renders every token, type step, color pair and component state from the generated CSS.

Done when: the style guide renders entirely from tokens and the contrast tests pass.

## Phase 2: Product design

Claude Code designs the actual products, using the design system.

1. **Product line** (`design/products/catalog.ts`, typed): 8 to 12 products with name, age group, subject, learning goals, what's inside, page count. This is the single source for the PDFs, the images and the Shopify catalog CSV.
2. **Printable learning packs:** HTML and CSS paged media (`@page`, named pages, page counters) rendered to PDF with Playwright. Print-ready: A4 and US Letter versions, safe margins for home printers, embedded subset fonts, vector artwork, ink-light layouts (large white areas, no full-bleed dark fills). Cover, 4 to 6 worksheets, answer key. Templates are data-driven, so a new pack is a new data entry, not a new design.
3. **Sticker sets:** original SVG illustrations in the Phase 1 style. Each sticker has a generated die-cut outline (offset path around the artwork) on its own layer, so the files are cut-ready for a printer. Sticker sheet layout generated from the set data.
4. **Gift card:** artwork for the Wonderkin Shop gift card in the same system. (A Shopify gift card can only be spent in the shop, not on the Wonderkin app's plans, so the name says "Shop".)
5. **Store images:** a render pipeline in `tools/render/` produces every product image from source: cover shot, inside-page spread, sticker sheet, composed flat-lay. Output with `sharp` to WebP and AVIF at fixed aspect ratios with consistent background, lighting style and crop. One command (`pnpm render`) rebuilds every PDF and image.
6. **Tests:** every product in the catalog has all required outputs, image sizes and aspect ratios are correct, PDFs have the right page count and embedded fonts, and visual snapshots of each render catch unintended changes.

Done when: every product has its finished files and store images, all rebuilt from source by one command, with tests passing.

## Phase 3: Web design

Claude Code designs the store as static HTML and CSS before any Liquid is written, using the generated tokens and the real product images.

1. **Information architecture:** sitemap, navigation model, and the content hierarchy of each template written out before layout. Primary user journeys: browse by age, browse by subject, gift purchase.
2. **Component inventory:** header, nav (desktop and mobile drawer), product card, price, badge, variant picker, quantity input, button set, accordion, cart line, toast, empty states, error states. Every component designed with all states: default, hover, focus-visible, active, disabled, loading, error.
3. **Page designs** in `design/web/`: home, collection (with filtering and sorting), product, cart, search, 404. Desktop and phone width for each.
4. **Interaction design:** variant changes without page reload, add-to-cart feedback, cart drawer, and page transitions using the View Transitions API as progressive enhancement.
5. **Accessibility by design:** visible focus on everything, touch targets at least 24px (WCAG 2.2), heading order, labels on every control, color never the only signal.
6. **Performance by design:** above-the-fold hero image sized for LCP, no layout shift (explicit dimensions and aspect ratios everywhere), only the fonts the page needs.
7. **Review and approval:** I review every page in the browser. Approved pages are captured at desktop and phone width into `design/screenshots/` and become the visual regression baseline for the theme.

Done when: I approve every page and component state on desktop and mobile.

## Phase 4: Catalog and data model

1. **Metafield definitions** with validation: `custom.age_range`, `custom.learning_goals` (list), `custom.whats_inside` (list), `custom.pages_count` (integer, min 1), `custom.sample_pages` (file list).
2. **Metaobjects** for reusable structured content: `skill` (name, description, icon) referenced by products, and `faq_item` used by the FAQ section. Content lives in Shopify, not hardcoded in the theme.
3. Variants: packs by age group, sticker sets by size. Gift card product.
4. Catalog generated from `catalog.ts`: a script writes the Shopify product CSV with image URLs from the render pipeline. Re-imports cleanly into an empty store. Also try applying it directly through the Admin GraphQL API with `shopify store execute` (check the current docs first, and confirm it works on a client transfer store; CSV import is the fallback).
5. Automated collections by age, subject and "New". Search and Discovery filters on age, subject and price.
6. Shipping zones (digital products no shipping), discount codes `WELCOME10` and `FREESHIP`.

Done when: the full catalog rebuilds from source into an empty store with no manual edits.

## Phase 5: Theme architecture and templates

1. Tokens from Phase 1 wired in through `assets/tokens.css` and theme settings. The theme must match the approved Phase 3 designs, enforced by Playwright visual regression against the baselines.
2. Theme structure: layout, section groups for header and footer, JSON templates for every page type, snippets for every shared component. One component, one snippet, one small custom element if it needs behavior.
3. **Images done properly:** `image_url` with `srcset` and `sizes` everywhere, explicit width and height, lazy loading below the fold, eager plus `fetchpriority="high"` for the LCP image.
4. **Fonts:** self-hosted WOFF2, preload only the critical weight, `font-display: swap`, fallback metrics adjusted to avoid layout shift.
5. **JavaScript:** small custom elements, loaded with `defer`, no global framework. Every feature works without JS first.
6. Structured data (Product, Offer, BreadcrumbList) and clean meta tags per template.
7. Demo banner as a theme setting.

Done when: every template matches its approved design within the visual diff threshold and Theme Check is clean.

## Phase 6: Custom sections and blocks

Each section has a full schema with settings, blocks and presets, and uses current Shopify theme block features where they fit (check current docs).

1. **Age picker:** editable cards linking to age collections.
2. **What's inside:** product page section driven by metafields and `skill` metaobjects. Renders nothing when data is missing, never a broken block.
3. **Sample pages viewer:** accessible image gallery of inside pages with keyboard support.
4. **Featured collection:** merchant picks collection, count and layout.
5. **FAQ:** driven by `faq_item` metaobjects, accessible `details`/`summary` accordion.
6. **Trust row:** icons and short text (no fake reviews).

Done when: a non-developer can rebuild the home and product pages in the theme editor using only these sections.

## Phase 7: Cart and checkout

1. Variant picker updates price, availability and URL with the Section Rendering API, no full reload, with a no-JS fallback.
2. Cart drawer with the Ajax Cart API, quantity changes, discount codes, live region announcements for screen readers.
3. Gift card product and artwork ready. The end-to-end gift card purchase is tested after Phase 11, because client transfer stores can't sell gift cards.
4. Playwright tests for the full purchase flow, plus test orders with the test payment gateway (Bogus): digital, physical, discounted.

Done when: all flows pass in Playwright across Chromium, WebKit and a phone viewport.

## Phase 8: Custom app and order webhook

1. Small custom app via Shopify CLI (current template). Subscribe to `orders/create`. Note: the client transfer store docs say these stores can't install custom or draft apps while they sit in your organization, so build and test against a separate plain dev store (`shopify store create dev`), then install on the live store after Phase 11. Re-check the docs before starting.
2. Receiver in `hooks/` (Next.js route handler on Vercel):
   - Verify `X-Shopify-Hmac-Sha256` over the raw body with HMAC-SHA256 and the app secret, constant-time compare. Invalid requests get 401.
   - Idempotent: deduplicate on the webhook ID header with a unique constraint, so retries never double-insert.
   - Acknowledge fast with 200, keep processing small.
   - Store a minimal order record in a separate Supabase project (order ID, total, currency, line count, created time). No names, emails or addresses. RLS on.
3. Tests first: valid signature, bad signature, missing header, duplicate delivery, malformed body, out-of-order delivery.
4. Login-protected read-only page with the last 20 orders.
5. ADR: webhook verification and idempotency approach.

Done when: a test order lands once in Supabase within seconds, and replays never duplicate.

## Phase 9: WooCommerce to Shopify migration tool

1. Export products from a WooCommerce store I built (gaitbeacon).
2. Converter in `tools/migrate/` (TypeScript): maps simple and variable products, attributes to options, variants, SKUs, prices, images, categories to tags, and sanitizes description HTML.
3. Two output modes: Shopify product CSV, and direct import through the Admin GraphQL API with idempotent upserts keyed by handle (check current mutation in docs).
4. `--dry-run` produces a migration report: counts, warnings (missing images, duplicate SKUs, too many options), and nothing is written.
5. Generates the URL redirect CSV (old product URLs to new) so SEO is preserved.
6. Tests first with fixture exports: simple, variable, missing image, HTML descriptions, duplicate SKUs, re-run produces no duplicates.
7. Run against a second, plain dev store (`wonderkin-migration-test`, made with `shopify store create dev`; it never needs to go public) and verify every product by script, not by eye.

Done when: the dry-run report is clean, the import is idempotent, and every old URL redirects.

## Phase 10: Quality gates

1. Lighthouse CI budget on home, collection and product (mobile): Performance 90+, Accessibility 100, Best Practices 100, SEO 100. LCP under 2.5s, CLS under 0.1.
2. axe accessibility scan in Playwright on every template, zero violations. Keyboard-only walkthrough of the full purchase flow.
3. Visual regression against the Phase 3 baselines on every PR.
4. Total JS and CSS size budget per template, checked in CI.

Done when: every gate is enforced in CI and passing.

## Phase 11: Go public

1. Move the store to a paid Basic plan (check the current intro offer). The docs disagree on how: the Help Center says you can choose a paid plan in the Shopify admin and stay the owner, while shopify.dev says to transfer the store first. Try the admin first; if that is blocked, transfer to my own merchant email. Shopify Payments, even in test mode, must be off before any transfer. Then test the gift card purchase end to end.
2. Connect `shop.wonderkin.net` with the CNAME record Shopify gives, verify, wait for SSL.
3. Remove the password page. Confirm the demo banner is on and no live payment provider is active.
4. README: overview, architecture diagram, design system summary with style guide screenshots, product design samples, approved designs next to the live store, Lighthouse scores, CI gates, links to ADRs, webhook and migration notes.
5. Calendar note to decide on the plan before the intro period ends.

## Resume line (only after Phase 11 is done)

Wonderkin Shop: designed and built a Shopify store end to end, from a token-driven design system and an original product line (print-ready PDFs, die-cut sticker artwork, automated image pipeline) to a custom Liquid theme with metafield and metaobject-driven sections, an idempotent HMAC-verified order webhook, and a tested WooCommerce to Shopify migration tool, with Lighthouse, accessibility and visual regression gates in CI.
