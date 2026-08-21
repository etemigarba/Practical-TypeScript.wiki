# Part 2 — Intermediate

Reusable types: generics, classes, utility types, and modelling state you cannot
get wrong.

**Package:** `packages/part2-intermediate` · **Run:** `npm run part2`

## Topics

| # | Topic | File |
|---|---|---|
| 1 | Generics | `src/01-generics/` |
| 2 | Constraints, `keyof`, `T[K]` | `src/02-constraints/constraints.ts` |
| 3 | Classes and modifiers | `src/03-classes/repository.ts` |
| 4 | Utility types | `src/04-utility-types/derive.ts` |
| 5 | Discriminated unions | `src/05-discriminated-unions/state.ts` |
| 6 | Guards and assertion functions | `src/06-guards/guards.ts` |
| 7 | Modules and `.d.ts` | `src/07-modules/` |
| 8 | Typed async | `src/08-async/api.ts` |
| 9 | The `Result` pattern | `src/09-result/result.ts` |
| 10 | The strictness dial | `src/10-strictness/README.md` |

## The highest-value hour: discriminated unions

```ts
type Load<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'ok'; data: T }
  | { status: 'error'; message: string };
```

One shared literal field tells the compiler which branch you are in. Reading
`data` outside the `ok` case is an error. This replaces `isLoading` +
`isError` + `data?` — and makes "loading and error at the same time"
unrepresentable.

Add a `never` check in the `default` case and forgetting a branch stops the build.

## Derive, never re-declare

```ts
type NewStudent   = Omit<Student, 'id'>;
type PatchStudent = Partial<Omit<Student, 'id'>>;
type StudentCard  = Pick<Student, 'id' | 'name'>;
```

Change `Student` once; all three follow.

## Validation is not optional

`res.json()` returns `any`. Assign it to `unknown`, then validate. This is the
most common hole in an otherwise "typed" application.

`catch (e)` is `unknown` too — narrow with `instanceof Error` before reading
`.message`.

## Capstone

A [typed API client library](Capstones): generic, validated, impossible to misuse.
