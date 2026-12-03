# Changelog

All notable changes to this project are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). There are no versioned releases yet, so changes are listed under Unreleased.

## [Unreleased]

### Added

- `PLAN.md`: the full build plan, with a three-day fast track.
- `docs/fast-track-day-1.md`: the detailed plan for Day 1.
- `README.md`, `CHANGELOG.md` and `.gitignore`.
- `LICENSE` (MIT for the code; the brand and product artwork stay all rights reserved), `CLAUDE.md` (project rules), `.editorconfig` and `.node-version`.
- Claude Code project settings: Shopify's official Shopify and Liquid plugins, enabled for this repo only, with their usage telemetry turned off.

### Changed

- `PLAN.md` updated to match the current Shopify docs (December 2026):
  - the client transfer store is created in the Dev Dashboard;
  - Theme Check runs through the pinned Shopify CLI;
  - the gift card purchase is tested after the store moves to a paid plan, because client transfer stores can't sell gift cards;
  - custom app work happens on a separate dev store;
  - the gift card is renamed "Wonderkin Shop gift card", because it can only be spent in the shop;
  - the tokens file uses the spec's recommended `.tokens.json` extension.
