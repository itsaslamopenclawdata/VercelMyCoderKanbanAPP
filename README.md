# VercelMyCoderKanbanAPP

A lightweight single-board Kanban (To Do / In Progress / Done) built end-to-end on the Vercel platform. This repository is a learning artifact — a single deployable codebase that exercises every primitive in the Vercel stack: Next.js App Router, React Server Components, Server Actions, Vercel Postgres, and Vercel CI/CD.

> Status: Draft. Author: itsaslamopenclawdata. Date: 2026-06-10. Spec source: `itsaslamopenclawdata/CodingDeveloperRules` → `CodingOppurtunitiesInitialRequirements/initial_requirements.md`. Total requirements tracked: 32.

---

## Problem

A solo developer learning the Vercel full-stack loop needs a hands-on, end-to-end artifact that exercises every primitive in the platform without the noise of a real product. Existing options fall into one of three traps:

- Black-box SaaS with no code to read (Trello, ClickUp, GitHub Projects)
- Self-hosting ops that distract from the Vercel primitives (Kanboard, Wekan)
- No visual board at all (TODO.md, GitHub Issues, spreadsheets)

This repo solves none of those — it is the smallest possible artifact that touches every layer of the Vercel stack: drag-and-drop client component → server action → Postgres row → preview-deploy CI.

## Why Now

Three concrete shifts in the last 12 months make this buildable in 30 days when it wasn't a year ago:

1. Vercel Postgres is GA on the Hobby plan. 256 MB storage, 60 compute hours/month, up to 10,000 rows, up to 1,000 branches. Source: vercel.com/docs/storage/vercel-postgres/usage-and-pricing.
2. Server Actions are stable and `useOptimistic` is the official pattern. Stable since Next.js 14.1 (April 2024). Drag-and-drop-triggered mutations (no `<form>`) call the action from a client component inside `startTransition` and `revalidatePath` to update the RSC tree.
3. The recommended drag-and-drop library has shifted. `@dnd-kit/core` is in maintenance after the 2024 maintainer transition. The 2025–2026 default for new React builds is Atlassian's `pragmatic-drag-and-drop` — framework-agnostic, accessible, used in Jira and Trello.

## Wedge

The win is measured in learning, not users or revenue. This is the only solution that demonstrates the Vercel + Next.js App Router + Server Actions + Vercel Postgres + Vercel CI/CD loop end-to-end in a single deployable codebase. Every other option either requires self-hosting, is a black-box SaaS, or has no visual board at all.

## Target User & Monetization

- Primary user: a solo developer learning the Vercel full-stack loop, who wants a clean reference artifact they can re-read in six months.
- Secondary user: a developer evaluating Vercel as a platform, who wants every primitive exercised in one codebase.
- Monetization: None. Portfolio / learning build only. No billing tier, no Stripe, no auth. Cost projection reflects Hobby tier only.

## Architecture

```
flowchart LR
    User([Solo developer]) -->|HTTPS| Frontend[Next.js App Router<br/>Vercel-hosted]
    Frontend -->|RSC fetch<br/>initial board state| ServerActions[Server Actions<br/>createTask / moveTask / deleteTask]
    ServerActions -->|SQL via Prisma| DB[(Vercel Postgres<br/>Neon-backed)]
    Frontend -->|Optimistic UI<br/>useOptimistic| Frontend
    ServerActions -->|revalidatePath| Frontend
    GH[GitHub Repo] -->|git push| Actions[GitHub Actions CI]
    Actions -->|preview URL| Frontend
    Frontend -.->|Vercel CI/CD| Vercel[Vercel Platform]
    Vercel -->|provision| DB
```

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Framework | Next.js 14+ App Router | Vercel-native, RSC, server actions, one-click deploy |
| Language | TypeScript strict | Catches type errors at build time |
| Styling | Tailwind CSS + shadcn/ui | Fast, accessible defaults, zero runtime cost |
| DnD library | pragmatic-drag-and-drop (Atlassian) | 2025–2026 default, accessible, framework-agnostic |
| Server state | React Server Components + `revalidatePath` | No client cache to invalidate |
| Optimistic UI | React 19 `useOptimistic` | Official React primitive for optimistic updates |
| DB | Vercel Postgres (Neon) | GA on Hobby, dashboard-native, 1k branches |
| ORM | Prisma | Best DX for this schema size |
| Validation | Zod | Single source for client + server type safety |
| API style | Server Actions only | No third-party clients; simplest correct choice |
| Testing (unit) | Vitest | Fast, ESM-native, Jest-compatible |
| Testing (E2E) | Playwright | Runs against Vercel preview URLs |
| Deployment | Vercel | The point of the build |
| CI | GitHub Actions | Lint, typecheck, test, build on every PR |

