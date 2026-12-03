# Fast Track Day 1: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task by task. Steps use checkbox (`- [ ]`) syntax for tracking. Execution method: implemented in the main session, one task at a time, and every change is shown to Allan for review before it is committed.

**Goal:** Build Phase 0 in full, a slim Phase 1 (design tokens, contrast gate, style guide) and a slim Phase 2 (4 products with PDFs and store images), all to the same standard as their full phases.

**Architecture:** A pnpm monorepo. `theme/` is the Shopify theme, scaffolded from Skeleton. `design/` holds the brand data: tokens, product catalog and artwork. `tools/` holds tested TypeScript build tools. One tokens file generates `theme/assets/tokens.css` and the style guide. One `pnpm render` command builds every PDF and store image from the catalog and artwork.

**Tech stack (latest versions on 2026-12-03, pinned exactly):** Node 22 (22.12 or newer), pnpm 10.28.2, Shopify CLI 5.2.0, TypeScript 7.0.2, Vitest 5.1.2, tsx 4.23.15, Playwright 1.65.2, sharp 0.35.6, pdf-lib 1.17.1, Fraunces and Nunito from `@fontsource-variable` 5.3.0 (SIL OFL 1.1), Prettier 3.10.1. GitHub Actions: `actions/checkout` v7.0.1, `actions/setup-node` v7.2.0, `pnpm/action-setup` v6.1.1.

**Spec:** [PLAN.md](../PLAN.md): "Fast track, Day 1", plus Phases 0, 1 and 2 for the standard each slim item must meet.

---

## Decisions made on 2026-12-03

| Topic | Decision |
|---|---|
| Store | Client transfer store, created in the Dev Dashboard, free for now. Allan creates it. |
| Repo | `RonaldAllanRivera/wonderkin-shop`, public from Day 1. Commits use the GitHub no-reply email. |
| Brand | Wonderkin brand family: Fraunces for headings, Nunito for body text, cream, cocoa, coral and honey. Darker coral and taupe steps are added so every text pair passes WCAG AA. |
| Characters | The 5 Wonderkin animals (fox, bunny, bear, owl, cat), Allan's own artwork, reused across every product. |
| Artwork | SVG written by hand in code, rendered by script. No AI images and no stock art. |
| Products | 2 learning packs (ages 4–6 math, ages 7–9 reading and writing), 1 sticker set, 1 gift card. |
| Gift card | "Wonderkin Shop Gift Card". It can only be spent in the shop, not on the app's plans. |
| Token build | Our own small TypeScript build, written test-first. Style Dictionary is recorded as the alternative in ADR-0002. |
| If the day runs long | Part C (products) moves to Day 2 morning. |
| Claude Code plugins | Shopify's official plugins are enabled for this repo only, with telemetry off. Unrelated plugins are switched off here only. |

## What Allan does by hand

