# Backend Architecture

This document expands the modular Clean Architecture model used by `backend/AGENTS.md`.

## Dependency Direction

The intended direction is:

```text
Presentation
    -> Application
    -> Domain

Infrastructure
    -> Application and Domain
```

Domain code must not depend on NestJS, TypeORM, Redis, BullMQ, HTTP, provider SDKs, or infrastructure implementations.

Application code may depend on domain objects and application-owned contracts.

Infrastructure implements contracts owned by inner layers.

Presentation maps transports to application use cases.

## Modules And Features

A module represents a business capability or bounded context.

A feature represents a focused capability owned by a module, such as authentication, profile management, or session management.

Use module-level layers for concepts shared by several features in the same module. Use feature-level layers for behavior specific to one feature.

Do not move code upward merely because two files currently use it. Move code upward only when it represents a stable module-level concept.

## Layer Responsibilities

Domain owns business concepts:

- entities
- value objects
- aggregates
- policies
- domain services
- domain events
- domain errors

Application owns orchestration:

- commands
- queries
- use cases
- application services
- inbound and outbound ports
- transaction coordination
- application DTOs and mappers

Infrastructure owns technology:

- TypeORM entities and repositories
- Redis adapters
- BullMQ producers and processors
- provider SDK clients
- persistence mappers
- provider error translation

Presentation owns transports:

- HTTP controllers
- request DTOs
- response DTOs
- presenters
- guards
- pipes
- consumers

## Controller Flow

Recommended HTTP flow:

```text
HTTP request
    -> request DTO validation
    -> actor context
    -> command or query
    -> use case
    -> presenter
    -> response DTO
```

Controllers must stay thin and must not call TypeORM, Redis, BullMQ, or provider SDKs directly.
