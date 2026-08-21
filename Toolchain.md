# Toolchain

## Build and run

| Tool | Why |
|---|---|
| `typescript` | The compiler. See [FAQ](FAQ) on why two are installed. |
| `tsx` | Run a `.ts` file directly — no build step while learning |
| `vite` | Dev server and bundler for Track 3A |

## Quality

| Tool | Why |
|---|---|
| `vitest` | One test runner for all five packages, including type-level tests |
| `eslint` + `typescript-eslint` | Type-aware linting |
| `tsc --build` in CI | A submission that does not compile does not merge |

## Validation and data

| Tool | Why |
|---|---|
| `zod` | Schema at the boundary; the static type is derived with `z.infer` |
| `node:sqlite` | Real SQL with **no install** — it is inside the Node binary |
| `express` | Track 3C's HTTP layer |
| `prisma` | Optional, in `examples/prisma-optional/`, outside CI |

## Why `node:sqlite` and not `better-sqlite3`

Native modules mean `node-gyp`, prebuilt-binary mismatches, and a class of
install failure that has nothing to do with TypeScript. `node:sqlite` ships with
Node. It is a release candidate and prints an experimental warning on Node 22;
that warning is gone on Node 24.

## Reading

- The TypeScript Handbook — the reference, and genuinely well written
- `type-challenges` — the gym for Track 3B
- The release notes for each TypeScript version — short, and the fastest way to
  stay current

## Two habits

1. Turn `strict` on before you write anything.
2. Validate every value that comes from outside your program.
