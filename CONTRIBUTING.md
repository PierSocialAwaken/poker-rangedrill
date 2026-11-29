# Contributing to Rangedrill

Thanks for helping make Rangedrill, the free preflop range trainer, better. Bug reports, chart corrections, new packs, translations, docs and code are all welcome.

## Before you start
- Search [issues](https://github.com/PierSocialAwaken/poker-rangedrill/issues) and [Discussions](https://github.com/PierSocialAwaken/poker-rangedrill/discussions) first.
- For anything bigger than a small fix, open an issue so we can agree on the approach before you write code.

## What Rangedrill will not become
These are not up for discussion, so please do not spend time on them:
- No overlay, no help during a real-money hand, no way around the study lock while a poker client runs.
- No reading of a poker client, a table, the screen or hand histories during play.
- No account, no cloud sync, no telemetry.
- No claim that the bundled charts are exact GTO or that they guarantee results.

## Chart corrections and new packs
- Every chart change needs a source: a solver setup (game, stack depth, rake, sizes) or a published chart you are allowed to share.
- Bundled charts keep one action per hand. Say how you rounded mixed strategies.
- A new pack lists its game, stack depth, opening sizes and how many charts it has, and adds a line to the packs table in the README.

## Reporting a bug
Use the **Bug report** template. Include the Rangedrill version, OS, pack, mode and seat, the hand, the answer you gave and the answer you expected.

## Development setup
```bash
git clone https://github.com/PierSocialAwaken/poker-rangedrill
cd rangedrill
# app source lives in /app (Tauri 2 + Rust + TypeScript)
npm install
npm run tauri dev
```

## What a good pull request looks like
- One topic per PR, with a short description and a linked issue.
- **UI** changes follow `design notes`: game-like trainer, SF Pro expanded for display type, one flat periwinkle accent `#7c83ff`, round pills, flat fills only, no emoji. Re-render the screenshots with `re-render the screenshots`
- No new network requests without discussion. The only automatic request is the update check.
- Update `CHANGELOG.md` under **Unreleased**.

## Translations
UI strings are in `app/src/i18n/<lang>.json`. Copy `en.json`, translate it and open a PR. Keep the poker terms players use in English (UTG, BTN, 3-bet, open raise, bb).

## Code of conduct
Be kind, assume good intent, keep discussions about the work. Harassment of any kind is not tolerated.

By contributing you agree that your contribution is licensed under the MIT License.
