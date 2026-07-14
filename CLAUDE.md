# Working on this repo

Read the README for layout and commands. These rules come from Simon and apply to all code.

## What this is

Kindred: a realtime social platform (posts, reactions, 1:1 DMs, notifications that update live).

### Monorepo

One pnpm workspace (`pnpm-workspace.yaml`: `apps/*`, `packages/*`), orchestrated by Turborepo.
Packages are named `@some/<name>` and depend on each other with `workspace:*`.

| Path                 | Package           | Kind                                                  |
| -------------------- | ----------------- | ----------------------------------------------------- |
| `apps/api`           | `@some/api`       | Backend: NestJS 11 HTTP + WebSocket server            |
| `apps/frontend`      | `@some/frontend`  | Frontend: Next.js 16 web app (React 19)               |
| `packages/contracts` | `@some/contracts` | Zod schemas, DTO types, realtime events; used by both |
| `packages/db`        | `@some/db`        | Prisma 7 schema, migrations and the generated client  |

- `apps/` are deployables; `packages/` are libraries built to `dist/` and consumed by the apps.
  Turbo runs `^build` first, so `dev`, `typecheck` and `test` always see built packages.
- Only the API imports `@some/db`. The frontend never touches the database; it talks to the API.
- Tooling lives at the root: Biome (lint + format), `tsconfig.base.json`, one `.env`.
  Postgres 17 and Redis 7 run via `docker-compose.yml`.

### Backend (`apps/api`)

A stateless NestJS 11 server on the Fastify adapter, run as ESM on Node 24 (SWC in dev).
It serves the REST API on `:40002` and one WebSocket per client at `/ws` (`@nestjs/platform-ws`).

- Postgres through Prisma (`@some/db`, `@prisma/adapter-pg`) is the source of truth.
- Redis (ioredis) carries sharded pub/sub, so any API instance can deliver any realtime event;
  instances can scale horizontally.
- Auth: short-lived JWT access tokens + rotating refresh tokens in an httpOnly,
  `SameSite=Strict` cookie.
- One NestJS module per domain under `src/` (auth, posts, feed, messages, notifications,
  realtime, media, ...); shared infrastructure in `src/infra` and `src/common`.
- Tests: Vitest end-to-end against the real Postgres and Redis.

### Frontend (`apps/frontend`)

A Next.js 16 App Router app on `:30002`, rendered server-first with client leaves.

- Route groups in `app/`: `(auth)` for login/register, `(app)` for the signed-in app,
  `(viewer)` for the full-screen stories viewer.
- Server state in TanStack Query; the API client does single-flight token refresh, and a
  reconnecting realtime client feeds WebSocket events into the query cache.
- Styling: Tailwind 4 tokens + SCSS.

## Which rules win

1. What Simon says in the conversation.
2. This file.
3. `apps/frontend/AGENTS.md`: the full frontend and styling rulebook, plus per-feature notes
   (messages, stories, profiles). Read it before any frontend change.
4. The existing code. When code breaks a rule here, follow the rule in new code and mention the
   mismatch; don't spread the old pattern.

The root `AGENTS.md` is an older copy of this file; its `features/` folder rule is obsolete.

## How to work

### Before writing code

- Read the files next to where you'll work: a module of the same kind, a hook of the same
  shape. Copy their structure, naming and import style instead of inventing a new one.
- Next.js 16 differs from what you know. Before using a Next.js API (routing, metadata,
  caching, `next/navigation`, config), read the guide in `apps/frontend/node_modules/next/dist/docs/`.
- Look for an existing building block first: `components/ui/`, `hooks/dom/`, `lib/format/`,
  `src/common/`. Extend it rather than writing a second one.

### Order of work for a feature

Always build from the contract outwards. Nothing is faked in the frontend while an endpoint is
missing, and there is no sample data anywhere.

