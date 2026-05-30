# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Creative Agency Management · Created: 2025-05-25

## Philosophy

This model gives every agency concept its own table with explicit foreign keys. Projects are the central entity, linking to clients, phases, tasks, deliverables, time entries, and budgets. Retainers get dedicated tables separate from projects because a retainer represents an ongoing client commitment that spans multiple projects. Skills are normalised into a reference table with a junction table, enabling proper skills-based resource matching queries.

The normalised approach makes complex cross-entity queries straightforward — "show all projects over budget where the client has an active retainer with remaining capacity" is a simple JOIN. Real-time profitability is computed from relational aggregates of time entries and expenses against project budgets, with no JSONB traversal required.

Creative workflow concepts — briefs, deliverables, approvals, and change orders — each get their own table so that approval bottleneck analytics and scope creep detection can query structured data directly.

**Best for:** Mid-size agencies with complex billing arrangements (hybrid budgets, retainers with rollover), multiple practice areas, and enterprise clients requiring detailed profitability reporting.

**Trade-offs:**
- (+) Full referential integrity — the database enforces business rules
- (+) Skills-based resource matching is a standard SQL query
- (+) Retainer tracking separated from project billing for clean financial reporting
- (+) Approval bottleneck analytics query structured data directly
- (-) ~25 tables is a significant schema to maintain
- (-) Adding new deliverable types or approval stages requires no migration but more JOIN complexity
- (-) Custom project fields require an EAV pattern or JSONB column

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 21502 | Project lifecycle modelled through `projects.status` and `project_phases` |
| ISO 21504 | Portfolio management via cross-project queries grouped by client |
| AAAA Billing Standards | `projects.budget_type` supports retainer, fixed-price, T&M, and hybrid; retainer tables model standard agency billing arrangements |
| IAB Ad Unit Portfolio | `deliverables.deliverable_type` and `deliverables.format_spec` can reference IAB standard ad formats |
| OpenAPI 3.1 | Schema designed to map directly to REST API resources |
| JSON:API v1.1 | Relationship structure (projects → phases → tasks → time_entries) follows JSON:API resource linkage patterns |
| OAuth 2.0 | `integrations` table stores OAuth tokens for QBO, Xero, Adobe CC, Slack |
| CloudEvents | `audit_log` follows CloudEvents attribute naming |
| SOC 2 / ISO 27001 | `audit_log` provides continuous monitoring evidence |

---

## Agency & Staff

```sql
CREATE TABLE agencies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    address JSONB,
    phone TEXT,
    website TEXT,
    default_currency TEXT DEFAULT 'USD',
    default_hourly_rate_cents BIGINT,
    fiscal_year_end_month INT CHECK (fiscal_year_end_month BETWEEN 1 AND 12) DEFAULT 12,
    settings JSONB DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE teams (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    name TEXT NOT NULL,
    description TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_teams_agency ON teams(agency_id);

CREATE TABLE staff (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    team_id UUID REFERENCES teams(id),
    email TEXT NOT NULL,
    full_name TEXT NOT NULL,
    role TEXT NOT NULL CHECK (role IN (
        'owner', 'creative_director', 'art_director', 'designer',
        'copywriter', 'developer', 'strategist', 'account_manager',
        'project_manager', 'producer', 'admin', 'intern'
    )),
    title TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    hourly_rate_cents BIGINT,
    cost_rate_cents BIGINT,           -- internal cost for margin calculation
    target_billable_hours_weekly NUMERIC(5,1),
    target_utilisation_pct NUMERIC(5,1) DEFAULT 80.0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (agency_id, email)
);
CREATE INDEX idx_staff_agency ON staff(agency_id);
CREATE INDEX idx_staff_team ON staff(team_id);
CREATE INDEX idx_staff_role ON staff(agency_id, role);

CREATE TABLE skills (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    name TEXT NOT NULL,
    category TEXT CHECK (category IN (
        'design', 'development', 'strategy', 'writing', 'production',
        'motion', 'photography', 'video', 'ux', 'social', 'other'
    )),
    UNIQUE (agency_id, name)
);
CREATE INDEX idx_skills_agency ON skills(agency_id);

CREATE TABLE staff_skills (
    staff_id UUID NOT NULL REFERENCES staff(id) ON DELETE CASCADE,
    skill_id UUID NOT NULL REFERENCES skills(id) ON DELETE CASCADE,
    proficiency TEXT CHECK (proficiency IN ('beginner', 'intermediate', 'advanced', 'expert')) DEFAULT 'intermediate',
    PRIMARY KEY (staff_id, skill_id)
);
```

