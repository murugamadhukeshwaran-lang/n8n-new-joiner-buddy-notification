# New-Joiner Buddy Notification — n8n Prototype

An event-driven onboarding notification workflow built and tested as an internship assignment. The objective was to notify an assigned buddy to arrange training for a new joiner, after checking required input fields.

## Architecture

```mermaid
flowchart TD
 A[Database row event] --> B[n8n webhook]
 B --> C[JavaScript input validation]
 C --> D{Valid record?}
 D -->|Yes| E[Send email via Gmail]
 D -->|No| F[Stop and Error]
 E -->|Send failure| G[Separate error workflow]
 F --> G
 G --> H[Notify workflow owner]
```

## Technologies

n8n Cloud, Baserow webhooks, JavaScript, JSON, regular expressions, conditional routing and Gmail HTML email.

## Implemented features

- Receives row creation and update events via a webhook.
- Checks the presence of a name and recipient email, and applies an email-format pattern.
- Uses conditional routing to separate valid inputs from failed validation.
- Sends a personalized HTML notification through Gmail.
- Routes workflow failures to a separate error-notification workflow.

## Testing evidence

The supplied technical handover records one live success email and two live error alerts. It also describes 10 webhook calls (five HTTP 200 and five HTTP 404). These are historical results reported in the handover, not newly executed tests. See [test summary](docs/testing-and-limitations.md).

## Scope and limitations

This was a manually tested prototype on a personal trial with authorized access to an internal data source. Production activation is not confirmed. Duplicate protection, database write-back, multi-row processing and complete validation coverage were not implemented or verified. The original workflow export and screenshots are not available in this package.

## Publication status

Local documentation draft only. No credentials, internal schema, webhook URL, workflow export, original email template, internal records or screenshots are included. Obtain explicit permission for public disclosure of the project description and workflow design before uploading. This repository is documentation, not an importable or runnable workflow.