1. `packages/contracts`: request schema (Zod) and response type.
2. `packages/db`: schema change and migration (`pnpm db:migrate`), if the data model changes.
3. `apps/api`: repository → service → controller, plus an e2e test in `apps/api/test/`.
4. `apps/frontend/lib/api/<feature>/`: the `*.api.ts` functions and `*.keys.ts` key factory.
5. `apps/frontend/hooks/<feature>/`: data hooks and the component's view hook.
6. `apps/frontend/components/<feature>/` and `scss/components/<feature>/`.
7. Route in `app/` last.

### Scope

- Do what was asked. Don't refactor, rename or reformat unrelated code along the way; mention
  what you noticed instead.
- Ask before: adding a dependency, a migration that drops or rewrites data, changing a
  realtime event's shape, or a design that needs a new colour.
- Don't commit or push unless asked.

### Before you finish

`pnpm lint && pnpm typecheck && pnpm test` must pass. If something fails, fix it or say plainly
what fails and why.

Don't test the frontend in a browser. No browser tools, screenshots, Playwright or other
browser tests, and don't start the dev server to click through a change. Simon checks the UI
himself; verification stops at lint, typecheck and the API tests.

## Code style (all code)

Write it the way a senior with 20 years of Next.js and NestJS experience would. Performance is
the first design constraint: every hot path has a latency budget (see the architecture plan).
The code should read as if an experienced developer wrote it by hand.

- Small, single-purpose files. One class, hook or component per file, named after what it
  exports (`use-sell-form.ts` exports `useSellForm`; `posts.service.ts` exports `PostsService`).
  File names are `kebab-case`.
- Plain, descriptive names (`answeredAuthorId`, `repliesOpen`), not abbreviations or clever ones.
- Short functions. Several clear lines beat one dense chained expression.
- Comments only where the _why_ isn't obvious: one-line `/** … */` on a non-obvious function,
  a short line above a surprising branch. No comments that narrate the code, no JSDoc on
  everything.
- Strict TypeScript, no `any`. `import type` for type-only imports. Prefer `unknown` + narrowing,
  and let the return type come from `@some/contracts` where one exists.
- A few constants at the top of a file are fine. When there get to be many, move them to a
  `*.constants.ts` file (or the logic into a hook). Constants are `SCREAMING_SNAKE_CASE`.
- Barrel files (`index.ts`) only at package boundaries (`packages/*`), never inside apps.
- Biome formats everything; don't hand-format against it.
- The repo, code, comments and copy are English, even when Simon writes Danish.

## Shared contracts (`packages/contracts`)

Request schemas, DTO types, realtime events and WebSocket close codes live here. Change them here
first; the build then breaks everywhere they're used, which is the point.

- `schemas.ts`, grouped by feature under `// --- <feature>` headers:
  - Request bodies are Zod schemas named `<Action><Thing>Body` (`CreatePostBody`, `SendMessageBody`).
  - Query strings are `<Thing>Query` (`FeedQuery`, `ReplyQuery`), built on `PageQuery`.
  - Responses are plain interfaces named `<Thing>Dto` (`PostDetailDto`) or a domain name
    (`FeedItem`, `Page<T>`).
  - Enums are a `const` tuple plus a type: `FEED_TABS` / `FeedTab`.
  - Limits shared by client and server are constants here (`STORY_TEXT_MAX`, `MEDIA_MAX_BYTES`).
- `events.ts`: `ServerEvent` (server → client) and `ClientEvent` (client → server) unions, and
  the Redis channel names (`user:{id}`, `post:{id}`). A new live event is added here first.
- Trim and bound every string in a schema (`z.string().trim().min(1).max(5000)`); IDs are `z.uuid()`.

## Backend rules (`apps/api`, NestJS)

### Module layout

One module per domain, each part in its own file (see `src/posts/`):

```
src/<domain>/
  <domain>.module.ts
  <domain>.controller.ts
  <domain>.service.ts
  <domain>.repository.ts
  <domain>.constants.ts      # when there are constants
  dto/<domain>.dto.ts        # createZodDto wrappers only
```

Shared infrastructure (Prisma, Redis, rate limiter) lives in `src/infra`, small helpers like
`toPage` in `src/common`. Imports are relative with a `.js` suffix (ESM).

### Controllers: thin

