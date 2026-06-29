# Persistence

This document expands the TypeORM and PostgreSQL rules from `backend/AGENTS.md`.

## Separation

Keep TypeORM entities in infrastructure.

Keep domain entities in the domain layer.

Map explicitly between persistence and domain representations.

Do not expose TypeORM entities through:

- repository ports
- use-case results
- controllers
- response DTOs
- domain services

## Repository Ports

Repository interfaces belong to an inner layer.

TypeORM implementations belong to infrastructure.

Repository ports should express meaningful persistence operations, not every possible query.

Use separate query ports or read-model implementations for complex read operations.

## Transactions

Use a transaction when an operation must update several records atomically.

Transactions should be:

- explicit
- short
- focused
- free from unnecessary remote network calls

Use a unit-of-work or transaction port when application orchestration requires transaction control without depending on TypeORM.

For workflows requiring both a database commit and message publication, evaluate an outbox pattern rather than assuming both operations are atomic.

## Migrations

Use migrations for schema changes.

Production configuration must not rely on automatic schema synchronization.

Every schema change must consider:

- forward migration
- rollback or recovery plan
- existing data
- nullability transition
- default values
- locking impact
- index creation cost
- deployment compatibility

Do not alter or drop production columns destructively without an explicit migration plan.

## Query Performance

For new or changed queries:

- select only required columns
- use bounded pagination
- use deterministic ordering
- avoid N+1 queries
- avoid eager relations by default
- inspect generated SQL for non-trivial queries
- add indexes based on actual access patterns
- use batch operations when appropriate

Do not add an index to every column automatically.
