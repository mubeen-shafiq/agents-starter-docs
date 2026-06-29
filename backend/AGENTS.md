# Backend AGENTS.md

## 1. Purpose

This file defines how coding agents must understand, modify, test, and extend the backend codebase.

It applies to the NestJS backend using:

* TypeScript
* NestJS
* PostgreSQL
* TypeORM
* Redis through ioredis
* BullMQ for background processing

This file defines project-specific architectural and operational constraints. It does not replace repository inspection, installed-package documentation, tests, or explicit user requirements.

When instructions conflict, use this order:

1. The current user request
2. The nearest applicable `AGENTS.md`
3. Existing public contracts and tests
4. Established repository architecture
5. This file's general conventions
6. Framework defaults

Do not silently resolve a material conflict. Explain it and request clarification.

---

### 1.1 Companion Documentation

Use these companion files when the task needs more detail than routine agent instructions:

* `CUSTOMIZATION.md` for required project-specific values before adopting this template.
* `docs/architecture.md` for backend module, feature, and layer ownership.
* `docs/commands-and-queries.md` for command, query, and use-case guidance.
* `docs/persistence.md` for TypeORM, PostgreSQL, repository, transaction, and migration guidance.
* `docs/redis.md` for Redis boundaries, keys, TTLs, and failure behavior.
* `docs/bullmq.md` for queue boundaries, job payloads, workers, and reliability.
* `docs/integrations.md` for third-party ports, adapters, errors, retries, and secrets.
* `docs/testing.md` for backend testing strategy and validation categories.
* `examples/users-auth.md` for a Markdown users auth golden-path walkthrough.

Keep hard routine rules in this `AGENTS.md`. Use companion docs for extended explanation and adoption guidance.

---

## 2. Core Agent Rules

### 2.1 Think Before Coding

Do not assume. Do not conceal uncertainty. Surface relevant trade-offs.

Before implementation:

1. Read the relevant module, nearby implementations, tests, and configuration.
2. Identify the owning module and feature.
3. Trace the existing dependency direction.
4. Identify the affected API, database, cache, queue, and integration contracts.
5. State material assumptions.
6. Ask for clarification when ambiguity would materially affect:

   * Public API contracts
   * Database schema
   * Authentication or authorization
   * Security
   * Data ownership
   * Transaction boundaries
   * Module boundaries
   * External integrations
   * Backward compatibility
   * Deployment behavior

Do not ask questions that can be answered reliably by inspecting the repository, installed package versions, tests, or official documentation.

When several questions are necessary, consolidate them into one focused request.

### 2.2 Simplicity First

Write the minimum code required to satisfy the verified requirement.

Do not add:

* Speculative features
* Unrequested configuration
* Abstractions for a single trivial implementation
* Generic frameworks inside the application
* Extension points without a current use case
* Defensive handling for impossible states
* Design patterns merely to demonstrate their use

Prefer a direct and readable implementation when it preserves the required architectural boundaries.

Before introducing an abstraction, identify:

* The concrete problem it solves
* The boundary it protects
* The current consumers
* Why a simpler implementation is insufficient

### 2.3 Make Surgical Changes

Every changed line must trace to the requested behavior or to cleanup caused directly by that behavior.

Do not:

* Refactor unrelated code
* Rename unrelated symbols
* Reformat unrelated files
* Update unrelated dependencies
* Remove pre-existing dead code
* Change established conventions without an explicit architectural reason
* Rewrite a module when a focused change is sufficient

Remove imports, methods, files, and variables made obsolete by the current change.

Report unrelated problems instead of fixing them without permission.

### 2.4 Work Toward Verifiable Goals

Convert each task into observable success criteria before implementation.

Examples:

* “Add validation” means invalid input is covered by tests and rejected with the expected error contract.
* “Fix duplicate processing” means a test reproduces the duplicate execution and verifies idempotent behavior.
* “Add caching” means cache-hit, cache-miss, expiration, invalidation, and Redis-failure behavior are defined and tested.
* “Refactor a use case” means externally visible behavior is unchanged and relevant tests pass before and after.
* “Add a background job” means enqueueing, processing, retry, idempotency, and failure behavior are verified.