- Routes only: decorators, parameters, one service call, typed return (`Promise<FeedItem>`).
- Protected routes use `@UseGuards(JwtAuthGuard)` and get the user with `@UserId()`.
- Path IDs go through `ParseUUIDPipe`. Bodies and queries are DTOs from `dto/`.
- No `if`s, no Prisma, no mapping in a controller.

### Validation

DTOs are `class XDto extends createZodDto(XBody) {}` over a schema from `@some/contracts`.
Never class-validator, never a schema defined only in the API.

### Services: the logic

- Business rules, permissions and mapping rows to DTOs live here.
- Throw Nest exceptions (`NotFoundException`, `ForbiddenException`, ...). Something the viewer
  isn't allowed to see is `NotFoundException`, so it doesn't leak that it exists.
- Fan-out (pub/sub, notifications, mail) happens after the response: `setImmediate(() => void …)`.
  The request never waits for it, and its failure never fails the request.

### Repositories: the only place that touches Prisma

- Plain Prisma calls for simple reads and writes.
- On hot paths (feed, post, inbox), `$queryRaw`/`$executeRaw` tagged templates when one query
  replaces several round trips. Cast parameters (`${id}::uuid`). Never `$queryRawUnsafe`.
- A write that moves a counter does it in the same `$transaction`. Counters are denormalized;
  never `COUNT(*)` on a read path.
- Keyset pagination: `WHERE id < $cursor ORDER BY id DESC`, fetch `limit + 1` rows and turn them
  into a page with `toPage`. Never OFFSET. IDs are UUIDv7.

### Database

- Edit `packages/db/prisma/schema.prisma`, then `pnpm db:migrate`.
- Partial indexes, CHECK constraints and anything else Prisma can't express go by hand into the
  migration SQL, with a comment saying why.
- Every query on a hot path has an index that serves it; say which one when you add the query.

### Realtime

- Publish to Redis channels from `channels` in `@some/contracts`; the gateway delivers them.
- Events carry the changed data (new counts, the new message), so clients update their cache
  without refetching.

### Tests

- One e2e file per domain: `apps/api/test/<domain>.e2e.test.ts`, against the real Postgres and
  Redis (`pnpm infra:up` first).
- Use the helpers in `test/support/`: `startTestApp`, `resetDb`, `resetRateLimits`, `signUp`
  (returns an `ApiUser` with `call<T>(method, path, body)`), and `eventually` for async fan-out.
- Test through HTTP like a client would: status code plus `toMatchObject` on the body. Cover the
  happy path, validation, permissions/visibility and counter changes.
- Every new endpoint gets tests in the same change.

## Frontend rules (`apps/frontend`, Next.js App Router)

`apps/frontend/AGENTS.md` has the full rules with examples. The essentials:

### Where files go: by kind first, then by feature

There is no `features/` folder.

| Kind                  | Path                                         |
| --------------------- | -------------------------------------------- |
| Routes                | `app/(group)/<route>/page.tsx`               |
| Components            | `components/<feature>/<name>.tsx`            |
| Shared building blocks | `components/ui/`                            |
| Hooks                 | `hooks/<feature>/use-<name>.ts`              |
| Generic DOM hooks     | `hooks/dom/`                                 |
| Types                 | `types/<feature>.ts`                         |
| Constants             | `constants/<feature>/<feature>.constants.ts` |
| Plain helpers         | `lib/<feature>/<name>.ts`                    |
| API calls + query keys | `lib/api/<feature>/<feature>.{api,keys}.ts` |
| Styles                | `scss/components/<feature>/<name>.scss`      |
| Env                   | `config/env.ts`, the only file that reads `process.env` |

A component folder holds only `.tsx` files. Imports use the `@/` alias.

### Routes

`page.tsx` is a Server Component that exports `metadata` (`title: "<Page> · SoMe"`) and renders
one component from `components/`. No logic, no fetching, no markup beyond that.

### Components: presentational

- A component calls **one** view hook, `use<Component>()` from `hooks/<feature>/`, and only
  renders what it returns. No `useState`, no queries or mutations side by side, no derived
  values or multi-line handlers in the component body. Inline wiring like
  `onClick={() => remove(item.id)}` in a list is fine.
