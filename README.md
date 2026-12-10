# Naukri HR AI Platform

**A WhatsApp-first AI recruitment workspace for businesses and hiring teams.**

Naukri HR AI helps a business start recruiting through WhatsApp without building a chatbot from scratch. A business owner or HR administrator connects a WhatsApp Business number, chooses a ready-made recruitment template, makes a small set of changes to the conversation flow, and starts receiving candidate enquiries and applications. Every interaction is recorded against a candidate and is visible in the Admin Dashboard.

> **Product promise:** Connect WhatsApp. Choose a hiring template. Publish a simple flow. Manage every candidate from one dashboard.

## 1. What the product does

The platform has two sides:

- **Candidate experience:** Candidates talk to the business through WhatsApp. The assistant answers approved job-related questions, collects application details, and guides the candidate through the next step.
- **Business experience:** HR users configure the WhatsApp assistant, manage jobs and templates, review conversations, and track candidates from the Admin Dashboard.

This is a focused recruitment product—not a generic chatbot builder or a full enterprise HRMS.

## 2. The 5-minute setup experience

1. **Create a business account** — register the company and the first administrator.
2. **Connect WhatsApp** — use Meta WhatsApp Embedded Signup to authorize a WhatsApp Business Account and select a phone number.
3. **Choose a template** — start with one of the five recruitment templates.
4. **Configure the flow** — edit the welcome message, questions, required fields, and hand-off destination in a simple visual flow editor.
5. **Publish and test** — send a test message, verify the webhook, and activate the assistant.

The interface should make this feel like one-click connection. Actual activation still depends on Meta authorization, eligible WhatsApp Business assets, permissions, and any required Meta review.

## 3. Ready-made recruitment templates

| Template | Purpose | Typical information collected |
|---|---|---|
| Job Application | Accept applications for an open role | Name, location, experience, skills, resume |
| Candidate Screening | Ask role-specific screening questions | Notice period, salary expectation, qualification, eligibility |
| Interview Scheduling | Coordinate an interview | Preferred date/time, interview mode, availability |
| Application Status | Answer candidate status questions | Application reference or verified phone number |
| Job Alerts | Collect preferences and share relevant openings | Preferred role, location, experience, alert consent |

Templates are starting points. HR can edit wording, fields, and next steps. WhatsApp message templates that require Meta approval must be submitted and approved through Meta before they can be used outside the customer-service window.

## 4. Simple conversation flow builder

The flow builder is intentionally small and understandable. It is not a complex low-code automation studio.

Supported node types:

- **Welcome / Message** — greet the candidate and explain the purpose.
- **Ask a question** — ask for text, phone, date, choice, or confirmation.
- **Capture a field** — save the answer to a candidate/application field.
- **Condition** — branch on a simple answer or eligibility rule.
- **Show options** — present a small set of choices.
- **Create / Update application** — create or update the candidate's application.
- **Assign to HR** — hand the conversation to a recruiter or HR queue.
- **End** — close the flow politely.

A business selects a template, edits the messages and questions, connects the steps, previews the conversation, and publishes a version. Published versions are immutable so existing conversations do not unexpectedly change.

## 5. Candidate journey

```mermaid
flowchart TD
    A[Candidate sends WhatsApp message] --> B[Webhook receives message]
    B --> C[Resolve business and WhatsApp number]
    C --> D[Find or create candidate]
    D --> E[Load active template and flow version]
    E --> F[Ask question / collect answer]
    F --> G{Flow complete?}
    G -- No --> F
    G -- Yes --> H[Create or update application]
    H --> I[Notify HR / assign recruiter]
    I --> J[Candidate and conversation visible in Admin]
```

## 6. Admin Dashboard

The dashboard is the business's control centre.

| Area | What the HR team can see or do |
|---|---|
| Overview | New candidates, active jobs, applications by stage, unread conversations |
| WhatsApp | Connection status, business account, phone number, webhook health, reconnect action |
| Jobs | Create, edit, publish, pause, and close job openings |
| Templates | Browse the five templates, customize, duplicate, and activate |
| Flow Builder | Edit questions, fields, branches, hand-off, preview, publish |
| Candidates | Search, filter, view profile, resume, skills, source, and application history |
| Applications | Track Applied → Screening → Shortlisted → Interview → Selected / Rejected |
| Inbox | Read conversations, reply, assign, add internal notes, and hand off to a human |
| Team | Invite administrators, HR managers, and recruiters; assign role-based access |
| Settings | Company profile, notification preferences, data retention, and integrations |

