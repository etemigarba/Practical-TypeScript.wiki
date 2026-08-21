# Part 3C — Backend (Data Access Layer)

Types at the two edges that lie the most: the network and the database.

**Package:** `packages/part3c-backend` · **Run:** `npm run part3c`

## Topics

| Topic | File |
|---|---|
| Typed request handlers | `src/01-handlers/routes/students.ts` |
| Schema as the source of truth | `src/02-validation/schema.ts` |
| The generic repository | `src/03-repository/` |
| Typed configuration | `src/04-config/env.ts` |

## The core idea

A type annotation is a promise about runtime that TypeScript **cannot keep** at a
boundary. A schema checks it and hands the type back:

```ts
export const StudentInput = z.object({
  name: z.string().min(2),
  cgpa: z.number().min(0).max(5),
  email: z.email().optional(),
});

export type StudentInput = z.infer<typeof StudentInput>;
```

Never write both the schema and the interface by hand — they will drift.

## Handlers

`req.body` is `any` by default. Generic parameters plus `safeParse` close the hole.
A handler is typed to return `void`, so in Express 5 you call `res.json(...)` and
then `return;` on its own line.

## The repository is the seam

```ts
export interface Repository<T, New = Omit<T, 'id'>> {
  findById(id: string): Promise<T | null>;
  create(input: New): Promise<T>;
  // ...
}
```

Business logic never sees SQL, tests never need a database, and swapping storage
touches one file. This repository ships two adapters — in-memory and
`node:sqlite` — and runs **one contract test suite against both**. That is the
proof the abstraction holds.

## Configuration

Parse once at boot and export the typed object. Crash at startup, not at 2 a.m.
No `process.env` access deeper in the program.

## Mini-project

A students service: schema-validated routes, a generic repository with two
adapters, typed env, and tests that need no database.
