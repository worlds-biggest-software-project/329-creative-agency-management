# Creative Agency Management — Phased Development Plan

> Project: 329-creative-agency-management · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the three `data-model-suggestion-*.md` files into concrete technology decisions, an architecture, and a phased implementation roadmap. The canonical database schema adopts **data-model-suggestion-1 (Entity-Centric Normalized Relational, 26 tables)** because the MVP centres on real-time margin reporting, approval-bottleneck analytics, and skills-based resource matching — all of which are simple SQL JOINs under that model and would require JSONB-path or read-model machinery under suggestions 2 and 3. The append-only `audit_log` table (CloudEvents-shaped) carries forward the analytical-history benefit of suggestion 3's event sourcing without forcing full CQRS on the codebase.

---

## Core Requirements (synthesis)

1. **What it does** — A unified, AI-native, open-source operations platform for creative agencies that covers the full lifecycle: brief intake → scoping/estimation → project & task delivery → time tracking → client approvals → margin reporting → invoicing & payment. It replaces the typical 2–3-tool stack (PM + time tracking + invoicing) and adds AI scoping, brief extraction, and scope-creep detection that incumbents gate behind proprietary engines.
2. **Who uses it** — Boutique studios (simple scope/approve/invoice), mid-size integrated agencies (resource planning + real-time margins), large agencies with retainers (burn tracking + utilisation), in-house creative teams (brief-to-deliverable), and freelancer networks (client portal + payment collection). User classes: agency **staff** (role-scoped) and external **client contacts** (portal-scoped, no full account).
3. **Differentiators** — AI-native scope estimation from comparable past projects; structured brief extraction from unstructured inputs; predictive scope-creep detection with auto-drafted change orders; intelligent approval-bottleneck detection with drafted follow-ups; open-source + self-hostable so agencies keep brand assets and financial data under their own control.
4. **MVP feature set** (features.md "Must-have"): project/task management (Kanban, list, Gantt); time tracking (timer + manual) linked to budgets and rates; budget management (fixed-price, T&M, retainer, hybrid); invoicing tied to tracked time and milestones; client portal for brief intake, deliverable sharing, and approval capture; real-time project margin and profitability reporting.
5. **Post-MVP** (features.md "Should-have"/"Nice-to-have"): AI scope estimation; brief extraction; scope-creep detection; resource planning + skills matching; approval analytics + follow-up drafting; CRM; creative proofing/markup; retainer health scoring; MCP server; multi-entity/multi-currency.
6. **Deployment model** — Hybrid: self-hosted (Docker Compose) is the primary, first-class target; the same image runs on managed cloud. Single-tenant per deployment, but the schema is `agency_id`-scoped so a multi-tenant SaaS can be layered later.
7. **Integration surface** — Accounting (QuickBooks Online, Xero); payments (Stripe, PayPal); collaboration (Slack, Google Workspace); creative (Adobe Creative Cloud — backlog); LLM providers (OpenAI / Anthropic via a provider abstraction); inbound email/webhooks for brief intake; outbound webhooks; an MCP server.
8. **Standards compliance** — OpenAPI 3.1 (machine-readable spec shipped with the API); JSON:API v1.1 response conventions; OAuth 2.0 (RFC 6749) + JWT (RFC 7519) for the API and integrations; OpenID Connect for enterprise SSO (later); iCalendar (RFC 5545) export for deadlines; CloudEvents-shaped `audit_log`; OWASP Top Ten as the security checklist; GDPR/CCPA data-subject support; MCP Nov-2025 spec for the agent server; AAAA billing practices (retainer/markup) and IAB ad formats (deliverable `format_spec`) modelled in the schema.
9. **Data model** — data-model-suggestion-1 verbatim (26 tables) is the source of truth. The SQL DDL in that file is the migration baseline.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Language (backend) | **Python 3.12** | The differentiators are LLM-heavy (brief extraction, scope estimation, scope-creep detection). Python has the richest LLM tooling (OpenAI/Anthropic SDKs, `instructor`/structured-output, `pdfplumber`) and first-class async. Domain logic (margins, retainer burn) is plain arithmetic, so Python's speed is irrelevant. |
| API framework | **FastAPI** | Generates an OpenAPI 3.1 document automatically (a required deliverable per standards.md), validates with Pydantic v2, supports async I/O for LLM and integration calls, and has built-in dependency injection for auth/tenancy scoping. |
| Data validation | **Pydantic v2** | Single source of truth for request/response schemas; powers OpenAPI generation and JSON Schema (Draft 2020-12) export for the data objects standards.md calls out. |
| ORM / DB access | **SQLAlchemy 2.0 (async) + Alembic** | Maps cleanly onto the 26-table normalized schema; Alembic gives versioned migrations from the suggestion-1 DDL baseline. |
| Database | **PostgreSQL 16** | The chosen model relies on `UUID`, `JSONB`, `TEXT[]`, `GIN` indexes, partial indexes, `CHECK` constraints, and table partitioning (`audit_log`) — all Postgres features. Real-time margin math uses relational aggregates. |
| Migrations baseline | data-model-suggestion-1 DDL | Adopted verbatim; Alembic `0001_initial` reproduces it. |
| Task queue | **Celery + Redis** | Async workloads: LLM calls (estimation, extraction), inbound-email/brief parsing, scope-creep scans, invoice PDF rendering, accounting sync, approval reminders, webhook delivery. Redis doubles as cache and Celery broker. |
| Scheduler | **Celery Beat** | Periodic jobs: nightly scope-creep scan, retainer-period rollover, overdue-invoice marking, approval-reminder sweeps, retainer health scoring. |
| LLM access | **Provider abstraction over OpenAI + Anthropic SDKs**, structured output via JSON-schema-constrained calls | Self-hosters must be able to swap providers or point at a local/OpenAI-compatible endpoint. All AI features depend on structured (typed) extraction, not free text. |
| Frontend | **Next.js 15 (App Router) + React + TypeScript + Tailwind + shadcn/ui** | Two distinct web UIs (internal agency app + external client portal) sharing a component library; SSR for fast dashboards; TanStack Query for API state. |
| Gantt / boards | **dnd-kit** (Kanban drag), **frappe-gantt** (Gantt), TanStack Table (list) | Mature, permissively licensed; avoids heavyweight commercial scheduling components. |
| Auth (internal) | **OAuth 2.0 password/refresh + JWT access tokens** (RFC 6749 / 7519); OIDC SSO later | Short-lived access tokens + refresh tokens is the 2026 baseline per standards.md; OIDC added in the enterprise phase. |
| Auth (client portal) | **Signed, scoped magic-link / portal tokens** | Bonsai's "no account required" pattern; portal users get capability-scoped JWTs, never staff credentials. |
| Object storage | **S3-compatible (MinIO self-hosted / AWS S3 cloud)** via `boto3` | Deliverable versions, documents, receipts, brief attachments; presigned URLs for upload/download. |
| Payments | **Stripe** (primary), **PayPal** (secondary) | Stripe Invoices/PaymentIntents + webhooks; standards.md and README name both. |
| Accounting | **QuickBooks Online + Xero** via OAuth 2.0 | Named in README and every competitor; one-way push of invoices/payments in MVP+1. |
| PDF generation | **WeasyPrint** | HTML/CSS → PDF for invoices; no headless-browser dependency. |
| MCP server | **Official Python MCP SDK** (`mcp`) | First-class deliverable per standards.md; exposes read/write tools over projects, tasks, time, clients. |
| Containerisation | **Docker + Docker Compose** | Self-hosted is the primary deployment; Compose wires api, worker, beat, db, redis, minio, web. |
| Testing | **pytest + pytest-asyncio + httpx + factory_boy + testcontainers** (backend); **Vitest + Playwright** (frontend) | testcontainers spins a real Postgres for integration tests; Playwright for E2E across both UIs. |
| Code quality | **ruff** (lint+format), **mypy** (types), **ESLint + Prettier + tsc** (frontend) | Standard, fast, enforced in CI. |
| Package mgmt | **uv** (Python), **pnpm** (frontend) | Fast, reproducible lockfiles. |
| Key libraries | `pdfplumber` (PDF text), `python-multipart`, `httpx`, `tenacity` (retry), `icalendar` (RFC 5545), `cryptography` (token signing), `python-jose` (JWT) | Domain-specific dependencies. |