### Candidate detail page

Each candidate has one consolidated record:

- Contact details and consent/preferences
- Resume file and parsed profile fields (when parsing is enabled)
- Skills, experience, education, location, and notice period
- Jobs applied for and current application stages
- WhatsApp conversation timeline and message delivery status
- Screening answers and interview schedule
- Recruiter owner, internal notes, tags, and activity history

Do not expose one company's candidate records to another company. Every tenant-owned record must be scoped by the authenticated tenant.

## 7. Roles and permissions

- **Platform Admin:** manages the SaaS platform, tenant accounts, platform configuration, and operational health.
- **Business Owner:** owns one business workspace, WhatsApp connection, billing/settings, and team access.
- **HR Admin:** manages jobs, templates, flows, candidates, and team assignments.
- **Recruiter:** works with assigned jobs, candidates, applications, and conversations.
- **Viewer (optional):** read-only access to permitted hiring data.

A user can belong to more than one business in the future. Authorization must check both the user's role and their membership in the current tenant.

## 8. Proposed architecture

The initial implementation should be a **modular monolith**: one deployable API with clear modules and boundaries. This keeps the first release understandable and avoids premature microservices. Background jobs handle webhook processing, notifications, resume parsing, and retries.

```mermaid
flowchart TB
    C[Candidate on WhatsApp] --> META[Meta WhatsApp Cloud API]
    META --> WH[Webhook endpoint]
    HR[HR / Recruiter Web App] --> API[ASP.NET Core API]
    WH --> API
    API --> AUTH[Identity & Tenant Access]
    API --> JOBS[Jobs & Applications]
    API --> FLOW[Template & Flow Runtime]
    API --> CAND[Candidate & Conversation]
    API --> WA[WhatsApp Integration]
    API --> ADMIN[Admin Workspace]
    AUTH --> DB[(PostgreSQL)]
    JOBS --> DB
    FLOW --> DB
    CAND --> DB
    WA --> DB
    ADMIN --> DB
    API --> REDIS[(Redis - cache / queue)]
    API --> OBJ[(Object Storage - resumes)]
    REDIS --> WORKER[Background Worker]
    WORKER --> META
    WORKER --> OBJ
```

### Recommended technology baseline

| Layer | Recommendation | Responsibility |
|---|---|---|
| Admin web app | React + TypeScript | Business setup, flow editor, inbox, candidate dashboard |
| API | ASP.NET Core Web API | Authentication, tenant boundary, business modules, REST endpoints |
| Database | PostgreSQL + EF Core | Tenant, user, job, candidate, application, flow, and message data |
| Background processing | Hosted Worker + durable queue; Redis where needed | Webhook processing, retries, notifications, resume processing |
| WhatsApp | Meta WhatsApp Cloud API + Embedded Signup | Authorization, messages, templates, webhooks |
| File storage | S3-compatible object storage | Resumes and attachments |
| AI provider boundary | Provider interface behind application services | Optional resume extraction and assisted answers; deterministic flow remains in control |

Technology choices are proposed architecture, not a claim that all components are already implemented.

## 9. Core modules and ownership

- **Identity:** registration, login, refresh tokens, memberships, roles, invitations.
- **Tenant Workspace:** company profile, workspace settings, tenant context.
- **WhatsApp Integration:** Embedded Signup callback, encrypted credentials, phone-number mapping, webhook verification and ingestion.
- **Recruitment Templates:** built-in templates, tenant copies, template versions.
- **Flow Designer & Runtime:** node/edge validation, flow publishing, execution state, answer capture.
- **Jobs:** job descriptions, locations, employment type, status, published details.
- **Candidates:** deduplicated contact profile, resume metadata, skills and consent.
- **Applications:** candidate-to-job relationship, stage transitions, screening answers.
- **Conversations & Inbox:** inbound/outbound messages, delivery state, assignment, human hand-off.
- **Admin & Audit:** dashboard summaries, activity log, operational status.

## 10. Core data model

Every business-owned entity includes `TenantId` (or is reachable only through a tenant-scoped parent). Suggested initial entities:

- `Tenant`, `User`, `TenantMembership`, `Role`
- `WhatsAppConnection`, `WhatsAppPhoneNumber`, `WebhookEvent`
- `RecruitmentTemplate`, `TemplateVersion`, `FlowDefinition`, `FlowVersion`, `FlowNode`
- `Job`, `Candidate`, `CandidateResume`, `Application`, `ApplicationStageHistory`
- `Conversation`, `ConversationMessage`, `ConversationAssignment`
- `ScreeningResponse`, `Interview`, `CandidateConsent`, `AuditEvent`

Use unique constraints for tenant-scoped identifiers, such as a candidate's normalized phone number within a tenant and a WhatsApp phone-number ID mapping. Store provider IDs separately from internal IDs.

## 11. WhatsApp connection lifecycle

1. HR clicks **Connect WhatsApp**.
2. The frontend starts Meta Embedded Signup.
3. The business owner signs in to Meta and selects/creates eligible WhatsApp Business assets.
4. Meta returns authorization data to the backend callback.
5. The backend validates the callback, exchanges/validates credentials as required, and stores tokens encrypted.
6. The backend registers or verifies the webhook subscription and maps the phone-number ID to the tenant.
7. The UI checks connection health and displays the connected business and number.
8. Incoming webhook events are verified, deduplicated, persisted, and processed asynchronously.

Never place a permanent Meta access token in browser storage or source control. Verify webhook signatures, make event processing idempotent, and keep tenant mapping explicit. Meta permissions, app review, business eligibility, and template approval are external prerequisites.

## 12. Repository layout target

```text
naukri-hr-ai-platform/
├── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── PRODUCT_FLOWS.md
│   ├── DATA_MODEL.md
│   └── WHATSAPP_ONBOARDING.md
├── src/
│   ├── NaukriHr.Api/
│   ├── NaukriHr.Application/
│   ├── NaukriHr.Domain/
│   └── NaukriHr.Infrastructure/
├── web/
│   └── admin/
├── tests/
│   ├── NaukriHr.UnitTests/
│   └── NaukriHr.IntegrationTests/
└── deploy/
```

This is the target structure. The current branch is a product/architecture reset blueprint; application modules are to be implemented against these boundaries.

## 13. Implementation milestones

1. **Foundation:** solution structure, PostgreSQL, EF Core, migrations, tenant-aware identity, role-based access.
2. **Business onboarding:** company workspace, admin dashboard shell, Meta Embedded Signup, webhook verification and connection status.
3. **Recruitment core:** jobs, candidate profile, applications, stage history, resume storage.
4. **Templates and flow runtime:** five seeded templates, simple editor, validation, versioning, preview and publish.
5. **WhatsApp inbox:** inbound/outbound messages, delivery states, human assignment and hand-off.
6. **AI assistance:** optional resume extraction, candidate summaries and controlled FAQ answers grounded in business/job data.
7. **Quality:** tenant-isolation tests, webhook replay/idempotency tests, flow runtime tests, end-to-end candidate journey.

## 14. Local development (planned)

Prerequisites: .NET SDK matching the API target, Node.js LTS, PostgreSQL, and optionally Redis.

The exact commands will be added when the API and web projects are scaffolded. Do not copy production credentials into local configuration. Use environment variables or user secrets.

## 15. Product principles

- **WhatsApp-first:** the candidate should not need to install another app.
- **Simple setup:** connect, choose a template, configure a few questions, publish.
- **Human-controlled hiring:** AI can assist, but HR owns decisions and candidate outcomes.
- **Tenant isolation:** every query and background job must carry a trusted tenant context.
- **Traceable automation:** record flow version, answers, message IDs, and stage changes.
- **Privacy by design:** collect only necessary candidate data, capture consent, and define retention/deletion rules.
- **No fake integrations:** show WhatsApp as connected only after the provider confirms the connection.

## 16. Current status

This repository is being reset from its previous FamilyAI sample into the Naukri HR AI product blueprint. The documentation describes the intended product and target architecture. It does **not** mean the React app, WhatsApp integration, flow builder, or recruitment modules are already implemented.

---

**Project:** Naukri HR AI Platform  
**Repository:** [premranjanpro/naukri-hr-ai-platform](https://github.com/premranjanpro/naukri-hr-ai-platform)
