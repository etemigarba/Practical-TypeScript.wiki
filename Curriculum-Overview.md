# Curriculum overview

48 slides, five packages, four capstones. Code first, brief explanations, and a
build at the end of every part.

## Progression

**Part 1 — Absolute Beginners** (12 topics). Setup and `tsconfig`; primitives and
annotations; inference; arrays, tuples and enums; objects with `readonly` and
optional properties; functions, defaults and overloads; unions and literals;
`any` / `unknown` / `never`; narrowing; `type` vs `interface`.
Closes with the **typed CLI task tracker**.

**Part 2 — Intermediate** (10 topics). Generics; constraints, `keyof` and indexed
access; classes; utility types; discriminated unions with exhaustive `switch`;
type predicates and assertion functions; modules and declaration files; typed
async; the `Result` pattern; the strictness dial.
Closes with the **typed API client library**.

**Part 3 — Advanced**, three parallel tracks. Pick one.

| Track | You will build | Core idea |
|---|---|---|
| [3A Frontend](Part-3A-Frontend) | A five-component kit | Props that make misuse impossible |
| [3B Logic](Part-3B-Logic) | A collections and algorithms package | Types that compute |
| [3C Backend](Part-3C-Backend) | A students service | The schema is the source of truth |

Then teams of three — one member per track — build **one typed system** over a
single shared types package.

## Why this order

Unions and narrowing (slides 12–14) come before generics deliberately. A student
who can model states as a union writes better generic code later; the reverse is
not true.

Runtime validation appears three times — slide 13 (`unknown`), slide 25 (async),
slide 43 (schemas) — because it is the single idea students most often skip and
most often regret skipping.

## What you need

Node 22.12 or newer, npm, and an editor. No database, no Docker, no build tools.
