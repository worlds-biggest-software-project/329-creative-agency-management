# Data Model Suggestion 2: Hybrid Relational + JSONB

> Project: Creative Agency Management · Created: 2025-05-25

## Philosophy

This model keeps core operational entities relational — agencies, staff, clients, projects, retainers — while collapsing variable-structure data into JSONB columns. Project phases, tasks, deliverables, briefs, and approval workflows all live as JSONB on the project row. Retainer period tracking remains relational because it requires financial integrity for billing. Staff skills are embedded as a JSONB array rather than a junction table.

The hybrid approach reduces the schema from 26 tables to 9 while making the project a self-contained document that can be loaded in one query. Adding a new deliverable type, approval stage, or task field requires no migration. This makes the platform fast to iterate during the MVP phase and flexible across different agency workflows.

**Best for:** Startups building an MVP, boutique studios and small agencies where rapid iteration and schema flexibility matter more than complex cross-entity reporting.

**Trade-offs:**
- (+) 9 tables — dramatically simpler schema
- (+) Project is a self-contained document — one query loads the full context
- (+) Adding new deliverable types, task fields, or approval stages requires no migration
- (+) Staff skills as JSONB array simplifies team profiles
- (-) Cross-project resource utilisation queries require JSONB aggregation
- (-) Approval bottleneck analytics across all projects requires JSONB path expressions
- (-) No foreign-key enforcement for tasks, deliverables, or approvals within JSONB
- (-) Large projects with many tasks/deliverables may create oversized JSONB columns

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 21502 | Project lifecycle modelled through `projects.status` and `phases` JSONB |
| AAAA Billing Standards | `projects.budget_type` supports retainer/fixed/T&M/hybrid; retainer tables model standard billing |
| IAB Ad Unit Portfolio | `deliverables[].format_spec` references IAB ad format standards |
| JSON:API v1.1 | JSONB structures follow JSON:API resource linkage patterns |
| OAuth 2.0 | Integration tokens stored in `agencies.settings` |
| CloudEvents | `audit_log` follows CloudEvents attribute naming |

---

## Agencies & Staff

```sql
CREATE TABLE agencies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    default_currency TEXT DEFAULT 'USD',
    default_hourly_rate_cents BIGINT,
    settings JSONB DEFAULT '{}',
    -- settings example:
    -- {
    --   "address": {"street": "...", "city": "...", "state": "...", "zip": "..."},
    --   "teams": [{"id": "uuid", "name": "Design"}, {"id": "uuid", "name": "Strategy"}],
    --   "skill_catalogue": ["UI Design", "UX Research", "Motion Graphics", "Copywriting",
    --                        "Brand Strategy", "Web Development", "Video Production"],
    --   "deliverable_types": ["logo", "website", "social_post", "video", "brochure"],
    --   "integrations": {
    --     "quickbooks_online": {"status": "connected", "realm_id": "..."},
    --     "slack": {"status": "connected", "team_id": "..."},
    --     "stripe": {"status": "connected"}
    --   }
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE staff (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    email TEXT NOT NULL,
    full_name TEXT NOT NULL,
    role TEXT NOT NULL CHECK (role IN (
        'owner', 'creative_director', 'art_director', 'designer',
        'copywriter', 'developer', 'strategist', 'account_manager',
        'project_manager', 'producer', 'admin', 'intern'
    )),
    is_active BOOLEAN DEFAULT TRUE,
    hourly_rate_cents BIGINT,
    cost_rate_cents BIGINT,
    profile JSONB DEFAULT '{}',
    -- profile example:
    -- {
    --   "title": "Senior Designer",
    --   "team": "Design",
    --   "skills": [
    --     {"name": "UI Design", "proficiency": "expert"},
    --     {"name": "Motion Graphics", "proficiency": "advanced"},
    --     {"name": "Figma", "proficiency": "expert"}
    --   ],
    --   "target_billable_hours_weekly": 32,
    --   "target_utilisation_pct": 80,
    --   "phone": "555-0100"
    -- }
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (agency_id, email)
);
CREATE INDEX idx_staff_agency ON staff(agency_id);
CREATE INDEX idx_staff_profile ON staff USING GIN (profile);
```

---

## Clients