---

## Clients & CRM

```sql
CREATE TABLE clients (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    name TEXT NOT NULL,
    client_type TEXT CHECK (client_type IN ('brand', 'startup', 'agency', 'non_profit', 'government', 'individual', 'other')),
    industry TEXT,
    website TEXT,
    address JSONB,
    is_active BOOLEAN DEFAULT TRUE,
    portal_enabled BOOLEAN DEFAULT FALSE,
    account_manager_id UUID REFERENCES staff(id),
    health_score NUMERIC(5,2),          -- AI-computed client/retainer health
    health_score_updated_at TIMESTAMPTZ,
    tags TEXT[] DEFAULT '{}',
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_clients_agency ON clients(agency_id);
CREATE INDEX idx_clients_tags ON clients USING GIN (tags);
CREATE INDEX idx_clients_active ON clients(agency_id, is_active);

CREATE TABLE client_contacts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    client_id UUID NOT NULL REFERENCES clients(id),
    full_name TEXT NOT NULL,
    email TEXT,
    phone TEXT,
    role TEXT,                          -- e.g. 'marketing_director', 'cmo', 'brand_manager'
    is_primary BOOLEAN DEFAULT FALSE,
    is_approver BOOLEAN DEFAULT FALSE,  -- can approve deliverables
    is_portal_user BOOLEAN DEFAULT FALSE,
    portal_last_login_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_client_contacts_client ON client_contacts(client_id);

CREATE TABLE opportunities (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    client_id UUID REFERENCES clients(id),
    name TEXT NOT NULL,
    stage TEXT NOT NULL CHECK (stage IN (
        'lead', 'qualified', 'proposal_sent', 'negotiating', 'won', 'lost'
    )) DEFAULT 'lead',
    estimated_value_cents BIGINT,
    probability_pct INT CHECK (probability_pct BETWEEN 0 AND 100),
    expected_close_date DATE,
    assigned_to_id UUID REFERENCES staff(id),
    source TEXT,
    notes TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_opportunities_agency ON opportunities(agency_id);
CREATE INDEX idx_opportunities_stage ON opportunities(agency_id, stage);
```

---

## Projects & Phases

```sql
CREATE TABLE projects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    client_id UUID NOT NULL REFERENCES clients(id),
    opportunity_id UUID REFERENCES opportunities(id),
    retainer_id UUID REFERENCES retainers(id),
    project_number TEXT,
    name TEXT NOT NULL,
    description TEXT,
    status TEXT NOT NULL CHECK (status IN (
        'draft', 'briefed', 'scoping', 'approved', 'in_progress',
        'in_review', 'completed', 'on_hold', 'cancelled'
    )) DEFAULT 'draft',
    -- Budget and billing
    budget_type TEXT NOT NULL CHECK (budget_type IN (
        'fixed_price', 'time_and_materials', 'retainer', 'hybrid'
    )),
    budget_cents BIGINT,
    budget_hours NUMERIC(7,2),
    fee_cents BIGINT,                  -- agreed client fee (may differ from budget)
    currency TEXT DEFAULT 'USD',
    -- Profitability
    actual_cost_cents BIGINT DEFAULT 0,
    actual_revenue_cents BIGINT DEFAULT 0,
    margin_pct NUMERIC(5,2),
    ai_profitability_score NUMERIC(5,2),
    -- AI scope
    ai_estimated_hours NUMERIC(7,2),
    ai_estimated_fee_cents BIGINT,
    ai_scope_creep_risk NUMERIC(3,2),  -- 0.0-1.0
    -- Dates
    start_date DATE,
    due_date DATE,
    completed_at TIMESTAMPTZ,
    -- Assignments
    project_manager_id UUID REFERENCES staff(id),
    creative_director_id UUID REFERENCES staff(id),
    tags TEXT[] DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_projects_agency ON projects(agency_id);
CREATE INDEX idx_projects_client ON projects(client_id);
CREATE INDEX idx_projects_retainer ON projects(retainer_id);
CREATE INDEX idx_projects_status ON projects(agency_id, status);
CREATE INDEX idx_projects_tags ON projects USING GIN (tags);

CREATE TABLE project_phases (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id),
    name TEXT NOT NULL,
    phase_order INT NOT NULL,
    status TEXT NOT NULL CHECK (status IN ('not_started', 'in_progress', 'completed', 'skipped')) DEFAULT 'not_started',
    budget_cents BIGINT,
    budget_hours NUMERIC(7,2),
    start_date DATE,
    due_date DATE,
    completed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, phase_order)
);
CREATE INDEX idx_phases_project ON project_phases(project_id);
```