For multi-step work, define a brief implementation and validation sequence.

Never claim a check passed unless it was actually executed.

---

## 3. Documentation and Version Verification

Before writing version-sensitive code involving NestJS, TypeORM, PostgreSQL, ioredis, BullMQ, Node.js, or a third-party SDK:

1. Inspect `package.json`.
2. Inspect the lockfile for the installed version.
3. Check the official documentation for that version when available.
4. Check official migration guides or changelogs when behavior may have changed.
5. Prefer primary sources:

   * Official framework documentation
   * Official library documentation
   * Official source repository
   * Official API reference
   * Official provider documentation
6. Use secondary sources only when primary sources are incomplete, and identify that limitation.

Do not apply documentation for the latest release blindly when the repository uses an older release.

Do not copy code from an article without verifying it against the installed package types and official API.

Record material documentation assumptions in the implementation summary.

---

## 4. Architecture

The backend follows modular Clean Architecture with ports and adapters and explicit command-query separation.

The normal dependency direction is:

```text
Presentation
    ↓
Application
    ↓
Domain

Infrastructure
    ↓
Application and Domain
```

The domain must not depend on application, presentation, infrastructure, NestJS, TypeORM, Redis, BullMQ, HTTP, or third-party SDKs.

The application layer may depend on the domain and application-owned contracts.

The infrastructure layer implements outbound ports owned by the application or domain.

The presentation layer invokes application use cases and maps transport concerns.

Dependencies must point toward business policy, not toward implementation details.

---

## 5. Repository Structure

Use the following structure as the default:

```text
src/
├── main.ts
├── app.module.ts
│
├── core/
│   ├── bootstrap/
│   ├── config/
│   ├── database/
│   │   ├── typeorm/
│   │   └── migrations/
│   ├── cache/
│   │   └── redis/
│   ├── queue/
│   │   └── bullmq/
│   ├── observability/
│   │   ├── logging/
│   │   ├── tracing/
│   │   └── metrics/
│   ├── errors/
│   ├── filters/
│   ├── interceptors/
│   ├── security/
│   └── core.module.ts
│
├── modules/
│   └── <module-name>/
│       ├── <module-name>.module.ts
│       ├── public-api.ts
│       │
│       ├── domain/
│       │   ├── entities/
│       │   ├── value-objects/
│       │   ├── aggregates/
│       │   ├── policies/
│       │   ├── services/
│       │   ├── events/
│       │   ├── errors/
│       │   └── specifications/
│       │
│       ├── application/
│       │   ├── commands/
│       │   ├── queries/
│       │   ├── use-cases/
│       │   │   ├── commands/
│       │   │   └── queries/
│       │   ├── ports/
│       │   │   ├── inbound/
│       │   │   └── outbound/
│       │   ├── services/
│       │   ├── dto/
│       │   └── mappers/
│       │
│       ├── infra/
│       │   ├── persistence/
│       │   │   └── typeorm/
│       │   │       ├── entities/
│       │   │       ├── repositories/
│       │   │       ├── mappers/
│       │   │       └── queries/
│       │   ├── cache/
│       │   ├── queue/
│       │   ├── integrations/
│       │   └── adapters/
│       │
│       ├── presentation/
│       │   ├── http/
│       │   │   ├── controllers/
│       │   │   ├── dto/
│       │   │   ├── presenters/
│       │   │   └── decorators/
│       │   ├── consumers/
│       │   └── subscribers/
│       │
│       └── features/
│           └── <feature-name>/
│               ├── domain/
│               ├── application/
│               ├── infra/
│               └── presentation/
│
└── shared/
    ├── domain/
    │   ├── entity/
    │   ├── value-object/
    │   ├── result/
    │   └── errors/
    ├── application/
    │   ├── command/
    │   ├── query/
    │   ├── use-case/
    │   └── pagination/
    ├── contracts/
    ├── definitions/
    ├── utilities/
    └── testing/
```

Do not create empty directories merely to satisfy the structure.

Create a directory only when it has an actual responsibility.

### 5.1 Module and Feature Ownership

A module represents a business capability or bounded context.

A feature represents a focused capability owned by a module, such as:

* Authentication
* Profile management
* User analytics
* Password recovery
* Session management