```sql
CREATE TABLE clients (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    name TEXT NOT NULL,
    client_type TEXT CHECK (client_type IN ('brand', 'startup', 'agency', 'non_profit', 'government', 'individual', 'other')),
    industry TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    portal_enabled BOOLEAN DEFAULT FALSE,
    account_manager_id UUID REFERENCES staff(id),
    health_score NUMERIC(5,2),
    churn_risk TEXT CHECK (churn_risk IN ('low', 'medium', 'high')),
    tags TEXT[] DEFAULT '{}',
    contacts JSONB DEFAULT '[]',
    -- contacts example:
    -- [
    --   {"id": "uuid", "name": "Jane Smith", "email": "jane@brand.com",
    --    "role": "marketing_director", "is_primary": true, "is_approver": true,
    --    "is_portal_user": true, "portal_last_login": "2026-05-20T14:30:00Z"},
    --   {"id": "uuid", "name": "Bob Jones", "email": "bob@brand.com",
    --    "role": "brand_manager", "is_approver": true}
    -- ]
    pipeline JSONB DEFAULT '[]',
    -- pipeline example (CRM opportunities):
    -- [
    --   {"id": "uuid", "name": "Q3 Campaign Redesign", "stage": "proposal_sent",
    --    "value_cents": 5000000, "probability_pct": 60,
    --    "expected_close": "2026-07-15", "assigned_to": "uuid"}
    -- ]
    profile JSONB DEFAULT '{}',
    -- {"address": {...}, "website": "https://brand.com", "notes": "Preferred vendor"}
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_clients_agency ON clients(agency_id);
CREATE INDEX idx_clients_tags ON clients USING GIN (tags);
CREATE INDEX idx_clients_contacts ON clients USING GIN (contacts);
CREATE INDEX idx_clients_active ON clients(agency_id, is_active);
```

---

## Projects

