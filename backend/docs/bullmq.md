# BullMQ

BullMQ is an infrastructure mechanism for background execution. It must not define business policy.

## Queue Boundaries

Application code should enqueue work through a feature-specific port.

Preferred:

```typescript
export interface UserReportQueuePort {
  enqueueGeneration(input: GenerateUserReportJob): Promise<JobReference>;
}
```

Do not expose BullMQ `Queue`, `Job`, connection types, or ioredis clients outside infrastructure and presentation consumers.

## Job Payloads

Job payloads should contain:

- stable identifiers
- minimal immutable input
- schema or version information when payload evolution is expected
- correlation or causation identifiers when needed

Do not place TypeORM entities, domain aggregates, HTTP request objects, large binary objects, secrets, or unbounded nested data inside job payloads.

Store large data in durable storage and pass a reference.

## Workers

A worker or processor is an inbound adapter.

It should:

1. Validate the job payload.
2. Construct a command.
3. Invoke an application use case.
4. Report success or propagate a classified failure.

Do not implement core business rules directly in BullMQ processors.

## Reliability

Every background job must define:

- retry policy
- backoff policy
- timeout expectation
- idempotency behavior
- duplicate-processing behavior
- failure reporting
- observability
- retention of completed and failed jobs
- manual recovery procedure where required

Assume a job may execute more than once.

Use application-level idempotency for side-effecting operations.

## Connections

Use dedicated BullMQ connection configuration.

Do not use ioredis `keyPrefix` with BullMQ. Use BullMQ queue prefix configuration where namespacing is required.

Close workers, queues, queue event listeners, and Redis connections during graceful shutdown.