### Project Structure

```
creative-agency-management/
├── docker-compose.yml
├── docker-compose.prod.yml
├── README.md
├── .env.example
├── backend/
│   ├── pyproject.toml
│   ├── Dockerfile
│   ├── alembic.ini
│   ├── alembic/
│   │   └── versions/
│   │       └── 0001_initial.py          # suggestion-1 DDL baseline
│   ├── app/
│   │   ├── main.py                      # FastAPI app factory, router mount, OpenAPI export
│   │   ├── config.py                    # Pydantic Settings (env-driven)
│   │   ├── db.py                        # async engine, session dependency
│   │   ├── deps.py                      # auth/tenancy/role dependencies
│   │   ├── security.py                  # JWT issue/verify, password hashing, portal tokens
│   │   ├── audit.py                     # CloudEvents audit_log writer
│   │   ├── models/                      # SQLAlchemy ORM models (one module per domain)
│   │   │   ├── agency.py  staff.py  client.py  project.py  task.py
│   │   │   ├── brief.py  deliverable.py  approval.py  change_order.py
│   │   │   ├── time_entry.py  expense.py  retainer.py  invoice.py
│   │   │   └── document.py  audit.py
│   │   ├── schemas/                     # Pydantic request/response models (JSON:API-shaped)
│   │   ├── routers/                     # FastAPI routers (one per resource group)
│   │   ├── services/                    # business logic (margins, retainer burn, invoicing)
│   │   │   ├── profitability.py  retainer.py  invoicing.py  approvals.py
│   │   │   └── resourcing.py
│   │   ├── ai/                          # LLM provider abstraction + AI features
│   │   │   ├── provider.py              # OpenAI/Anthropic abstraction
│   │   │   ├── prompts.py               # versioned prompt templates
│   │   │   ├── brief_extraction.py  scope_estimation.py  scope_creep.py
│   │   │   └── approval_followup.py  retainer_health.py
│   │   ├── integrations/                # stripe, paypal, qbo, xero, slack, email_inbound
│   │   ├── workers/                     # Celery app, tasks, beat schedule
│   │   ├── mcp/                         # MCP server exposing tools
│   │   └── webhooks/                    # inbound (stripe) + outbound delivery
│   └── tests/
│       ├── conftest.py                  # testcontainers Postgres, factories, client
│       ├── unit/  integration/  e2e/  fixtures/
├── frontend/
│   ├── package.json
│   ├── Dockerfile
│   ├── app/
│   │   ├── (internal)/                  # agency staff app
│   │   │   ├── projects/  clients/  time/  invoices/  reports/  resourcing/
│   │   └── (portal)/                    # client portal (scoped)
│   │       ├── briefs/  deliverables/  approvals/
│   ├── components/  lib/ (api client, auth)  hooks/
│   └── tests/  e2e/ (Playwright)
└── docs/
    ├── openapi.json                     # generated, committed
    └── ARCHITECTURE.md
```

The structure is grouped by concern (models, schemas, routers, services, ai, integrations) so each phase adds files without restructuring.

---

## Phase 1: Foundation — Project Skeleton, Database, Auth, Tenancy

### Purpose
Establish the runnable skeleton every later phase depends on: containerised services, the full database schema, configuration, authentication, role/tenancy scoping, and the audit log. After this phase a developer can run `docker compose up`, authenticate, and hit a health endpoint with auth enforced — but no business resources exist yet.

### Tasks

#### 1.1 — Repository, tooling, and Docker Compose
**What**: Scaffold the monorepo, dependency manifests, linting/type config, and a Compose file wiring api, worker, beat, db (Postgres 16), redis, minio, web.

