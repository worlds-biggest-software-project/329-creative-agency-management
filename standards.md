# Standards & API Reference

> Project: Creative Agency Management · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

**ISO 21502:2020 — Guidance on Project Management**
- URL: https://www.iso.org/standard/74947.html
- Provides practice-level guidance for managing projects across any industry, covering lifecycle phases, scope, schedule, cost, risk, quality, resources, procurement, stakeholder communication, and change control. Delivery-agnostic (agile, waterfall, hybrid), making it directly applicable to creative agency project workflows.

**ISO 21500:2021 — Project, Programme and Portfolio Management: Context and Concepts**
- URL: https://www.iso.org/standard/75704.html
- Foundational concepts and terminology for project, programme, and portfolio management. Relevant for structuring the data model around projects, clients, and portfolios in an agency management tool.

**ISO 21504:2015 — Portfolio Management Guidance**
- URL: https://www.iso.org/standard/56567.html
- Guidance for managing a collection of projects as a portfolio, directly applicable to agencies managing multiple client accounts and campaigns simultaneously with shared resources.

**ISO 9001:2015 — Quality Management Systems**
- URL: https://www.iso.org/standard/62085.html
- Quality management standard adopted by larger creative agencies seeking enterprise client certification. Agency workflow software must support process documentation and audit trails to facilitate ISO 9001 compliance.

**ISO/IEC 27001:2022 — Information Security Management Systems**
- URL: https://www.iso.org/standard/27001
- Defines requirements for establishing and managing an information security management system. Relevant for agencies storing client brand assets, campaign materials, contracts, and financial data — particularly enterprise clients requiring security certification.

---

### W3C & IETF Standards

**RFC 5545 — Internet Calendaring and Scheduling Core Object Specification (iCalendar)**
- URL: https://datatracker.ietf.org/doc/html/rfc5545
- Defines the iCalendar format for representing events, to-dos, and free/busy time. Relevant for scheduling integrations, deadline management, and calendar sync features within an agency management tool.

**RFC 6638 — Scheduling Extensions to CalDAV**
- URL: https://datatracker.ietf.org/doc/html/rfc6638
- Extends CalDAV with scheduling operations for collaborative calendaring. Applicable to multi-user resource scheduling and deadline management features.

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- The foundational standard for delegated authorisation, used by all major agency management tool APIs (Kantata, Wrike, Scoro variants). Required for secure third-party integrations and SSO support.

**RFC 7519 — JSON Web Tokens (JWT)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- Defines compact, URL-safe claims representation for OAuth 2.0 access tokens. Standard for stateless API authentication in modern SaaS integrations.

**RFC 7231 — HTTP/1.1 Semantics and Content**
- URL: https://datatracker.ietf.org/doc/html/rfc7231
- Core HTTP semantics underpinning REST API design. Relevant for ensuring correct HTTP verb semantics (GET, POST, PUT, PATCH, DELETE) in a public API.

**RFC 8288 — Web Linking**
- URL: https://datatracker.ietf.org/doc/html/rfc8288
- Defines link relations and Link headers for RESTful APIs. Relevant for hypermedia-driven navigation of project, task, and resource API resources.

---

### Data Model & API Specifications

**OpenAPI Specification 3.1**
- URL: https://www.openapis.org/
- The industry-standard format for documenting and designing REST APIs. Enterprise teams in 2026 expect OpenAPI specifications as deliverables alongside working API code. Both Kantata and Productive publish OpenAPI-compatible specifications. Any agency management platform API should ship with a machine-readable OpenAPI 3.1 document.

**JSON:API v1.1**
- URL: https://jsonapi.org/format/
- A specification for building APIs in JSON that eliminates debates about response formatting through shared conventions. Productive's API implements JSON:API (media type `application/vnd.api+json`), making it a relevant reference for data model design — particularly around resource relationships (projects, tasks, users, budgets).

**JSON Schema (Draft 2020-12)**
- URL: https://json-schema.org/
- Standard for validating and documenting JSON document structure. Relevant for defining the schema of project, task, invoice, time-entry, and brief data objects exchanged through the API.

