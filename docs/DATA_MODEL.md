# Initial Data Model

This is a logical starting model. Final columns, indexes, and relationships should be reviewed during implementation and migration design.

## Tenant and identity

- **Tenant**: Id, Name, Slug, Status, CreatedAt
- **User**: Id, Email, Phone, PasswordHash, DisplayName, Status
- **TenantMembership**: Id, TenantId, UserId, RoleId, Status
- **Role / Permission**: role definitions and permitted actions

Unique constraints: Tenant.Slug; TenantMembership(TenantId, UserId).

## WhatsApp

- **WhatsAppConnection**: Id, TenantId, Provider, BusinessAccountId, Status, ConnectedAt, TokenReference
- **WhatsAppPhoneNumber**: Id, TenantId, ConnectionId, ProviderPhoneNumberId, DisplayPhoneNumber, VerifiedName, Status
- **WebhookEvent**: Id, TenantId nullable until resolved, ProviderEventId, EventType, ReceivedAt, ProcessedAt, Status, ErrorCode
- **OutboundMessage**: Id, TenantId, ConversationId, ProviderMessageId, IdempotencyKey, Status, SentAt

Never store raw access tokens in plain text. Use a secret reference or encrypted credential payload.

## Templates and flows

- **RecruitmentTemplate**: Id, TenantId nullable for system templates, Name, Purpose, IsSystem, Status
- **TemplateVersion**: Id, TemplateId, Version, ConfigurationJson, CreatedAt
- **FlowDefinition**: Id, TenantId, TemplateId, Name, Status
- **FlowVersion**: Id, FlowDefinitionId, Version, DefinitionJson, PublishedAt, PublishedByUserId
- **ConversationFlowState**: Id, TenantId, ConversationId, FlowVersionId, CurrentNodeKey, StateJson, UpdatedAt

System templates are read-only; a tenant creates its own editable copy.

## Recruitment

- **Job**: Id, TenantId, Title, Description, Location, EmploymentType, Status, PublishedAt, ClosingAt
- **Candidate**: Id, TenantId, FullName, NormalizedPhone, Email, Location, ExperienceYears, SkillsJson, ConsentStatus, CreatedAt
- **CandidateResume**: Id, TenantId, CandidateId, ObjectKey, FileName, ContentType, SizeBytes, UploadedAt, ParseStatus
- **Application**: Id, TenantId, CandidateId, JobId, CurrentStage, Source, AppliedAt, AssignedRecruiterId
- **ApplicationStageHistory**: Id, TenantId, ApplicationId, FromStage, ToStage, ChangedByUserId, ChangedAt, Note
- **ScreeningResponse**: Id, TenantId, ApplicationId, FieldKey, AnswerJson, CapturedAt
- **Interview**: Id, TenantId, ApplicationId, StartsAt, EndsAt, Mode, Status, MeetingReference

Candidate uniqueness should normally be tenant-scoped, for example a unique index on (TenantId, NormalizedPhone). A candidate can have multiple applications.

## Conversations and audit

- **Conversation**: Id, TenantId, CandidateId, WhatsAppPhoneNumberId, Status, AssignedToUserId, StartedAt, LastMessageAt, FlowVersionId
- **ConversationMessage**: Id, TenantId, ConversationId, ProviderMessageId, Direction, MessageType, Content, DeliveryStatus, CreatedAt
- **ConversationAssignment**: Id, TenantId, ConversationId, AssignedToUserId, AssignedByUserId, AssignedAt
- **CandidateConsent**: Id, TenantId, CandidateId, Purpose, ConsentStatus, CapturedAt, Source
- **AuditEvent**: Id, TenantId, ActorUserId, Action, EntityType, EntityId, OccurredAt, MetadataJson

## Data rules

1. All tenant-owned tables carry TenantId or have an enforced tenant-scoped parent relationship.
2. Use UTC timestamps.
3. Use provider IDs in separate columns; do not use provider IDs as primary keys.
4. Add indexes for tenant + created date, candidate phone, application stage, assigned recruiter, conversation last activity, and webhook processing status.
5. Apply retention and deletion policies to candidate data, resumes, and conversations.