- Server Components by default; `"use client"` only on the leaves that need state or events.
- Props are typed inline for one or two props, otherwise with an `interface <Name>Props`.
- Import the component's stylesheet as the last import: `import "@/scss/components/feed/post-card.scss";`.

### Hooks

- The view hook owns state, queries, mutations, infinite-scroll sentinels, derived labels and
  handlers, and returns a flat object of what the component needs.
- Data hooks wrap TanStack Query: `useApi()` for the client, functions from `lib/api/`, keys from
  the feature's key factory. Never build a query key inline.
- Use `select` to subscribe to the slice a component needs.
- Reactions and DMs are optimistic: `onMutate` cancels and snapshots, `onError` rolls back,
  `onSuccess` writes the server's answer (see `hooks/feed/use-set-reaction.ts`).
- Memoize only where it prevents a real re-render. No effects for derived state. Use
  `useEffectEvent` for handlers inside effects and `useSyncExternalStore` for external stores.
- Realtime: each `ServerEvent` type has exactly one listener (`useRealtimeEvent`); a second one
  double-counts. Posts on screen are watched with `useWatchPost`.

### API layer

- `lib/api/<feature>/<feature>.api.ts`: one function per endpoint, taking the `ApiClient` first
  (`fetchFeed(client, params)`, `createPost(client, body)`), typed with contract types.
- `lib/api/<feature>/<feature>.keys.ts`: the key factory (`all`, `lists()`, `list(...)`, `detail(id)`).
- Components never call the API; hooks do.

## Design rules

The app has one look: dark, calm, with brand red for the one thing that matters on the screen.
Everything comes from tokens in `apps/frontend/app/globals.css` (`@theme`) and the shared
components in `components/ui/`. A design that needs a value with no token gets a new token
named after its role; never an arbitrary value.

### Markup and SCSS

- Class names are semantic `snake_case`, prefixed with the component's block:
  `post_card`, `post_card_head`, `post_card_name`. Never utility strings in `className`.
- One `.scss` per component, mirroring the component's path. It starts with
  `@use "../../interaction" as *;` (if it needs mixins), then `@reference "../../../app/globals.css";`.
- Nest children under the block with `&_child`, states with `&:focus-visible`, `&[aria-selected="true"]`.
- Style with `@apply` and Tailwind utilities; plain CSS properties only where Tailwind has none.
- No CSS Modules, no `next/font`, no inline `style` except for values computed at runtime.

### Colour

Dark theme only (`color-scheme: dark`). Use the role, not the hex:

| Role                                        | Token                                  |
| ------------------------------------------- | -------------------------------------- |
| Page background                             | `canvas`                               |
| Sidebar / rail                              | `rail`                                 |
| Raised panels, cards, popovers              | `surface`                              |
| Inputs, chips, pills                        | `field`                                |
| Borders (default / quiet)                   | `line` / `line-subtle`                 |
| Headings and primary text                   | `fg`                                   |
| Body text                                   | `body`                                 |
| Secondary text (meta, timestamps, hints)    | `muted`, `subtle`, `soft`              |
| Primary action, selection, unread badge     | `brand` (`brand-hover` on hover)       |
| Inline links                                | `link`                                 |
| Online dot / success                        | `online` / `success`                   |
| Close friends                               | `close-friends`                        |
| Image overlays                              | `scrim` with opacity (`bg-scrim/35`)   |

- Brand red is for the primary action on a screen, the selected item and counts that need
  attention. One primary (brand) button per view; everything else is quiet.
- Opacity modifiers on tokens (`fill-brand-pale/25`) are fine; new colours are not (ask first).

### Typography

Inter Variable is the only font (`font-sans`). Each text token sets size, line height, tracking
and weight together, so don't add `font-*` or `leading-*` on top of one.

