# Manyusitech

Manyusitech is a technology-focused project aimed at providing
educational, software, and engineering solutions.

## Technologies Used
- HTML
- CSS
- JavaScript
- PHP
- MySQL

## Features
- Educational content
- Student management system
- Technology-based solutions

## Author
Asimwe Manyusi Alphonce




# CIVILOS — ARCHITECTURE.md

## 1. High-Level Architecture (P0)

```
┌─────────────────────┐        HTTPS/JSON        ┌──────────────────────┐
│   React SPA          │ ───────────────────────► │   NestJS API          │
│  (Vite, Tailwind,     │ ◄─────────────────────── │  /api/v1/*            │
│   React Query)        │                           │                       │
└─────────────────────┘                           └──────────┬───────────┘
                                                                │ Prisma Client
                                                     ┌──────────▼───────────┐
                                                     │  PostgreSQL + PostGIS │
                                                     └───────────────────────┘
                                                     ┌───────────────────────┐
                                                     │  Redis (reserved for   │
                                                     │  caching/queues, P1+)  │
                                                     └───────────────────────┘
```

## 2. Backend Layering

CIVILOS follows: **Controller → Service → Repository (Prisma) → Database.**

- **Controllers** parse/validate HTTP input (via DTOs + `class-validator`)
  and delegate to services. They contain no business logic.
- **Services** own business rules: password hashing, RBAC checks,
  lifecycle transition validation, audit logging.
- **Prisma** acts as the repository layer — typed queries, no raw SQL
  string-building, migrations tracked in version control.

Every module (`auth`, `users`, `organizations`, `projects`) is a
self-contained NestJS module with its own controller, service, and DTOs,
wired together in `app.module.ts`.

## 3. Cross-Cutting Concerns

| Concern             | Implementation |
|----------------------|----------------|
| Authentication        | `JwtAuthGuard` (global) + `@Public()` to opt out |
| Authorization (RBAC)  | `RolesGuard` (global) + `@Roles(...)` decorator; resolves org membership server-side |
| Validation             | Global `ValidationPipe` (`whitelist`, `forbidNonWhitelisted`, `transform`) |
| Error handling         | Global `HttpExceptionFilter` → consistent `{ success, data, message }` envelope, human-readable messages |
| Logging                | `LoggingInterceptor` (request timing) + `AuditService` (persisted business-event log) |
| Rate limiting          | `@nestjs/throttler`, global guard |
| Secrets                | `.env` (never committed); `.env.example` provided |

## 4. Multi-Tenancy Model

CIVILOS is multi-tenant at the **Organization** level:

- A `User` can belong to multiple `Organization`s via `OrganizationMember`.
- Each membership has exactly one `Role`.
- Project-scoped routes require the `x-organization-id` header, which
  `RolesGuard` uses to resolve the caller's role **within that org**
  before allowing access — this is the actual enforcement point.
  Hiding UI elements is a UX nicety, never a security boundary.
- `Project` belongs to exactly one `Organization` and optionally one
  `Client`. All future modules (BOQ, Drawings, Materials, etc.) attach
  to `Project`, keeping the "one project, one source of truth"
  principle intact as the system grows.

## 5. RBAC Design

15 system roles are seeded once (`prisma/seed.ts`), not invented ad hoc
in code. Permissions are modeled as `Permission` rows joined to `Role`
via `RolePermission`, so future modules can add fine-grained
permissions (e.g. `boq.approve`, `drawings.publish`) without schema
changes — only new seed data.

`RolesGuard` is intentionally simple in P0 (role-name based). As
modules mature, it can be extended to check specific `Permission` keys
without changing the guard's calling convention (`@Roles(...)` stays,
a `@RequiresPermission(...)` decorator can be added alongside it).

## 6. Frontend Architecture

Follows: **Pages → Features/Components → Hooks → Services → State.**

- **Pages** (`src/pages`) compose one screen from components + data hooks.
- **Components** (`src/components`) are presentational/reusable
  (`AppShell`, `StatusBadge`, `CreateProjectModal`, etc.)
- **Services** (`src/services/api.ts`) centralizes the Axios instance,
  auth header injection, and silent-refresh-on-401 logic.
- **State** (`src/store/auth.store.ts`) uses Zustand with `persist`
  for auth/session data; server data itself is owned by React Query
  (cache, refetch, invalidation) rather than duplicated into global state.

No business logic lives inside UI components — mutations and status
transition rules are enforced by the backend; the frontend only
reflects what the API allows.

## 7. Why Not Build Every Module Now

Per the CIVILOS project instructions: features are not "complete"
until backend, database, frontend, validation, permissions, error
handling, tests, and docs all exist together. Modules like CAD/Drawing,
3D, GIS, BOQ, and AI each carry enough domain complexity (real-time
editing state, spatial data, deterministic financial calculations,
model-output safety labeling) to be full increments on their own.
Building their UI shells now — without the governed data model and
backend behind them — would produce exactly the "fake dashboards" /
"static UI with no backend logic" anti-pattern the project explicitly
forbids. The current navigation marks these modules **"SOON"** rather
than shipping non-functional buttons.

## 8. Extensibility Notes for Future Phases

- **P2 (Drawings):** add `Drawing`, `DrawingVersion`, `DrawingObject`
  tables; drawing objects as normalized rows (or JSON documents keyed
  by object id) rather than opaque blobs, so quantities can later be
  derived from them for BOQ (P3).
