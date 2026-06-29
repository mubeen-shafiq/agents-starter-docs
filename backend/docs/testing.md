# Backend Testing

Use tests to verify behavior at the correct architectural boundary.

## Domain Tests

Test:

- entities
- value objects
- policies
- domain services
- invariants
- state transitions

Domain tests must not require NestJS, PostgreSQL, Redis, BullMQ, or network access.

## Application Tests

Test use cases with controlled port implementations or test doubles.

Verify:

- business orchestration
- port interactions
- error behavior
- authorization decisions
- transaction behavior
- idempotency behavior

Do not mock the method under test.

Avoid assertions tied unnecessarily to private implementation details.

## Infrastructure Integration Tests

Test concrete adapters against realistic infrastructure where practical.

Examples:

- TypeORM repositories against PostgreSQL
- Redis adapters against Redis
- BullMQ producers and workers against Redis
- persistence mappers
- migration execution

Do not treat a mocked TypeORM repository as proof that a real SQL query works.

## End-to-End Tests

Use end-to-end tests for critical external behavior:

- authentication
- authorization
- validation
- API contract
- error mapping
- persistence effects
- important queue-triggering flows

## Regression Tests

A bug fix should include a test that fails before the fix and passes after it whenever practical.

Do not weaken or delete tests to make an implementation pass.

## Validation Commands

The customized template must list real project commands for:

- domain tests
- application tests
- integration tests
- end-to-end tests
- type checking
- linting
- production build
- migration verification

Do not report a skipped check as successful.
