# Wonderkin Shop: project rules for Claude Code

The build plan is [PLAN.md](PLAN.md). The current day's plan is in `docs/` (Day 1: [docs/fast-track-day-1.md](docs/fast-track-day-1.md)). Decisions are recorded in `docs/adr/`.

## How we work

- One fast-track day at a time. Each day gets an in-depth plan in `docs/`, approved by Allan before any code is written.
- Build step by step, test-first wherever code can be tested. Show every change for review before it is committed.
- Build every slim item to the same standard as its full phase, so later phases extend the work instead of redoing it.
- Before using any Shopify CLI command, API version or theme feature, read the current page on shopify.dev and cite it in the commit body or ADR. Shopify changes often, so don't trust memory. If PLAN.md is out of date, say so and suggest the fix.
- Keep this project fully separate from the Wonderkin app and its database. Brand values may be read from the app; never change anything there, and never write its local path into this repo.
- Original names and artwork only. No customer personal data anywhere.
- Small, clear conventional commits (`feat:`, `fix:`, `chore:`, `docs:`, `test:`). Keep CI green.
- Secrets (store password, API tokens) live in environment variables only, never in the repo.
- At the end of each day, update README.md and CHANGELOG.md, and list what Allan should check by hand.

## Constraints that apply to all code

- WCAG 2.2 AA contrast: 4.5:1 for body text, 3:1 for large text and UI parts. The contrast gate in CI enforces it.
- Every generated CSS custom property starts with `--wk-`, so it can't clash with the theme's own variables.
- Generated files (such as `theme/assets/tokens.css`) are never edited by hand. Change the source and rebuild.
- Telemetry stays off: `.claude/settings.json` sets `OPT_OUT_INSTRUMENTATION`, `DO_NOT_TRACK` and `SHOPIFY_CLI_NO_ANALYTICS`, and CI sets the same.

## Commands

Added as the scripts land, starting with Day 1, Task A2.