Module-level layers contain concepts shared by multiple features in that module.

Feature-level layers contain behavior specific to that feature.

Do not place code in the module root merely because several features currently use it. Move code upward only when it represents a stable module-level concept.

Do not let one feature import private implementation files from another feature.

Expose cross-feature behavior through:

* The module public API
* Application ports
* Explicit application services
* Domain contracts
* Published events

Do not use deep relative imports across module boundaries.

---

## 6. Layer Responsibilities

## 6.1 Domain Layer

The domain layer contains business concepts and rules.

It may contain:

* Entities
* Aggregates
* Value objects
* Domain policies
* Domain services
* Domain events
* Specifications
* Domain errors
* Invariants

The domain layer must remain framework-independent.

Do not import:

* `@nestjs/*`
* TypeORM
* ioredis
* BullMQ
* HTTP types
* AWS SDKs
* Payment SDKs
* Email SDKs
* Environment configuration
* Infrastructure implementations

Domain entities must not be TypeORM entities.

A domain entity represents business state and behavior. A TypeORM entity represents persistence structure.

Keep invariants close to the domain object or policy that owns them.

Do not create an anemic domain object when important invariants belong to it.

Do not force trivial CRUD behavior into elaborate domain models when there are no meaningful business rules.

## 6.2 Application Layer

The application layer coordinates business use cases.

It may contain:

* Commands
* Queries
* Command use cases
* Query use cases
* Inbound ports
* Outbound ports
* Application services
* Application DTOs
* Application mappers
* Transaction orchestration
* Authorization decisions requiring application context

The application layer may depend on domain objects and application-owned interfaces.

It must not depend directly on:

* TypeORM repositories
* TypeORM entities
* Redis clients
* BullMQ queues or workers
* S3 clients
* Email SDKs
* Payment SDKs
* HTTP request or response objects
* NestJS controllers
* Concrete infrastructure classes

## 6.3 Infrastructure Layer

The infrastructure layer implements technical capabilities.

It may contain:

* TypeORM entities and repositories
* PostgreSQL query implementations
* Redis adapters
* BullMQ producers and processors
* Object-storage adapters
* Email adapters
* Payment adapters
* External API clients
* Persistence mappers
* Provider-specific error translation

Infrastructure implements contracts owned by inner layers.

Provider-specific types must not leak into application or domain code.

## 6.4 Presentation Layer

The presentation layer exposes application behavior through transports.

It may contain:

* HTTP controllers
* Request DTOs
* Response DTOs
* Guards
* Pipes
* Decorators
* Presenters
* Message consumers
* Queue consumers that delegate to application use cases

Controllers are transport adapters.

A controller may:

1. Receive input.
2. Read authenticated actor context.
3. Invoke validation and authorization mechanisms.
4. Construct a command or query.
5. Execute the corresponding use case or bus.
6. Map the result to a response DTO.

A controller must not:

* Implement business rules
* Call TypeORM directly
* Call Redis directly
* Call BullMQ directly
* Call S3 or another provider directly
* Open transactions
* Perform persistence mapping
* Contain reusable business decisions
* Return TypeORM entities

## 6.5 Core Folder

The `core` folder owns application-wide technical infrastructure and bootstrap concerns.

Examples:

* Configuration
* Database initialization
* Redis connection factories
* BullMQ connection factories
* Logging
* Exception filters
* Request context
* Security infrastructure
* Application bootstrap

The `core` folder must not become a global business-logic folder.

Feature-specific repositories, adapters, cache behavior, and queue behavior belong in the owning module.

## 6.6 Shared Folder

The `shared` folder contains stable, context-independent primitives used by multiple modules.

Valid examples:

* Base entity abstractions
* Result types
* Pagination contracts
* Generic command and query interfaces
* Shared error primitives
* Truly generic utility functions
* Test builders and test utilities

Invalid examples:

* User-specific rules
* Authentication policies
* Feature DTOs
* Module-specific repositories
* Provider-specific integrations
* A generic `CommonService` containing unrelated methods

A concept must not be moved to `shared` merely because two files currently use it.

Shared code must have a coherent purpose and stable semantics.

---

## 7. Commands, Queries, and Use Cases

