# Project Rules

- Comment only where the code can't explain itself (a non-obvious why, a workaround, an external constraint); don't narrate what the code does.
- React Compiler is enabled; don't add useMemo/useCallback/memo in new code.
- Prefer Tailwind's built-in utilities and the theme tokens in `src/styles.css` (`@theme`) over arbitrary values or custom CSS; `pnpm lint` flags non-canonical classes.
- Enforce auth server-side via `authedQuery`/`authedMutation` (`convex/functions.ts`) or `getAuthUserId`; client route guards are UX only, not security.

## Heavy lifting — use Convex components

Reach for the official components instead of hand-rolling; register them in `convex/convex.config.ts`:

- [Aggregate](https://www.convex.dev/components/aggregate) — counts, sums, leaderboards without scanning the table.
- [Workflow](https://www.convex.dev/components/workflow) — durable, long-running, multi-step operations.
- [Workpool](https://www.convex.dev/components/workpool) — rate-limited / parallel background jobs.

<!-- convex-ai-start -->

This project uses [Convex](https://convex.dev) as its backend.

When working on Convex code, **always read
`convex/_generated/ai/guidelines.md` first** for important guidelines on
how to correctly use Convex APIs and patterns. The file contains rules that
override what you may have learned about Convex from training data.

Convex agent skills for common tasks can be installed by running
`npx convex ai-files install`.

<!-- convex-ai-end -->