**Design**:
- `backend/pyproject.toml` with `uv`-managed deps (fastapi, sqlalchemy[asyncio], asyncpg, alembic, pydantic-settings, celery[redis], httpx, python-jose[cryptography], passlib[bcrypt], boto3, ruff, mypy, pytest, pytest-asyncio, factory_boy, testcontainers).
- `app/config.py`:
  ```python
  class Settings(BaseSettings):
      database_url: str
      redis_url: str = "redis://redis:6379/0"
      jwt_secret: str
      jwt_access_ttl_seconds: int = 900
      jwt_refresh_ttl_seconds: int = 1_209_600
      portal_token_ttl_seconds: int = 604_800
      s3_endpoint: str | None = None
      s3_bucket: str = "agency-assets"
      llm_provider: Literal["openai", "anthropic"] = "anthropic"
      llm_api_key: str | None = None
      model_config = SettingsConfigDict(env_prefix="CAM_", env_file=".env")
  ```
- `docker-compose.yml`: postgres:16 (named volume), redis:7, minio (console + api ports), api (uvicorn), worker (celery), beat (celery beat), web (next dev). `.env.example` lists every `CAM_*` var.

**Testing**:
- `Unit: Settings loads from env with defaults → access_ttl == 900 when unset`.
- `Integration: docker compose config → valid; all services resolve`.
- `Smoke: docker compose up; GET /health → 200 {"status":"ok"}`.

#### 1.2 — Database schema & migrations
**What**: Reproduce data-model-suggestion-1's 26-table DDL as Alembic `0001_initial` and define matching SQLAlchemy ORM models.

**Design**:
- `alembic/versions/0001_initial.py` contains the verbatim DDL from `data-model-suggestion-1.md` (agencies, teams, staff, skills, staff_skills, clients, client_contacts, opportunities, projects, project_phases, tasks, resource_allocations, briefs, deliverables, deliverable_versions, approvals, change_orders, time_entries, expenses, retainers, retainer_periods, invoices, invoice_line_items, payments, documents, audit_log) including all CHECK constraints, indexes, and the `audit_log` RANGE partition by `ce_time` with a default partition.
- ORM models mirror columns exactly; enums modelled as `str` + `CHECK` (not native PG enums) to match the DDL.
- Every tenant-scoped query MUST filter `agency_id`; add a SQLAlchemy query helper `scoped(session, Model, agency_id)`.

**Testing**:
- `Integration (testcontainers PG): alembic upgrade head → 26 tables + expected indexes present (introspect pg_indexes)`.
- `Integration: alembic downgrade base → upgrade head round-trips cleanly`.
- `Unit: inserting time_entry with duration_minutes <= 0 → IntegrityError (CHECK)`.
- `Unit: inserting staff with role 'wizard' → IntegrityError (role CHECK)`.

#### 1.3 — Authentication & token security
**What**: Staff login issuing JWT access + refresh tokens; password hashing; portal-token issuer/verifier.

**Design**:
- `security.py`: `hash_password`, `verify_password` (bcrypt); `create_access_token(sub: staff_id, agency_id, role)`, `create_refresh_token`, `decode_token` (python-jose, HS256, `exp`, `iat`, `jti`). Portal tokens carry `scope`, `client_id`, allowed `resource_ids`, short TTL.
- Endpoints: `POST /auth/login {email,password} → {access_token, refresh_token, token_type:"bearer"}`; `POST /auth/refresh {refresh_token} → new access token`; `POST /auth/logout` (refresh-token denylist in Redis).
- OWASP alignment: generic error on bad credentials (no user-enumeration), bcrypt cost ≥ 12, rate-limit login (10/min/IP via Redis).

**Testing**:
- `Unit: hash then verify → True; verify wrong password → False`.
- `Integration: login valid → 200 with both tokens; jti present`.
- `Integration: login bad password → 401, body identical to unknown-email case`.
- `Integration: refresh after logout → 401 (jti denylisted)`.
- `Integration: expired access token → 401`.

#### 1.4 — Tenancy, role dependencies, and audit log
**What**: FastAPI dependencies that resolve the current staff/agency and enforce roles; an audit writer.

**Design**:
- `deps.py`: `current_staff()` (decodes bearer, loads staff, 401 on failure); `require_role(*roles)` factory → 403 if role not allowed; `current_agency_id()` derived from token. Portal requests use `current_portal()` returning a scoped principal.
- `audit.py`: `write_audit(session, *, agency_id, actor_type, actor_id, resource_type, resource_id, action, ce_type, detail)` inserts a CloudEvents-shaped row (`ce_source="urn:cam:api"`, `ce_specversion="1.0"`). Called by service-layer mutations.
- Role matrix (initial): `owner/admin` full; `project_manager/producer` project & financial write; `account_manager` client/CRM write; `designer/...` task & time write; `intern` time write only.

**Testing**:
- `Integration: protected route without token → 401`.
- `Integration: designer hitting an owner-only route → 403`.
- `Unit: write_audit inserts row with ce_type and detail JSONB intact`.
- `Integration: cross-tenant access (token agency A requests agency B resource) → 404 (not 403, no existence leak)`.

---

## Phase 2: Core Domain — Clients, Projects, Phases, Tasks

### Purpose
Build the operational heart of the platform: the client/project/phase/task hierarchy with the three required views' data backing (Kanban, list, Gantt). This is the central entity that every later module (time, budgets, approvals, invoicing, AI) attaches to.

### Tasks

#### 2.1 — Clients & contacts CRUD
**What**: Manage clients and their contacts (including approver/portal flags).

**Design**:
- Routers: `clients` and nested `client_contacts`. JSON:API-shaped responses (`{"data":{"type":"clients","id":...,"attributes":{...},"relationships":{...}}}`, media type `application/vnd.api+json`).
- Pydantic `ClientCreate` mirrors the `clients` columns (name, client_type, industry, website, address, account_manager_id, tags, notes). `is_active` default true.
- Endpoints: `GET/POST /clients`, `GET/PATCH/DELETE /clients/{id}`, `GET/POST /clients/{id}/contacts`, `PATCH/DELETE /contacts/{id}`. List supports `?filter[is_active]`, `?page[size]`, `?page[number]`, `?sort`.

**Testing**:
- `Integration: create client → 201, row scoped to caller's agency_id`.
- `Integration: list clients only returns caller's agency`.
- `Unit: ClientCreate with client_type 'banana' → ValidationError naming the field`.
- `Integration: create contact with is_approver=true → persisted; queryable as approver`.

#### 2.2 — Projects & phases
**What**: Project CRUD with budget fields and phase sub-resources; status lifecycle.