## Frontend Spec

- REQ-FE-001: Single page at `/` showing a 3-column board (To Do / In Progress / Done). No nav, no settings, no auth.
- REQ-FE-002: Each column renders tasks as draggable cards. Title only — no description, assignee, or due date in v1.
- REQ-FE-003: "Add task" input at the bottom of each column. Enter submits and creates a new task at the top of the column (lowest `orderIndex`).
- REQ-FE-004: Cards draggable within a column (reorder) and across columns (change status). Drop position is the visual midpoint between two existing cards.
- REQ-FE-005: Delete control on each card (hover / focus) with an undo toast (5-second window) — no native confirm dialog.
- REQ-FE-006: Optimistic UI: every move / create / delete reflects instantly in the DOM, then resolves when the server action returns. Failed actions revert the optimistic state and surface a toast.
- REQ-FE-007: Empty state per column ("No tasks in 'To Do' yet — press Enter to add one") when empty.
- REQ-FE-008: Loading state on initial page load is implicit (RSC streams HTML) — no spinners. Subsequent server actions are non-blocking (`startTransition`).
- REQ-FE-009: Mobile breakpoint (≤640px): columns stack vertically with the active column expanded; DnD uses long-press to lift. Tested at 375×667.
- REQ-FE-010: Accessibility: WCAG 2.1 AA target, keyboard DnD via pragmatic-drag-and-drop's keyboard sensor, focus ring preserved, screen-reader announces "Moved {title} to {column}".
- REQ-FE-011: Performance budget: LCP < 2.0s, INP < 200ms, CLS < 0.05, measured via Vercel Web Analytics.
- REQ-FE-012: SEO: minimal — title "Kanban", description "A simple personal Kanban board", sitemap.xml + robots.txt via Next.js metadata API.

## Backend Spec

All mutations go through server actions. No public REST API in v1.

- REQ-BE-001: `createTask({ columnStatus, title })` — Zod-validates `title` is 1–120 chars trimmed, inserts with `orderIndex = MIN(orderIndex) - 1`, calls `revalidatePath('/')`. Returns the new task.
- REQ-BE-002: `moveTask({ taskId, toStatus, toIndex })` — Zod-validates `toStatus ∈ {TODO, IN_PROGRESS, DONE}` and `toIndex` is a non-negative integer. Returns the updated task.
- REQ-BE-003: `deleteTask({ taskId })` — deletes by `id`, calls `revalidatePath('/')`. Returns `{ ok: true }`.
- REQ-BE-004: `getBoard()` — RSC-only function used by the page component; returns all tasks grouped by status, ordered by `orderIndex ASC`. Single SQL query with a covering index on `(boardId, status, orderIndex)`.
- REQ-BE-005: Error model — every server action returns `{ ok: true, data }` or `{ ok: false, error: { code, message } }`. Client maps `code` to user-facing toast text via a single table in `/lib/errors.ts`. No raw stack traces to the client.
- REQ-BE-006: Auth — none. Single-user local toy. Clerk is the planned provider for a future multi-user promotion.
- REQ-BE-007: Rate limiting — none in v1. Vercel's default per-IP function invocation limits are sufficient.
- REQ-BE-008: Logging — every server action logs `{ action, taskId?, statusCode, durationMs }` as structured JSON to Vercel Logs. No PII.

