# Naukri HR AI

<p align="center">
  <strong>WhatsApp-first recruitment. One simple workspace for your hiring team.</strong>
  <br />
  Find, screen, and manage candidates directly from WhatsApp — without building a chatbot from scratch.
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> ·
  <a href="#whatsapp-templates">Templates</a> ·
  <a href="#admin-workspace">Admin workspace</a> ·
  <a href="docs/ARCHITECTURE.md">Architecture</a>
</p>

---

## Hiring starts with a WhatsApp message

Naukri HR AI helps businesses turn WhatsApp conversations into structured job applications.

Connect a WhatsApp Business number, choose a ready-made hiring template, customize a short conversation, and let candidates apply through chat. Your HR team can manage candidates, applications, and conversations from one dashboard.

**Connect WhatsApp → Choose a template → Publish → Manage candidates**

## Why Naukri HR AI?

| <div align="center">💬 WhatsApp-first</div> | <div align="center">⚡ Ready-made templates</div> | <div align="center">🧩 Simple flow builder</div> | <div align="center">👥 Candidate workspace</div> |
|:---:|:---:|:---:|:---:|
| Candidates apply in a familiar chat experience. | Start with proven recruitment conversation patterns. | Customize questions and steps without complex automation. | Keep candidate profiles, applications, and chat history together. |

## How it works

```mermaid
flowchart LR
    A[Create business] --> B[Connect WhatsApp]
    B --> C[Choose a template]
    C --> D[Customize the chat]
    D --> E[Publish]
    E --> F[Candidates apply]
    F --> G[HR manages candidates]
```

1. **Create your workspace** — add your company and invite your HR team.
2. **Connect WhatsApp** — authorize your WhatsApp Business account using Meta.
3. **Choose a template** — select the recruitment flow that matches your need.
4. **Customize the conversation** — edit messages, questions, and required fields.
5. **Publish and receive applications** — review every candidate from the Admin Workspace.

> The setup is designed to feel like a one-click connection. Actual activation depends on Meta account eligibility, permissions, authorization, and any required review.

## WhatsApp templates

Start quickly with five built-in recruitment templates.

| Template | What it does |
|---|---|
| **Job Application** | Collect candidate details and applications for an open role. |
| **Candidate Screening** | Ask role-specific questions and capture eligibility details. |
| **Interview Scheduling** | Collect availability and coordinate interview slots. |
| **Application Status** | Respond to candidate questions about their application. |
| **Job Alerts** | Collect job preferences and share relevant openings with consent. |

Templates are editable starting points. Meta approval is required for WhatsApp message templates that fall under Meta's approval rules.

## A simple flow builder

Build a candidate conversation by connecting a small set of clear steps:

- **Message** — welcome the candidate or share information.
- **Ask Question** — collect a text, date, phone, or choice response.
- **Capture Field** — save an answer to the candidate profile.
- **Condition** — route the conversation based on an answer.
- **Show Options** — let the candidate choose from available options.
- **Update Application** — create an application or update its status.
- **Assign to HR** — hand the conversation to a recruiter.
- **End** — close the conversation politely.

No complicated workflow language is required. HR can preview the conversation before publishing it.

## Admin workspace

Everything your hiring team needs, in one place.

| Workspace area | Key capabilities |
|---|---|
| **Dashboard** | New candidates, open jobs, application stages, and unread chats |
| **WhatsApp** | Connection details, phone number, status, and reconnect flow |
| **Jobs** | Create, publish, pause, and close job openings |
| **Templates & Flows** | Customize, preview, and publish recruitment conversations |
| **Candidates** | Search profiles, review resumes, skills, experience, and history |
| **Applications** | Track Applied, Screening, Shortlisted, Interview, Selected, and Rejected |
| **Inbox** | Read and reply to chats, assign recruiters, and add internal notes |
| **Team & Settings** | Manage team roles, company details, and preferences |

### Candidate profile

Each candidate gets a consolidated profile with:

- Contact details and consent
- Resume and profile information
- Skills, experience, education, and location
- Jobs applied for and application progress
- Screening answers and interview details
- WhatsApp conversation history
- Assigned recruiter, notes, tags, and activity

Candidate data is scoped to the business workspace that owns it.

## Product architecture

The planned first release uses a **modular monolith**: one API with clearly separated business modules. This keeps the product easier to build, test, and operate while leaving room to scale later.

```mermaid
flowchart TB
    C[Candidate] --> W[WhatsApp]
    W --> WH[Webhook]
    HR[HR Web App] --> API[ASP.NET Core API]
    WH --> API
    API --> ID[Identity & Tenant Access]
    API --> REC[Recruitment Modules]
    API --> FLOW[Template & Flow Runtime]
    API --> MSG[Conversation & Inbox]
    ID --> DB[(PostgreSQL)]
    REC --> DB
    FLOW --> DB
    MSG --> DB
    API --> Q[Background Processing]
    API --> FILES[Resume Storage]
```

### Technology

| Component | Planned technology |
|---|---|
| Admin application | React + TypeScript |
| Backend API | ASP.NET Core Web API |
| Data access | Entity Framework Core |
| Database | PostgreSQL |
| WhatsApp | Meta WhatsApp Cloud API + Embedded Signup |
| Background processing | .NET Worker; Redis/queue where needed |
| File storage | S3-compatible object storage |
| AI capabilities | Optional provider-based resume extraction and candidate assistance |

AI is an assistive layer. Recruitment rules, application updates, and hiring decisions remain controlled by the business and its HR team.

## Repository structure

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
└── deploy/
```

The folders above describe the target structure. The current repository is a documentation-first product blueprint; the application code is not implemented yet.

## Documentation

- [Architecture & module boundaries](docs/ARCHITECTURE.md)
- [Product flows and template behavior](docs/PRODUCT_FLOWS.md)
- [Core data model](docs/DATA_MODEL.md)
- [WhatsApp onboarding and connection lifecycle](docs/WHATSAPP_ONBOARDING.md)

## Development status

<details>
  <summary><strong>Planned implementation sequence</strong></summary>

  1. Tenant-aware identity, company workspace, and database foundation
  2. WhatsApp Embedded Signup, webhook verification, and connection status
  3. Jobs, candidates, applications, and candidate profiles
  4. Five templates, visual flow editor, preview, and publishing
  5. WhatsApp inbox, recruiter assignment, and human hand-off
  6. Optional AI assistance and end-to-end quality tests

</details>

**Current status:** Product and architecture blueprint. The React admin app, backend modules, WhatsApp integration, and flow builder still need implementation.

## Product principles

- **Simple for HR:** configure hiring conversations without technical skills.
- **Familiar for candidates:** apply through WhatsApp.
- **Human-led hiring:** AI assists; recruiters make hiring decisions.
- **Tenant isolation:** each business can access only its own data.
- **Reliable messaging:** verify, deduplicate, and safely process webhook events.
- **Privacy-aware:** collect necessary candidate data and respect consent and retention requirements.

---

<p align="center">
  <strong>Naukri HR AI</strong><br />
  <sub>Turn WhatsApp conversations into organized recruitment.</sub>
</p>
