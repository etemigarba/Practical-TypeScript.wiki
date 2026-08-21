# FAQ

### Do I need permission to use this course?

No. It is MIT licensed. Adopt it, edit it, refactor it, translate it, teach from
it, sell a course built on it — no permission required. Attribution is
appreciated, not demanded.

### Why does `npx tsc` say 6.0.3 when the README mentions TypeScript 7?

Both are installed on purpose. `typescript-eslint` cannot consume TypeScript 7's
API yet, so `typescript` is aliased to the 6.0 compatibility package to keep
type-aware linting working, and the native 7 compiler is aliased to `typescript7`.

Use `npm run typecheck` for the native compiler. `npm run typecheck:compare` runs
both and fails if they ever disagree. Full reasoning in
`docs/typescript-versions.md`.

### Why do I see "SQLite is an experimental feature"?

`node:sqlite` is a release candidate. Harmless, and gone on Node 24.

### Can I use `any` in a submission?

No — except where the exercise explicitly asks for it. If you reach for `any`,
the type is usually telling you something true about your design.

### Why does the course use `type` instead of `interface`?

Both are correct for object shapes; slide 15 covers the difference. The course
picks one and stays consistent. The `consistent-type-definitions` lint rule is
disabled so the linter does not overrule the curriculum.

### My `@ts-expect-error` now says it is unused. What did I break?

Nothing — you fixed the underlying error, which is exactly what that directive is
for. Delete it. This is why the course never uses `@ts-ignore`, which would have
stayed silent.

### I put `@ts-expect-error` on a line and it still crashed.

It suppresses the **compiler**, not the runtime. The compiler was not being
fussy; it was telling you the line would throw.

### Which advanced track should I pick?

Whichever job you want. 3A if you build interfaces, 3C if you build services,
3B if you want to understand why the other two work. You need only one — the
final capstone puts a member of each in the same team.

### Can I do more than one track?

Yes, but finish one properly first. The mini-project matters more than breadth.

### Do the examples assume a particular country or domain?

They use a university domain — students, courses, CGPA. Search and replace is
safe: the types are the lesson, not the nouns.

### Something in the slides disagrees with the code.

The code is verified by tests, so trust it — and please open an issue with the
**Content error** template. Known differences are listed in
`docs/slide-to-code-map.md`.