---

## Tasks & Resource Allocation

```sql
CREATE TABLE tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id),
    phase_id UUID REFERENCES project_phases(id),
    parent_task_id UUID REFERENCES tasks(id),
    name TEXT NOT NULL,
    description TEXT,
    status TEXT NOT NULL CHECK (status IN (
        'backlog', 'to_do', 'in_progress', 'in_review', 'blocked',
        'completed', 'cancelled'
    )) DEFAULT 'to_do',
    priority TEXT CHECK (priority IN ('low', 'medium', 'high', 'urgent')) DEFAULT 'medium',
    assigned_to_id UUID REFERENCES staff(id),
    estimated_hours NUMERIC(5,2),
    actual_hours NUMERIC(5,2) DEFAULT 0,
    is_billable BOOLEAN DEFAULT TRUE,
    is_client_visible BOOLEAN DEFAULT FALSE,
    start_date DATE,
    due_date DATE,
    completed_at TIMESTAMPTZ,
    sort_order INT DEFAULT 0,
    tags TEXT[] DEFAULT '{}',
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_tasks_project ON tasks(project_id);
CREATE INDEX idx_tasks_phase ON tasks(phase_id);
CREATE INDEX idx_tasks_assigned ON tasks(assigned_to_id, status);
CREATE INDEX idx_tasks_due ON tasks(due_date) WHERE status NOT IN ('completed', 'cancelled');
CREATE INDEX idx_tasks_parent ON tasks(parent_task_id);

CREATE TABLE resource_allocations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    staff_id UUID NOT NULL REFERENCES staff(id),
    project_id UUID NOT NULL REFERENCES projects(id),
    week_starting DATE NOT NULL,       -- Monday of the week
    allocated_hours NUMERIC(5,2) NOT NULL,
    role_on_project TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (staff_id, project_id, week_starting)
);
CREATE INDEX idx_allocations_staff ON resource_allocations(staff_id, week_starting);
CREATE INDEX idx_allocations_project ON resource_allocations(project_id);
```

---

## Briefs & Deliverables