```sql
CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    client_id UUID NOT NULL REFERENCES clients(id),
    retainer_id UUID REFERENCES retainers(id),
    project_number TEXT,
    name TEXT NOT NULL,
    description TEXT,
    status TEXT NOT NULL CHECK (status IN (
        'draft', 'briefed', 'scoping', 'approved', 'in_progress',
        'in_review', 'completed', 'on_hold', 'cancelled'
    )) DEFAULT 'draft',
    budget_type TEXT NOT NULL CHECK (budget_type IN (
        'fixed_price', 'time_and_materials', 'retainer', 'hybrid'
    )),
    budget_cents BIGINT,
    budget_hours NUMERIC(7,2),
    fee_cents BIGINT,
    currency TEXT DEFAULT 'USD',
    -- Profitability
    actual_cost_cents BIGINT DEFAULT 0,
    actual_revenue_cents BIGINT DEFAULT 0,
    margin_pct NUMERIC(5,2),
    -- AI
    ai_estimated_hours NUMERIC(7,2),
    ai_estimated_fee_cents BIGINT,
    ai_scope_creep_risk NUMERIC(3,2),
    ai_profitability_score NUMERIC(5,2),
    -- Dates
    start_date DATE,
    due_date DATE,
    completed_at TIMESTAMPTZ,
    -- Staff
    project_manager_id UUID REFERENCES staff(id),
    creative_director_id UUID REFERENCES staff(id),
    tags TEXT[] DEFAULT '{}',
    brief JSONB,
    -- brief example:
    -- {
    --   "id": "uuid", "title": "Q3 Brand Refresh",
    --   "status": "confirmed", "source_type": "email",
    --   "objective": "Refresh visual identity for summer campaign",
    --   "target_audience": "25-34 urban professionals",
    --   "key_messages": "Modern, sustainable, premium",
    --   "deliverable_requirements": "Logo refresh, social templates, landing page",
    --   "budget_indication_cents": 5000000,
    --   "ai_extracted": true, "ai_confidence": 0.88,
    --   "ai_raw_input": "Hey team, we need to refresh our brand for summer...",
    --   "submitted_at": "2026-05-01T10:00:00Z",
    --   "confirmed_at": "2026-05-02T14:00:00Z"
    -- }
    phases JSONB DEFAULT '[]',
    -- phases example:
    -- [
    --   {"id": "uuid", "name": "Discovery", "order": 1, "status": "completed",
    --    "budget_cents": 1000000, "start_date": "2026-05-05", "due_date": "2026-05-12"},
    --   {"id": "uuid", "name": "Concepts", "order": 2, "status": "in_progress",
    --    "budget_cents": 2000000, "start_date": "2026-05-13", "due_date": "2026-05-26"},
    --   {"id": "uuid", "name": "Production", "order": 3, "status": "not_started",
    --    "budget_cents": 2000000}
    -- ]
    tasks JSONB DEFAULT '[]',
    -- tasks example:
    -- [
    --   {"id": "uuid", "name": "Competitive audit", "phase": "uuid",
    --    "status": "completed", "assigned_to": "uuid", "priority": "high",
    --    "estimated_hours": 8, "actual_hours": 6, "is_billable": true,
    --    "due_date": "2026-05-08", "completed_at": "2026-05-07T16:00:00Z"},
    --   {"id": "uuid", "name": "Logo concepts x3", "phase": "uuid",
    --    "status": "in_progress", "assigned_to": "uuid",
    --    "estimated_hours": 16, "is_billable": true, "due_date": "2026-05-20"}
    -- ]
    deliverables JSONB DEFAULT '[]',
    -- deliverables example:
    -- [
    --   {"id": "uuid", "name": "Logo refresh", "type": "logo",
    --    "status": "client_review", "assigned_to": "uuid",
    --    "current_version": 2, "max_revisions": 3, "revisions_used": 1,
    --    "due_date": "2026-05-25",
    --    "versions": [
    --      {"version": 1, "file_path": "/projects/329/logo_v1.ai",
    --       "uploaded_at": "2026-05-18T10:00:00Z"},
    --      {"version": 2, "file_path": "/projects/329/logo_v2.ai",
    --       "uploaded_at": "2026-05-22T11:00:00Z"}
    --    ],
    --    "approvals": [
    --      {"id": "uuid", "version": 1, "approver_type": "internal",
    --       "approver_id": "uuid", "status": "approved",
    --       "requested_at": "2026-05-18T10:30:00Z",
    --       "responded_at": "2026-05-18T14:00:00Z", "wait_hours": 3.5},
    --      {"id": "uuid", "version": 1, "approver_type": "client",
    --       "approver_id": "uuid", "status": "revision_requested",
    --       "feedback": "Love the direction, can we try bolder colours?",
    --       "requested_at": "2026-05-18T15:00:00Z",
    --       "responded_at": "2026-05-20T09:00:00Z", "wait_hours": 42.0,
    --       "reminder_count": 1}
    --    ]},
    --   {"id": "uuid", "name": "Social templates (5x)", "type": "social_post",
    --    "format_spec": "1080x1080 + 1080x1920", "status": "not_started"}
    -- ]
    change_orders JSONB DEFAULT '[]',
    -- change_orders example:
    -- [
    --   {"id": "uuid", "number": 1, "title": "Additional social formats",
    --    "status": "approved", "additional_hours": 12,
    --    "additional_fee_cents": 240000,
    --    "ai_detected": true, "ai_confidence": 0.82,
    --    "ai_detection_reason": "Client requests for 3 additional formats beyond original scope",
    --    "proposed_at": "2026-05-22T10:00:00Z",
    --    "approved_at": "2026-05-22T16:00:00Z"}
    -- ]
    resource_plan JSONB DEFAULT '[]',
    -- resource_plan example:
    -- [
    --   {"staff_id": "uuid", "role": "Lead Designer", "weeks": [
    --     {"week": "2026-05-13", "hours": 24},
    --     {"week": "2026-05-20", "hours": 16}
    --   ]},
    --   {"staff_id": "uuid", "role": "Copywriter", "weeks": [
    --     {"week": "2026-05-20", "hours": 8}
    --   ]}
    -- ]
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_projects_agency ON projects(agency_id);
CREATE INDEX idx_projects_client ON projects(client_id);
CREATE INDEX idx_projects_retainer ON projects(retainer_id);
CREATE INDEX idx_projects_status ON projects(agency_id, status);
CREATE INDEX idx_projects_tags ON projects USING GIN (tags);
CREATE INDEX idx_projects_tasks ON projects USING GIN (tasks);
CREATE INDEX idx_projects_deliverables ON projects USING GIN (deliverables);
```

---

## Retainers

```sql
CREATE TABLE retainers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    client_id UUID NOT NULL REFERENCES clients(id),
    name TEXT NOT NULL,
    status TEXT NOT NULL CHECK (status IN ('active', 'paused', 'cancelled', 'expired')) DEFAULT 'active',
    retainer_type TEXT NOT NULL CHECK (retainer_type IN ('hours', 'fee', 'hybrid')),
    monthly_hours NUMERIC(7,2),
    monthly_fee_cents BIGINT,
    rollover_policy TEXT CHECK (rollover_policy IN ('forfeit', 'rollover', 'rollover_capped')),
    rollover_cap_hours NUMERIC(7,2),
    billing_day_of_month INT CHECK (billing_day_of_month BETWEEN 1 AND 28) DEFAULT 1,
    currency TEXT DEFAULT 'USD',
    start_date DATE NOT NULL,
    end_date DATE,
    health_score NUMERIC(5,2),
    churn_risk TEXT CHECK (churn_risk IN ('low', 'medium', 'high')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_retainers_agency ON retainers(agency_id);
CREATE INDEX idx_retainers_client ON retainers(client_id);
CREATE INDEX idx_retainers_active ON retainers(agency_id) WHERE status = 'active';

CREATE TABLE retainer_periods (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    retainer_id UUID NOT NULL REFERENCES retainers(id),
    period_start DATE NOT NULL,
    period_end DATE NOT NULL,
    allocated_hours NUMERIC(7,2),
    rollover_hours NUMERIC(7,2) DEFAULT 0,
    total_available_hours NUMERIC(7,2),
    used_hours NUMERIC(7,2) DEFAULT 0,
    remaining_hours NUMERIC(7,2),
    overage_hours NUMERIC(7,2) DEFAULT 0,
    overage_fee_cents BIGINT DEFAULT 0,
    burn_rate_pct NUMERIC(5,2),
    invoice_id UUID REFERENCES invoices(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (retainer_id, period_start)
);
CREATE INDEX idx_retainer_periods_retainer ON retainer_periods(retainer_id);
```