**Model Context Protocol (MCP) — November 2025 Specification**
- URL: https://modelcontextprotocol.io/specification/2025-11-25
- An open protocol (now governed by the Linux Foundation's Agentic AI Foundation) enabling AI assistants to connect to external tools and data sources. With 30% of enterprise SaaS vendors expected to publish MCP servers in 2026, a creative agency management platform should expose an MCP server providing read/write access to projects, tasks, time entries, and client data for AI agent workflows.

---

### Security & Authentication Standards

**OAuth 2.0 (RFC 6749) — Authorisation Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- Required for all third-party integrations and for the public API. Short-lived tokens (not long-lived API keys) are the baseline security posture for enterprise SaaS in 2026.

**OpenID Connect 1.0**
- URL: https://openid.net/connect/
- Identity layer on top of OAuth 2.0 enabling SSO and federated identity. Required for enterprise agency clients demanding SSO through their identity providers (Okta, Azure AD, Google Workspace).

**OWASP Top Ten (2021 edition)**
- URL: https://owasp.org/www-project-top-ten/
- Industry reference for web application security risks. Relevant for a SaaS platform handling client financial data, contracts, and brand assets — injection, broken access control, and cryptographic failures are the highest-priority risks in this context.

**SOC 2 Type II (AICPA Trust Services Criteria)**
- URL: https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2
- Voluntary but expected compliance standard for SaaS platforms targeting enterprise clients. Covers security, availability, processing integrity, confidentiality, and privacy. Required for agency tools used by enterprise brand clients with procurement security requirements.

**GDPR (EU Regulation 2016/679)**
- URL: https://gdpr.eu/
- Applies to agencies (and their software vendors) handling personal data of EU residents, covering client contact data, employee records, and audience data in campaign materials. Software must support data subject access requests, right to erasure, and data portability.

**CCPA (California Consumer Privacy Act)**
- URL: https://oag.ca.gov/privacy/ccpa
- US state privacy regulation applicable to California residents' data. Overlaps with GDPR in most practical implementations; relevant for agencies serving US clients or storing US audience data.

---

### Domain-Specific Standards

**AAAA (American Association of Advertising Agencies) Billing Standards**
- URL: https://www.aaaa.org/
- Industry guidance covering retainer structures, project fee estimation, and production cost pass-throughs. An agency management platform's billing and retainer modules should accommodate AAAA-standard billing arrangements to be credible with US advertising agency buyers.

**IAB Digital Advertising Standards — Ad Unit Portfolio**
- URL: https://www.iab.com/guidelines/iab-new-ad-portfolio/
- Defines standard digital ad formats and delivery specifications. Relevant for deliverable management within an agency tool: a creative management platform should be capable of tracking IAB-standard ad format deliverables as structured output types.

---

## Similar Products — Developer Documentation & APIs

### Scoro

- **Description:** All-in-one PSA and agency management platform covering project management, quoting, time tracking, resource planning, and invoicing.
- **API Documentation:** https://api.scoro.com/api/v2 (official); https://support.scoro.com/hc/en-us/articles/12805005214477 (help article)
- **SDKs/Libraries:** Go SDK (https://pkg.go.dev/github.com/packform/go-scoro); Python via dltHub; Postman collection (https://www.postman.com/scoro-api)
- **Developer Guide:** https://support.scoro.com/hc/en-us/articles/12805005214477-API-Application-Programming-Interface
- **Standards:** REST/JSON; API base URL `https://{subdomain}.scoro.com/api/v2`
- **Authentication:** API key or user token passed in the JSON request body

---

### Kantata

- **Description:** Enterprise PSA platform for professional services and creative agencies with AI-powered resource planning, forecasting, and margin management.
- **API Documentation:** https://developer.kantata.com
- **SDKs/Libraries:** Python via dltHub; GitHub organisation at https://github.com/mavenlink (107 repositories)
- **Developer Guide:** https://knowledge.kantata.com/hc/en-us/categories/202807888-API-Docs
- **Standards:** REST/JSON; OpenAPI specification available for download from developer portal
- **Authentication:** OAuth 2.0 tokens

---

### Productive

- **Description:** Agency management and PSA platform with project management, multi-type budgeting, time tracking, resource planning, and invoicing.
- **API Documentation:** https://developer.productive.io/reference
- **SDKs/Libraries:** JavaScript client (https://github.com/BenEdgeContra/productive-client); PHP SDK (https://github.com/brandlabs/productiveio)
- **Developer Guide:** https://developer.productive.io/integrations.html; FAQ at https://developer.productive.io/faq.html
- **Standards:** JSON:API v1.1 (`application/vnd.api+json`); REST
- **Authentication:** Personal access token via `X-Auth-Token` header; rate limit 100 requests/10 seconds

---

### Wrike

- **Description:** Creative project management platform with best-in-class proofing, approval workflows, and digital asset management integrations.
- **API Documentation:** https://developers.wrike.com/
- **SDKs/Libraries:** .NET SDK (https://github.com/staviloglu/Taviloglu.Wrike.ApiClient); Zapier, Make, Pipedream integrations
- **Developer Guide:** https://developers.wrike.com/overview/
- **Standards:** REST API v4; JSON responses; webhooks for folder/account/space events with granular event filtering
- **Authentication:** OAuth 2.0; every API request must include `Authorization` header with access token

---

### Workamajig

- **Description:** Agency management platform with 30+ years of creative agency domain expertise, integrating CRM, project management, time tracking, and accounting.
- **API Documentation:** https://support.workamajig.com/hc/en-us/sections/360003613852-API-Info
- **SDKs/Libraries:** Zapier integration; no official SDK
- **Developer Guide:** https://support.workamajig.com/hc/en-us/articles/360023007451-API-Overview
- **Standards:** REST; token-based authentication
- **Authentication:** API access token + user token

---

### monday.com

- **Description:** Highly configurable Work OS used by creative agencies for project tracking, workflow automation, and AI-powered content operations.
- **API Documentation:** https://developer.monday.com/api-reference/
- **SDKs/Libraries:** Official SDKs for JavaScript and Python; Marketplace apps ecosystem; Make, Zapier, and Pipedream connectors
- **Developer Guide:** https://developer.monday.com/api-reference/docs/introduction-to-graphql
- **Standards:** GraphQL API at `https://api.monday.com/v2`; webhooks for board and item-level events
- **Authentication:** API token via `Authorization` header; OAuth 2.0 for Marketplace apps

---

### Function Point

- **Description:** Creative agency management platform purpose-built for advertising and design agencies covering project, time, financial, and client management.
- **API Documentation:** https://apitracker.io/a/function-point (third-party tracker; limited official developer docs)
- **SDKs/Libraries:** Zapier available; no official SDK
- **Developer Guide:** Limited public developer documentation; integrations primarily via Zapier
- **Standards:** REST
- **Authentication:** Token-based

---

## Notes

1. **Open-source gap**: No open-source agency management platform of comparable depth to Scoro, Kantata, or Productive was identified in this research. This represents a clear opportunity for an AI-native open-source alternative.

2. **MCP adoption**: The Model Context Protocol is expected to see rapid adoption in 2026, with 30% of enterprise SaaS vendors publishing MCP servers. An AI-native agency platform should include an MCP server as a first-class deliverable to integrate with emerging AI agent workflows.

3. **GraphQL vs REST**: monday.com's use of GraphQL is the exception; all other major agency platforms use REST with JSON. OpenAPI 3.1 is the expected documentation format.

4. **JSON:API**: Productive's use of the JSON:API specification (v1.1) is notable — it provides a standardised response format that reduces client-side implementation effort. Worth considering as the API response format for a new platform.

5. **IAB standards**: The IAB ad format standards are not yet modelled as structured deliverable types in any agency platform reviewed. This is a potential data model opportunity for a creative-first platform.
