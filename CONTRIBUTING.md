# Contributing to ARA 2789 — Habitat Guardian · Bats

Thank you for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent for guarding bat habitat. Welcome contributions include habitat audit checklists, dark-corridor guidance, bat-box advice, translations, accessibility fixes and tests.

## Ground rules
- **Local-first, always.** No accounts, no analytics, no network calls, no tracking. Site records stay in the browser (`localStorage` under the `ara2789:` namespace).
- **i18n parity.** Every user-facing string must exist in English, Português (pt-BR) and Español in the same change, including the three READMEs and `docs/guide.md`.
- **Evidence-based actions.** Recommend only measures with a plausible benefit to bats, note uncertainty, and direct roost work to permitted experts.
- **Wildlife ethics.** Never encourage handling bats, entering closed roosts, or publishing exact sensitive locations.

## Development
1. Open `index.html` in a browser — there is no build step.
2. Make your change, keeping the page self-contained.
3. Run the tests before committing:

```sh
node tests/run.mjs
```

All tests must pass; extend `tests/run.mjs` for new behaviour and its EN/PT/ES strings.

## Commits and pull requests
Use small, focused commits with clear messages. Describe what changed, why, and how you tested it. Never include private site records, real roost coordinates or personal data.

## Translations
Native-speaker review is valued, especially for habitat terminology. Keep local names for bats with a gloss, and scientific names in italics.