**Design**:
- `ProjectCreate`: client_id (required), name, budget_type (`fixed_price|time_and_materials|retainer|hybrid`), budget_cents, budget_hours, fee_cents, currency, start_date, due_date, project_manager_id, creative_director_id, tags. Auto-assign `project_number` (`{AGENCY_PREFIX}-{YYYY}-{seq}`).
- Status state machine (enforced server-side):
  ```
  draft → briefed → scoping → approved → in_progress → in_review → completed
  any (except completed/cancelled) → on_hold → in_progress
  any → cancelled
  ```
  Invalid transition → 409 with allowed-transitions list.
- `ProjectPhase` CRUD nested under project with `phase_order` uniqueness.

**Testing**:
- `Unit: status transition draft→in_progress (skipping) → rejected; draft→briefed → allowed`.
- `Integration: create project with retainer budget_type but no retainer_id → allowed (retainer linked later)`.
- `Integration: two phases with same phase_order → 409 (unique constraint surfaced)`.
- `Integration: project_number auto-increments per agency per year`.

#### 2.3 — Tasks, subtasks, and board ordering
**What**: Task CRUD supporting hierarchy, status board, priority, billability, and drag-ordering.

**Design**:
- `TaskCreate`: project_id, phase_id?, parent_task_id?, name, status, priority, assigned_to_id?, estimated_hours, is_billable, is_client_visible, start_date, due_date, sort_order, tags.
- Board move endpoint: `POST /tasks/{id}/move {status, sort_order}` updates status + fractional/integer sort_order; returns the task.
- List endpoint supports grouping params used by all three views: `?group_by=status` (Kanban), flat sorted (list), `?include=dates` (Gantt). Gantt needs `start_date`,`due_date`,`parent_task_id` for dependency lines.

**Testing**:
- `Integration: create subtask referencing parent → parent_task_id set; appears nested in tree query`.
- `Integration: move task to in_progress with sort_order 3 → persisted; board query orders correctly`.
- `Unit: task with due_date < start_date → ValidationError`.
- `Integration: client-visible filter returns only is_client_visible tasks for portal principal`.

#### 2.4 — OpenAPI export & JSON:API error format
**What**: Commit a generated OpenAPI 3.1 doc and standardise error envelopes.

**Design**:
- `make openapi` writes `docs/openapi.json` from `app.openapi()`.
- Exception handler emits JSON:API errors: `{"errors":[{"status":"422","title":"Validation Error","detail":"...","source":{"pointer":"/data/attributes/budget_type"}}]}`.

**Testing**:
- `Integration: validation failure → JSON:API error array with source.pointer`.
- `Unit: generated openapi.json is valid OpenAPI 3.1 (schema-validate)`.

---

## Phase 3: Time Tracking & Real-Time Profitability

### Purpose
Deliver the first headline MVP capability: time capture (timer + manual) linked to projects/tasks at billable and cost rates, feeding real-time project margin and profitability — the differentiator every competitor either lacks (Wrike, monday.com) or gates behind higher tiers (Productive).

### Tasks

#### 3.1 — Time entries (manual + timer)
**What**: Create/edit time entries; start/stop a server-side timer.

**Design**:
- `TimeEntryCreate`: project_id, task_id?, date, duration_minutes (>0), description, is_billable, source (`manual|timer|calendar_import`). On create, resolve `rate_cents` (entry override → staff.hourly_rate_cents → agency.default_hourly_rate_cents) and compute `amount_cents = round(duration_minutes/60 * rate_cents)`.
- Timer: `POST /time/timer/start {project_id, task_id?}` stores an open timer in Redis keyed by staff_id; `POST /time/timer/stop` computes duration, writes a `source='timer'` entry. Only one open timer per staff.
- Status lifecycle: `draft → submitted → approved → invoiced | written_off`.

**Testing**:
- `Unit: amount = round(90/60 * 15000) → 22500 cents`.
- `Integration: start timer twice → second returns 409 (timer already running)`.
- `Integration: stop timer → entry created with computed duration within tolerance`.
- `Unit: rate resolution falls through staff → agency default when both entry and staff rate null`.

#### 3.2 — Profitability service
**What**: Compute project actual cost, revenue, and margin from time + expenses vs budget, in real time.

**Design**:
- `services/profitability.py`:
  ```python
  def recompute_project_financials(session, project_id) -> ProjectFinancials:
      # revenue  = Σ billable approved/invoiced time amount_cents + billable expenses*(1+markup)
      # cost     = Σ (duration_hours * staff.cost_rate_cents) + non-billable expense cost
      # margin_pct = (revenue - cost) / revenue * 100  (None if revenue == 0)
  ```
  Writes back `projects.actual_cost_cents`, `actual_revenue_cents`, `margin_pct`. Triggered on time-entry/expense status change to `approved` and on expense create.
- Budget-burn endpoint: `GET /projects/{id}/financials → {budget_cents, actual_cost_cents, actual_revenue_cents, margin_pct, hours_burned, budget_hours, burn_pct}`.

**Testing**:
- `Unit: 10h billable @ $150 rate, $80 cost rate → revenue 150000, cost 80000, margin_pct 46.67`.
- `Unit: zero revenue → margin_pct is None (no divide-by-zero)`.
- `Integration: approving a time entry recomputes and persists project margin_pct`.
- `Integration: billable expense with 15% markup adds 115% to revenue`.

#### 3.3 — Expenses
**What**: Project expenses with categories and AAAA-style pass-through markup.

**Design**:
- `ExpenseCreate`: project_id, date, description, amount_cents, category, is_billable, markup_pct (default 0), receipt upload (presigned S3). Billable amount = `amount_cents * (1 + markup_pct/100)`.
- Status lifecycle mirrors time entries (`draft → approved → invoiced | written_off`).

**Testing**:
- `Unit: $1000 expense, 20% markup → billable 1200_00 cents`.
- `Integration: receipt presigned upload URL issued; object key recorded on approve`.

#### 3.4 — Approval workflow for time/expenses
**What**: Submit and approve timesheets and expenses with role gating.

**Design**:
- `POST /time/{id}/submit`, `POST /time/{id}/approve` (PM/owner only), `POST /time/{id}/reject {reason}`. Bulk endpoints accept `ids[]`. Approval writes audit events.

