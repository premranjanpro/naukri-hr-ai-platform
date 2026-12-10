# System Architecture

## 1. Architecture decision

Start with a modular monolith using ASP.NET Core. Keep business capabilities in separate modules and enforce boundaries through interfaces and application services. Extract services only when scale, team ownership, or operational requirements justify it.

## 2. Runtime topology

- React Admin Web communicates with the ASP.NET Core API over HTTPS.
- Meta sends WhatsApp webhook events to a dedicated public webhook endpoint.
- The API validates and persists events before acknowledging them.
- A background worker processes inbound messages, flow transitions, outbound messages, and retries.
- PostgreSQL is the system of record.
- Redis is optional for cache, distributed coordination, and queue support; do not make it the only durable store for critical webhook events.
- Object storage holds resumes and attachments. Store metadata and access policies in PostgreSQL.

## 3. Application layers

### Domain
Entities, value objects, domain rules, enums, and domain events. No HTTP, EF Core, Meta SDK, or AI provider dependencies.

### Application
Use cases, commands/queries, validation, authorization requirements, transaction boundaries, and interfaces for external systems.

### Infrastructure
EF Core repositories/configuration, PostgreSQL, Meta WhatsApp adapter, token encryption, object storage, queue adapters, email/SMS providers, and AI provider adapters.

### API
Authentication endpoints, tenant resolution, controllers/minimal APIs, webhook endpoints, request validation, exception handling, and OpenAPI.

### Web
Tenant-aware admin experience: onboarding wizard, WhatsApp connection, template gallery, flow editor, jobs, candidates, inbox, team and settings.

## 4. Suggested module boundaries

| Module | Owns |
|---|---|
| Identity | Users, login, refresh tokens, memberships, roles |
| Tenancy | Tenant lifecycle, tenant context, workspace settings |
| WhatsApp | Embedded Signup, phone numbers, webhook events, message provider |
| Recruitment | Jobs, candidates, applications, stage history |
| Templates | Built-in templates, tenant copies, versions |
| Flow Runtime | Flow definitions, published versions, execution state |
| Conversations | Sessions, messages, assignments, human hand-off |
| Admin | Dashboard queries, audit events, tenant configuration |
| AI Assistance | Resume extraction, summaries, approved knowledge answers |

Modules must not bypass another module's application boundary to mutate its tables.

## 5. Tenant isolation

- Resolve tenant from an authenticated membership or a verified WhatsApp phone-number mapping. Never trust a tenant ID supplied by an anonymous request body.
- Apply tenant scope in application services and database queries.
- Add tenant-aware unique indexes and foreign-key relationships where applicable.
- Background jobs must carry tenant ID and validate it before reading or writing data.
- Add integration tests that attempt cross-tenant reads, writes, file access, and webhook routing.
- Consider PostgreSQL Row-Level Security as defence in depth after application-level tenant scoping is correct.

## 6. Message processing

1. Receive webhook request.
2. Verify Meta signature and expected app configuration.
3. Normalize the event and resolve the phone-number-to-tenant mapping.
4. Persist the provider event with a unique provider event/message identifier.
5. Return a successful webhook response quickly.
6. Worker claims the event and processes it idempotently.
7. Resolve candidate and conversation, load the pinned flow version, validate state, and produce the next action.
8. Persist the inbound message, answer, state transition, and outbound message intent.
9. Send outbound message through the WhatsApp adapter.
10. Persist provider response and delivery/read/failure status updates.

Use an outbox for outbound messages and retry transient provider failures with bounded backoff. Never send the same logical response twice when a webhook is redelivered.

## 7. Flow execution model

A published flow is immutable and versioned. A conversation stores the exact flow version it started with. A flow contains typed nodes and edges. Runtime validates node configuration and allowed transitions before publishing.

Initial node types: Message, Question, CaptureField, Options, Condition, CreateApplication, AssignToHuman, End.

Do not let an LLM invent arbitrary workflow actions. The flow runtime determines what data can be collected and which transition is allowed. AI may help interpret free text, but validated application rules control state changes.

## 8. Security and privacy baseline

- Hash passwords with a modern password hashing algorithm; use short-lived access tokens and rotated refresh tokens.
- Encrypt Meta credentials at rest using a managed key or envelope encryption.
- Keep secrets out of source control, frontend bundles, logs, and error messages.
- Verify webhook signatures and protect callback state against CSRF.
- Restrict resume downloads with authorization and short-lived signed URLs.
- Capture candidate consent and purpose; support retention and deletion workflows.
- Audit administrative access, exports, role changes, and application-stage changes.
- Apply rate limits and payload size limits to public endpoints.

## 9. Observability

Record correlation IDs across API request, webhook event, conversation, and outbound message. Track webhook processing lag, duplicate events, message send failures, queue depth, flow errors, and provider throttling. Avoid logging full resumes, access tokens, or unnecessary personal data.