```sql
CREATE TABLE briefs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id),
    client_contact_id UUID REFERENCES client_contacts(id),
    title TEXT NOT NULL,
    status TEXT NOT NULL CHECK (status IN ('draft', 'ai_extracted', 'confirmed', 'revised')) DEFAULT 'draft',
    source_type TEXT CHECK (source_type IN ('manual', 'email', 'document', 'pdf', 'portal')),
    -- Structured brief fields
    objective TEXT,
    target_audience TEXT,
    key_messages TEXT,
    deliverable_requirements TEXT,
    brand_guidelines_ref TEXT,
    budget_indication_cents BIGINT,
    timeline_notes TEXT,
    -- AI extraction
    ai_extracted BOOLEAN DEFAULT FALSE,
    ai_raw_input TEXT,                 -- original unstructured input
    ai_confidence NUMERIC(3,2),
    submitted_at TIMESTAMPTZ,
    confirmed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_briefs_project ON briefs(project_id);

CREATE TABLE deliverables (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id),
    phase_id UUID REFERENCES project_phases(id),
    brief_id UUID REFERENCES briefs(id),
    name TEXT NOT NULL,
    deliverable_type TEXT NOT NULL CHECK (deliverable_type IN (
        'logo', 'brand_identity', 'website', 'landing_page', 'social_post',
        'video', 'animation', 'print_ad', 'digital_ad', 'brochure',
        'packaging', 'presentation', 'illustration', 'photography',
        'copywriting', 'strategy_doc', 'other'
    )),
    format_spec TEXT,                  -- e.g. 'IAB 300x250', 'A4 print', '1920x1080 MP4'
    status TEXT NOT NULL CHECK (status IN (
        'not_started', 'in_progress', 'internal_review', 'client_review',
        'revision_requested', 'approved', 'delivered'
    )) DEFAULT 'not_started',
    current_version INT DEFAULT 0,
    max_revisions INT,
    revisions_used INT DEFAULT 0,
    assigned_to_id UUID REFERENCES staff(id),
    due_date DATE,
    delivered_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_deliverables_project ON deliverables(project_id);
CREATE INDEX idx_deliverables_status ON deliverables(status);

CREATE TABLE deliverable_versions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    deliverable_id UUID NOT NULL REFERENCES deliverables(id),
    version_number INT NOT NULL,
    file_path TEXT NOT NULL,
    file_size_bytes BIGINT,
    mime_type TEXT,
    thumbnail_path TEXT,
    notes TEXT,
    uploaded_by_id UUID REFERENCES staff(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (deliverable_id, version_number)
);
CREATE INDEX idx_versions_deliverable ON deliverable_versions(deliverable_id);
```

---

## Approvals

```sql
CREATE TABLE approvals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    deliverable_id UUID NOT NULL REFERENCES deliverables(id),
    deliverable_version_id UUID NOT NULL REFERENCES deliverable_versions(id),
    approver_type TEXT NOT NULL CHECK (approver_type IN ('internal', 'client')),
    approver_staff_id UUID REFERENCES staff(id),
    approver_contact_id UUID REFERENCES client_contacts(id),
    status TEXT NOT NULL CHECK (status IN (
        'pending', 'approved', 'revision_requested', 'rejected', 'expired'
    )) DEFAULT 'pending',
    requested_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    responded_at TIMESTAMPTZ,
    feedback TEXT,
    annotations JSONB,                 -- proofing markup coordinates
    -- Bottleneck analytics
    wait_hours NUMERIC(7,2),           -- computed: responded_at - requested_at
    reminder_count INT DEFAULT 0,
    last_reminder_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_approvals_deliverable ON approvals(deliverable_id);
CREATE INDEX idx_approvals_pending ON approvals(status) WHERE status = 'pending';
CREATE INDEX idx_approvals_approver_staff ON approvals(approver_staff_id);
CREATE INDEX idx_approvals_approver_contact ON approvals(approver_contact_id);
```

---

## Change Orders (Scope Creep)

```sql
CREATE TABLE change_orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id UUID NOT NULL REFERENCES projects(id),
    change_order_number INT NOT NULL,
    title TEXT NOT NULL,
    description TEXT,
    status TEXT NOT NULL CHECK (status IN (
        'draft', 'ai_detected', 'proposed', 'approved', 'rejected', 'withdrawn'
    )) DEFAULT 'draft',
    -- Scope change
    additional_hours NUMERIC(7,2),
    additional_fee_cents BIGINT,
    new_due_date DATE,
    -- AI scope creep detection
    ai_detected BOOLEAN DEFAULT FALSE,
    ai_detection_reason TEXT,
    ai_confidence NUMERIC(3,2),
    -- Approval
    proposed_by_id UUID REFERENCES staff(id),
    approved_by_contact_id UUID REFERENCES client_contacts(id),
    proposed_at TIMESTAMPTZ,
    approved_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (project_id, change_order_number)
);
CREATE INDEX idx_change_orders_project ON change_orders(project_id);
CREATE INDEX idx_change_orders_status ON change_orders(status);
```

---

## Time Tracking & Expenses