## Data Model

Three tables total. The default template's `User / Workspace / Membership` is omitted because the build has no auth and no multi-tenant boundary. The board is the entire app.

- REQ-DATA-001: Table `Board` — single row, hardcoded `id = 'default'`, `createdAt`, `updatedAt`.
- REQ-DATA-002: Table `Task` — `id` (cuid), `boardId` (FK → Board.id, default 'default'), `title` (text, 1–120), `status` (enum: TODO, IN_PROGRESS, DONE), `orderIndex` (integer), `createdAt`, `updatedAt`. Indexes: `(boardId, status, orderIndex)` covering index; `(boardId)` FK index. `onDelete: Cascade` from Board.
- REQ-DATA-003: Enum `TaskStatus` — TODO, IN_PROGRESS, DONE.
- REQ-DATA-004: Migration tool — `prisma migrate dev` for dev, `prisma migrate deploy` for prod. All migrations committed; reversibility documented as a `// down:` comment at the top of each migration file.
- REQ-DATA-005: Seeding — `prisma db seed` inserts the single `Board` row on first deploy. Idempotent via `upsert`.

```prisma
model Board {
  id        String   @id @default(cuid())
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  tasks     Task[]
}

model Task {
  id         String     @id @default(cuid())
  boardId    String
  title      String
  status     TaskStatus
  orderIndex Int
  createdAt  DateTime   @default(now())
  updatedAt  DateTime   @updatedAt

  board Board @relation(fields: [boardId], references: [id], onDelete: Cascade)

  @@index([boardId, status, orderIndex])
}

enum TaskStatus {
  TODO
  IN_PROGRESS
  DONE
}
```

## Vercel Compatibility Constraints

- REQ-OPS-001: Runtime = Node.js serverless. DnD is client, server actions are Node, Postgres `pg` driver is not Edge-compatible.
- REQ-OPS-002: Cold start budget = ~250ms–1.5s. Board state is a single SQL query with a covering index; expected p95 under 50ms on Hobby.
- REQ-OPS-003: Build size: 250MB deployment package limit, 200KB gzipped initial-route budget enforced via `@next/bundle-analyzer` in CI.
- REQ-OPS-004: Stateless functions. No background workers, no cron in v1. All state lives in Vercel Postgres.
- REQ-OPS-005: Region: `iad1` (US East) default. `fra1` switch requires a Neon region migration.
- REQ-OPS-006: Env vars: only `POSTGRES_URL` and `POSTGRES_PRISMA_URL` (auto-injected by Vercel Postgres). No third-party keys in v1.
- REQ-OPS-007: Hobby function timeout 10s, request body 4.5MB, response body 100MB — all sufficient.
- REQ-OPS-008: Each PR gets a Vercel preview deployment AND a Neon preview branch via the Vercel Postgres integration. Branches auto-cleaned after 5 days via a GitHub Action.

## Testing Strategy

- REQ-TEST-001: Vitest unit tests for `createTask` / `moveTask` / `deleteTask` with mocked Prisma. One happy path + one Zod-validation failure per action. 100% line coverage on `/lib` and `/server`.
- REQ-TEST-002: Vitest integration tests against a real Neon preview branch. One happy path + one DB error per action.
- REQ-TEST-003: Playwright E2E — 5 critical journeys, run on every PR against the Vercel preview URL:
  1. Visit `/`, see empty board.
  2. Add a task to "To Do", see it appear.
  3. Drag a task from "To Do" to "In Progress", see it move.
  4. Delete a task, see it disappear.
  5. Reload the page, see the task state persisted.
