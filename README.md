# Wonderkin Shop

A Shopify store for printable learning packs, sticker sets and gift cards for children aged 4 to 12, built end to end as a public portfolio project. It covers an original product line, a token-driven design system and a custom Liquid theme. Part of the Wonderkin brand family.

> **Status: in progress.** Day 1 of the fast track is being planned. The store is not live yet. The full build plan is in [PLAN.md](PLAN.md).

## What it will show

- **A design system as code.** One W3C design tokens file generates the theme's CSS variables and a living style guide. Color contrast is tested in CI, so an unreadable text and background pair fails the build.
- **Products designed in code.** Learning packs, a sticker set and a gift card. Print-ready PDFs and every store image are rebuilt from source with one command.
- **A custom Liquid theme** on Shopify's Skeleton theme, with metafield-driven sections, small vanilla JS custom elements and no front-end framework.
- **Integration and migration work** (after the fast track): an HMAC-verified, idempotent order webhook, and a WooCommerce to Shopify migration tool.

## Architecture (planned)

| Folder | What it holds |
|---|---|
| `theme/` | The Liquid theme, based on Shopify's Skeleton theme |
| `design/` | Design tokens, product data, brand artwork and the style guide |
| `tools/` | TypeScript build tools: the token build, the render pipeline, and later the migration tool |
| `hooks/` | Later: the Next.js receiver for the order webhook |

## Quality gates

CI runs Theme Check, a TypeScript typecheck and Vitest on every pull request. Later phases add Playwright (functional, visual regression and axe accessibility tests) and Lighthouse performance budgets.

## Ground rules

- Original names and artwork only.
- No customer personal data is stored.
- No real payments: Shopify's test payment gateway, and a demo banner once the store is public.

## Docs

- [PLAN.md](PLAN.md): the full build plan, phase by phase.
- [docs/fast-track-day-1.md](docs/fast-track-day-1.md): the detailed plan for Day 1.
- `docs/adr/`: architecture decision records, added as decisions are made.
- [CHANGELOG.md](CHANGELOG.md): what changed and when.

## Running it locally

Setup steps arrive with the first code on Day 1 (Node 22, pnpm, Shopify CLI).

## License

- **Code:** MIT, see [LICENSE](LICENSE).
- **Brand and product artwork:** the characters, illustrations, product designs, and the PDFs and images rendered from them are © 2026 Ronald Allan Rivera, all rights reserved. The MIT license does not cover them.
- **Theme base:** `theme/` starts from Shopify's Skeleton theme, which keeps its own license (`theme/LICENSE.md`).