---

## Time Entries

```sql
CREATE TABLE time_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    staff_id UUID NOT NULL REFERENCES staff(id),
    project_id UUID NOT NULL REFERENCES projects(id),
    date DATE NOT NULL,
    duration_minutes INT NOT NULL CHECK (duration_minutes > 0),
    description TEXT,
    is_billable BOOLEAN DEFAULT TRUE,
    rate_cents BIGINT,
    amount_cents BIGINT,
    source TEXT NOT NULL CHECK (source IN ('manual', 'timer', 'ai_passive', 'calendar_import')) DEFAULT 'manual',
    status TEXT NOT NULL CHECK (status IN ('draft', 'submitted', 'approved', 'invoiced', 'written_off')) DEFAULT 'draft',
    task_ref JSONB,
    -- task_ref example (links to task in project JSONB):
    -- {"task_id": "uuid", "task_name": "Logo concepts x3"}
    invoice_id UUID REFERENCES invoices(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_time_entries_agency_date ON time_entries(agency_id, date);
CREATE INDEX idx_time_entries_staff ON time_entries(staff_id, date);
CREATE INDEX idx_time_entries_project ON time_entries(project_id);
CREATE INDEX idx_time_entries_status ON time_entries(agency_id, status);
```

---

## Invoices

```sql
CREATE TABLE invoices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    client_id UUID NOT NULL REFERENCES clients(id),
    project_id UUID REFERENCES projects(id),
    retainer_period_id UUID REFERENCES retainer_periods(id),
    invoice_number TEXT NOT NULL,
    status TEXT NOT NULL CHECK (status IN (
        'draft', 'pending_review', 'sent', 'viewed',
        'partially_paid', 'paid', 'overdue', 'written_off', 'void'
    )) DEFAULT 'draft',
    invoice_type TEXT NOT NULL CHECK (invoice_type IN (
        'project_milestone', 'time_and_materials', 'retainer', 'deposit', 'final'
    )),
    issue_date DATE,
    due_date DATE,
    total_cents BIGINT NOT NULL DEFAULT 0,
    amount_paid_cents BIGINT DEFAULT 0,
    balance_due_cents BIGINT NOT NULL DEFAULT 0,
    currency TEXT DEFAULT 'USD',
    line_items JSONB NOT NULL DEFAULT '[]',
    -- line_items example:
    -- [
    --   {"type": "time", "staff_name": "Jane Doe", "description": "Logo concepts x3",
    --    "hours": 16, "rate_cents": 20000, "amount_cents": 320000},
    --   {"type": "expense", "description": "Stock photography (10 images)",
    --    "amount_cents": 25000, "markup_pct": 15,
    --    "total_cents": 28750},
    --   {"type": "milestone", "description": "Discovery phase complete",
    --    "amount_cents": 100000}
    -- ]
    payments JSONB DEFAULT '[]',
    -- payments example:
    -- [{"id": "uuid", "amount_cents": 448750, "method": "credit_card",
    --   "date": "2026-06-01", "stripe_payment_id": "pi_abc123"}]
    notes TEXT,
    sent_at TIMESTAMPTZ,
    stripe_invoice_id TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (agency_id, invoice_number)
);
CREATE INDEX idx_invoices_agency ON invoices(agency_id);
CREATE INDEX idx_invoices_client ON invoices(client_id);
CREATE INDEX idx_invoices_status ON invoices(agency_id, status);
```

---

## Audit Log

