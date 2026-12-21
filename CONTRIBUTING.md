# Contributing to ARA 2865 · Historian · Ruins

Thank you for helping this local-first, trilingual (EN/PT/ES) history and heritage agent read ruins more carefully.

## Principles
- **Local-first:** `index.html` must work offline in a browser. No accounts, trackers, external fonts or network calls.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. Update `README.md`, `README.pt-BR.md` and `README.es.md` together.
- **Evidence first:** separate documented fact, inference and legend; cite sources for dates and claims about ruined sites.
- **Do no harm:** never encourage climbing, moving, cleaning or collecting historic fabric.

## Before you commit
Run the test suite with Node 20 or newer:

```sh
node tests/run.mjs
```

All checks must pass. If you add a feature, extend `tests/run.mjs` and update `docs/guide.md`, `examples/scenarios.md` and `CHANGELOG.md` in the same change.

## Pull requests
Keep each pull request focused, describe what changed in all three languages when user-facing, and mention how you verified it (tests, manual browser check, sources consulted).
