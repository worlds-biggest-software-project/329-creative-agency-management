# Data Model Suggestion 3: Event-Sourced / Audit-First

> Project: Creative Agency Management · Created: 2025-05-25

## Philosophy

This model treats the immutable event store as the single source of truth. Every state change — a task completed, a deliverable approved, a time entry logged, a scope creep signal detected — is appended as an event. Read models (materialised views prefixed `rm_`) are projected from events to serve operational queries. CQRS separates the write path from the read path.

For a creative agency platform, event sourcing enables powerful analytical capabilities: the complete history of every project — from brief intake through scoping, production, approval cycles, and invoicing — is available for AI pattern analysis. Scope estimation uses historical project event streams to predict hours and fees for similar briefs. Scope creep detection monitors the ratio of change-order events to original scope events. Approval bottleneck analytics replay approval request/response event pairs to compute reviewer turnaround times. Retainer health scoring analyses the pattern of burn events relative to allocation.

**Best for:** Agencies where AI-powered scope estimation, scope creep detection, and margin analytics are core differentiators, and where complete project history enables continuous improvement in estimation accuracy.

**Trade-offs:**
- (+) Complete project history enables AI scope estimation from comparable past projects
- (+) Scope creep detection from event pattern analysis (change order frequency vs. baseline)
- (+) Approval bottleneck analytics from event timing (request → response pairs)
- (+) Adding new projections requires no schema change to the source data
- (-) Read models must be maintained and kept in sync
- (-) Simple queries require read models rather than direct lookups
- (-) Developers must understand CQRS patterns
- (-) Storage grows with every state change

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 21502 | Project lifecycle events track scope, schedule, cost, risk, and change control |
| ISO 21504 | Portfolio-level read model aggregates across project event streams |
| AAAA Billing Standards | Retainer events track standard billing arrangements; burn/rollover as events |
| IAB Ad Unit Portfolio | `deliverable.created` events include format_spec for IAB standard formats |
| CloudEvents | Every event follows CloudEvents 1.0 attribute structure |
| SOC 2 / ISO 27001 | Event store provides continuous monitoring evidence by construction |
| MCP Protocol | Read models can be exposed as MCP resources for AI agent access |

---

## Event Store Infrastructure

