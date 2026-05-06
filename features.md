# Creative Agency Management — Feature & Functionality Survey

> Candidate #329 · Researched: 2026-05-03

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| Scoro | All-in-one PSA/agency management | Commercial SaaS (from $26/user/month) | https://www.scoro.com |
| Kantata (formerly Mavenlink/Kimble) | Enterprise PSA/agency management | Commercial SaaS (quote only) | https://www.kantata.com |
| Productive | Agency management & PSA | Commercial SaaS (from $9/user/month) | https://productive.io |
| Function Point | Creative agency management | Commercial SaaS (from $50/user/month) | https://functionpoint.com |
| Wrike | Creative project management | Commercial SaaS (from $10/user/month) | https://www.wrike.com |
| Bonsai | Freelancer/small agency client management | Commercial SaaS (from $25/month) | https://www.hellobonsai.com |
| Ravetree | All-in-one agency management | Commercial SaaS (from $29/user/month) | https://www.ravetree.com |
| Workamajig | All-in-one agency management | Commercial SaaS (quote) | https://www.workamajig.com |
| monday.com | Configurable work OS | Commercial SaaS (from $9/user/month) | https://monday.com |
| Net Net | AI-infused agency project management | Commercial SaaS | https://hellonetnet.com |

---

## Feature Analysis by Solution

### Scoro

**Core features**
- End-to-end project lifecycle management from quote to invoice
- Quoting and proposal generation with line-item pricing
- Time tracking with timesheet approval workflows
- Resource planning with utilisation dashboards
- Real-time project profitability and margin reporting
- CRM with pipeline management and client portal
- Automated invoicing tied to tracked time and project milestones
- Custom KPI dashboards for billable utilisation and revenue targets
- Retainer tracking and recurring billing management
- Multi-currency and multi-entity financial management

**Differentiating features**
- ELI AI Assistant (2026) — conversational interface over projects, tasks, and reports
- Unified quote-to-cash flow eliminating the need for separate accounting tools
- Granular "cost per project" and margin visibility updated in real time

**UX patterns**
- Dashboard-first with highly configurable widgets
- Kanban, list, and Gantt project views
- Progressive disclosure of financial data behind project cards
- Onboarding wizard for initial configuration but steeper curve for advanced setup

**Integration points**
- Native QuickBooks and Xero accounting integration
- REST API (v2) at https://api.scoro.com/api/v2 with JSON request/response
- Zapier and Pipedream connectors
- Google Workspace, Outlook, Slack

**Known gaps**
- Configuration complexity can be high for smaller agencies
- Creative-specific proofing and visual markup not native
- Mobile experience weaker than desktop

**Licence / IP notes**
- Proprietary commercial SaaS; no open-source components documented

---

### Kantata

**Core features**
- Resource planning with workload balancing and skills-based allocation
- Real-time margin and profitability tracking at project and portfolio level
- Gantt charts, task management, and milestone tracking
- Financial forecasting across active pipeline
- Team collaboration with shared documents and real-time updates
- Client and project portfolio management
- Automated pricing and budget calculations
- Time and expense tracking with approval workflows
- Revenue recognition and billing automation
- 1,200+ prebuilt connectors via integration layer

**Differentiating features**
- Kantata Expertise Engine — AI Services Language Model for scoping, pricing, and risk prediction
- Resourcing Agent — AI agent that detects overallocations and auto-adjusts resource assignments
- Enterprise-grade forecasting across entire project pipeline

**UX patterns**
- Feature-rich, complex interface designed for operations managers
- Role-specific views (resource manager, project manager, finance)
- Onboarding is multi-week; suited to agencies with dedicated ops teams

**Integration points**
- REST API with OAuth2 authentication; OpenAPI spec available at https://developer.kantata.com
- Native Salesforce, NetSuite, HubSpot, Workday, Sage Intacct, Microsoft Dynamics 365
- Google Workspace, Jira, Slack integrations
- 1,200+ connectors via Celigo and Boomi

**Known gaps**
- Expensive for small and mid-size agencies
- Steep configuration and implementation effort
- Creative-specific deliverable review and visual proofing not native

**Licence / IP notes**
- Proprietary commercial SaaS; AI models are proprietary ("Services Language Model")

---

### Productive

**Core features**
- Project and task management with multiple views (board, list, timeline)
- Multi-type budgeting: fixed-price, time & materials, recurring, and hybrid
- Time tracking via timer, manual entry, and resource planning suggestions
- Resource planning with capacity and utilisation views
- Profitability reporting with real-time budget burn
- Invoicing with Xero and QuickBooks integration
- CRM for sales pipeline management
- Expense management and time off tracking
- Custom reports and dashboards
- Billable time approval workflows