```sql
CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL,
    ce_source TEXT NOT NULL,
    ce_type TEXT NOT NULL,
    ce_time TIMESTAMPTZ NOT NULL DEFAULT now(),
    ce_specversion TEXT NOT NULL DEFAULT '1.0',
    actor_type TEXT NOT NULL CHECK (actor_type IN ('staff', 'client', 'system', 'ai', 'integration')),
    actor_id UUID,
    actor_ip INET,
    resource_type TEXT NOT NULL,
    resource_id UUID,
    action TEXT NOT NULL,
    detail JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (ce_time);

CREATE INDEX idx_audit_agency_time ON audit_log(agency_id, ce_time);
CREATE INDEX idx_audit_actor ON audit_log(actor_id, ce_time);
CREATE INDEX idx_audit_resource ON audit_log(resource_type, resource_id);
```

---

## Example Queries

### Find projects with scope creep risk above threshold

```sql
SELECT p.project_number, p.name, c.name AS client_name,
       p.ai_scope_creep_risk, p.budget_cents, p.actual_cost_cents,
       p.margin_pct
FROM projects p
JOIN clients c ON c.id = p.client_id
WHERE p.agency_id = $1
  AND p.status = 'in_progress'
  AND p.ai_scope_creep_risk > 0.6
ORDER BY p.ai_scope_creep_risk DESC;
```

### Approval bottleneck analytics

```sql
SELECT
    approver->>'approver_type' AS approver_type,
    AVG((approver->>'wait_hours')::numeric) AS avg_wait_hours,
    COUNT(*) FILTER (WHERE (approver->>'reminder_count')::int > 0) AS required_reminders,
    COUNT(*) AS total_approvals
FROM projects p,
     jsonb_array_elements(p.deliverables) AS del,
     jsonb_array_elements(del->'approvals') AS approver
WHERE p.agency_id = $1
  AND approver->>'status' IN ('approved', 'revision_requested')
GROUP BY approver->>'approver_type';
```

### Skills-based resource search

```sql
SELECT s.full_name, s.role, skill->>'name' AS skill_name,
       skill->>'proficiency' AS proficiency,
       (s.profile->>'target_billable_hours_weekly')::numeric AS target_hours
FROM staff s,
     jsonb_array_elements(s.profile->'skills') AS skill
WHERE s.agency_id = $1
  AND s.is_active = TRUE
  AND skill->>'name' = 'Motion Graphics'
  AND skill->>'proficiency' IN ('advanced', 'expert')
ORDER BY skill->>'proficiency' DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Agency & Staff | 2 | agencies (teams/skills/integrations in JSONB), staff (skills/profile in JSONB) |
| Client Management | 1 | clients (contacts/pipeline in JSONB) |
| Projects | 1 | projects (brief/phases/tasks/deliverables/approvals/change_orders/resources in JSONB) |
| Retainers | 2 | retainers, retainer_periods (kept relational for financial integrity) |
| Time Tracking | 1 | time_entries (task_ref in JSONB) |
| Invoices | 1 | invoices (line_items/payments in JSONB) |
| Audit | 1 | audit_log (partitioned, CloudEvents) |
| **Total** | **9** | |

---

## Key Design Decisions

1. **Project as a rich document** — brief, phases, tasks, deliverables (with versions and approvals), change orders, and resource plan all live on the project row. This makes the project a self-contained unit that can be loaded and rendered in one query.

2. **Retainers kept relational** — retainers and retainer periods require financial integrity for billing calculations (rollover, overage, burn rate). These remain relational with proper constraints while everything project-specific collapses into JSONB.

3. **Approvals nested under deliverables** — each deliverable's `approvals` array captures the full approval chain with timing data. Bottleneck analytics aggregate across the JSONB arrays using `jsonb_array_elements`.

4. **Skills as JSONB on staff profile** — rather than a junction table, skills with proficiency levels live in `staff.profile.skills`. This simplifies the schema at the cost of requiring JSONB queries for skills-based matching.

5. **Change orders embedded on projects** — change orders are always viewed in the context of their project. The AI detection fields (`ai_detected`, `ai_confidence`, `ai_detection_reason`) keep AI-initiated scope creep detection alongside manually created change orders.

6. **CRM pipeline embedded on clients** — opportunities are always viewed in the context of a client relationship. The JSONB array keeps the pipeline on the client record rather than in a separate table.

7. **Time entries remain relational** — time entries are the financial backbone of the platform. They link to projects and staff with proper foreign keys and are the source of truth for billing, utilisation, and profitability calculations.

8. **Resource plan as JSONB on projects** — weekly allocation plans for each staff member live on the project. Cross-project utilisation views aggregate from both `time_entries` (actuals) and `projects.resource_plan` (planned).

9. **Deliverable versions nested in deliverable JSONB** — version history lives as an array within each deliverable object. This avoids a separate table while preserving the full version chain with file paths and upload timestamps.