- REQ-TEST-004: Visual regression (Playwright snapshots) — 1 baseline snapshot of the empty board at desktop (1280×800) and mobile (375×667).
- REQ-TEST-005: CI gate — PR cannot merge unless `pnpm test` and `pnpm exec playwright test` are both green on the preview URL.
- REQ-TEST-006: Contract — code without tests is not done. Every REQ-FE / REQ-BE / REQ-DATA ID must be referenced in a test file or explicitly deferred with a written reason.

## GitHub Workflow

- REQ-GH-001: Trunk-based, short-lived feature branches off `main`, PR → Vercel preview URL → merge.
- REQ-GH-002: Conventional Commits. PR titles reference REQ IDs: `feat: implement REQ-FE-001 dashboard empty state`.
- REQ-GH-003: PR template — link to `initial_requirements.md`, change summary, test plan, screenshots (if UI), breaking changes.
- REQ-GH-004: GitHub Actions:
  - `ci.yml` — install, lint, typecheck, test, build on every PR.
  - `preview-cleanup.yml` — delete Vercel preview deployments older than 5 days.
  - `drift-check.yml` — runs `scripts/check-drift.sh` weekly and on every PR; comments if `initial_requirements.md` has drifted from the actual code.
- REQ-GH-005: CODEOWNERS — `@itsaslamopenclawdata` owns `/prisma/migrations/` and `vercel.json` (extra review on schema and infra changes).
- REQ-GH-006: Drift check — `bash scripts/check-drift.sh` greps for every `REQ-*` ID in the doc and verifies it appears in either a test file or a code comment. Phase 0 starts at "all routes are ghost routes" — expected. After Phase 2 the score should be 0/2.

## Phased Delivery Plan

### Phase 0 — Skeleton (Day 1)

Deliverables:
- GitHub repo created and linked to Vercel.
- Next.js 14 App Router + TypeScript strict + Tailwind + shadcn/ui scaffold.
- Folder structure: `/app`, `/lib`, `/server`, `/components/ui`, `/components/feature`, `/prisma`, `/scripts`.
- CI green: `pnpm lint && pnpm typecheck && pnpm build && pnpm test` all pass.
- `/healthz` returns 200 `{ status: "ok" }`.
- `/` returns 200 with "Phase 0 complete" placeholder.

Exit criteria: a blank app is live at the Vercel preview URL. PR open with the preview screenshot.

### Phase 1 — Database + Server Actions (Days 2–4)

Deliverables:
- Prisma schema for `Board` + `Task` + `TaskStatus` committed (REQ-DATA-001 through REQ-DATA-005).
- Vercel Postgres provisioned; `POSTGRES_URL` + `POSTGRES_PRISMA_URL` set in Production and Preview.
- `createTask` / `moveTask` / `deleteTask` server actions implemented (REQ-BE-001 through REQ-BE-003).
- Vitest unit + integration tests passing (REQ-TEST-001, REQ-TEST-002).
- `/api/health/db` returns 200 if DB reachable, 503 otherwise.

Exit criteria: `pnpm exec prisma studio` shows the schema; each server action mutates rows correctly from a Node REPL; CI green on the preview URL.

### Phase 2 — Core Feature (Days 5–9)

Deliverables:
- Frontend board UI implementing REQ-FE-001 through REQ-FE-012.
- pragmatic-drag-and-drop wired with keyboard sensor (REQ-FE-010).
- `useOptimistic` integration in the client wrapper around server actions (REQ-FE-006).
- 5 Playwright E2E tests passing against the preview URL (REQ-TEST-003).
- Visual regression baseline (REQ-TEST-004).

Exit criteria: a real user can visit the preview URL, add / move / delete tasks, reload, and see state persist. All 5 E2E tests pass. Lighthouse perf budgets met.

### Phase 3 — Polish + Launch Prep (Day 10)

Deliverables:
- 404 / 500 / error pages designed.
- `vercel.json` security headers (CSP, HSTS, X-Frame-Options, Referrer-Policy).
- `robots.txt` + `sitemap.xml` + OpenGraph metadata.
- README.md with deploy-from-scratch instructions.
- Vercel production deployment live.
- Drift check clean: 0/2 REQs unaccounted for.

