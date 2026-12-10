# Product Flows

## 1. Business onboarding

```mermaid
flowchart TD
    A[Sign up] --> B[Create business workspace]
    B --> C[Connect WhatsApp]
    C --> D[Choose recruitment template]
    D --> E[Configure job and questions]
    E --> F[Preview conversation]
    F --> G[Send test message]
    G --> H[Publish flow]
    H --> I[Start receiving candidates]
```

The onboarding wizard should show progress and explain any Meta approval or asset requirement. A failed Meta connection must remain visibly disconnected and offer a retry path.

## 2. Candidate application flow

1. Candidate sends a message or responds to a business-initiated approved template.
2. Platform identifies the business using the receiving WhatsApp phone-number ID.
3. Candidate is matched by normalized phone number within that tenant, or a new candidate is created.
4. Active flow asks the candidate which job they are interested in.
5. Flow collects only configured fields and validates required answers.
6. Application is created or updated; screening answers are linked to the application.
7. Candidate receives a confirmation.
8. HR sees the candidate, answers, source conversation, and application stage in the dashboard.

## 3. Five built-in templates

### Job Application
Welcome → select job → name → location → experience → skills → resume upload → consent → application created → HR notification.

### Candidate Screening
Select application → role-specific questions → validate configured criteria → save answers → mark screening pending/completed → assign recruiter. The system must not make a final hiring decision automatically.

### Interview Scheduling
Confirm candidate/application → offer configured time slots or collect preferences → HR confirmation → send approved confirmation/reminder message.

### Application Status
Verify candidate using a safe identifier → retrieve only that tenant's application status → respond with approved status wording → hand off if status is unavailable.

### Job Alerts
Explain alerts and capture consent → preferred role/location/experience → save preferences → send relevant openings only when permitted and within WhatsApp policy.

## 4. Simple flow editor

The editor has a node palette, central canvas, node settings panel, validation panel, preview, and publish button.

Publishing checks:
- Exactly one start node.
- Every non-terminal node has a valid next step.
- All required node settings are present.
- Field keys are unique within the flow.
- Conditions refer to fields that exist.
- No unreachable nodes or invalid cycles.
- The flow has a supported template/category and a version number.

## 5. Admin candidate lifecycle

Suggested stages: New → Applied → Screening → Shortlisted → Interview → Selected / Rejected / On Hold.

Every stage transition records previous stage, next stage, actor, timestamp, and optional note. HR can override a stage with a reason. AI output is advisory and must not silently change a candidate's stage.

## 6. Human hand-off

The flow can assign a conversation to a team or recruiter. Once assigned, the bot should pause or follow a clearly configured assist mode. The inbox must show assignment, unread status, last message, and conversation history. HR replies are sent through the connected WhatsApp number and recorded in the timeline.