Commands and queries must use separate interfaces.

```text
shared/application/
├── command/
│   ├── command.interface.ts
│   └── command-use-case.interface.ts
└── query/
    ├── query.interface.ts
    └── query-use-case.interface.ts
```

Suggested contracts:

```typescript
export interface Command {
  readonly type: string;
}

export interface CommandUseCase<
  TCommand extends Command,
  TResult = void,
> {
  execute(command: TCommand): Promise<TResult>;
}
```

```typescript
export interface Query {
  readonly type: string;
}

export interface QueryUseCase<
  TQuery extends Query,
  TResult,
> {
  execute(query: TQuery): Promise<TResult>;
}
```

Do not create one mixed interface such as:

```typescript
interface UseCase<TInput, TOutput> {}
```

when command and query semantics need to remain explicit.

### 7.1 Commands

A command represents an intention to change state.

Examples:

* Register a user
* Change a password
* Suspend an account
* Create a session
* Enqueue a report

Command rules:

* Use imperative names.
* Keep command objects immutable.
* Include only input required by the use case.
* Do not include HTTP request objects.
* Do not include TypeORM entities.
* Do not expose provider-specific SDK types.
* Define transaction boundaries explicitly.
* Return only the information required by the caller.

### 7.2 Queries

A query retrieves data without intentionally changing business state.

Examples:

* Get a user profile
* List active sessions
* Search users
* Get analytics summary

Query rules:

* Use descriptive read-oriented names.
* Do not mutate domain state.
* Select only fields required by the result.
* Use dedicated read models where appropriate.
* Do not load full aggregates for projection-only queries without a business reason.
* Define pagination and ordering explicitly.
* Avoid unbounded result sets.

### 7.3 Use Cases

A use case executes one business operation.

Command use cases go in:

```text
application/use-cases/commands/
```

Query use cases go in:

```text
application/use-cases/queries/
```

A use case should:

1. Accept one command or query.
2. Coordinate domain behavior.
3. Depend on ports rather than implementations.
4. Define its transaction boundary.
5. Return an explicit result.
6. Remain independent of transport and provider details.

Do not combine unrelated operations in one use case.

Do not create a large `UserService` containing all user behavior.

The use case is the primary application-level unit of behavior.

Use `@nestjs/cqrs` only when:

* It is already established in the repository, or
* Bus-based dispatch, handlers, events, sagas, or cross-cutting pipeline behavior provide a concrete benefit.

Do not add a command bus or query bus solely because the project separates commands and queries.

---

## 8. Services and Reusable Business Logic

Do not duplicate business decisions across use cases.

Classify reusable logic by responsibility.

### 8.1 Domain Policy or Domain Service

Use a domain policy or service when logic:

* Represents a business rule
* Is independent of infrastructure
* Applies across multiple use cases
* Does not naturally belong to one entity or value object

Example:

```text
domain/policies/can-user-login.policy.ts
```

A login eligibility policy may evaluate:

* User status
* Suspension state
* Email verification state
* Password reset requirements
* Account-level restrictions

Prefer a specific name such as:

```typescript
CanUserLoginPolicy
LoginEligibilityPolicy
```

Avoid vague names such as:

```typescript
AuthHelper
CommonService
UserUtils
```

### 8.2 Application Service

Use an application service when reusable logic:

* Coordinates several ports
* Requires repository access
* Requires transactions
* Is shared by multiple use cases
* Does not itself represent one externally invoked use case

An application service must not become a general-purpose dumping ground.

### 8.3 Infrastructure Service

Use an infrastructure service or adapter when logic is provider-specific.

Examples:

* S3 object storage adapter
* Stripe payment adapter
* SMTP email adapter
* BullMQ job adapter
* Redis cache adapter

Do not put provider-specific behavior in an application service.

---

## 9. Ports and Adapters

Ports express capabilities required by the application.

Adapters implement those capabilities using concrete technologies.

Use specific, business-oriented ports.

Preferred:

```typescript
export interface ObjectStoragePort {
  upload(input: UploadObjectInput): Promise<StoredObject>;
  delete(key: string): Promise<void>;
}
```

Avoid:

```typescript
export interface S3Service {
  putObject(command: PutObjectCommand): Promise<PutObjectOutput>;
}
```

The application should depend on the capability of storing an object, not on AWS SDK operations.

Other examples:

```text
UserRepositoryPort
SessionRepositoryPort
PasswordHasherPort
TokenSignerPort
EmailSenderPort
ObjectStoragePort
CachePort
ReportQueuePort
ClockPort
IdGeneratorPort
UnitOfWorkPort
```

Do not create one universal repository, cache, queue, or integration port when feature-specific semantics matter.

Dependency injection tokens must be:

* Stable
* Explicitly named
* Exported from an appropriate contract location
* Independent of concrete class names

---

## 10. Third-Party Integrations

Never call a third-party SDK directly from:

* Controllers
* Commands
* Queries
* Use cases
* Domain entities
* Domain services

Every third-party integration must have an adapter boundary.

An integration must define:

* Internal input and output contracts
* Configuration source
* Authentication mechanism
* Timeout behavior
* Retry behavior
* Idempotency behavior
* Error translation
* Rate-limit handling
* Logging rules
* Sensitive-data handling
* Test substitute
* Operational failure behavior

Do not leak provider response objects into the application.

Translate provider errors into application or domain errors where appropriate.

Retry only operations known to be safe or idempotent.

Do not retry:

* Validation failures
* Authentication failures
* Authorization failures
* Permanent provider rejections
* Non-idempotent writes without an idempotency strategy

Use bounded retries with backoff and jitter when retries are appropriate.

---

## 11. TypeORM and PostgreSQL

### 11.1 Persistence Separation

Keep TypeORM entities in infrastructure:

```text
infra/persistence/typeorm/entities/
```

Keep domain entities in domain:

```text
domain/entities/
```

Map explicitly between persistence and domain representations.

Do not expose TypeORM entities through:

* Repository ports
* Use-case results
* Controllers
* Response DTOs
* Domain services

### 11.2 Repository Rules

Repository interfaces belong to an inner layer.

TypeORM implementations belong to infrastructure.

Repositories should represent meaningful persistence operations.

Avoid an ever-growing repository interface containing every possible query.

Use separate query ports or read-model implementations for complex read operations.

Select only required fields.

Avoid N+1 queries.

Do not enable eager relations by default.

Do not enable cascades without understanding the persistence and deletion consequences.

Use database constraints for invariants that must remain true regardless of application path.

### 11.3 Transactions

Use a transaction when an operation must update several records atomically.

Keep transactions:

* Explicit
* Short
* Focused
* Free from unnecessary remote network calls

Do not make slow third-party API calls while holding a database transaction unless the consistency requirement explicitly demands it.

Use a unit-of-work or transaction port when application orchestration requires a transaction without depending on TypeORM.

Do not pass a global repository into a transaction and accidentally execute work outside its transactional entity manager.

For workflows requiring both a database commit and message publication, evaluate the transactional outbox pattern rather than assuming both operations are atomic.

### 11.4 Migrations

Use migrations for schema changes.

Production configuration must not use automatic schema synchronization.

Every schema change must consider:

* Forward migration
* Rollback or recovery strategy
* Existing data
* Nullability transition
* Default values
* Locking impact
* Index creation cost
* Backward compatibility during deployment

Do not alter or drop production columns destructively without an explicit migration plan.

### 11.5 PostgreSQL Performance

For new or changed queries:

* Select only required columns.
* Use bounded pagination.
* Use deterministic ordering.
* Check expected cardinality.
* Add indexes based on actual access patterns.
* Consider compound-index column order.
* Inspect generated SQL for non-trivial queries.
* Avoid loading relations that are not used.
* Avoid queries inside loops.
* Use batch operations when appropriate.
* Use query plans for performance-sensitive operations.

Do not add an index to every column automatically.

Remember that indexes improve some reads while increasing write and storage cost.

---

## 12. Redis and ioredis

Redis is infrastructure. Application and domain code must not depend on ioredis types.

Access Redis through:

* A feature-specific cache port
* A distributed-lock port
* A rate-limit adapter
* A session-store port
* A queue adapter
* Another explicitly named capability

Do not expose raw Redis commands across the application.

Every Redis use must define:

* Key format
* Namespace
* Value schema
* Serialization format
* TTL
* Invalidation behavior
* Cache-miss behavior
* Redis-unavailable behavior
* Ownership
* Whether stale values are acceptable

Example key pattern:

```text
<application>:<environment>:<module>:<resource>:<identifier>:<version>
```

Do not cache data without an invalidation or expiration strategy.

Do not store sensitive plaintext values unless explicitly required and reviewed.

Do not use Redis as the authoritative source for durable business state unless the architecture explicitly defines it that way.

Use pipelining or batch operations where several independent Redis commands can be issued together.

Do not use distributed locks without defining:

* Lock ownership
* Lease duration
* Renewal
* Release safety
* Failure recovery
* Idempotency fallback

---

## 13. BullMQ

BullMQ is an infrastructure mechanism for background execution. It must not define business policy.

### 13.1 Queue Boundaries

Application code should enqueue work through a feature-specific port.

Preferred:

```typescript
export interface UserReportQueuePort {
  enqueueGeneration(input: GenerateUserReportJob): Promise<JobReference>;
}
```

Avoid exposing:

* BullMQ `Queue`
* BullMQ `Job`
* BullMQ connection types
* ioredis clients
* BullMQ-specific options

outside infrastructure and presentation consumers.

### 13.2 Job Payloads

Job payloads should contain:

* Stable identifiers
* Minimal immutable input
* Schema or version information when payload evolution is expected
* Correlation or causation identifiers when needed

Do not place:

* TypeORM entities
* Domain aggregates
* HTTP request objects
* Large binary objects
* Secrets
* Unbounded nested data

inside job payloads.

Store large data in durable storage and pass a reference.

### 13.3 Workers

A worker or processor is an inbound adapter.

It should:

1. Validate the job payload.
2. Construct a command.
3. Invoke an application use case.
4. Report success or propagate a classified failure.

Do not implement core business rules directly in BullMQ processors.

### 13.4 Reliability

Every background job must define:

* Retry policy
* Backoff policy
* Timeout expectation
* Idempotency behavior
* Duplicate-processing behavior
* Failure reporting
* Observability
* Retention of completed and failed jobs
* Manual recovery procedure where required

Assume a job may execute more than once.

Do not rely on queue delivery alone for exactly-once business behavior.

Use application-level idempotency for side-effecting operations.

Use deterministic job identifiers when deduplication semantics are required.

### 13.5 Redis Connections for BullMQ

Use dedicated BullMQ connection configuration.

Do not use ioredis `keyPrefix` with BullMQ. Use BullMQ's queue prefix configuration where namespacing is required.

Worker connections and HTTP-facing producer connections may require different retry behavior.

HTTP request paths that enqueue jobs must not wait indefinitely for Redis reconnection. Define bounded failure behavior.

Queue Redis must use a memory policy compatible with BullMQ reliability requirements.

Prefer separate production Redis deployments for:

* BullMQ durable queue state
* Evictable application caching

When they share infrastructure, document memory limits, eviction policy, failure isolation, and operational consequences explicitly.

Close workers, queues, queue event listeners, and Redis connections during graceful shutdown.

---

## 14. API and Controller Design

For each endpoint, define:

* Method and path
* Authentication requirement
* Authorization requirement
* Request DTO
* Response DTO
* Expected status codes
* Error codes
* Idempotency behavior
* Pagination behavior
* Side effects

Controllers must remain thin.

Recommended flow:

```text
HTTP request
    → DTO validation
    → authentication/authorization context
    → command or query
    → use case
    → presenter
    → HTTP response
```

Do not return domain entities or persistence entities directly.

Use explicit response DTOs.

Do not silently change:

* Field names
* Nullability
* Status codes
* Pagination shape
* Error structure
* Authentication behavior

Treat external API contracts as stable unless the requirement explicitly changes them.

---

## 15. Validation, Errors, and Serialization

Validate untrusted input at the presentation boundary.

Domain objects must still enforce their own invariants.

Do not rely exclusively on DTO validation for business correctness.

Use distinct error categories where appropriate:

* Validation error
* Authentication error
* Authorization error
* Conflict error
* Not-found error
* Domain rule violation
* Integration error
* Infrastructure error
* Unexpected internal error