**Differentiating features**
- Budget type flexibility — hybrid budgets accommodate mixed billing arrangements in a single project
- Advanced forecasting with overhead cost calculations (Ultimate plan)
- HubSpot integration for CRM-to-project handoff

**UX patterns**
- Modern, clean UI with progressive feature disclosure by plan tier
- Onboarding guided with templates for common agency workflows
- Multiple project views accessible per user preference

**Integration points**
- JSON:API-compliant REST API at https://api.productive.io/api/v2
- Developer documentation at https://developer.productive.io
- Personal access token authentication; rate limit 100 requests per 10 seconds
- Native Xero, QuickBooks, HubSpot integrations; Zapier available

**Known gaps**
- Approval workflow depth is limited compared to enterprise tools
- Creative proofing and asset management not native
- Advanced resource planning behind higher-cost plans

**Licence / IP notes**
- Proprietary commercial SaaS; open API documented publicly

---

### Function Point

**Core features**
- Agency-purpose-built project management with job and task setup
- Integrated time tracking with custom rate cards and billability preferences
- Detailed project estimates and scoping tools
- Financial reporting with budget vs. actuals comparison
- CRM for client and contact management
- Invoicing with automated billing linked to tracked time
- Native QuickBooks integration for accounting sync
- Project templates for common creative deliverable types
- Resource scheduling and staff capacity planning
- Reporting dashboards for project profitability

**Differentiating features**
- Deep agency-specific workflow (brief → estimate → job → invoice)
- Boutique/Studio/Large Studio tiered pricing designed for agency team sizes
- Specialised for creative agencies rather than adapted from generic PM tools

**UX patterns**
- Clear navigation between client, job, and financial views
- Compared to competitors, considered user-friendly despite breadth of features
- Dated visual design but functional for agency ops workflows

**Integration points**
- REST API documented; limited third-party SDK availability
- QuickBooks native sync; Zapier available
- API documentation available via Function Point developer portal

**Known gaps**
- Capped at 49 users on standard plans; custom plans required for scale
- Task management and CMS features considered limited by users
- Financial reporting flexibility below enterprise alternatives
- Dated UI compared to modern alternatives like Productive

**Licence / IP notes**
- Proprietary commercial SaaS

---

### Wrike

**Core features**
- Highly flexible project and task management (boards, Gantt, tables, calendars)
- Creative proofing with visual markup for images, PDFs, HTML, and motion graphics
- Approval-based reporting with approval duration analytics
- Digital asset management (DAM) integration via Cloud Content Connector
- Automated approval routing with trigger-based workflow automations
- Client guest access for reviews and approvals directly within tasks
- Custom forms for creative request intake and brief capture
- Cross-project portfolio dashboards
- Version history and file commenting
- 400+ app integrations

**Differentiating features**
- Best-in-class in-platform creative proofing with multi-format support
- Approval-stage tracking showing pending/completed approvals with duration analytics
- DAM integrations (MediaValet, Tenovos) with Adobe Creative Cloud connector

**UX patterns**
- Highly configurable; complexity can be a barrier for small teams
- Space/project/task hierarchy that can model agency client/campaign/deliverable structures
- Guest portal for external client review without full account access

**Integration points**
- REST API v4 with OAuth 2.0 authentication at https://developers.wrike.com
- Webhooks for folder, account, and space-level event notifications with granular event filtering
- Adobe Creative Cloud, Slack, Microsoft Teams, Google Workspace, Salesforce
- DAM connectors: MediaValet, Tenovos

**Known gaps**
- No native financial management (time tracking, invoicing, margins) — requires separate tools
- Not agency-finance-specific; used broadly across industries
- Can be over-engineered for small creative teams

**Licence / IP notes**
- Proprietary commercial SaaS

---

### Bonsai

**Core features**
- Proposal and quote generation with customisable templates
- E-signature contract management
- Client portal with secure branded document sharing (no client account required)
- Invoicing with recurring billing and automatic payment reminders
- Multi-currency billing
- Time tracking linked to project budgets
- Project management with basic task views
- Integrated payment processing (Stripe, PayPal)
- Expense tracking
- Basic CRM for client records

**Differentiating features**
- Frictionless client portal — clients access documents without creating an account
- Complete proposal-to-payment workflow in a single tool focused on client experience
- Strong contract template library with editable clauses and e-signature