- **P3 (BOQ/Cost):** `BOQ` → `BOQItem` → `Material`/`MaterialPrice`,
  with an explicit `source` field on every quantity/price row
  (Drawing | Formula | Manual | Supplier), per the CIVILOS data
  traceability principle.
- **P5 (GIS):** enable the PostGIS extension (already provisioned via
  the `postgis/postgis` Docker image) and add geometry columns to
  `Site`/`Plot` once those entities are introduced.
- **P6 (AI):** introduce an `AiRequest`/`AiOutput` audit trail (user,
  project, prompt, model, output, timestamp) as mandated by the
  knowledge base — do not call AI providers directly from controllers;
  route through a dedicated `AiModule` service layer.




  # CIVILOS — DATABASE.md

## Engine

PostgreSQL 16 with the **PostGIS** extension (provisioned via the
`postgis/postgis:16-3.4-alpine` Docker image). PostGIS is not yet used
by any P0 table, but is enabled from day one since the GIS/Site module
(P5) requires geometry columns and spatial indexes that are much
easier to introduce onto an already-PostGIS-enabled database.

Prisma is the schema source of truth (`backend/prisma/schema.prisma`).
Never modify the database structure by hand — always via
`prisma migrate dev` (development) / `prisma migrate deploy`
(production), so every change is a reviewable, versioned migration.

## Entity Overview (P0)

| Table                  | Purpose |
|-------------------------|---------|
| `users`                  | Individual accounts. Password stored as an argon2 hash, never plaintext. |
| `refresh_tokens`         | Hashed (SHA-256) refresh tokens with rotation + revocation support. |
| `organizations`          | Tenant boundary. Every project belongs to exactly one organization. |
| `roles`                  | The 15 fixed CIVILOS roles (system-seeded, not user-editable in P0). |
| `permissions`            | Fine-grained capability keys (e.g. `projects.create`). |
| `role_permissions`       | Many-to-many join between roles and permissions. |
| `organization_members`   | A user's membership + role within one organization. |
| `invitations`            | Pending/accepted/expired/revoked invites to join an organization with a specific role. |
| `clients`                | An organization's clients, optionally linked to projects. |
| `projects`               | The central entity. Everything else in later phases hangs off this table. |
| `project_members`        | A user's role on a *specific* project (can differ from their org-wide role). |
| `audit_logs`             | Append-only log of sensitive/critical actions for compliance and traceability. |

## Design Decisions

- **UUID primary keys** everywhere, generated via `@default(uuid())`,
  so IDs are safe to expose in URLs and never leak sequential
  information about record counts.
- **`createdAt` / `updatedAt`** on every substantive entity.
- **Soft deletion** (`deletedAt: DateTime?`) on `User`-adjacent business
  entities (`Organization`, `Client`, `Project`) rather than hard
  deletes, per the CIVILOS rule: *"Never delete important engineering
  history permanently unless explicitly required."* Auth-security
  tables (`RefreshToken`) use hard deletion/revocation instead, since
  they hold no engineering history.
- **`Decimal` for money** (`budgetAmount Decimal @db.Decimal(18,2)`),
  never `Float`, to avoid floating-point rounding errors in financial
  data — this convention must be followed by every future
  cost/BOQ/finance table.
- **Composite unique constraints** (`@@unique([organizationId, userId])`
  on `OrganizationMember`, `@@unique([projectId, userId])` on
  `ProjectMember`) prevent duplicate memberships at the database level,
  not just in application code.
- **Indexes** on every foreign key that is frequently filtered on
  (`organizationId`, `userId`, `status`, `action`), to keep queries fast
  as project/org counts grow.
- **`AuditLog` uses `onDelete: SetNull`** on its relations rather than
  `Cascade` — an audit trail must be able to outlive the record it
  refers to (e.g. a deleted user's past actions remain visible with a
  null user reference, not silently erased).

## Naming Conventions

- Tables: `snake_case`, plural (`@@map("organization_members")`).
- Prisma models: `PascalCase`, singular (`OrganizationMember`).
- Enums: `UPPER_SNAKE_CASE` values (`ORGANIZATION_ADMIN`, `PLANNING`).

## Migration Naming (per project instructions)

```
<YYYYMMDD>_<description>
```
Example: `20260826_create_p0_foundation`

## Planned Extensions (not yet implemented)

These are **not** in the current schema — listed here so future work
attaches to `Project` correctly instead of inventing a parallel model:

```
Drawing, DrawingVersion, DrawingObject       (P2)
BuildingModel, BuildingFloor, Room           (P2)
BOQ, BOQItem                                  (P3)
Material, MaterialPrice, Supplier             (P3)
CostEstimate, EstimateItem                    (P3)
Task, Milestone, Dependency, Schedule         (P4)
ProgressUpdate, SiteReport, SitePhoto         (P4)
Inspection, Issue, Variation                  (P4)
GisLayer, SurveyPoint (PostGIS geometry cols) (P5)
AiRequest, AiOutput                           (P6)
RoadProject, RoadAlignment, RoadSection       (P7)
ProcurementRequest, PurchaseOrder, Delivery,
Inventory, Expense, Payment, Invoice          (P8)
Document, DocumentVersion, Approval, Comment  (P1/ongoing)
```

  