Exit criteria: app is publicly accessible at the Vercel production URL with all security headers present. Drift check passes.

## Cost Projection

Hobby-tier-only build. No paid tier, no Stripe, no auth provider, no AI API.

| MAU tier | Vercel plan | DB plan | Total est./mo |
|---|---|---|---|
| 1 (solo dev) | Hobby $0 | Vercel Postgres Hobby $0 | $0 |
| 10 (if shared) | Hobby $0 | Vercel Postgres Hobby $0 | $0 (still under 256MB / 60 compute-hr) |
| 100 (theoretical) | Pro $20 | Vercel Postgres Hobby $0 (probably still fits) | $20 |
| 1,000+ | Out of scope — would require a redesign (auth, multi-tenant) | | N/A |

## Risk Register

| ID | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R-01 | Vercel Postgres Hobby free tier shrinks or is removed | Low | High | Schema is portable — `prisma migrate deploy` works on any Postgres. Migration to Neon direct or Supabase is a `DATABASE_URL` change. |
| R-02 | pragmatic-drag-and-drop API changes | Low | Medium | Pinned to a specific minor version. If a breaking change lands, `@dnd-kit/core` is a documented fallback. |
| R-03 | Server Actions mutation loses data on network failure | Medium | High | `useOptimistic` is wrapped in try/catch that reverts state and surfaces a toast. No silent failures. |
| R-04 | Neon branch per PR inflates branch count past the 1k limit | Low | Low | `preview-cleanup.yml` deletes previews older than 5 days. |
| R-05 | Cold start causes initial board render to feel slow | Low | Low | RSC streams HTML; cold-start cost is amortized over the initial page load. Measured in Phase 3. |
| R-06 | Drag-and-drop keyboard accessibility gaps | Medium | Medium | pragmatic-drag-and-drop ships a keyboard sensor. Playwright E2E test covers keyboard-only flow. |
| R-07 | Schema migration on a live DB breaks existing data | Low | High | No destructive migrations in v1. All migrations additive. Reversibility comment required on every migration. |
| R-08 | Vercel platform changes (pricing, runtime limits) | Medium | Medium | Pinned runtime in `vercel.json`. Cost projection refreshed quarterly. |

## Out of Scope

Each item below names the explicit trigger that would promote it back into scope.

- Authentication / multi-user — promoted when the user wants to share the board. Implementation: Clerk.
- Multiple boards — promoted when the user has more than one project. `Board` already exists in the schema; promotion is a UI + routing change.
- Labels, priorities, due dates, descriptions, comments — promoted when the user explicitly asks. Each is one new column + one form field + one DnD sort key.
- Mobile native apps — promoted when the user reports the mobile web experience is insufficient. PWA first, React Native only if PWA proves inadequate.
- i18n — promoted when the user explicitly requests a non-English UI. Defer to v2.
- AI features (auto-categorize, suggest next task) — out of scope for a learning build.
- Team billing / Stripe — out of scope because there is no product.
- Production SLA, SOC 2, GDPR data-processing agreement — out of scope because there is no production customer.

## Environment Variables

| Name | Environment | Source | Required |
|---|---|---|---|
| `POSTGRES_URL` | Production + Preview | Vercel Postgres integration | Yes |
| `POSTGRES_PRISMA_URL` | Production + Preview | Vercel Postgres integration | Yes |
| `POSTGRES_URL_NON_POOLING` | Production + Preview | Vercel Postgres integration (for `prisma migrate deploy`) | Yes |

## Endpoints

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/` | None | Renders the board page |
| GET | `/healthz` | None | Returns `{ status: "ok" }` for CI / uptime |
| GET | `/api/health/db` | None | Returns 200 if Prisma can reach the DB, 503 otherwise |

All mutations go through server actions, not API routes.

## License

MIT.