**Testing**:
- `Integration: designer cannot approve own time → 403`.
- `Integration: bulk approve 3 entries → all approved, project financials recomputed once`.

---

## Phase 4: Budgets, Retainers & Invoicing

### Purpose
Complete the MVP financial loop: hybrid budget types, retainer burn tracking across periods, and invoicing generated from tracked time, expenses, and milestones — culminating in a PDF invoice. This is the quote-to-cash flow that consolidates the agency's separate invoicing tool.

### Tasks

#### 4.1 — Retainers & period rollover
**What**: Retainer CRUD and automatic monthly period generation with rollover/overage.

**Design**:
- `RetainerCreate`: client_id, name, retainer_type (`hours|fee|hybrid`), monthly_hours, monthly_fee_cents, rollover_policy (`forfeit|rollover|rollover_capped`), rollover_cap_hours, billing_day_of_month, start_date, end_date.
- `services/retainer.py`:
  - `open_period(retainer, period_start)`: `total_available_hours = monthly_hours + min(prev.remaining_hours, cap)` per policy.
  - `apply_time_to_retainer(time_entry)`: increments `used_hours`/`used_fee_cents` on the open period; computes `overage_hours` when used > available; sets `burn_rate_pct`.
  - Celery Beat `rollover_retainer_periods` runs daily, opening new periods on `billing_day_of_month`.

**Testing**:
- `Unit: rollover_capped with 12h remaining, cap 8 → available = monthly + 8`.
- `Unit: forfeit policy → next period available == monthly_hours`.
- `Unit: 45h used on 40h retainer → overage_hours 5, burn_rate_pct 112.5`.
- `Integration (Beat): period opens on billing_day; idempotent if run twice`.

#### 4.2 — Invoice generation
**What**: Build invoices from approved time/expenses, milestones, or retainer periods.

**Design**:
- `POST /invoices/generate {project_id?, retainer_period_id?, invoice_type, time_entry_ids?, expense_ids?, milestone_lines?}`. Builds `invoices` + `invoice_line_items`; marks source time/expenses `invoiced`; computes subtotal/tax/total/balance_due. `invoice_number` unique per agency.
- Line types per DDL: `time|expense|milestone|retainer_fee|overage|adjustment|discount`.
- Status lifecycle: `draft → pending_review → sent → viewed → partially_paid → paid` (+ `overdue|written_off|void`). Beat job marks `sent`/`viewed` invoices `overdue` past `due_date`.

**Testing**:
- `Integration: generate T&M invoice from 5 approved entries → 5 time lines, entries flagged invoiced`.
- `Unit: subtotal + tax == total; total - amount_paid == balance_due`.
- `Integration: regenerating from already-invoiced entries → 409 (no double billing)`.
- `Integration (Beat): invoice past due_date → status overdue`.

#### 4.3 — Invoice PDF & delivery
**What**: Render an invoice to PDF and send it (email + portal).

**Design**:
- `GET /invoices/{id}/pdf` → WeasyPrint render of an HTML template (agency branding, line items, totals, payment terms). Stored to S3; presigned link returned.
- `POST /invoices/{id}/send` sets `sent_at`, emails the client primary contact, exposes it in the portal.

**Testing**:
- `Integration: PDF endpoint returns application/pdf, non-empty, contains invoice_number`.
- `Integration: send marks sent_at and creates an audit event`.

#### 4.4 — Payments & Stripe webhook
**What**: Record payments manually and via Stripe.

**Design**:
- `POST /invoices/{id}/payments {amount_cents, payment_method, payment_date, reference_number}` → inserts `payments`, updates `amount_paid_cents`/`balance_due_cents`, transitions to `partially_paid`/`paid`.
- Stripe: create a Stripe invoice/PaymentIntent on send; `POST /webhooks/stripe` verifies signature, on `payment_intent.succeeded` records the payment idempotently (`stripe_payment_id` unique guard).

**Testing**:
- `Integration: full payment → status paid, balance_due 0`.
- `Integration (mocked Stripe): valid signature + succeeded event → payment recorded`.
- `Integration: replayed Stripe event (same stripe_payment_id) → no duplicate payment`.
- `Integration: invalid Stripe signature → 400, no payment`.

---

## Phase 5: Client Portal — Briefs, Deliverables & Approvals

### Purpose
Ship the external-facing MVP surface: a scoped client portal where clients submit briefs, review deliverable versions, and capture approvals — moving approval out of email (a named 2026 trend) and generating the timing data that powers Phase 8's bottleneck analytics.

### Tasks

#### 5.1 — Portal authentication & scoping
**What**: Magic-link issuance and capability-scoped portal sessions (no full account).

**Design**:
- `POST /portal/invite {contact_id}` (staff) → emails a signed magic link `?token=...`. `POST /portal/auth {token}` → short-lived portal JWT scoped to `client_id` + permitted resources. `current_portal()` dependency enforces scope; portal principals can only read `is_client_visible` data and act on their own approvals/briefs.

**Testing**:
- `Integration: portal token cannot list staff or financials → 403/404`.
- `Integration: expired magic link → 401`.
- `Integration: portal user A cannot access client B's project → 404`.

#### 5.2 — Brief intake
**What**: Manual structured brief submission from the portal and internal app.

**Design**:
- `BriefCreate`: project_id, client_contact_id?, title, objective, target_audience, key_messages, deliverable_requirements, brand_guidelines_ref, budget_indication_cents, timeline_notes, source_type. `status: draft → confirmed`. (AI extraction added in Phase 7; the `ai_*` columns stay null here.)
- Attachments via documents/S3.

**Testing**:
- `Integration: portal submits brief → status draft, project set to briefed`.
- `Unit: BriefCreate without title → ValidationError`.

#### 5.3 — Deliverables & version uploads
**What**: Deliverables with IAB-aware `format_spec`, version files, and revision caps.

**Design**:
- `DeliverableCreate`: project_id, phase_id?, brief_id?, name, deliverable_type, format_spec (e.g. `IAB 300x250`, `1920x1080 MP4`), max_revisions, assigned_to_id, due_date.
- `POST /deliverables/{id}/versions` (presigned upload) increments `current_version`; on a client-requested revision, increments `revisions_used` and blocks once `revisions_used >= max_revisions` (→ prompts a change order, Phase 8).
- Status: `not_started → in_progress → internal_review → client_review → revision_requested → approved → delivered`.

