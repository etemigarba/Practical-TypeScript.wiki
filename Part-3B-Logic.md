# Part 3B — Logic (Algorithms & Types)

Types as a small functional language, and generic data structures that carry
proofs.

**Package:** `packages/part3b-logic` · **Run:** `npm run part3b`

## Topics

| Topic | File |
|---|---|
| Conditional types and `infer` | `src/01-conditional/conditional.ts` |
| Mapped types | `src/02-mapped/mapped.ts` |
| Generic data structures | `src/03-structures/` |
| Comparators and branded types | `src/04-algorithms/` |

## Read a conditional type as a function

```ts
type ElementOf<T> = T extends readonly (infer E)[] ? E : never;
```

`T` is the argument, `extends` is the condition, the two branches are return
values. `infer` declares a type variable filled in by pattern matching — it is
how `ReturnType` and `Awaited` are built.

## Mapped types transform every key

```ts
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K]
};
```

`+`/`-` with `readonly` and `?` add or remove modifiers. `-?` makes an optional
field required.

## Structures that tell the truth

`pop()` returns `T | undefined`. An empty pop has no value, and encoding that in
the return type forces every caller to handle it.

`Node<T>` referring to `Node<T>` is how lists, trees and graphs get typed.

One subtlety: under `exactOptionalPropertyTypes`, a mutable field that gets
reassigned needs `#head: Node<T> | undefined`, not `#head?: Node<T>`. Optional
properties describe shape; mutable slots need a union.

## Branded types

```ts
type StudentId = Brand<string, 'Student'>;
type CourseId  = Brand<string, 'Course'>;
```

Both are strings at runtime. Swapping the arguments of
`enrol(courseId, studentId)` is now a compile error.

## Discipline

If a type takes longer to read than the code it guards, simplify it. Cleverness
is a cost. `sortBy` needs a constraint on its key because `>` is not defined for
an arbitrary `T[K]` — that constraint is the lesson, not a workaround.

## Mini-project

A typed collections and algorithms package with runtime **and** type-level tests.