**UX patterns**
- Simple, consumer-friendly UI designed for solo operators and small teams
- Linear workflow from proposal to contract to invoice reduces training overhead
- Branded client portal experience emphasises professionalism for small agencies

**Integration points**
- Stripe and PayPal payment processing
- Zapier available for custom automations
- Limited formal API documentation for developers

**Known gaps**
- Limited user permissions and team collaboration features
- Not suited to multi-person resource planning or utilisation tracking
- No native approval workflows for creative deliverables
- Payment processing delays reported by users

**Licence / IP notes**
- Proprietary commercial SaaS

---

### Ravetree

**Core features**
- Project management with Gantt, Kanban, and list views
- CRM with client and contact management
- Resource planning with workload and capacity views
- Time tracking and billing
- Real-time financial reporting and project margin tracking
- Budget management with real-time profitability updates
- Skills-based resource matching
- Document management with version control
- Client portal for deliverable review
- Custom dashboards and reporting

**Differentiating features**
- Breadth of coverage at mid-market pricing — CRM + project + resource + finance in one tool
- Real-time project profitability tracking that updates as resources are booked
- Positioned as a simpler alternative to Kantata for mid-size agencies

**UX patterns**
- All-in-one interface with module switching between CRM, projects, and resources
- Smaller user community but positive reviews for ease of implementation vs. enterprise alternatives

**Integration points**
- REST API available; documentation at Ravetree developer resources
- Zapier, Slack, Google Workspace integrations
- QuickBooks and Xero financial integrations

**Known gaps**
- Smaller install base than major competitors; fewer third-party integrations
- Advanced resource planning less sophisticated than Kantata
- Creative proofing and visual markup not native

**Licence / IP notes**
- Proprietary commercial SaaS

---

### Workamajig

**Core features**
- Full agency lifecycle: CRM → intake → project → time tracking → invoicing
- Custom intake forms and creative request management
- Task management with advanced staff scheduling and estimate builders
- Real-time project monitoring with Gantt charts
- Integrated accounting module communicating with project data
- Automated cost estimation during project planning
- Budget monitoring with overrun alerts
- Client billing from tracked time and project data
- Team collaboration: file sharing, commenting, annotations, version history
- Financial reporting and profitability dashboards

**Differentiating features**
- 30+ years of creative agency-specific development; deep domain expertise
- Fully integrated accounting (not just an integration) means financials and project data share the same data model
- Custom project intake forms designed for agency creative request workflows

**UX patterns**
- Dense, feature-rich interface reflecting decades of agency requirements
- Separate views for project managers, traffic managers, and finance
- Steeper learning curve; suited to agencies with dedicated operations staff

**Integration points**
- REST API with token authentication; documentation at Workamajig support portal
- Plaid for company credit card tracking
- Exchange 365 and Google Calendar for personal calendar sync
- SSO for enterprise organisations
- Zapier integration available

**Known gaps**
- Visual design is dated relative to modern SaaS alternatives
- UI complexity can slow adoption for smaller teams
- Creative proofing and visual markup tools limited

**Licence / IP notes**
- Proprietary commercial SaaS

---

### monday.com

**Core features**
- Highly configurable work boards, views (Kanban, Gantt, timeline, map, calendar), and automations
- Creative request intake via customisable forms
- Workflow automation builder with 200+ platform integrations
- Portfolio-level dashboards for cross-project visibility
- AI features: brief automation, summarisation, sentiment analysis, content generation
- Creative production templates for intake-to-approval workflows
- Cross-team resource management for enterprise accounts
- Guest access for external client collaboration
- Adobe Creative Cloud integration
- Docs and wikis for project context

**Differentiating features**
- Extreme configurability enables agencies to model any workflow without code
- AI Blocks with prebuilt AI actions (categorise, summarise, detect sentiment, translate, generate)
- Fortune 250 adoption; scales from small teams to enterprise

**UX patterns**
- Visual board-centric UI with drag-and-drop configuration
- Shallow onboarding learning curve; template library for fast setup
- Complexity emerges when customising automations and cross-board formulas

**Integration points**
- GraphQL API at https://api.monday.com/v2; developer docs at https://developer.monday.com
- Webhooks for board and item-level event notifications
- 200+ native integrations including Salesforce, HubSpot, Slack, Adobe Creative Cloud, Jira
- SDKs and apps ecosystem via monday.com Marketplace

**Known gaps**
- No native financial management; time tracking, invoicing, and margin visibility require separate tools or paid add-ons
- Not designed specifically for agency billing, retainer tracking, or project profitability
- Complexity in advanced automation configuration

**Licence / IP notes**
- Proprietary commercial SaaS; publicly listed company (MNDY)