```sql
CREATE TABLE time_entries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    staff_id UUID NOT NULL REFERENCES staff(id),
    project_id UUID NOT NULL REFERENCES projects(id),
    task_id UUID REFERENCES tasks(id),
    date DATE NOT NULL,
    duration_minutes INT NOT NULL CHECK (duration_minutes > 0),
    description TEXT,
    is_billable BOOLEAN DEFAULT TRUE,
    rate_cents BIGINT,
    amount_cents BIGINT,
    source TEXT NOT NULL CHECK (source IN ('manual', 'timer', 'ai_passive', 'calendar_import')) DEFAULT 'manual',
    status TEXT NOT NULL CHECK (status IN ('draft', 'submitted', 'approved', 'invoiced', 'written_off')) DEFAULT 'draft',
    invoice_id UUID REFERENCES invoices(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_time_entries_agency_date ON time_entries(agency_id, date);
CREATE INDEX idx_time_entries_staff ON time_entries(staff_id, date);
CREATE INDEX idx_time_entries_project ON time_entries(project_id);
CREATE INDEX idx_time_entries_task ON time_entries(task_id);
CREATE INDEX idx_time_entries_status ON time_entries(agency_id, status);

CREATE TABLE expenses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    staff_id UUID NOT NULL REFERENCES staff(id),
    project_id UUID NOT NULL REFERENCES projects(id),
    date DATE NOT NULL,
    description TEXT NOT NULL,
    amount_cents BIGINT NOT NULL,
    category TEXT CHECK (category IN (
        'stock_photography', 'stock_video', 'printing', 'shipping',
        'media_buy', 'production', 'travel', 'software', 'freelancer', 'other'
    )),
    is_billable BOOLEAN DEFAULT TRUE,
    markup_pct NUMERIC(5,2) DEFAULT 0,  -- agency markup on pass-through costs
    receipt_path TEXT,
    status TEXT NOT NULL CHECK (status IN ('draft', 'approved', 'invoiced', 'written_off')) DEFAULT 'draft',
    invoice_id UUID REFERENCES invoices(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_expenses_project ON expenses(project_id);
CREATE INDEX idx_expenses_staff ON expenses(staff_id, date);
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
    -- AI health scoring
    health_score NUMERIC(5,2),
    churn_risk TEXT CHECK (churn_risk IN ('low', 'medium', 'high')),
    health_updated_at TIMESTAMPTZ,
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
    rollover_hours NUMERIC(7,2) DEFAULT 0,  -- from previous period
    total_available_hours NUMERIC(7,2),      -- allocated + rollover
    used_hours NUMERIC(7,2) DEFAULT 0,
    remaining_hours NUMERIC(7,2),
    allocated_fee_cents BIGINT,
    used_fee_cents BIGINT DEFAULT 0,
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

## Invoicing & Payments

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
    subtotal_cents BIGINT NOT NULL DEFAULT 0,
    tax_cents BIGINT DEFAULT 0,
    total_cents BIGINT NOT NULL DEFAULT 0,
    amount_paid_cents BIGINT DEFAULT 0,
    balance_due_cents BIGINT NOT NULL DEFAULT 0,
    currency TEXT DEFAULT 'USD',
    payment_terms_days INT DEFAULT 30,
    notes TEXT,
    sent_at TIMESTAMPTZ,
    paid_at TIMESTAMPTZ,
    stripe_invoice_id TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (agency_id, invoice_number)
);
CREATE INDEX idx_invoices_agency ON invoices(agency_id);
CREATE INDEX idx_invoices_client ON invoices(client_id);
CREATE INDEX idx_invoices_project ON invoices(project_id);
CREATE INDEX idx_invoices_status ON invoices(agency_id, status);

CREATE TABLE invoice_line_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id UUID NOT NULL REFERENCES invoices(id) ON DELETE CASCADE,
    description TEXT NOT NULL,
    line_type TEXT NOT NULL CHECK (line_type IN (
        'time', 'expense', 'milestone', 'retainer_fee', 'overage', 'adjustment', 'discount'
    )),
    time_entry_id UUID REFERENCES time_entries(id),
    expense_id UUID REFERENCES expenses(id),
    quantity NUMERIC(10,2) NOT NULL DEFAULT 1,
    rate_cents BIGINT,
    amount_cents BIGINT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_invoice_lines_invoice ON invoice_line_items(invoice_id);

CREATE TABLE payments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    invoice_id UUID NOT NULL REFERENCES invoices(id),
    amount_cents BIGINT NOT NULL,
    payment_method TEXT CHECK (payment_method IN ('ach', 'credit_card', 'wire', 'check', 'paypal', 'other')),
    payment_date DATE NOT NULL,
    reference_number TEXT,
    stripe_payment_id TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_payments_invoice ON payments(invoice_id);
```

