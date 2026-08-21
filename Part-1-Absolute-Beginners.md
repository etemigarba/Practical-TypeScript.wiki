# Part 1 — Absolute Beginners

From plain JavaScript to a compiler that catches your bugs before your users do.

**Package:** `packages/part1-beginners` · **Run:** `npm run part1`

## Topics

| # | Topic | File |
|---|---|---|
| 1 | Why TypeScript | `src/01-why-typescript/` |
| 2 | Setup and your first compile | `src/02-setup/main.ts` |
| 3 | The six `tsconfig` options that matter | `src/03-tsconfig/strict-demo.ts` |
| 4 | Annotations and primitives | `src/04-primitives/primitives.ts` |
| 5 | Letting inference do the typing | `src/05-inference/inference.ts` |
| 6 | Arrays, tuples, enums | `src/06-collections/` |
| 7 | Objects, optional and `readonly` | `src/07-objects/student.ts` |
| 8 | Functions, defaults, overloads | `src/08-functions/functions.ts` |
| 9 | Union and literal types | `src/09-unions/unions.ts` |
| 10 | `any`, `unknown`, `never` | `src/10-any-unknown-never/safety.ts` |
| 11 | Narrowing — the five guards | `src/11-narrowing/narrowing.ts` |
| 12 | `type` vs `interface` | `src/12-type-vs-interface/` |

## The ideas that matter most

**TypeScript is JavaScript plus types, erased at build time.** Zero runtime cost.
You still ship `.js`.

**Annotate boundaries, infer the middle.** Parameters and exported return types
get annotations. `const n = 5` does not.

**Optional is not nullable.** `email?: string` means the key may be absent, and
you must check before use. That check is the value you paid for.

**The five guards** — `typeof`, `instanceof`, `in`, `===`/`!==`, and truthiness.
A union is unusable until you narrow it.

**`unknown`, never `any`.** `any` turns checking off and spreads. `unknown`
defers checking until you prove the type.

## A trap worth meeting early

`@ts-expect-error` silences the **compiler**, not the runtime:

```ts
export function emailLengthUnchecked(target: Student): number {
  // @ts-expect-error TS18048: 'target.email' is possibly 'undefined'.
  return target.email.length;   // still throws when email is absent
}
```

The compiler was not being fussy. It was right.

## Capstone

A [typed CLI task tracker](Capstones) — everything from Part 1, nothing from Part 2.