---

### Net Net

**Core features**
- Project, retainer, and task management with effort and timeline tracking
- AI-infused project management (version 2 launching July 2026)
- Retainer burn tracking per client
- Time tracking linked to retainer and project budgets
- Agency-specific task management for creative deliverables

**Differentiating features**
- Built specifically for creative and technical agencies with AI natively integrated
- Retainer-first design tracking every retainer alongside project work

**UX patterns**
- Smaller, focused product with agency-oriented onboarding

**Integration points**
- Limited public API documentation available at time of research

**Known gaps**
- Smaller product with limited ecosystem vs. major players
- Version 2 features not yet fully available for evaluation

**Licence / IP notes**
- Proprietary commercial SaaS

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Project and task management with Kanban, list, and Gantt views
- Time tracking (timer and manual entry) linked to project budgets
- Invoicing and billing tied to tracked time or milestone completion
- Client portal for sharing documents, contracts, and deliverable status
- Basic resource scheduling and capacity views
- CRM or contact management for clients and prospects
- Custom reporting and dashboards
- Integrations with accounting tools (QuickBooks, Xero)

### Differentiating Features
- Real-time project profitability and margin tracking updated on resource booking
- Hybrid budget types accommodating fixed-price, T&M, and retainer within one project
- Creative proofing with visual markup directly on deliverables (images, PDFs, video)
- Approval workflow analytics (pending, completed, duration by reviewer)
- AI-powered resource matching based on skills, availability, and past project performance
- Dedicated agency AI engines for scoping, pricing, and risk prediction (Kantata)
- Fully integrated accounting (not just integration) sharing the same data model as projects

### Underserved Areas / Opportunities
- **Automated scope creep detection**: No tool proactively surfaces change order opportunities before margin is fully eroded; tools offer budget alerts but not predictive scope creep analysis
- **AI-generated project estimates from brief**: Most tools require manual scoping; no tool fully auto-generates a fee estimate by analysing historical comparable projects
- **Structured creative brief extraction**: Unstructured client emails and documents must still be manually transcribed into project management tools
- **Intelligent approval routing**: Monitoring review cycle bottlenecks and drafting follow-up communication is a manual activity across all tools reviewed
- **Cross-tool fragmentation**: Most agencies still use two to three tools (PM + time tracking + invoicing); no open-source alternative exists to consolidate this at lower total cost
- **AI-assisted retainer health scoring**: Tools track retainer burn but none proactively score retainer health or flag at-risk retainers before client churn occurs

### AI-Augmentation Candidates
- Scope estimation from historical project data and deliverable type
- Creative brief parsing from unstructured inputs (email, PDF, voice)
- Resource recommendation based on availability, skills, and project-type fit
- Approval bottleneck detection and automated follow-up drafting
- Predictive scope creep alerting with automated change order generation
- Retainer health scoring and proactive churn risk signals

---

## Legal & IP Summary

All tools surveyed are proprietary commercial SaaS products. No open-source agency management platforms of comparable depth were identified. Kantata's "Services Language Model" and "Expertise Engine" are described as proprietary AI models, suggesting potential trade secret or patent protection around their scoping and forecasting algorithms. monday.com is publicly listed and its platform features are documented publicly. No specific patents were identified for other tools, though feature concepts like approval-based reporting and AI resource matching may be subject to IP claims. No features identified in this survey are known to be covered by published patents; however, an AI-native open-source implementation should independently develop its own algorithms rather than reverse-engineering proprietary models.

---

## Recommended Feature Scope

**Must-have (MVP)**
- Project and task management with Kanban, list, and Gantt views
- Time tracking (timer + manual) linked to project budgets and billable rates
- Budget management supporting fixed-price, T&M, and retainer types
- Invoicing tied to tracked time and project milestones
- Client portal for brief intake, deliverable sharing, and approval capture
- Real-time project margin and profitability reporting

**Should-have (v1.1)**
- AI-assisted scope estimation from historical project data
- Creative brief extraction from unstructured inputs (email, document, PDF)
- Predictive scope creep detection with change order prompts
- Resource planning with utilisation dashboard and skills-based matching
- Approval workflow with bottleneck analytics and automated follow-up drafting
- CRM for client pipeline and contact management

**Nice-to-have (backlog)**
- Creative proofing with in-platform visual markup and annotation
- Retainer health scoring with AI-generated churn risk signals
- MCP server exposing project, resource, and financial data to AI agents
- Advanced portfolio-level forecasting across multiple client retainers
- Multi-entity and multi-currency financial management