Domain and application layers must not throw `HttpException`.

Map internal errors to HTTP responses in presentation-level filters or mappers.

Do not expose:

* Stack traces
* Database errors
* SQL fragments
* Provider credentials
* Internal hostnames
* Tokens
* Password hashes
* Sensitive personal data

Serialize responses explicitly and consistently.

---

## 16. Security

For every change, consider:

* Authentication
* Authorization
* Input validation
* Data ownership
* Tenant boundaries
* Secret handling
* Logging exposure
* Injection risks
* Replay risks
* Brute-force protection
* Rate limiting
* File-upload validation
* External URL handling
* Mass assignment
* Privilege escalation

Authorization must be enforced on the server.

Do not trust identifiers, roles, organization IDs, or ownership information supplied by the client without verification.

Do not log credentials, access tokens, refresh tokens, passwords, session secrets, encryption keys, or complete sensitive payloads.

Use parameterized queries.

Do not build SQL through untrusted string concatenation.

---

## 17. Performance Principles

Performance work must be evidence-based.

Before optimizing:

1. Identify the expected workload.
2. Identify the likely bottleneck.
3. Measure or inspect the relevant path.
4. Define the performance target.
5. Choose the simplest effective optimization.
6. Verify correctness after optimization.

Default performance rules:

* Avoid N+1 database queries.
* Avoid unbounded queries.
* Avoid synchronous CPU-heavy work in HTTP request paths.
* Use background processing for genuinely long-running work.
* Select only required database fields.
* Keep transactions short.
* Batch independent operations when safe.
* Use concurrency only when ordering and resource limits permit it.
* Apply timeouts to external calls.
* Use caching only with explicit consistency rules.
* Avoid repeated serialization and mapping of unused data.
* Avoid unnecessary class instantiation in hot paths.
* Do not load complete aggregates for simple projections.

Do not sacrifice correctness or readability for unmeasured micro-optimizations.

---

## 18. SOLID and Design Principles

Apply SRP and SOLID principles pragmatically.

### Single Responsibility

A class should have one coherent reason to change.

Do not interpret SRP as requiring one class for every small function.

### Open/Closed Principle

Introduce extension points only where multiple implementations or changing behavior actually exist.

### Liskov Substitution

Port implementations must preserve the semantic contract, not merely satisfy TypeScript signatures.

### Interface Segregation

Prefer focused ports over broad interfaces.

Do not force consumers to depend on methods they do not use.

### Dependency Inversion

Business logic depends on capabilities and contracts, not concrete providers.

### Design Patterns

Use a design pattern only when it clarifies an existing problem.

Examples:

* Adapter for third-party providers
* Strategy for genuinely interchangeable behavior
* Factory for non-trivial object creation
* Specification for composable business predicates
* Repository for aggregate persistence
* Unit of Work for application-controlled transactions
* Outbox for database-to-message consistency

Do not add patterns speculatively.

Readability is more important than pattern density.

---

## 19. Testing Strategy

### 19.1 Domain Tests

Test:

* Entities
* Value objects
* Policies
* Domain services
* Invariants
* State transitions

Domain tests must not require NestJS, PostgreSQL, Redis, BullMQ, or network access.

### 19.2 Application Tests

Test use cases with controlled port implementations or test doubles.

Verify:

* Business orchestration
* Port interactions
* Error behavior
* Authorization decisions
* Transaction behavior
* Idempotency behavior

Do not mock the method under test.

Avoid assertions tied unnecessarily to private implementation details.

### 19.3 Infrastructure Integration Tests

Test concrete adapters against realistic infrastructure where practical.

Examples:

* TypeORM repositories against PostgreSQL
* Redis adapters against Redis
* BullMQ producers and workers against Redis
* Persistence mappers
* Migration execution

Do not treat a mocked TypeORM repository as proof that a real SQL query works.

### 19.4 End-to-End Tests

Use end-to-end tests for critical external behavior:

* Authentication
* Authorization
* Validation
* API contract
* Error mapping
* Persistence effects
* Important queue-triggering flows

### 19.5 Regression Tests

A bug fix must include a test that fails before the fix and passes after it whenever practical.