**Testing**:
- `Integration: upload v1 then v2 → current_version 2; versions listed descending`.
- `Unit: format_spec accepts arbitrary IAB string; stored verbatim`.
- `Integration: revision beyond max_revisions → 409 referencing change-order path`.

#### 5.4 — Approval capture & timing
**What**: Request, approve, reject, and request-revision on deliverable versions, capturing wait time.

**Design**:
- `POST /deliverables/{id}/versions/{vid}/request-approval {approver_contact_id|approver_staff_id, approver_type}` creates a `pending` approval with `requested_at`.
- Portal: `POST /approvals/{id}/respond {status, feedback, annotations?}` sets `responded_at`, computes `wait_hours = responded_at - requested_at`. `annotations` JSONB holds markup coords (proofing UI is backlog; data captured now).
- Approval drives deliverable status (`approved` → deliverable `approved`; `revision_requested` → `revision_requested`).

**Testing**:
- `Integration: request then approve → wait_hours computed; deliverable status approved`.
- `Integration: non-approver contact responds → 403`.
- `Integration: revision_requested increments deliverable.revisions_used`.
- `Unit: wait_hours = (responded_at - requested_at) in fractional hours`.

---

## Phase 6: Frontend Application & Client Portal UI

### Purpose
Deliver the human-facing product: the internal agency app (projects, boards, time, financials, invoices) and the external client portal (briefs, deliverables, approvals), both consuming the Phase 1–5 API. After this phase the MVP is usable end-to-end by real agencies. This phase can run concurrently with Phases 7–8 once Phases 2–5 APIs are stable.

### Tasks

#### 6.1 — API client, auth, and app shell
**What**: Typed API client, token storage/refresh, route groups, and navigation for both UIs.

**Design**:
- `lib/api.ts` generated from `docs/openapi.json` (openapi-typescript) wrapped with TanStack Query hooks. Access token in memory, refresh token in httpOnly cookie; silent refresh on 401.
- Route groups `(internal)` (staff JWT) and `(portal)` (portal JWT) with separate layouts and guards.

**Testing**:
- `Vitest: 401 response triggers one refresh attempt then retries`.
- `Playwright: staff login → redirected to /projects; portal magic link → /briefs`.

#### 6.2 — Project workspace: Kanban, list, Gantt
**What**: Three task views over a project plus task detail drawer.

**Design**:
- Kanban (dnd-kit) columns by status, drag calls `POST /tasks/{id}/move`. List (TanStack Table) with sort/filter. Gantt (frappe-gantt) from task `start_date/due_date/parent_task_id`. View toggle persists per user.

**Testing**:
- `Playwright: drag task Kanban column → status updates and persists on reload`.
- `Playwright: Gantt renders a bar per task within project date range`.

#### 6.3 — Time tracking & profitability dashboards
**What**: Timer widget, timesheet grid, and a project financials dashboard.

**Design**:
- Global timer (start/stop) bound to project/task. Weekly timesheet grid with submit. Project dashboard: budget-burn gauge, margin %, hours burned vs budget_hours from `GET /projects/{id}/financials`.

**Testing**:
- `Playwright: start timer, stop → entry appears in timesheet with computed duration`.
- `Playwright: approving time updates the margin gauge`.

#### 6.4 — Invoicing, clients/CRM, and portal screens
**What**: Invoice builder + PDF preview; client list/detail; portal brief/deliverable/approval screens.

**Design**:
- Invoice builder selects approved time/expenses → preview → send. Portal: brief submission form, deliverable gallery with version history, approve/reject/request-revision with comment + (stub) annotation layer.

**Testing**:
- `Playwright (E2E): client submits brief → staff sees it; staff uploads deliverable → client approves → status approved`.
- `Playwright: generate invoice from approved time → PDF preview shows correct total`.

---

## Phase 7: AI — Brief Extraction & Scope Estimation

