# Commands And Queries

Commands and queries must use separate contracts.

## Commands

A command represents an intention to change state.

Examples:

- Register user
- Create session
- Change password
- Suspend account
- Enqueue report generation

Command rules:

- Use imperative names.
- Keep command objects immutable.
- Include only input required by the use case.
- Do not include HTTP request objects.
- Do not include TypeORM entities.
- Do not expose provider SDK types.
- Define transaction boundaries explicitly.
- Return only information required by the caller.

## Queries

A query retrieves data without intentionally changing business state.

Examples:

- Get user profile
- List active sessions
- Search users
- Get analytics summary

Query rules:

- Use read-oriented names.
- Do not mutate domain state.
- Select only fields required by the result.
- Use read models where appropriate.
- Define pagination and ordering explicitly.
- Avoid unbounded result sets.

## Use Cases

A use case executes one business operation.

Command use cases belong in `application/use-cases/commands`.

Query use cases belong in `application/use-cases/queries`.

A use case should:

- accept one command or query
- coordinate domain behavior
- depend on ports rather than implementations
- define its transaction boundary
- return an explicit result
- remain independent of transport and provider details

Do not create a large service containing unrelated behavior.

## Bus Libraries

Use `@nestjs/cqrs` only when it is already established or when bus-based dispatch, handlers, events, sagas, or pipeline behavior provide a concrete benefit.

Do not add a command bus or query bus solely because commands and queries are separated.