| Use                                     | Token                  |
| --------------------------------------- | ---------------------- |
| Auth hero headline                      | `text-display`         |
| Large titles in flows (sign-up steps)   | `text-title`           |
| Page heading (Messages, Marketplace)    | `text-page`            |
| Post or listing title                   | `text-heading`         |
| Profile name                            | `text-name`            |
| Section heading inside a page or panel  | `text-section`         |
| Intro paragraph under a headline        | `text-lead`            |
| Input text                              | `text-input`           |
| Labels, buttons, chips                  | `text-label`           |
| Badges, tiny meta                       | `text-2xs`             |
| Ordinary text and meta                  | `text-sm` / `text-xs`  |

Copy is sentence case ("Close friends", "More options"), short and direct. Use `…` for
in-progress labels ("Sending…").

### Space, size and shape

- Spacing uses the Tailwind scale (`gap-3`, `px-4.5`); layout widths and heights use the
  `--container-*` and `--spacing-*` tokens (`max-w-page`, `basis-feed-basis`, `h-field`, `h-button`).
  A `--spacing-*` name must never repeat a `--container-*` name.
- Corners: `rounded-panel` for large panels and the auth hero, `rounded-card`/`rounded-section`
  for cards and sections, `rounded-field` for inputs, `rounded-popover` for popovers and menus,
  `rounded-bubble` for chat bubbles, `rounded-full` for pills, chips and avatars.
- Shadows: `shadow-cta`(`-hover`) only on brand buttons, `shadow-pill` on brand pills,
  `shadow-popover` on popovers, `shadow-lift`/`shadow-float` on raised elements, `shadow-dock` on
  the quick chat, `shadow-selected` for the selected row in a list.

### Layout

- Signed-in pages sit in `AppShell`: sidebar on the left, the page's aside on the right, the main
  column between, capped at `max-w-page` and centred with `mx-auto`.
- Auth pages (`AuthScreen`) are full width. The stories viewer is full screen with no shell.
- Design for desktop first, then make it work narrower; `lg` is where the quick chat and asides
  disappear.

### Interaction and motion

- Everything you can point at has a hover state and a `transition`. Use the mixins from
  `scss/_interaction.scss` (`hover`, `press`, `link`) and `scss/_forms.scss` (`field-control`,
  `field-label`), never a bare `&:hover` on a control.
- Buttons lift on hover (`-translate-y-0.5` + stronger shadow) and press in (`scale-98`).
- Durations and easing come from the theme: write a bare `transition`, never a custom duration.
  `prefers-reduced-motion` is handled once in `globals.css`.
- Every focusable element shows `focus-visible` (outline in `fg`).

### Shared components first

Use `components/ui/` before writing any control: `PrimaryButton`, `CompactButton`, `GhostButton`,
`TextButton`, `IconButton`, `PrimaryLink`, `TextField`, `SelectField`, `SearchField`, `Checkbox`,
`Switch`, `SegmentedControl`, `TabBar`, `FilterChips`, `FormError`, `Avatar`, `Icon`, `BrandMark`.
Never style a raw `<input>` or `<button>` in a feature. If a design needs something they can't
do, extend the shared component.

### Every view has all its states

- **Loading:** a skeleton with the shape of the content (see `components/feed/post-skeleton.tsx`),
  not a spinner on an empty page. Buttons show `busy` while their mutation runs.
- **Empty:** one short, friendly sentence in a `<block>_empty` element, saying what will show up
  here or what to do ("You're all caught up.").
- **Error:** forms show `FormError`; failed optimistic updates roll back silently.
- **Disabled:** disabled controls look inactive and get no hover.

### Accessibility

- Semantic elements: `<article>` for a post, `<nav>`, `<time dateTime>`, headings in order.
  A link goes somewhere (`<Link>`), a button does something.
- `IconButton` always gets `aria-label`; icons themselves are decorative.
- Toggles set `aria-expanded`/`aria-controls`; tabs and selected items set `aria-selected` or
  `aria-current`. Style those states from the attribute.
- Form fields always have a label (`TextField` gives you one).

### Icons and images

- `<Icon name="…" size="xs|sm|md|lg|xl|xxl|hero" />`. New icons are path data in
  `components/ui/icon.constants.ts`.
- Images from the API are already WebP: show them with a plain `<img>`, not `next/image`.