### Purpose
Activate the first AI-native differentiators: turn unstructured client inputs (email, document, PDF) into structured briefs, and generate evidence-based fee/hour estimates from comparable historical projects — capabilities incumbents gate behind proprietary engines (Kantata's "Services Language Model"). Requires Phases 2–5 (projects, briefs, historical time data).

### Tasks

#### 7.1 — LLM provider abstraction
**What**: A swappable provider interface with structured (schema-constrained) output and retries.

**Design**:
- `ai/provider.py`:
  ```python
  class LLMProvider(Protocol):
      async def complete_structured(self, *, system: str, user: str,
                                     schema: type[BaseModel], temperature: float = 0.2) -> BaseModel: ...
  ```
  Implementations: `OpenAIProvider`, `AnthropicProvider` (config-selected). `tenacity` retry on transient errors; token-usage logged to `audit_log` (actor_type `ai`).

**Testing**:
- `Unit (mocked): provider returns JSON conforming to schema → parsed Pydantic model`.
- `Unit: malformed JSON from model → one retry then ValidationError surfaced`.

#### 7.2 — Brief extraction
**What**: Extract a structured brief from unstructured email/document/PDF input.

**Design**:
- `ai/brief_extraction.py`: `extract_brief(raw_text) -> BriefExtraction` where `BriefExtraction` mirrors brief fields (objective, target_audience, key_messages, deliverable_requirements[], budget_indication_cents, timeline_notes) + `confidence: float`.
- PDF via `pdfplumber`; inbound email via `webhooks`/`integrations/email_inbound.py`. Endpoint `POST /briefs/extract {raw_input, source_type}` creates a brief with `ai_extracted=true`, `ai_confidence`, `status='ai_extracted'`; PM confirms (`status='confirmed'`).
- Prompt template (versioned in `ai/prompts.py`):
  ```
  System: You are an agency producer extracting a structured creative brief.
          Return only fields supported by the input. Use null when absent.
  User:   <raw_input>
  ```

**Testing**:
- `Integration (mocked LLM): sample brief email → brief with objective + ≥1 deliverable, status ai_extracted`.
- `Integration: PDF fixture → text extracted then structured`.
- `Unit: low confidence (<0.5) flags brief for manual review`.

#### 7.3 — Scope & fee estimation
**What**: Estimate hours and fee for a new brief from comparable past projects.

**Design**:
- `ai/scope_estimation.py`: select comparable completed projects (same `deliverable_type`s, similar client_type, with actual hours/fees) via SQL; feed their actuals + the new brief to the LLM to produce `ScopeEstimate {estimated_hours, estimated_fee_cents, confidence, rationale, comparable_project_ids[]}`. Writes `projects.ai_estimated_hours`, `ai_estimated_fee_cents`.
- Endpoint `POST /projects/{id}/estimate`. Runs async via Celery; result polled or pushed.
- Cold-start: if <3 comparables, return estimate flagged `low_confidence` with a note.

**Testing**:
- `Integration (mocked LLM, seeded history): estimate populates ai_estimated_* and lists comparable_project_ids`.
- `Unit: <3 comparables → low_confidence flag set`.
- `Integration: comparables query excludes other agencies and non-completed projects`.

---

## Phase 8: AI — Scope Creep Detection, Approval Analytics & Resourcing

### Purpose
Deliver the highest-value underserved differentiators from features.md: predictive scope-creep detection that auto-drafts change orders before margin erodes, approval-bottleneck analytics with drafted follow-ups, and skills-based resource matching. Requires Phases 3–5 (time/expense/approval/task history).

### Tasks

#### 8.1 — Scope-creep detection & change orders
**What**: Detect scope creep and auto-draft change orders.

**Design**:
- `ai/scope_creep.py`: a nightly Celery Beat scan over active projects computes signals — hours_burned vs budget_hours, task additions since `approved`, deliverable `revisions_used` vs `max_revisions`, approval cycle count. A heuristic gate (e.g. burn_pct > 0.8 with <0.8 completion, or revisions exceeded) triggers an LLM call drafting a `change_order` with `additional_hours`, `additional_fee_cents`, `ai_detection_reason`, `ai_confidence`, `status='ai_detected'`. Also sets `projects.ai_scope_creep_risk` (0–1).
- PM reviews → `proposed`; client approves via portal → `approved`.

**Testing**:
- `Unit: burn_pct 0.9 at 0.5 completion → creep signal true`.
- `Integration (mocked LLM): flagged project → change_order created with ai_detected=true`.
- `Integration: revisions_used == max_revisions on a deliverable → creep signal + change-order draft`.
- `Integration: under-budget project → no change order`.

#### 8.2 — Approval bottleneck analytics & follow-up drafting
**What**: Surface slow approvals and draft follow-up messages.

**Design**:
- `services/approvals.py` analytics: avg `wait_hours` by reviewer, % requiring reminders, currently-pending approvals aged > threshold. Endpoint `GET /reports/approval-bottlenecks`.
- Beat `approval_reminder_sweep`: for pending approvals past SLA, increment `reminder_count`, set `last_reminder_at`, and `ai/approval_followup.py` drafts a polite follow-up (returned for staff send, optionally Slack/email).

**Testing**:
- `Unit: two approvals (2h, 50h) for reviewer → avg wait 26h`.
- `Integration (Beat): pending approval older than SLA → reminder_count incremented, follow-up drafted`.
- `Integration: report excludes responded approvals from pending-aged count`.

#### 8.3 — Resource planning & skills matching
**What**: Utilisation dashboard data and skills-based team recommendations.

**Design**:
- `services/resourcing.py`: utilisation = allocated/target hours per staff per week from `resource_allocations` vs `target_billable_hours_weekly`. Endpoint `GET /resourcing/utilisation?week_starting=`.
- Skills match: `POST /resourcing/recommend {project_id, required_skill_ids[], week_starting}` → ranks `staff` by skill proficiency (`staff_skills`) AND available capacity (target − allocated). Pure SQL ranking; an LLM rationale string is optional.

**Testing**:
- `Unit: staff allocated 30h, target 40h → utilisation 75%`.
- `Integration: recommend designers with expert motion skill → returns only matching, available staff ranked by proficiency`.
- `Integration: fully-allocated expert ranked below available intermediate`.

---

## Phase 9: Integrations — Accounting, Slack, Calendar & Outbound Webhooks

### Purpose
Connect the platform to the de-facto agency stack so it fits existing workflows: push invoices/payments to QuickBooks/Xero, notify via Slack, export deadlines as iCalendar, and emit outbound webhooks for extensibility. Requires Phase 4 (invoices) and Phase 1 (OAuth token storage).

### Tasks

#### 9.1 — OAuth integration framework
**What**: Generic OAuth 2.0 connect/callback flow storing tokens per agency.

**Design**:
- `integrations/oauth.py`: `GET /integrations/{provider}/connect` → redirect; `GET /integrations/{provider}/callback` → exchange code, store encrypted tokens in an `integrations`-style store (extend schema with an `integrations` table: provider, agency_id, access_token, refresh_token, expires_at, scope). Refresh on expiry.

**Testing**:
- `Integration (mocked provider): callback exchanges code → tokens stored encrypted`.
- `Unit: expired token triggers refresh before use`.

#### 9.2 — QuickBooks Online & Xero invoice push
**What**: One-way push of invoices and payments to the connected accounting system.

**Design**:
- `integrations/qbo.py`, `integrations/xero.py` implement a common `AccountingSync` interface: `push_invoice(invoice) -> external_id`, `push_payment(payment)`. Triggered on invoice `sent` and payment recorded (Celery task with retry); store external IDs.

**Testing**:
- `Integration (mocked QBO): send invoice → push_invoice called, external_id persisted`.
- `Integration: push retried on 5xx via tenacity; gives up after N → integration error event`.

#### 9.3 — Slack notifications & iCalendar export
**What**: Slack alerts for key events; deadline calendar feed.

**Design**:
- Slack: post to a configured channel on approval requests, overdue invoices, scope-creep alerts. `GET /calendar/deadlines.ics` (RFC 5545 via `icalendar`) emits project/task/deliverable due dates as VEVENTs; token-scoped feed URL.

**Testing**:
- `Integration (mocked Slack): scope-creep alert → message posted with project link`.
- `Unit: .ics output validates as RFC 5545; one VEVENT per due item`.

#### 9.4 — Outbound webhooks
**What**: Subscribable outbound webhooks for resource events.

**Design**:
- `webhooks/outbound.py`: subscriptions (agency_id, url, event_types[], secret). On domain events (invoice.sent, approval.completed, change_order.created) enqueue signed (HMAC) deliveries with retry/backoff; CloudEvents-shaped payloads.

**Testing**:
- `Integration: subscribed event → POST to URL with valid HMAC signature header`.
- `Integration: endpoint 500 → retried with backoff; delivery marked failed after max attempts`.

---

## Phase 10: MCP Server, Hardening, Compliance & Release

### Purpose
Make the platform AI-agent-ready and production-grade: ship an MCP server (a first-class deliverable per standards.md), enforce the OWASP/security baseline, add GDPR/CCPA data-subject tooling and SSO, and prepare the self-hosted release. Requires the full API surface.

### Tasks

#### 10.1 — MCP server
**What**: Expose projects, tasks, time entries, and clients as MCP tools for AI agents.

**Design**:
- `app/mcp/server.py` using the Python `mcp` SDK (Nov-2025 spec). Tools: `list_projects`, `get_project`, `list_tasks`, `create_task`, `log_time`, `list_clients`, `get_project_financials`. Auth via a scoped service token mapped to a staff role; all writes audit-logged. Read/write scopes configurable.

**Testing**:
- `Integration: MCP list_projects tool → returns caller-agency projects only`.
- `Integration: log_time tool creates a time entry and audit event`.
- `Integration: read-only token rejects create_task`.

#### 10.2 — Security hardening (OWASP) & rate limiting
**What**: Close OWASP Top Ten risks and add global rate limiting.

**Design**:
- Verify access control on every endpoint (A01); parameterised queries only (A03); secrets from env/secret store (A02); security headers + CORS allowlist; per-token + per-IP rate limits (Redis); dependency audit in CI. Pen-test checklist documented.

**Testing**:
- `Integration: IDOR attempt across tenants → 404 on every resource type (regression suite)`.
- `Integration: rate limit exceeded → 429 with Retry-After`.
- `CI: dependency vulnerability scan passes`.

#### 10.3 — GDPR/CCPA tooling & SSO (OIDC)
**What**: Data-subject access/erasure/portability and enterprise SSO.

**Design**:
- `GET /privacy/export?contact_id=` (portable JSON), `POST /privacy/erase {contact_id}` (anonymise PII, preserve financial-record integrity), retention config. OIDC login (Okta/Azure AD/Google) via `authlib`, mapping IdP identity to staff.

**Testing**:
- `Integration: erase request anonymises contact PII but invoices remain valid`.
- `Integration: export returns all PII held for a contact as JSON`.
- `Integration (mocked OIDC): SSO callback provisions/links staff and issues tokens`.

#### 10.4 — Release packaging & docs
**What**: Production Compose, seed/demo data, and operator docs.

**Design**:
- `docker-compose.prod.yml` (gunicorn/uvicorn workers, MinIO/S3, managed PG option, healthchecks, backups). `make seed` loads a demo agency. `docs/ARCHITECTURE.md`, install guide, `.env` reference, committed `openapi.json`.

**Testing**:
- `Smoke (CI): prod compose builds and boots; /health 200; seeded login works`.
- `E2E (Playwright against prod compose): brief → project → time → invoice → payment happy path`.

---

## Phase Summary & Dependencies

```
Phase 1: Foundation (DB, auth, tenancy, audit)   ─── required by everything
    │
Phase 2: Core Domain (clients, projects, tasks)  ─── requires 1
    │
Phase 3: Time Tracking & Profitability           ─── requires 2
    │
Phase 4: Budgets, Retainers & Invoicing          ─── requires 3
    │
Phase 5: Client Portal (briefs, deliverables,    ─── requires 2 (briefs/deliverables),
         approvals)                                   4 (portal invoice view)
    │
    ├── Phase 6: Frontend & Portal UI             ─── requires 2–5 APIs; can parallel with 7 & 8
    ├── Phase 7: AI Brief Extraction & Estimation ─── requires 2,3,5; can parallel with 6 & 8
    └── Phase 8: AI Scope Creep, Approvals,        ─── requires 3,4,5; can parallel with 6 & 7
                 Resourcing
         │
Phase 9: Integrations (accounting, Slack, ical,  ─── requires 1 (OAuth) + 4 (invoices)
         webhooks)                                    can parallel with 6–8
    │
Phase 10: MCP, Hardening, Compliance, Release    ─── requires full API surface (1–5, 9)
```

**Parallelism opportunities**
- Phases **6, 7, 8** can be developed concurrently once Phases 2–5 APIs are stable (different teams: frontend, AI features, AI/analytics).
- Phase **9** can proceed in parallel with 6–8 after Phase 4.
- Within Phase 1, tasks 1.2 (schema) and 1.3 (auth) can parallel after 1.1.

**MVP boundary**: Phases 1–6 constitute the shippable MVP (all features.md "Must-have" items). Phases 7–8 deliver the "Should-have" AI differentiators; Phases 9–10 deliver "Should-have"/"Nice-to-have" integrations, MCP, and compliance.

---

## Definition of Done (per phase)

A phase is complete only when **all** of the following hold:

1. All tasks in the phase are implemented.
2. All unit and integration tests for the phase pass (`pytest`, `vitest`).
3. Linting and formatting pass (`ruff check`, `ruff format --check`, ESLint, Prettier).
4. Type checking passes (`mypy app`, `tsc --noEmit`).
5. `docker compose build` succeeds for all changed services.
6. The phase's headline capability works end-to-end (manual or Playwright E2E walkthrough).
7. New configuration options are documented in `.env.example` and the install guide.
8. New/changed API endpoints appear in the regenerated, committed `docs/openapi.json` (valid OpenAPI 3.1).
9. New schema changes have a forward **and** reverse Alembic migration that round-trips on a clean Postgres.
10. All mutating operations write a CloudEvents-shaped `audit_log` entry.
11. No new OWASP Top Ten regression (tenancy/IDOR suite green; no secrets committed).
```
