# Working on this repo

Read the README for layout and commands. These rules come from Simon and apply to all code.

## Mindset

Write it the way a senior with 20 years of Next.js and NestJS experience would. Performance
is the first design constraint: every hot path has a latency budget (see the architecture plan).

## Code organisation

- Small, single-purpose files. One class, hook or component per file.
- A few constants at the top of a component are fine. When there get to be many, split that
  responsibility out into a hook or a `*.constants.ts` file.
- Barrel files (`index.ts`) only at package boundaries (`packages/*`), never inside apps.
- Strict TypeScript, no `any`.

## Backend (`apps/api`, NestJS)

- One module per domain: `<domain>.module.ts`, `.controller.ts`, `.service.ts`,
  `.repository.ts`, `dto/`, `<domain>.constants.ts`, each in its own file.
- Thin controllers; logic in services; Prisma access only in repositories.
- Validation with Zod schemas from `@some/contracts` via `createZodDto` (never class-validator).
- Hot paths use `$queryRaw`/`$executeRaw` when it saves round trips. Fan-out (pub/sub,
  notifications) happens after the response.
- Keyset pagination (`WHERE id < $cursor ORDER BY id DESC`), never OFFSET. IDs are UUIDv7.
- Counters are denormalized and updated in the same transaction; never `COUNT(*)` on a read path.
- Indexes or constraints Prisma can't express go in the migration SQL, with a comment.

## Frontend (`apps/frontend`, Next.js App Router)

- Feature folders: `features/<name>/{api,hooks,components,constants,lib}` plus `types.ts`.
- Styling: Tailwind tokens + nested SCSS with semantic class names; rules in `apps/frontend/AGENTS.md`.
- Server Components by default; `"use client"` only on the leaves that need it.
- Logic and data fetching live in custom hooks; components stay presentational.
- TanStack Query with a key factory per feature (`<feature>.keys.ts`); use `select` to narrow
  re-renders; optimistic updates for reactions and DMs.
- Memoize (`useMemo`/`useCallback`) only where it prevents a real re-render. No effects for
  derived state. Use `useEffectEvent` for handlers inside effects, `useSyncExternalStore`
  for external stores.
- `process.env` is read only in `config/env.ts`.

## Shared contracts

Request schemas, DTO types, realtime events and WebSocket close codes live in
`packages/contracts`. Change them there first; the build breaks everywhere they're used.

## Before you finish

`pnpm lint && pnpm typecheck && pnpm test` must pass.
