# Contributing

Contributions from students, lecturers and adopters are welcome.

## The rules

1. `npm run verify` must stay green — typecheck, lint, and all tests.
2. No `any`, except in the three files that demonstrate its cost.
3. Deliberate errors use `@ts-expect-error` with the error code — never `@ts-ignore`.
4. Content changes must trace to a slide, and update `docs/slide-to-code-map.md`.

## Getting started

```bash
npm install
npm run verify        # confirm it was green before you started
# ... change something ...
npm run verify        # and after
```

## Most valuable contributions

- **Content errors** — a slide and its code disagreeing. Highest value we get.
- **Troubleshooting entries** — if something confused you, it will confuse others.
- **Exercises** — with a test, a solution, and a slide reference.
- **Translations** — the licence permits them freely.

Full detail in `CONTRIBUTING.md` at the repository root.