```sql
CREATE TABLE event_store (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type TEXT NOT NULL,
    stream_id UUID NOT NULL,
    event_type TEXT NOT NULL,
    event_data JSONB NOT NULL,
    metadata JSONB NOT NULL DEFAULT '{}',
    ce_source TEXT NOT NULL,
    ce_type TEXT NOT NULL,
    ce_time TIMESTAMPTZ NOT NULL DEFAULT now(),
    ce_specversion TEXT NOT NULL DEFAULT '1.0',
    actor_type TEXT NOT NULL CHECK (actor_type IN ('staff', 'client', 'system', 'ai', 'integration')),
    actor_id UUID,
    actor_ip INET,
    sequence_number BIGINT NOT NULL,
    global_position BIGSERIAL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, sequence_number)
) PARTITION BY RANGE (ce_time);

CREATE INDEX idx_events_stream ON event_store(stream_id, sequence_number);
CREATE INDEX idx_events_type ON event_store(event_type, ce_time);
CREATE INDEX idx_events_global ON event_store(global_position);
CREATE INDEX idx_events_actor ON event_store(actor_id, ce_time);

CREATE TABLE event_store_2026h1 PARTITION OF event_store
    FOR VALUES FROM ('2026-01-01') TO ('2026-07-01');
CREATE TABLE event_store_2026h2 PARTITION OF event_store
    FOR VALUES FROM ('2026-07-01') TO ('2027-01-01');

CREATE TABLE stream_snapshots (
    stream_id UUID NOT NULL,
    stream_type TEXT NOT NULL,
    snapshot_data JSONB NOT NULL,
    last_sequence_number BIGINT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, last_sequence_number)
);

CREATE TABLE projection_checkpoints (
    projection_name TEXT PRIMARY KEY,
    last_global_position BIGINT NOT NULL DEFAULT 0,
    last_updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Event Type Catalogue

### Agency Events (`stream_type: 'agency'`)
- `agency.created`, `agency.settings_updated`
- `agency.team_created`, `agency.team_updated`
- `agency.skill_added`, `agency.skill_removed`
- `agency.integration_connected`, `agency.integration_disconnected`

### Staff Events (`stream_type: 'staff'`)
- `staff.created`, `staff.updated`, `staff.deactivated`
- `staff.rate_changed` — billable and cost rates
- `staff.skill_added`, `staff.skill_updated`, `staff.skill_removed`
- `staff.team_assigned`

### Client Events (`stream_type: 'client'`)
- `client.created`, `client.updated`, `client.deactivated`
- `client.contact_added`, `client.contact_updated`, `client.contact_removed`
- `client.portal_enabled`, `client.portal_login`
- `client.health_score_computed` — AI retainer/client health update
- `client.opportunity_created`, `client.opportunity_stage_changed`, `client.opportunity_won`, `client.opportunity_lost`

### Project Events (`stream_type: 'project'`)
- `project.created`, `project.updated`, `project.completed`, `project.cancelled`
- `project.status_changed`
- `project.budget_set` — budget type, amount, hours
- `project.staff_assigned` — PM, CD, team members
- **Brief events:**
  - `project.brief_submitted` — manual or portal
  - `project.brief_ai_extracted` — AI parsed from unstructured input
  - `project.brief_confirmed`, `project.brief_revised`
- **Phase events:**
  - `project.phase_created`, `project.phase_started`, `project.phase_completed`
- **Task events:**
  - `project.task_created`, `project.task_assigned`
  - `project.task_started`, `project.task_completed`, `project.task_blocked`
- **Deliverable events:**
  - `project.deliverable_created` — with type, format_spec
  - `project.deliverable_version_uploaded` — new file version
  - `project.deliverable_submitted_for_review` — internal or client
  - `project.deliverable_approved` — with approver, wait_hours
  - `project.deliverable_revision_requested` — with feedback
  - `project.deliverable_delivered`
- **Change order events:**
  - `project.scope_creep_ai_detected` — AI flags scope expansion
  - `project.change_order_proposed` — with additional hours/fee
  - `project.change_order_approved`, `project.change_order_rejected`
- **Resource events:**
  - `project.resource_allocated` — staff + hours for week
  - `project.resource_deallocated`
  - `project.resource_ai_recommended` — AI skills-based suggestion

### Time Entry Events (`stream_type: 'time_entry'`)
- `time_entry.logged` — manual, timer, or calendar import
- `time_entry.ai_captured` — passive AI time capture
- `time_entry.ai_capture_accepted`, `time_entry.ai_capture_rejected`
- `time_entry.submitted`, `time_entry.approved`
- `time_entry.invoiced`, `time_entry.written_off`

### Retainer Events (`stream_type: 'retainer'`)
- `retainer.created`, `retainer.paused`, `retainer.cancelled`, `retainer.renewed`
- `retainer.period_opened` — new monthly period with allocation
- `retainer.hours_consumed` — linked to time entry
- `retainer.period_closed` — with burn rate, rollover/forfeit calculation
- `retainer.overage_incurred` — hours beyond allocation
- `retainer.health_scored` — AI churn risk assessment

### Invoice Events (`stream_type: 'invoice'`)
- `invoice.created`, `invoice.line_item_added`, `invoice.line_item_removed`
- `invoice.reviewed`, `invoice.sent`, `invoice.viewed`
- `invoice.payment_received` — with method, amount
- `invoice.partially_paid`, `invoice.paid`
- `invoice.overdue`, `invoice.reminder_sent`
- `invoice.written_off`, `invoice.voided`

### Approval Events (`stream_type: 'approval'`)
- `approval.requested` — with deliverable, version, approver
- `approval.reminder_sent` — with days waiting
- `approval.approved` — with wait_hours
- `approval.revision_requested` — with feedback
- `approval.expired`

### AI Events (`stream_type: 'ai'`)
- `ai.scope_estimated` — from historical project analysis
- `ai.brief_extracted` — from unstructured input
- `ai.scope_creep_detected` — with risk score and evidence
- `ai.resource_recommended` — skills-based team suggestion
- `ai.retainer_health_scored` — churn risk assessment
- `ai.approval_bottleneck_detected` — reviewer taking too long
- `ai.follow_up_drafted` — automated follow-up communication

---

## Read Models

### rm_projects — Project Dashboard

```sql
CREATE TABLE rm_projects (
    project_id UUID PRIMARY KEY,
    agency_id UUID NOT NULL,
    client_id UUID NOT NULL,
    client_name TEXT NOT NULL,
    project_number TEXT,
    name TEXT NOT NULL,
    status TEXT NOT NULL,
    budget_type TEXT NOT NULL,
    budget_cents BIGINT,
    budget_hours NUMERIC(7,2),
    fee_cents BIGINT,
    -- Actuals
    actual_hours NUMERIC(7,2) DEFAULT 0,
    actual_cost_cents BIGINT DEFAULT 0,
    actual_revenue_cents BIGINT DEFAULT 0,
    margin_pct NUMERIC(5,2),
    budget_burn_pct NUMERIC(5,2),
    -- AI
    ai_estimated_hours NUMERIC(7,2),
    ai_estimated_fee_cents BIGINT,
    ai_scope_creep_risk NUMERIC(3,2),
    ai_profitability_score NUMERIC(5,2),
    -- Progress
    task_summary JSONB,
    -- {"total": 12, "completed": 7, "in_progress": 3, "blocked": 0, "backlog": 2}
    deliverable_summary JSONB,
    -- {"total": 5, "delivered": 2, "in_review": 1, "in_progress": 2,
    --  "pending_approvals": 1, "avg_approval_hours": 18.5}
    change_order_count INT DEFAULT 0,
    change_order_value_cents BIGINT DEFAULT 0,
    -- Staff
    project_manager TEXT,
    creative_director TEXT,
    team_size INT DEFAULT 0,
    -- Dates
    start_date DATE,
    due_date DATE,
    -- Brief
    has_brief BOOLEAN DEFAULT FALSE,
    brief_ai_extracted BOOLEAN DEFAULT FALSE,
    tags TEXT[],
    last_activity_at TIMESTAMPTZ,
    last_event_id UUID,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_rm_proj_agency ON rm_projects(agency_id);
CREATE INDEX idx_rm_proj_client ON rm_projects(client_id);
CREATE INDEX idx_rm_proj_status ON rm_projects(agency_id, status);
CREATE INDEX idx_rm_proj_tags ON rm_projects USING GIN (tags);
```

### rm_staff_utilisation — Resource Dashboard

```sql
CREATE TABLE rm_staff_utilisation (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    staff_id UUID NOT NULL,
    agency_id UUID NOT NULL,
    week_starting DATE NOT NULL,
    full_name TEXT NOT NULL,
    role TEXT NOT NULL,
    team TEXT,
    -- Hours
    target_hours NUMERIC(5,1),
    billable_hours NUMERIC(7,2) DEFAULT 0,
    non_billable_hours NUMERIC(7,2) DEFAULT 0,
    total_hours NUMERIC(7,2) DEFAULT 0,
    allocated_hours NUMERIC(7,2) DEFAULT 0,    -- from resource plans
    utilisation_pct NUMERIC(5,2) DEFAULT 0,
    -- Cost
    cost_rate_cents BIGINT,
    total_cost_cents BIGINT DEFAULT 0,
    -- Skills
    skills JSONB DEFAULT '[]',
    -- [{"name": "UI Design", "proficiency": "expert"}]
    -- Project breakdown
    active_projects INT DEFAULT 0,
    by_project JSONB DEFAULT '[]',
    -- [{"project_id": "uuid", "project_name": "Brand Refresh",
    --   "hours": 24, "allocated": 24, "is_billable": true}]
    last_event_id UUID,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (staff_id, week_starting)
);
CREATE INDEX idx_rm_util_agency ON rm_staff_utilisation(agency_id, week_starting);
CREATE INDEX idx_rm_util_staff ON rm_staff_utilisation(staff_id, week_starting);
```

### rm_retainer_health — Retainer Tracking

```sql
CREATE TABLE rm_retainer_health (
    retainer_id UUID PRIMARY KEY,
    agency_id UUID NOT NULL,
    client_id UUID NOT NULL,
    client_name TEXT NOT NULL,
    name TEXT NOT NULL,
    status TEXT NOT NULL,
    retainer_type TEXT NOT NULL,
    monthly_hours NUMERIC(7,2),
    monthly_fee_cents BIGINT,
    rollover_policy TEXT,
    -- Current period
    current_period_start DATE,
    current_period_end DATE,
    current_allocated_hours NUMERIC(7,2),
    current_rollover_hours NUMERIC(7,2),
    current_used_hours NUMERIC(7,2),
    current_remaining_hours NUMERIC(7,2),
    current_burn_rate_pct NUMERIC(5,2),
    current_overage_hours NUMERIC(7,2),
    projected_end_hours NUMERIC(7,2),     -- AI projection of hours at period end
    -- Health
    health_score NUMERIC(5,2),
    churn_risk TEXT,
    health_factors JSONB,
    -- health_factors example:
    -- {
    --   "burn_consistency": 75,        -- how consistently client uses retainer
    --   "scope_stability": 80,         -- few change orders = stable scope
    --   "approval_speed": 60,          -- client responsiveness to approvals
    --   "payment_timeliness": 95,      -- invoices paid on time
    --   "relationship_tenure_months": 14,
    --   "risk_signals": ["Burn rate declining for 3 consecutive months"]
    -- }
    -- History
    total_periods INT DEFAULT 0,
    avg_burn_rate_pct NUMERIC(5,2),
    total_overage_hours NUMERIC(7,2) DEFAULT 0,
    total_forfeited_hours NUMERIC(7,2) DEFAULT 0,
    -- Active projects
    active_project_count INT DEFAULT 0,
    active_projects JSONB DEFAULT '[]',
    last_event_id UUID,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_rm_retainer_agency ON rm_retainer_health(agency_id);
CREATE INDEX idx_rm_retainer_client ON rm_retainer_health(client_id);
CREATE INDEX idx_rm_retainer_risk ON rm_retainer_health(agency_id, churn_risk);
```

### rm_approval_analytics — Approval Bottleneck Tracking

```sql
CREATE TABLE rm_approval_analytics (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL,
    month DATE NOT NULL,             -- first of month
    -- Aggregate metrics
    total_approvals_requested INT DEFAULT 0,
    total_approvals_completed INT DEFAULT 0,
    avg_wait_hours NUMERIC(7,2) DEFAULT 0,
    median_wait_hours NUMERIC(7,2) DEFAULT 0,
    p95_wait_hours NUMERIC(7,2) DEFAULT 0,
    approvals_requiring_reminders INT DEFAULT 0,
    avg_reminders_per_approval NUMERIC(5,2) DEFAULT 0,
    -- By approver type
    internal_avg_wait_hours NUMERIC(7,2) DEFAULT 0,
    client_avg_wait_hours NUMERIC(7,2) DEFAULT 0,
    -- Bottleneck detail
    bottleneck_approvers JSONB DEFAULT '[]',
    -- bottleneck_approvers example:
    -- [
    --   {"approver_id": "uuid", "approver_name": "Jane (Client)",
    --    "approver_type": "client", "total_requests": 8,
    --    "avg_wait_hours": 48.5, "max_wait_hours": 96,
    --    "reminders_sent": 5},
    --   {"approver_id": "uuid", "approver_name": "Bob (CD)",
    --    "approver_type": "internal", "total_requests": 15,
    --    "avg_wait_hours": 6.2, "reminders_sent": 0}
    -- ]
    -- AI follow-ups
    ai_follow_ups_drafted INT DEFAULT 0,
    ai_follow_ups_sent INT DEFAULT 0,
    last_event_id UUID,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (agency_id, month)
);
CREATE INDEX idx_rm_approval_agency ON rm_approval_analytics(agency_id, month);
```

### rm_agency_dashboard — Agency-Wide KPIs

```sql
CREATE TABLE rm_agency_dashboard (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL,
    snapshot_date DATE NOT NULL,
    -- Project metrics
    active_projects INT DEFAULT 0,
    projects_completed_this_month INT DEFAULT 0,
    projects_over_budget INT DEFAULT 0,
    avg_project_margin_pct NUMERIC(5,2),
    total_scope_creep_risk_projects INT DEFAULT 0,
    -- Billing metrics
    wip_cents BIGINT DEFAULT 0,
    invoiced_this_month_cents BIGINT DEFAULT 0,
    collected_this_month_cents BIGINT DEFAULT 0,
    ar_outstanding_cents BIGINT DEFAULT 0,
    ar_over_60_days_cents BIGINT DEFAULT 0,
    -- Staff metrics
    avg_utilisation_pct NUMERIC(5,2),
    total_billable_hours_this_week NUMERIC(7,1),
    overallocated_staff INT DEFAULT 0,
    underutilised_staff INT DEFAULT 0,
    -- Retainer metrics
    active_retainers INT DEFAULT 0,
    retainers_at_risk INT DEFAULT 0,
    avg_retainer_burn_pct NUMERIC(5,2),
    total_retainer_revenue_cents BIGINT DEFAULT 0,
    -- Pipeline
    pipeline_value_cents BIGINT DEFAULT 0,
    weighted_pipeline_cents BIGINT DEFAULT 0,
    -- AI metrics
    ai_scopes_generated INT DEFAULT 0,
    ai_briefs_extracted INT DEFAULT 0,
    ai_creep_alerts INT DEFAULT 0,
    ai_follow_ups_sent INT DEFAULT 0,
    last_event_id UUID,
    projected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (agency_id, snapshot_date)
);
CREATE INDEX idx_rm_dash_agency ON rm_agency_dashboard(agency_id, snapshot_date);
```

---

## Event-Driven Automation Patterns

### AI Scope Estimation
When `project.brief_confirmed` fires, the AI system replays historical project event streams for projects with similar deliverable types, budget types, and client profiles. It emits `ai.scope_estimated` with predicted hours, fee, and confidence level based on the comparable set.

### Scope Creep Detection
A projection monitors the ratio of `project.change_order_proposed` events to original `project.task_created` and `project.deliverable_created` events. When the ratio exceeds a threshold (or when actual hours exceed estimated hours by a configurable margin), `ai.scope_creep_detected` fires with the evidence.

### Approval Bottleneck Auto-Follow-Up
When `approval.requested` fires and no `approval.approved` or `approval.revision_requested` event arrives within the configured window, `ai.approval_bottleneck_detected` fires. The system drafts a follow-up message and emits `ai.follow_up_drafted`. If auto-send is enabled, `approval.reminder_sent` follows.

### Retainer Health Scoring
When `retainer.period_closed` fires, the projection analyses the pattern of `retainer.hours_consumed` events across the period, compares with historical burn patterns, and emits `retainer.health_scored` with a composite score incorporating burn consistency, scope stability, approval speed, and payment timeliness.

### Resource Recommendation
When `project.created` fires with a brief, the AI system analyses the deliverable types against staff skill profiles and current utilisation, emitting `ai.resource_recommended` with an optimal team composition.

### Passive Time Capture
The AI system monitors email, document, and calendar activity and emits `time_entry.ai_captured` events with source, confidence, and suggested duration. Staff review AI-captured entries and emit `time_entry.ai_capture_accepted` or `time_entry.ai_capture_rejected`.

### Project Profitability Auto-Update
Every `time_entry.approved` event triggers a recalculation of `rm_projects` cost and margin fields. When margin drops below a threshold, the scope creep detection logic is triggered proactively.

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Infrastructure | 3 | event_store (partitioned), stream_snapshots, projection_checkpoints |
| Read Model: Projects | 1 | rm_projects (tasks, deliverables, change orders, profitability) |
| Read Model: Staff | 1 | rm_staff_utilisation (weekly, with skills and project breakdown) |
| Read Model: Retainers | 1 | rm_retainer_health (burn tracking, AI health scoring) |
| Read Model: Approvals | 1 | rm_approval_analytics (monthly bottleneck tracking) |
| Read Model: Agency KPIs | 1 | rm_agency_dashboard (daily snapshot) |
| **Total** | **8** | 3 infrastructure + 5 read models |

---

## Key Design Decisions

1. **Scope creep detection from event patterns** — rather than a static threshold on budget, scope creep is detected by analysing the pattern of change orders, task additions, and hours logged relative to the original project scope. This is only possible because the full event history preserves the original scope alongside all subsequent changes.

2. **Approval analytics as a dedicated read model** — `rm_approval_analytics` aggregates approval event pairs (request → response) monthly, computing wait times, reminder counts, and identifying bottleneck approvers. This enables the agency to quantify the cost of slow approvals — a gap identified in every incumbent.

3. **Retainer health as a composite AI score** — `rm_retainer_health` combines burn consistency (how evenly the client uses allocated hours), scope stability (change order frequency), approval speed, and payment timeliness into a single health score. The `health_factors` JSONB preserves the contributing factors for transparency.

4. **Brief extraction as events** — `project.brief_submitted` (raw input) and `project.brief_ai_extracted` (structured output) are separate events, creating an audit trail of what the AI extracted and what the PM confirmed. This enables continuous improvement of brief extraction accuracy.

5. **Resource recommendation as AI events** — `ai.resource_recommended` events capture the AI's team composition suggestions with the reasoning (skills match, utilisation, past project performance). PMs can accept or override, and the outcomes feed back into future recommendations.

6. **Change orders in the project stream** — scope creep detection and change orders are events in the project stream, not a separate stream type. This keeps the complete project narrative in one replayable sequence: brief → scope → work → creep detected → change order → approval.

7. **Deliverable approval cycle as approval stream events** — while the deliverable lifecycle lives in the project stream, approval-specific events (`approval.requested`, `approval.approved`, `approval.reminder_sent`) get their own stream for cross-project approval analytics.

8. **Weekly staff utilisation with project breakdown** — `rm_staff_utilisation` shows actual hours, allocated hours, and utilisation per staff per week, with a `by_project` JSONB breakdown. This enables both the resource planning dashboard and the skills-based availability search.

9. **Agency dashboard includes AI activity metrics** — `rm_agency_dashboard` tracks not just traditional KPIs (utilisation, WIP, AR) but also AI activity: scopes generated, briefs extracted, creep alerts, and follow-ups sent. This lets agency leaders quantify AI ROI.

10. **Half-yearly event store partitions** — creative agency work tends to cluster around campaign seasons and fiscal quarters. Half-yearly partitions balance storage management with query performance.