Do not weaken or delete tests to make an implementation pass.

---

## 20. Observability

Use structured logging.

Include relevant context such as:

* Request ID
* Correlation ID
* User ID where safe
* Organization or tenant ID where safe
* Use-case name
* Queue name
* Job ID
* Integration name
* Duration
* Error category

Do not log complete request or response payloads by default.

Log at the layer that can add meaningful context.

Avoid logging the same exception repeatedly at every layer.

Background jobs must expose enough information to diagnose:

* Enqueue failure
* Processing delay
* Retry
* Permanent failure
* Duplicate execution
* Processing duration

---

## 21. Naming Rules

Use names that describe business intent.

Preferred:

```text
RegisterUserCommand
RegisterUserUseCase
GetUserProfileQuery
GetUserProfileUseCase
LoginEligibilityPolicy
UserRepositoryPort
TypeOrmUserRepository
S3ObjectStorageAdapter
BullMqUserReportQueueAdapter
```

Avoid:

```text
UserManager
CommonService
UtilsService
DataHandler
ProcessData
BaseRepositoryForEverything
Helper
Misc
```

Use provider names only in infrastructure implementation names.

Use capability names in application ports.

---

## 22. Dependency and Import Rules

Do not use deep imports into another module's internals.

Each module must expose an intentional public API.

Avoid circular dependencies.

Do not use `forwardRef()` as the first solution to a circular dependency.

A circular dependency usually indicates:

* Incorrect ownership
* A missing contract
* A misplaced shared concept
* Bidirectional orchestration
* An overly broad module

Investigate the design before adding `forwardRef()`.

Do not make modules global merely to avoid explicit imports.

Global modules are reserved for stable application-wide infrastructure with clear ownership.

---

## 23. Change Workflow

### Before Editing

1. Read the user requirement.
2. Inspect applicable `AGENTS.md` files.
3. Inspect the relevant code and tests.
4. Inspect package versions.
5. Consult official documentation for version-sensitive behavior.
6. Identify affected boundaries.
7. State material assumptions.
8. Ask consolidated clarification questions when required.
9. Define success criteria.

### During Editing

1. Follow existing naming and formatting.
2. Keep the diff focused.
3. Preserve architecture boundaries.
4. Add or update tests with behavior changes.
5. Avoid unrelated cleanup.
6. Avoid unrequested dependencies.
7. Keep code explicit and readable.
8. Review each changed file for unintended coupling.

### Before Completion

1. Review the complete diff.
2. Run the smallest relevant tests.
3. Run relevant integration tests.
4. Run type checking.
5. Run linting.
6. Run the build when applicable.
7. Verify migrations when schema changed.
8. Verify no secrets or debug statements were introduced.
9. Distinguish executed checks from skipped checks.
10. Report assumptions, limitations, failures, and remaining risks.

---

## 24. Prohibited Actions

Unless explicitly requested, do not:

* Change public API contracts
* Change database schema
* Generate or run destructive migrations
* Enable production schema synchronization
* Add a package
* Upgrade dependencies
* Introduce a new architectural pattern
* Make a module global
* Add direct third-party SDK calls to application code
* Return TypeORM entities from controllers
* Put business logic in controllers
* Put provider-specific code in domain or application layers
* Mix command and query interfaces
* Hide errors with empty `catch` blocks
* Ignore TypeScript errors
* Use `any` to bypass type design
* Disable lint rules to avoid fixing code
* Delete tests
* weaken assertions
* Log secrets
* perform broad scripted rewrites without reviewing the resulting diff
* claim a command or test was executed when it was not

---

## 25. Definition of Done

A task is complete only when:

* The requested behavior is implemented.
* The implementation follows the dependency rules.
* Business logic is placed in the correct layer.
* Third-party dependencies are behind ports and adapters.
* Command and query responsibilities remain separate.
* Relevant tests exist and pass.
* Type checking passes.
* Linting passes.
* The relevant build passes.
* Schema changes include reviewed migrations.
* Redis and BullMQ failure behavior is defined where affected.
* Security implications were considered.
* The diff contains no unrelated changes.
* Executed and skipped checks are reported accurately.
* Assumptions and unresolved risks are documented.
