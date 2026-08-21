# Capstones

Four graded builds. Each has a scaffold with acceptance tests you must make pass.

## Part 1 — Typed CLI task tracker (15%)

`capstones/part1-task-tracker`

Everything from Part 1, nothing from Part 2 — no generics, no utility types.
A `Task` type with a `priority` literal union and an optional `due` date;
`add` / `list` / `complete` / `remove`; filtering by priority; and a missing task
must not crash.

## Part 2 — Typed API client library (20%)

`capstones/part2-api-client`

```ts
const api = createClient({ base: '/api' });
const r = await api.get('/students/s1', isStudent);
if (r.ok) r.value.name;
else handle(r.error.kind);
```

`get<T>` and `post<T, B>` returning `Result<T, ApiError>`; a guard validating
every response; a discriminated `ApiError` of `network` | `http` | `parse`.

## Track mini-project (20%)

Pick the one matching your track:

- **3A** — a five-component design kit
- **3B** — a typed collections and algorithms package
- **3C** — a students service with a generic data access layer

## Final integrative capstone (35%)

`capstones/final-integrative` — teams of three, one member per track, one shared
types package.

| Member | Owns |
|---|---|
| 3A | Component kit from the shared types; load states as discriminated unions |
| 3B | The shared types package; derived payload types; branded ids |
| 3C | Validated routes and repositories; typed queries; env config |

**Non-negotiables:** `strict` on with no suppressions · zero `any` (or a written
justification per use) · types shared, never copied between frontend and backend ·
every external input validated at runtime · `npm run typecheck` clean in CI
before any merge.

Full rubrics: [Assessment](Assessment).
