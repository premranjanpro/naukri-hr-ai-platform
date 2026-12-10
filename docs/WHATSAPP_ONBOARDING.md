# WhatsApp One-Click Onboarding

## Goal

Make WhatsApp setup feel like one click from the HR dashboard while using Meta's official authorization and WhatsApp Cloud API flow.

## User experience

1. HR opens **Settings → WhatsApp** and clicks **Connect WhatsApp**.
2. The app opens Meta Embedded Signup.
3. The business owner authenticates with Meta and selects the WhatsApp Business Account and phone number.
4. The frontend sends the returned authorization code and state to the backend.
5. Backend validates state and completes the server-side authorization flow.
6. Backend stores the credential securely, saves the business/phone-number identifiers, and configures webhook subscription.
7. UI displays Connected, business name, display number, and last webhook health check.
8. HR can send a test message or disconnect/reconnect.

## Backend responsibilities

- Generate and validate an anti-CSRF state value.
- Validate the Meta callback and exchange authorization data server-side.
- Verify the returned business account and phone-number assets.
- Encrypt tokens at rest and restrict access to the WhatsApp integration module.
- Subscribe the app to the relevant webhook events.
- Map each provider phone-number ID to exactly one tenant connection.
- Support token expiry/revocation and explicit disconnect.
- Keep an audit event for connect, reconnect, disconnect, and failures.

## Webhook responsibilities

- Implement Meta's webhook verification challenge.
- Verify request signatures using the configured app secret.
- Parse message, status, and relevant account events.
- Persist each event before acknowledging it.
- Deduplicate provider event/message IDs.
- Route by the receiving phone-number ID, never by a tenant ID in message text or an untrusted payload field.
- Process events asynchronously and safely retry transient failures.

## WhatsApp policy and prerequisites

A one-click UI does not bypass Meta requirements. The business may need an eligible Meta Business Portfolio, WhatsApp Business Account, phone-number verification, required app permissions, business verification, and Meta app review depending on the integration mode and use case. Business-initiated conversations require approved message templates where applicable. Follow current Meta policies for opt-in, the customer-service window, template categories, and quality controls.

## Failure states to design

- User closes the Meta popup.
- User lacks permission to select the business asset.
- No eligible WhatsApp Business Account or phone number exists.
- Authorization code exchange fails.
- Webhook subscription fails.
- Number is already linked to another tenant.
- Token is revoked or expires.
- Meta rate-limits message sending.

Show a clear state and actionable retry/help message. Never display Connected until the backend has verified and persisted a usable connection.
