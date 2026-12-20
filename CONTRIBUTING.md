# Contributing to ARA 2719 — Habitat Guardian · Reptiles

Thank you for improving this local-first, trilingual (EN/PT/ES) reptile habitat-guardian agent.

## Principles
- **Local-first:** no accounts, servers, analytics, or network calls for core use; patrol data stays in the browser and exports are explicit.
- **Habitat first:** protect basking sites, refuges, water, nesting areas, and corridors; coordinate with land managers and authorities.
- **Wildlife first:** never handle reptiles or move refuges without permits/training; withhold precise locations of rare species and nests.
- **i18n parity:** every user-facing string, README section, guide heading, and scenario summary must exist in English, Portuguese (PT-BR), and Spanish (ES) with equivalent meaning.

## Development
Open `index.html` or serve the folder statically. Keep the app dependency-free. Update all three READMEs together, plus `docs/guide.md` and `examples/scenarios.md` when workflows change.

## Tests
Run before opening a pull request:

```sh
node tests/run.mjs
```

CI runs the same command on push and pull requests. Extend tests when adding files or language strings.

## Pull requests
Describe the change, guardianship use case, testing, and confirm EN/PT/ES parity. Keep commits small with imperative messages. Never commit sensitive locations or personal exports.

## Issues
Include browser/version, selected language, reproduction steps, and expected vs. actual behaviour. Cite reputable sources for habitat claims.