---

## Documents & Audit

```sql
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agency_id UUID NOT NULL REFERENCES agencies(id),
    project_id UUID REFERENCES projects(id),
    client_id UUID REFERENCES clients(id),
    uploaded_by_id UUID REFERENCES staff(id),
    name TEXT NOT NULL,
    file_path TEXT NOT NULL,
    file_size_bytes BIGINT,
    mime_type TEXT,
    category TEXT CHECK (category IN (
        'brief', 'proposal', 'contract', 'brand_guidelines',
        'reference', 'internal', 'other'
    )),
    is_client_visible BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_documents_project ON documents(project_id);
CREATE INDEX idx_documents_client ON documents(client_id);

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

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Agency & Staff | 5 | agencies, teams, staff, skills, staff_skills |
| Clients & CRM | 3 | clients, client_contacts, opportunities |
| Projects & Phases | 2 | projects, project_phases |
| Tasks & Resources | 2 | tasks, resource_allocations |
| Briefs & Deliverables | 3 | briefs, deliverables, deliverable_versions |
| Approvals | 1 | approvals |
| Change Orders | 1 | change_orders |
| Time & Expenses | 2 | time_entries, expenses |
| Retainers | 2 | retainers, retainer_periods |
| Invoicing & Payments | 3 | invoices, invoice_line_items, payments |
| Documents & Audit | 2 | documents, audit_log (partitioned) |
| **Total** | **26** | |

---

## Key Design Decisions

1. **Retainers separated from projects** — a retainer represents an ongoing client commitment, not a single project. Multiple projects can draw from one retainer (`projects.retainer_id`). `retainer_periods` tracks monthly burn, rollover, and overage independently.

2. **Skills as a normalised junction table** — `staff_skills` with proficiency levels enables proper skills-based resource matching: "find all available designers with expert-level motion graphics skills" is a standard SQL query.

3. **Deliverables with version tracking** — creative work requires multiple rounds of revision. `deliverables` tracks the creative output; `deliverable_versions` tracks each file iteration. `max_revisions` and `revisions_used` enforce scope on revision rounds.

4. **Approvals as a separate table** — each approval request creates its own record with timing data (`wait_hours`, `reminder_count`), enabling bottleneck analytics: average approval turnaround by reviewer, percentage of approvals requiring reminders, etc.

5. **Change orders for scope creep** — when AI detects scope creep or a PM identifies out-of-scope work, a `change_order` formalises the scope change with additional hours/fees. The `ai_detected` flag and `ai_detection_reason` capture AI-initiated change orders.

6. **Dual rate tracking on staff** — `hourly_rate_cents` (billable rate) and `cost_rate_cents` (internal cost) on each staff member enable real-time margin calculation: project profit = sum of billed amounts - sum of (hours × cost_rate).

7. **Resource allocations by week** — `resource_allocations` tracks planned hours per staff per project per week, enabling utilisation dashboards and capacity planning without overcomplicating the task model.

8. **Briefs with AI extraction fields** — `briefs` stores both structured brief fields (objective, audience, messages) and the raw unstructured input. The `ai_extracted` flag and `ai_confidence` score tell the PM how the brief was created and how much to trust it.

9. **Expense markup for pass-through costs** — `expenses.markup_pct` supports the AAAA standard practice of applying agency markup to production costs, stock photography, and other pass-through expenses.

10. **Project profitability computed from relational data** — `projects.actual_cost_cents` and `projects.actual_revenue_cents` are updated as time entries and expenses are approved. `margin_pct` is recomputed in real time, enabling the profitability dashboard without JSONB aggregation.
