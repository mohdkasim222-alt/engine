# WhatsApp Business Platform: Marketing Media Card Carousel Templates

> Research note: This guide is an implementation-oriented overview of Meta's Media Card Carousel Templates documentation. The supplied Markdown endpoint was not retrievable by the research browser during preparation, so exact field names, limits, version-specific constraints, and payload validation must be checked against the live Meta documentation before production use.

## Official source

- [Meta: Media Card Carousel Templates](https://developers.facebook.com/documentation/business-messaging/whatsapp/templates/marketing-templates/media-card-carousel-templates.md)
- [WhatsApp Business Platform documentation](https://developers.facebook.com/docs/whatsapp/)
- [WhatsApp Cloud API reference](https://developers.facebook.com/docs/whatsapp/cloud-api/)

## 1. Overview

A marketing media-card carousel is a WhatsApp message-template format that presents a sequence of media cards within one message. Each card can communicate a distinct offer, product, service, or next step. The recipient can browse the cards and interact with the actions configured for them.

This is a Business Platform feature. It is not a setting that turns an ordinary personal WhatsApp chat into a carousel builder.

## 2. Conceptual message structure

At a high level, an implementation has:

1. **Template identity and category** — the approved template name, language, and marketing classification.
2. **Template components** — the introductory/body content and carousel definition.
3. **Card content** — media plus any supported text or card-level content.
4. **Actions** — supported buttons or other interactions defined by the template format.
5. **Send-time parameters** — values and media references supplied when sending the approved template.

Treat this as a conceptual map, not a copy/paste API schema. Use the exact component names, nesting, parameter order, and constraints in the current Meta reference.

## 3. End-to-end workflow

1. Confirm the business owns or is authorized to use the WhatsApp Business Account (WABA) and phone number.
2. Configure the Meta app, business access, and required permissions for the intended API operations.
3. Prepare the marketing copy, media assets, card sequence, and customer action destinations.
4. Create the template using the exact current carousel component schema.
5. Submit it for Meta review and wait for an approved status.
6. Send the approved template through the supported Cloud API endpoint, supplying the required per-message parameters.
7. Process delivery, read, reply, and failure events through the configured webhook flow where applicable.
8. Monitor quality, opt-outs, policy compliance, and template status.

Approval is not guaranteed. Template creation and message sending are separate operations.

## 4. Implementation checklist

### Access and configuration
- [ ] Correct Meta Business Portfolio and WABA selected.
- [ ] App is configured for WhatsApp Business Platform.
- [ ] Required access token is securely managed server-side.
- [ ] Required permissions and asset assignments are confirmed in Meta's current setup guide.
- [ ] API version is pinned deliberately and reviewed before upgrades.

### Template design
- [ ] Template category is appropriate for promotional/marketing content.
- [ ] Template name and language follow Meta's current naming rules.
- [ ] Introductory text is clear and accurate.
- [ ] Every card has the required media and content.
- [ ] Card order is intentional and understandable.
- [ ] Buttons use supported types and valid destinations.
- [ ] All variable placeholders have matching send-time values.
- [ ] Content follows WhatsApp Business Messaging Policy and applicable consent requirements.

### Testing and operations
- [ ] Template is approved before production sends.
- [ ] Test recipients have appropriate permission/opt-in.
- [ ] Media references are accessible and meet current format/size requirements.
- [ ] Positive and negative API responses are handled.
- [ ] Webhook signature/verification and event processing are implemented where applicable.
- [ ] Rate limits, quality signals, opt-outs, and template status are monitored.
- [ ] Secrets and customer data are not committed to source control or written to logs unnecessarily.

## 5. Payload planning worksheet

Before coding, document the values required by the current Meta schema:

| Area | What to define |
|---|---|
| Template | Approved name, language, category |
| Intro/body | Static copy and any variables |
| Carousel | Number and ordering of cards, within Meta's current limits |
| Card media | Media type and approved upload/reference mechanism |
| Card content | Text/parameters required for each card |
| Actions | Supported button type and destination/value |
| Recipient | Correct WhatsApp recipient identifier |
| Version | Graph API version and endpoint |

Do not assume that a generic template payload or a standard single-image template payload is valid for a carousel. The carousel component has its own schema and parameter structure.

## 6. Illustrative pseudocode (not an API payload)

```text
Create/submit template:
  business account
  template name + language + marketing category
  components:
    introductory content
    carousel:
      card 1: media + supported card content + supported actions
      card 2: media + supported card content + supported actions
      ...
  review status: pending -> approved/rejected

Send approved template:
  recipient
  approved template name + language
  components:
    body parameters (if any)
    carousel card parameters in the exact documented order
```

This intentionally avoids inventing JSON keys or parameter nesting. Copy the exact request examples from the current Meta reference when implementing.

## 7. Common failure points

- Using a schema from a different template type.
- Sending before the template is approved.
- Mismatched card count, ordering, or parameter count.
- Missing or incorrectly typed media parameters.
- Incorrect button parameter values or destination formats.
- Using an API version or field that has changed.
- Invalid permissions, token, WABA, or phone-number association.
- Failing to handle asynchronous template review or webhook events.

For any API error, record the HTTP status, Meta error code/subcode, trace identifier, API version, and a redacted request shape. Never log access tokens or unnecessary personal data.

## 8. Security, privacy, and compliance

- Keep access tokens in a server-side secret manager or protected environment configuration.
- Never commit tokens, app secrets, customer phone numbers, or real message payloads containing personal data.
- Limit permissions to the minimum required by the integration.
- Obtain and respect appropriate user consent and opt-out requests.
- Use accurate promotional claims and approved destinations.
- Set retention and access controls for webhook and message logs.
- Do not use carousel campaigns to mislead recipients or evade platform policies.

## 9. Recommended project layout

For an application integrating this feature, keep the implementation modular:

```text
docs/
  whatsapp-business/
    media-card-carousel-templates.md
src/
  integrations/
    whatsapp/
      client.*
      templates.*
      webhooks.*
      types.*
tests/
  integrations/
    whatsapp/
      templates.*
      webhooks.*
```

Adapt this layout to the repository's existing conventions rather than creating duplicate abstractions.

## 10. Production readiness gate

Do not ship until all are true:

- [ ] Current Meta documentation has been checked for exact limits and schema.
- [ ] Template is approved in the target WABA.
- [ ] Request builder matches the current Graph API version.
- [ ] Tests cover card ordering, missing parameters, invalid media, and API errors.
- [ ] Secrets and personal data are protected.
- [ ] Consent, opt-out, and monitoring processes are in place.

## 11. Items to verify directly in Meta's live reference

Because the supplied Markdown page could not be fetched during this preparation, verify before implementation:

- Exact supported card count and media formats.
- Exact carousel/header/body/button component structure.
- Whether card layouts require consistent button counts/types.
- Exact parameter ordering and send-time JSON structure.
- Media upload/reference requirements and size limits.
- Template creation endpoint, review lifecycle, and send endpoint.
- Graph API version-specific behavior and permissions.

**Status:** Prepared as a research and implementation guide. It is not a verified working integration, approved template, or production-ready API payload.
