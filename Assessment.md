# Assessment

| Component | Weight |
|---|---|
| Part 1 capstone | 15% |
| Part 2 capstone | 20% |
| Track mini-project | 20% |
| Final integrative capstone | 35% |
| Labs and code review | 10% |

## The CI gate

A submission that does not pass `npm run typecheck` scores **zero on
correctness**. The whole claim of the course is that the compiler is a
correctness tool; a submission that does not compile has not used it.

## Marking order

1. **Type modelling** — do the types make invalid states unrepresentable?
   A correct program built on `any` scores poorly.
2. **Correctness** — including the edges: missing ids, empty collections,
   malformed input.
3. **Readability** — small modules, honest names, no cleverness that costs more
   to read than it saves.

Later criteria cannot rescue earlier ones.

## Labs and peer review

Labs are pass / fix / resubmit. No partial marks — the point is that you got it
working.

You review one peer submission per part, and reviews are marked. "Looks good"
scores nothing. A useful review names a specific input that would break the code,
or a type that admits a state the domain does not.

## AI use

Permitted and expected. You must disclose what you used and be able to explain
every line you submit. An undisclosed submission you cannot defend is treated as
plagiarism; a disclosed one you can defend is simply modern practice.

Per-capstone breakdowns are in `docs/assessment.md`.
