# Contributing to ARA 3054 · Fantasy Guide

Thank you for helping the Shooting Stars Fantasy Guide lead kinder, safer journeys. This is a small, local-first, trilingual (EN/PT/ES) project: a single-page agent in `index.html`, documentation in `docs/guide.md`, worked examples in `examples/scenarios.md`, and a dependency-free test script in `tests/run.mjs`.

## Principles

- **Local-first, always.** Journeys, dreams and wishes stay in the visitor's browser. Do not add analytics, trackers, remote fonts, CDNs or any network call that sends user content anywhere.
- **Consent at every threshold.** The Guide pauses before gates, states costs and gifts before routes, and obeys "pause", "softer" and "take me home" immediately. Features must strengthen, never weaken, that control.
- **Refuges are progress.** Resting, stopping early and returning safely are successful endings. Do not add streaks, scores or pressure mechanics that punish stopping.
- **i18n parity.** English, Portuguese (pt-BR) and Spanish are equal citizens. Any user-facing string or document section you add or change in one language must be added or changed in the other two in the same pull request. This applies to `index.html`, the three READMEs, `docs/guide.md` and the summaries in `examples/scenarios.md`.
- **Privacy by default.** Example journeys must be fictional or fully anonymised. Never commit real dreams, wishes, names or exports; keep private material in ignored folders such as `private/` or `exports/`.

## Before you commit

1. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

   It checks that the required files exist, that the page carries the agent identity, and that the trilingual documents are present. All checks must pass.
2. Open `index.html` locally and try the change in EN, PT and ES, including a pause and an early return.
3. If behaviour or wording changed, update `docs/guide.md` and, when relevant, `examples/scenarios.md` in all three languages.
4. Add a short entry to `CHANGELOG.md` under an "Unreleased" heading.

## Pull requests

- Keep each pull request focused on one improvement; small, well-described commits are welcome.
- Describe what changed, why, and how you tested it (including the `node tests/run.mjs` output).
- Screenshots help for visual changes; journey examples help for wording changes.
- Do not commit generated files, local exports or editor settings — `.gitignore` already covers the common cases.

## Reporting issues

Open an issue with the language you used, the steps to reproduce, what you expected the Guide to do, and what it did instead. Redact personal dreams or wishes before pasting them into an issue.