| # | When | Step |
|---|---|---|
| M1 | Before Task A6 | Sign in or sign up at dev.shopify.com. Then: **Stores**, **Create store**, **Client transfer store**. Name it `wonderkin-shop` (the name sets the `.myshopify.com` address and can't be changed). Pick your country. Leave Shopify Plus off. The docs don't state a price for the Dev Dashboard, so confirm it is free on the sign-up page. |
| M2 | Before Task A6 | Find the storefront password in the store admin (Online Store, Preferences). In your own shell, not in the repo: `export SHOPIFY_FLAG_STORE=wonderkin-shop` and `export SHOPIFY_FLAG_STORE_PASSWORD=...` |
| M3 | Task A6 | Run `pnpm theme:dev` once and log in to Shopify in the browser window it opens. |
| M4 | After Task A2 | Install the Shopify CLI globally, so the Liquid language server plugin can find it: `npm install -g @shopify/cli@5.2.0` |
| M5 | After each part | Review the pull request on GitHub and merge it with "Rebase and merge", which keeps the small commits. |

## Global Constraints

- Never change anything in the Wonderkin app repo. Brand values are copied from it by reading only. Committed files never contain its local path.
- Original names and artwork only. No customer personal data anywhere.
- Before using any Shopify CLI command or theme feature, re-read its page on shopify.dev. Cite the URL in the commit body or ADR.
- Test-first for the token build, the contrast gate, catalog and artwork validation, and the render pipeline.
- WCAG 2.2 AA contrast: 4.5:1 for body text, 3:1 for large text (24px, or 18.66px bold) and for UI parts such as borders and focus rings.
- Every generated CSS custom property starts with `--wk-`, so none can clash with Skeleton's own (`--color-background`, `--font-primary--family`, and others).
- PDFs come in A4 and US Letter, with a 12.7mm (0.5in) safe margin for home printers, embedded subset fonts, vector art and ink-light worksheets (no full-page dark fills).
- Store images are 2048 × 2048 px (1:1), saved as PNG master, WebP and AVIF.
- Telemetry is off locally and in CI: `DO_NOT_TRACK=1`, `SHOPIFY_CLI_NO_ANALYTICS=1`.
- Secrets (store password, tokens) live in environment variables only, never in the repo.
- Small commits with conventional messages (`feat:`, `chore:`, `docs:`, `test:`). CI stays green on `main`.

## Review Focus

Failure modes the spec implies that are easy to miss. Each one has a test in the task named.

1. **A token alias points to a missing token, or two aliases point at each other.** The build must stop and name the token path, not write half a CSS file. (Task B1)
2. **A contrast pair names a token that doesn't exist.** The gate must fail, not skip the pair. (Task B3)
3. **Someone edits the tokens file but forgets to rebuild, or hand-edits the generated CSS.** CI must fail on the difference. (Task B4)
4. **A long title overflows its box on Letter paper but not on A4,** or the reverse. Overflow is checked on both sizes. (Task C3)
5. **The brand fonts fail to load during rendering, and the PDF silently falls back to a system font.** The test checks that Fraunces and Nunito are embedded in the PDF. (Task C3)

## File structure

```
package.json                  root scripts, pinned dev tools, packageManager pnpm@10.28.2
pnpm-workspace.yaml           packages: design, tools/*
tsconfig.base.json            strict TypeScript shared by every package
vitest.config.ts              test projects: tokens, design, render
.node-version                 22
.editorconfig .prettierrc.json .prettierignore
.github/workflows/ci.yml      jobs: verify, theme-check, render
.github/dependabot.yml        weekly updates for npm and GitHub Actions
CLAUDE.md                     project rules for Claude Code sessions
docs/adr/                     0001 Skeleton, 0002 token build, 0003 artwork from source, 0004 Theme Check via CLI
theme/                        Skeleton theme; assets/tokens.css is generated (Task B4)
design/                       @wonderkin/design: brand data and its tests
  tokens/wonderkin.tokens.json   the single source of design truth (W3C format 2025.10)
  tokens/contrast-pairs.json     every text/background and UI pair the brand uses
  brand/characters/*.svg         fox, bunny, bear, owl, cat
  brand/props/*.svg              acorn, star, book, pencil, heart
  brand/ILLUSTRATION.md          the written art rules
  products/types.ts, catalog.ts  typed product data
  web/styleguide/                generated style guide (index.html, fonts/)
  test/                          brand token, catalog and artwork tests
tools/tokens/                 @wonderkin/tokens: generic token library and build command
  src/contrast.ts dtcg.ts fluid.ts css.ts styleguide.ts build.ts
tools/render/                 @wonderkin/render: PDFs and store images
  src/html.ts pdf.ts images.ts build.ts templates/*.ts scenes/*.ts
dist/products/<handle>/       render output (ignored by git, uploaded as a CI artifact)
```

`tools/tokens` knows nothing about Wonderkin: it parses any tokens file. Brand knowledge lives in `design/`, so the brand tests live there too.

---

## Part A: Phase 0, setup and CI

### Task A1: Repo basics and first commit

**Files:** Create `CLAUDE.md`, `.editorconfig`, `.node-version`. Commit the existing `README.md`, `CHANGELOG.md`, `PLAN.md`, `.gitignore`, `.claude/settings.json` and this plan.

- [ ] **Step 1:** Write `CLAUDE.md` with the project rules: the "How we work" list, the Global Constraints above, and a commands table that grows as scripts land.
- [ ] **Step 2:** Add `.editorconfig` (UTF-8, LF, 2 spaces, final newline) and `.node-version` containing `22`.
- [ ] **Step 3:** Run `git status --porcelain`. Expected: only the files listed above, and `.claude/settings.local.json` absent.
- [ ] **Step 4:** Commit `docs: add build plan, Day 1 plan and repo basics`. Add the remote. With your OK, run `git push -u origin main`.

### Task A2: pnpm workspace with pinned tools

**Files:** Create `package.json`, `pnpm-workspace.yaml`, `pnpm-lock.yaml`, `tsconfig.base.json`, `.prettierrc.json`, `.prettierignore` (ignores `theme/`, `dist/`, generated files).

- [ ] **Step 1:** Root `package.json`: `"private": true`, `"type": "module"`, `"packageManager": "pnpm@10.28.2"`, `"engines": { "node": ">=22.12" }`. Exact devDependencies: `@shopify/cli@5.2.0`, `typescript@7.0.2`, `vitest@5.1.2`, `prettier@3.10.1`, `@types/node@22`. Scripts so far: `format`, `format:check`. Every other script arrives with the task that needs it.
- [ ] **Step 2:** `tsconfig.base.json`: `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `module`/`moduleResolution` `nodenext`, `target` `es2023`, `verbatimModuleSyntax`.
- [ ] **Step 3:** Run `pnpm install`, then `pnpm exec shopify version` (expect 5.2.0) and `pnpm exec tsc -v` (expect 7.0.2).
- [ ] **Step 4:** If TypeScript 7 rejects an option or breaks Vitest, pin the latest 6.x and note why in the CHANGELOG.
- [ ] **Step 5:** Commit `chore: add pnpm workspace with pinned Shopify CLI, TypeScript and Vitest`.

### Task A3: Skeleton scaffold, untouched

**Files:** Create `theme/` (Skeleton). Modify the root `package.json` (`theme:check` script).

- [ ] **Step 1:** Re-read https://shopify.dev/docs/api/shopify-cli/theme/theme-init.
- [ ] **Step 2:** Run `pnpm exec shopify theme init theme --path .`. If it leaves a nested `theme/.git`, delete only that folder.
- [ ] **Step 3:** Run `pnpm exec shopify theme check --path theme --fail-level error`. Expected: exit 0 on the clean scaffold.
- [ ] **Step 4:** Commit `theme/` alone: `chore(theme): scaffold from Shopify Skeleton theme (untouched)`. Put the Skeleton commit SHA in the body (from `git ls-remote https://github.com/Shopify/skeleton-theme HEAD`).
- [ ] **Step 5:** Remove `theme/.github/`. It holds Skeleton's own CI and CLA workflows, and GitHub only runs workflows from the repo root. Add the script `"theme:check": "shopify theme check --path theme --fail-level error"`. Commit `chore(theme): drop upstream workflows, add theme:check script`.

### Task A4: First tested unit, the WCAG contrast ratio

**Files:** Create `tools/tokens/package.json` (`@wonderkin/tokens`), `tools/tokens/tsconfig.json`, `tools/tokens/src/contrast.ts`, `tools/tokens/test/contrast.test.ts`, `vitest.config.ts`. Modify the root `package.json` to add the scripts `"test": "vitest run --project tokens --project design"` (the browser tests run separately, as `test:render`) and `"typecheck": "pnpm -r --if-present typecheck"`, where each package runs `tsc --noEmit`.

**Interfaces (produces):**
```ts
export type ContrastLevel = 'body' | 'large' | 'ui'; // 4.5, 3, 3
export function contrastRatio(a: string, b: string): number; // '#rrggbb' inputs
export function meetsLevel(ratio: number, level: ContrastLevel): boolean;
```

- [ ] **Step 1: Write the failing tests:**
  - `contrastRatio('#000000', '#ffffff')` is 21 (`toBeCloseTo(21, 5)`), and swapping the arguments gives the same result.
  - `#777777` on `#ffffff` is about 4.48 (`toBeCloseTo(4.48, 2)`).
  - Wonderkin cocoa `#3b2a22` on cream `#fbf3ea` is about 12.41. Cream text `#fff6ef` on coral `#dd6b42` is about 3.15.
  - Upper-case hex is accepted. `'#fff'`, `'red'` and `''` throw a `TypeError`.
  - `meetsLevel(4.5, 'body')` is true, `meetsLevel(4.49, 'body')` is false and `meetsLevel(3, 'ui')` is true.
- [ ] **Step 2:** Run `pnpm test`. Expected: FAIL, because `contrast.ts` doesn't exist yet.
- [ ] **Step 3:** Implement with WCAG 2.2 relative luminance. The sRGB linear threshold is 0.04045, and the ratio is (L1 + 0.05) / (L2 + 0.05).
- [ ] **Step 4:** Run `pnpm test`, then `pnpm typecheck`. Expected: PASS.
- [ ] **Step 5:** Commit `feat(tokens): add WCAG 2.2 contrast ratio, test-first`.

Vitest's `projects` config syntax: check the Vitest 5 docs before writing `vitest.config.ts`.

### Task A5: CI and dependency updates

**Files:** Create `.github/workflows/ci.yml` and `.github/dependabot.yml`.

- [ ] **Step 1:** Set up `ci.yml`:
  - **Triggers:** `pull_request`, and `push` to `main`.
  - **Settings:** `permissions: contents: read`, concurrency with cancel-in-progress, and env `DO_NOT_TRACK=1`, `SHOPIFY_CLI_NO_ANALYTICS=1`.
  - **Job `verify`:** checkout, then pnpm setup, setup-node (`node-version-file: .node-version`, pnpm cache), `pnpm install --frozen-lockfile`, `pnpm format:check`, `pnpm typecheck`, `pnpm test`.
  - **Job `theme-check`:** the same setup, then `pnpm theme:check`.
  - **Pinning:** every action pinned by full commit SHA, with the version tag in a comment.
- [ ] **Step 2:** `dependabot.yml`: npm and github-actions, weekly, minor and patch updates grouped.
- [ ] **Step 3:** Push branch `day1/ci` and run `gh pr create`. Then run `gh pr checks --watch`. Expected: both jobs green.
- [ ] **Step 4:** With your OK, add a ruleset on `main` through `gh api`: require a pull request, require the status checks `verify` and `theme-check` (`render` is added in C5), and block force pushes and deletion. Verify it with `gh api repos/RonaldAllanRivera/wonderkin-shop/rulesets`.

Skeleton's own CI uses `shopify/theme-check-action@v2`. We use the pinned CLI instead, so the Theme Check version on your machine and in CI is the same (ADR-0004).

### Task A6: Store connected and preview loads

**Needs:** M1 to M3. **Files:** the root `package.json` (`theme:dev` script), `docs/adr/0001-skeleton-over-dawn.md`, `docs/adr/0004-theme-check-through-pinned-cli.md`.

- [ ] **Step 1:** Re-read https://shopify.dev/docs/api/shopify-cli/theme/theme-dev.
- [ ] **Step 2:** Add `"theme:dev": "shopify theme dev --path theme"`. The store and password come from `SHOPIFY_FLAG_STORE` and `SHOPIFY_FLAG_STORE_PASSWORD` in your shell.
- [ ] **Step 3:** You run `pnpm theme:dev` and log in, then open http://127.0.0.1:9292. Expected: the Skeleton home page renders with your store's data.
- [ ] **Step 4:** Write ADR-0001 and ADR-0004. Each has Context, Options, Decision and Trade-off, and is one page at most.
- [ ] **Step 5:** Commit `docs(adr): add 0001 Skeleton over Dawn and 0004 Theme Check through the pinned CLI`.

**Phase 0 is done when** CI is green on `main` and the preview loads.

---

## Part B: Phase 1 slim, the design system

### Task B1: Token parser for the W3C format 2025.10

**Files:** Create `tools/tokens/src/dtcg.ts`, `tools/tokens/test/dtcg.test.ts` and `tools/tokens/test/fixtures/*.tokens.json`.

**Interfaces (produces):**
```ts
export type TokenType = 'color' | 'dimension' | 'fontFamily' | 'fontWeight' | 'number';
export type Dimension = { value: number; unit: 'px' | 'rem' };
export type TokenValue = string /* color: '#rrggbb' */ | Dimension | string[] | number;
export interface Token {
  path: string[];            // ['color', 'coral', '700']
  type: TokenType;
  value: TokenValue;         // aliases already resolved
  aliasOf?: string[];        // set when $value was a reference
  description?: string;
  extensions?: Record<string, unknown>;
}
export class TokenError extends Error { readonly tokenPath: string }
export function parseTokens(doc: unknown): Token[];
```

- [ ] **Step 0:** Read the Color module, https://www.designtokens.org/TR/2025.10/color/, and confirm the shape of a color `$value`. This plan assumes `{ "colorSpace": "srgb", "components": [r, g, b], "hex": "#rrggbb" }`. We require `hex` for readability and check that it matches `components`.
- [ ] **Step 1: Write the failing tests, using small fixture files:**
  - A group's `$type` is inherited by its tokens, and a token's own `$type` wins.
  - `"{color.cream.100}"` resolves to the target's value and type, and chained aliases resolve.
  - `"$ref": "#/color/cream/100"` (JSON Pointer) resolves the same as the curly form.
  - A missing target throws `TokenError` with the referring token's path and the missing name.
  - An alias cycle a → b → a throws `TokenError` with "cycle" in the message.
  - Dimension unit `em` throws: the spec allows `px` and `rem` only.
  - A token with no `$type` in itself or any parent group throws.
  - A color whose `hex` and `components` differ by more than 1/255 throws.
  - `$description` and `$extensions` are kept, including keys we don't use (the spec says tools must keep them).
  - Keys starting with `$` are never read as group names.
- [ ] **Step 2:** Run `pnpm test`. Expected: FAIL.
- [ ] **Step 3:** Implement `parseTokens`. Walk the groups, apply type inheritance, then resolve references with a visited set to catch cycles.
- [ ] **Step 4:** Run `pnpm test`. Expected: PASS.
- [ ] **Step 5:** Commit `feat(tokens): parse W3C design tokens 2025.10 with aliases, test-first`.

### Task B2: CSS output and fluid type sizes

**Files:** Create `tools/tokens/src/fluid.ts`, `tools/tokens/src/css.ts` and their tests.

**Interfaces (produces):**
```ts
export function fluidClamp(min: Dimension, max: Dimension, viewport: { min: Dimension; max: Dimension }): string;
export function cssVarName(path: string[]): string;   // ['color','coral','700'] -> '--wk-color-coral-700'
export function toCss(tokens: Token[]): string;
```

- [ ] **Step 1: Write the failing tests:**
  - `fluidClamp({value:1,unit:'rem'}, {value:1.125,unit:'rem'}, {min:{value:360,unit:'px'}, max:{value:1280,unit:'px'}})` returns `'clamp(1rem, 0.9511rem + 0.2174vw, 1.125rem)'`.
  - Evaluating the middle term at 360px gives the min size, and at 1280px gives the max size (16px root, within 0.001rem).
  - Min larger than max throws. `px` inputs are converted to `rem` at 16px.
  - `cssVarName` gives lower-case kebab-case with the `--wk-` prefix, and rejects characters that aren't valid in a custom property name.
  - `toCss`:
    - outputs one `:root {}` block, sorted by name;
    - starts with the comment `Generated from design/tokens/wonderkin.tokens.json. Do not edit.`;
    - quotes font family names that contain spaces;
    - emits a `clamp()` for a token with `$extensions["net.wonderkin.fluid"]`;
    - emits an alias as `var(--wk-...)`, so the link between a semantic token and its base color shows in DevTools.
  - Every emitted name starts with `--wk-`.
- [ ] **Step 2:** Run `pnpm test`. Expected: FAIL.
- [ ] **Step 3:** Implement. Clamp math: slope = (max − min) / (maxViewport − minViewport), intercept = min − slope × minViewport. Output `clamp(min, intercept + slope×100 vw, max)`, rounded to 4 decimals. Keeping a rem part means text still grows with browser zoom.
- [ ] **Step 4:** Run `pnpm test`. Expected: PASS.
- [ ] **Step 5:** Commit `feat(tokens): emit CSS custom properties and fluid clamp() sizes`.

### Task B3: Wonderkin brand tokens and the contrast gate

**Files:** Create `design/package.json` (`@wonderkin/design`, which depends on `@wonderkin/tokens` via `workspace:*`), `design/tokens/wonderkin.tokens.json`, `design/tokens/contrast-pairs.json` and `design/test/brand-tokens.test.ts`. Modify `tools/tokens/src/contrast.ts` and its test to add `checkPairs`.

**Interfaces (produces, in `tools/tokens/src/contrast.ts`):**
```ts
export type ContrastPair = { fg: string; bg: string; level: ContrastLevel }; // token paths, dot-separated
export type ContrastResult = ContrastPair & { ratio: number; required: number; pass: boolean };
export function checkPairs(tokens: Token[], pairs: ContrastPair[]): ContrastResult[]; // throws TokenError if a token is missing
```

These are starting values. The tests decide: if a pair fails, the value changes, not the test.

| Group | Tokens |
|---|---|
| `color.cream` | 50 `#fffcf8` (card), 100 `#fbf3ea` (page background), 200 `#f1e6d8`, 300 `#ece0d0` (borders) |
| `color.cocoa` | 900 `#3b2a22` (body text, 12.41:1), 700 `#5a4030`, 600 `#6c5647` (muted text, 6.25:1), 400 `#9a7b66` (decoration only) |
| `color.coral` | 500 `#dd6b42` (brand color: large text, art, accents), 700 `#ad451f` (buttons and links, 5.24:1), 800 `#9c3e1c` (hover) |
| `color.honey` | 100 `#f6e3bc` (accent background), 700 `#6b4a28` (text on honey, 6.31:1) |
| `color.status` | success `#257458`, warning `#865713`, error `#a73f25`, info `#423795` |
| `color.art` | the fills used by the characters and props, the art palette limit |
| Semantic aliases | `surface.canvas`, `surface.card`, `text.default`, `text.muted`, `text.on-action`, `action.bg`, `action.bg-hover`, `link`, `focus-ring`, `border` |
| `font.family` | display: Fraunces, Georgia, serif. Body: Nunito, system-ui, sans-serif |
| `font.weight` | regular 400, semibold 600, bold 700 |
| `font.size` | `step--1` to `step-5`: base 1rem at 360px to 1.125rem at 1280px, ratio 1.2 to 1.25 |
| `font.line-height` | tight 1.15, body 1.5 |
| `space` | 1, 2, 3, 4, 6, 8, 12, 16 (× 4px, stored in rem) |
| `radius` | sm 0.6rem, md 0.8rem, lg 1rem, xl 1.4rem, pill 999px |
| `size.viewport` | min 360px, max 1280px |

`contrast-pairs.json` lists every pair the UI uses, as `{ "fg": "color.text.default", "bg": "color.surface.canvas", "level": "body" }`:
- body and muted text on the page and card backgrounds;
- button text on the button color, and on its hover color;
- links on the page background;
- each status color on the page background;
- honey text on honey;
- the focus ring and the button color against the page background, at level `ui`.

- [ ] **Step 1: Write the failing tests:**
  - The brand file parses without errors.
  - Every pair in `contrast-pairs.json` meets its level. A failure message names both tokens, the ratio and the required ratio. **This test is the CI contrast gate.**
  - A pair naming a missing token fails, rather than being skipped.
  - The gate can fail: a fixture with Wonderkin's original pair (cream text on coral 500, 3.15:1) fails at `body`.
  - Each type step ÷ the step below equals the ratio (±0.01), at both 360px and 1280px.
  - Every spacing value is a whole multiple of 4px.
- [ ] **Step 2:** Run `pnpm test`. Expected: FAIL (the files are missing).
- [ ] **Step 3:** Write both JSON files.
- [ ] **Step 4:** Run `pnpm test`. Expected: PASS.
- [ ] **Step 5:** Commit `feat(design): add Wonderkin brand tokens with a contrast gate`.

### Task B4: Build command and generated CSS

**Files:** Create `tools/tokens/src/build.ts`, its test, and the generated `theme/assets/tokens.css`. Modify the root `package.json` (`tokens` script) and `ci.yml` (drift check).

**Interfaces (produces):**
```ts
export async function build(opts: {
  tokensFile: string; pairsFile: string; cssOut: string; styleguideDir: string;
}): Promise<{ tokenCount: number; pairCount: number; failures: ContrastResult[] }>;
```

- [ ] **Step 1:** Write the failing test. Build into a temp folder, then assert the CSS file equals `toCss(parseTokens(file))` exactly. A failing pair makes the CLI exit with code 1 and list the failures.
- [ ] **Step 2:** Implement. Add `"tokens": "tsx tools/tokens/src/build.ts"` (tsx is a dev dependency of `@wonderkin/tokens`).
- [ ] **Step 3:** Run `pnpm tokens`, then `pnpm theme:check`. Expected: `theme/assets/tokens.css` is written and Theme Check still passes.
- [ ] **Step 4:** Add a drift check to the `verify` job: `pnpm tokens && git diff --exit-code -- theme/assets/tokens.css design/web/styleguide`.
- [ ] **Step 5:** Commit `feat(tokens): add build command and generated theme tokens.css`.

### Task B5: Living style guide

**Files:** Create `tools/tokens/src/styleguide.ts` and its test. Generated: `design/web/styleguide/index.html` and `design/web/styleguide/fonts/` (WOFF2 files and `OFL.txt` copied from the `@fontsource-variable` packages). Also `docs/adr/0002-own-token-build.md`.

**Interfaces (produces):** `renderStyleguide(tokens: Token[], results: ContrastResult[], cssHref: string): string`.

The page has these sections: colors (swatch, token name, hex), a contrast table (pair, ratio, level, pass or fail), the type scale (live samples that change size as you resize the window), spacing, radius and font families. Its only styles are `tokens.css` (linked as `../../../theme/assets/tokens.css`) and a small layout block that uses `var(--wk-...)` values only.

- [ ] **Step 1: Write the failing tests:**
  - Every token's CSS variable name appears in the HTML.
  - Every pair row shows its ratio to 2 decimals.
  - The page has `lang="en"`, one `h1` and headings in order.
  - The contrast table has a `caption` and `scope` on its header cells.
  - The layout CSS contains no hard-coded hex colors (regex).
- [ ] **Step 2:** Implement, and wire it into `build()`.
- [ ] **Step 3:** Run `pnpm tokens && pnpm test`. Expected: PASS.
- [ ] **Step 4:** You open `design/web/styleguide/index.html` at desktop and phone width and review it.
- [ ] **Step 5:** Write ADR-0002.
- [ ] **Step 6:** Commit `feat(design): add living style guide generated from tokens`.

**Phase 1 slim is done when** the style guide renders entirely from tokens, and the contrast gate passes but fails on a bad pair.

---

## Part C: Phase 2 slim, the products

### Task C1: Typed product catalog

**Files:** Create `design/products/types.ts`, `design/products/catalog.ts` and `design/test/catalog.test.ts`.

**Interfaces (produces):**
```ts
export type CharacterId = 'fox' | 'bunny' | 'bear' | 'owl' | 'cat';
export type WorksheetTemplate = 'count-objects' | 'trace-numbers' | 'story-map' | 'sentence-builder';
export type PageSpec =
  | { kind: 'cover' }
  | { kind: 'worksheet'; template: WorksheetTemplate; title: string; instructions: string };
interface ProductBase { handle: string; title: string; summary: string; characters: CharacterId[] }
export interface LearningPack extends ProductBase {
  kind: 'learning-pack'; ages: { min: number; max: number };
  subject: 'math' | 'reading-writing'; learningGoals: string[]; pages: PageSpec[];
}
export interface StickerSet extends ProductBase { kind: 'sticker-set'; stickers: { id: string; art: string }[] }
export interface GiftCard extends ProductBase { kind: 'gift-card'; denominationsUsd: number[] }
export type Product = LearningPack | StickerSet | GiftCard;
export const catalog: readonly Product[];
```

The products, with names for you to approve:

| Handle | Title | Contents |
|---|---|---|
| `critter-count-1-to-10` | Critter Count: Numbers 1 to 10 | Ages 4–6, math. Fox, bunny and bear. Cover, "Count the Acorns", "Trace the Numbers 1 to 5" |
| `story-trail-build-a-story` | Story Trail: Build a Story | Ages 7–9, reading and writing. Owl and cat. Cover, "My Story Map", "Sentence Builder" |
| `animal-pals-sticker-set` | Wonderkin Animal Pals Sticker Set | 10 stickers: the 5 animals, plus acorn, star, book, pencil and heart |
| `wonderkin-shop-gift-card` | Wonderkin Shop Gift Card | All 5 animals. USD 10, 25 and 50 |

A pack's page count is `pages.length`, so adding a worksheet later is a data change, not a design change.

- [ ] **Step 1: Write the failing tests:**
  - Handles are unique, kebab-case and at most 60 characters.
  - Ages stay within 4–12, with min below max.
  - Every pack starts with a cover and has at least 2 worksheets.
  - Every character has an SVG in `design/brand/characters/`. (This test passes after C2; until then it is marked `todo`.)
  - Gift card amounts are positive and ascending.
  - Every summary is at most 160 characters, so it fits a meta description later.
- [ ] **Step 2:** Run `pnpm test`. Expected: FAIL.
- [ ] **Step 3:** Write `types.ts` and `catalog.ts`.
- [ ] **Step 4:** Run `pnpm test`. Expected: PASS.
- [ ] **Step 5:** Commit `feat(design): add typed product catalog with validation`.

### Task C2: Brand artwork and illustration rules

**Files:**
- Create `design/brand/characters/{fox,bunny,bear,owl,cat}.svg`. These are copied from the Wonderkin app: Allan's own artwork, reused with his approval.
- Create `design/brand/props/{acorn,star,book,pencil,heart}.svg`. These are new, on the same 120 × 120 grid with the same rounded, flat style.
- Create `design/brand/ILLUSTRATION.md` and `design/test/artwork.test.ts`.
- Modify `wonderkin.tokens.json` to add the `color.art.*` values.

- [ ] **Step 1: Write the failing tests:**
  - Every SVG parses as XML, and has `viewBox="0 0 120 120"`, `role="img"` and an `aria-label`.
  - Every fill color is a `color.art.*` or brand token value. This is the art palette limit, enforced.
  - No `<script>`, no `<image>` and no external `href`.
- [ ] **Step 2:** Copy the 5 characters, draw the 5 props, and add the art colors to the tokens file.
- [ ] **Step 3:** Write `ILLUSTRATION.md`:
  - the shape language (rounded and friendly, built from simple shapes);
  - the palette rule (art tokens only);
  - no outlines thinner than 3 units;
  - the background tile (`rx="32"`);
  - how to add a new character.
- [ ] **Step 4:** Run `pnpm test`. Expected: PASS, including C1's character test.
- [ ] **Step 5:** Commit `feat(design): add character and prop artwork with enforced palette`.

### Task C3: Print templates and PDF render

**Files:**
- Create `tools/render/package.json` (`@wonderkin/render`). Its dependencies are `playwright`, `pdf-lib`, `sharp`, both `@fontsource-variable` fonts, and `@wonderkin/design` via `workspace:*`.
- Create `tools/render/src/html.ts`, `tools/render/src/pdf.ts` and `tools/render/src/templates/{cover,count-objects,trace-numbers,story-map,sentence-builder}.ts`.
- Create `tools/render/test/pdf.test.ts`.
- Modify the root `package.json` to add `"test:render": "vitest run --project render"`.

**Interfaces (produces):**
```ts
export type Paper = 'a4' | 'letter';
export function pageHtml(pack: LearningPack, page: PageSpec, paper: Paper): string;
export async function renderPackPdf(browser: Browser, pack: LearningPack, paper: Paper, outFile: string): Promise<void>;
```

Print rules:
- `@page` sets the paper size, with 0 margin.
- Content sits inside a 12.7mm safe area.
- Worksheets have a white background, line art and large writing spaces.
- `tokens.css` is inlined.
- Fonts load through `@font-face` from the Fontsource files.
- Render with `page.pdf({ preferCSSPageSize: true, printBackground: true })`, after waiting for `document.fonts.ready`.

- [ ] **Step 1:** Re-read the Playwright `page.pdf()` docs on playwright.dev for the options above.
- [ ] **Step 2: Write the failing tests** (Vitest project `render`, which needs Chromium):
  - Each pack gives `<handle>-a4.pdf` and `<handle>-letter.pdf`, and the page count equals `pages.length` (pdf-lib).
  - Page size: A4 is 595.28 × 841.89 pt and Letter is 612 × 792 pt (±1 pt).
  - Fonts are embedded: the PDF bytes contain `/FontFile`, and BaseFont names containing `Fraunces` and `Nunito`.
  - No overflow, on both paper sizes: every `[data-fit]` element has `scrollWidth ≤ clientWidth` and `scrollHeight ≤ clientHeight`.
  - Ink-light: each worksheet page rendered to PNG has a mean luminance of at least 0.85 (sharp stats).
- [ ] **Step 3:** Run `pnpm test:render`. Expected: FAIL.
- [ ] **Step 4:** Implement the templates and `renderPackPdf`.
- [ ] **Step 5:** Run `pnpm test:render`. Expected: PASS. You open the 4 PDFs and print one page at home if you can.
- [ ] **Step 6:** Commit `feat(render): add print-ready learning pack PDFs in A4 and Letter`.

### Task C4: Store images

**Files:** Create `tools/render/src/scenes/{cover-shot,spread,sticker-sheet,gift-card}.ts`, `tools/render/src/images.ts` and `tools/render/test/images.test.ts`.

**Interfaces (produces):**
```ts
export type ImageKind = 'cover' | 'spread' | 'sheet' | 'card';
export type OutputFile = { product: string; kind: ImageKind | 'pdf'; format: 'png' | 'webp' | 'avif' | 'pdf'; path: string; width?: number; height?: number };
export async function renderProductImages(browser: Browser, product: Product, outDir: string): Promise<OutputFile[]>;
export function expectedOutputs(product: Product): Omit<OutputFile, 'path' | 'width' | 'height'>[];
```

The images:
- **Packs:** `cover` (the cover on a soft cream background) and `spread` (the 2 worksheets side by side).
- **Sticker set:** `sheet`.
- **Gift card:** `card`.

Every image uses the same background, shadow style and crop margins. Each scene is screenshotted at 2048 × 2048, then sharp writes PNG, WebP and AVIF.

- [ ] **Step 1: Write the failing tests:**
  - Every output from `expectedOutputs()` exists.
  - Each image is 2048 × 2048 in the right format (sharp metadata).
  - Nothing extra is written.
- [ ] **Step 2:** Implement the scenes and `renderProductImages`.
- [ ] **Step 3:** Run `pnpm test:render`. Expected: PASS. You review the 6 images.
- [ ] **Step 4:** Commit `feat(render): add store images in PNG, WebP and AVIF`.

On Day 2, before uploading, check Shopify's current product image guidance and decide which format to upload.

### Task C5: One command, and the render job in CI

**Files:** Create `tools/render/src/build.ts` and `docs/adr/0003-artwork-rendered-from-source.md`. Modify the root `package.json` (the `render` script) and `ci.yml` (the `render` job).

- [ ] **Step 1:** Write the failing test: `dist/products/manifest.json` lists exactly `expectedOutputs()` for every catalog product, derived from the catalog rather than hard-coded.
- [ ] **Step 2:** Implement `pnpm render`:
  - it opens one Chromium;
  - renders every PDF and image into `dist/products/<handle>/`;
  - writes the manifest;
  - prints a summary;
  - exits with code 1 on any failure.
- [ ] **Step 3:** Add a CI job `render`:
  - install;
  - `pnpm exec playwright install --with-deps chromium`;
  - `pnpm render`;
  - `pnpm test:render`;
  - upload `dist/products` as an artifact with `actions/upload-artifact`, pinned by SHA.

  Add `render` to the required checks.
- [ ] **Step 4:** Write ADR-0003.
- [ ] **Step 5:** Commit `feat(render): build every product file with one command, in CI`.

**Phase 2 slim is done when** `pnpm render` builds 4 PDFs (2 packs × 2 paper sizes) and 18 images (6 images × 3 formats) from source, with the tests passing.

---

## Part D: Close the day

### Task D1: README, CHANGELOG and hand checks

- [ ] **Step 1:** Run every check locally: `pnpm format:check && pnpm typecheck && pnpm test && pnpm theme:check && pnpm render && pnpm test:render`. Expected: all pass.
- [ ] **Step 2:** Update the README:
  - a "Run it locally" commands table;
  - what Day 1 delivered;
  - links to the style guide and the ADRs;
  - a style guide screenshot in `docs/images/`.

  Update the CHANGELOG under Unreleased.
- [ ] **Step 3:** Commit `docs: update README and CHANGELOG for Day 1`. Merge the PR once CI is green.
- [ ] **Step 4:** Give you the list of things to check by hand: the preview, the style guide at 2 widths, the PDFs (one printed if possible), the images and the GitHub ruleset.

## Day 1 is done when

- CI is green on `main`, with `verify`, `theme-check` and `render` as required checks.
- `pnpm theme:dev` shows the Skeleton theme on your store.
- The style guide renders only from tokens, and the contrast gate passes but fails on a bad pair.
- `pnpm render` builds every PDF and store image from source.
- The README and CHANGELOG describe the day.

## Not today, and where it lands

- Theme setting defaults in `settings_schema.json` generated from tokens: Phase 1 full, with the theme wiring on Day 2.
- `tokens.css` and the fonts loaded by the theme layout: Day 2 (Phase 5).
- Full packs (4–6 worksheets and an answer key), sticker die-cut outlines, flat-lay images and visual snapshot tests: Phase 2 full.
- Uploading the products to Shopify: Day 2 (Phase 4).

## Facts checked on 2026-12-03

- Dev stores, client transfer stores and the Dev Dashboard: https://shopify.dev/docs/apps/build/dev-dashboard/stores/client-transfer-stores and https://shopify.dev/docs/apps/build/dev-dashboard/stores/development-stores
- Testing orders on client transfer stores (no gift cards): https://help.shopify.com/en/partners/manage-clients-stores/test-orders
- CLI requirements, install and analytics opt-out: https://shopify.dev/docs/api/shopify-cli
- `shopify theme init` (Skeleton by default): https://shopify.dev/docs/api/shopify-cli/theme/theme-init
- `shopify theme dev` (store password flag): https://shopify.dev/docs/api/shopify-cli/theme/theme-dev
- Theme Check config and commands: https://shopify.dev/docs/storefronts/themes/tools/theme-check/configuration and https://shopify.dev/docs/storefronts/themes/tools/theme-check/commands
- Theme folder rules: https://shopify.dev/docs/storefronts/themes/architecture
- `shopify store` commands (Day 2 catalog automation): https://shopify.dev/docs/api/shopify-cli/store
- Design Tokens Format Module 2025.10: https://www.designtokens.org/TR/2025.10/format/
- Package versions: `npm view` on 2026-12-03. Action versions: GitHub releases on 2026-12-03.

Still to verify while building: the Color module's value shape (B1), Vitest 5 `projects` syntax (A4), whether TypeScript 7 works with this setup (A2), and whether `theme init` leaves a nested `.git` (A3).
