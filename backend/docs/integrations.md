# Third-Party Integrations

Third-party integrations must be behind explicit boundaries.

Never call a provider SDK directly from:

- controllers
- commands
- queries
- use cases
- domain entities
- domain services

## Port And Adapter Shape

Define an internal capability contract first.

Preferred:

```typescript
export interface EmailSenderPort {
  sendPasswordReset(input: SendPasswordResetEmailInput): Promise<void>;
}
```

Avoid application contracts that expose provider SDK request or response types.

Infrastructure adapters may use provider SDKs and translate their behavior into application-safe results.

## Required Decisions

Every integration must define:

- internal input and output contracts
- configuration source
- authentication mechanism
- timeout behavior
- retry behavior
- idempotency behavior
- error translation
- rate-limit handling
- logging rules
- sensitive-data handling
- test substitute
- operational failure behavior

## Errors And Retries

Translate provider errors into application or domain errors where appropriate.

Retry only operations known to be safe or idempotent.

Do not retry:

- validation failures
- authentication failures
- authorization failures
- permanent provider rejections
- non-idempotent writes without an idempotency strategy

Use bounded retries with backoff and jitter when retries are appropriate.

## Secrets

Do not hardcode provider secrets, private URLs, or production credentials in docs, tests, examples, or configuration.

Use obvious placeholders when an example needs to refer to configuration.
