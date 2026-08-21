# Part 3A — Frontend (UI/UX)

React with TypeScript: components whose misuse does not compile.

**Package:** `packages/part3a-frontend` · **Run:** `npm run part3a`

## Topics

| Topic | File |
|---|---|
| Typed components and props | `src/01-props/Button.tsx` |
| Typing hooks | `src/02-hooks/Counter.tsx`, `useTimer.ts` |
| Events, forms, generic components | `src/03-events-generics/` |
| Variant APIs with template literals | `src/04-variants/tokens.ts` |

## Annotate the props, not the component

Skip `React.FC`. A plain function with a typed parameter infers its return type
and supports generics.

Inherit native attributes rather than listing them, but `Omit` anything you
override:

```ts
type ButtonProps = {
  label: string;
  onClick: () => void;
} & Omit<ComponentPropsWithoutRef<'button'>, 'onClick'>;
```

A plain intersection would collide `() => void` with the native
`MouseEventHandler` and produce a type nobody can satisfy cleanly.

## Hooks

- `useState('')` — inferred. `useState<User | null>(null)` — annotate when it
  starts empty.
- `useReducer` with a discriminated `Action` union makes every `dispatch` checked
  and the reducer's `switch` exhaustive.
- `useRef<HTMLInputElement>(null)` for DOM nodes; `useRef<T | undefined>(undefined)`
  for mutable slots.

## Generic components

```tsx
<List items={students} keyOf={s => s.id} render={s => s.name} />
```

Inside `render`, `s` is `Student` — inferred, not annotated. One component, every
data type, no casts, and full autocomplete for whoever consumes your design system.

## Design tokens that cannot drift

```ts
type Token = `${Hue}-${Shade}`;   // "blue-100" | ... | "amber-700"
```

The compiler enumerates your palette. A typo in a class name becomes a build
failure instead of an invisible styling bug.

## Two things React 19 changed

- `FormEvent` is deprecated — use `SyntheticEvent<HTMLFormElement, SubmitEvent>`.
- `FormData.get()` returns `string | File | null`. Check the branch; do not
  `String()` it, or a file upload becomes `"[object File]"`.

## Mini-project

A five-component kit: `Button`, `Input`, `Select`, `Modal`, `DataList`.
