# Backend Template Customization

<!-- REQUIRED: Replace placeholder values before using this template in a production project. -->

Use this file to adapt `backend/AGENTS.md` to a real backend project. A copied template with unresolved placeholders must be treated as incomplete.

## Required Project Facts

- Project name: `<REQUIRED>`
- Project purpose: `<REQUIRED>`
- Package manager: `<REQUIRED>`
- Node.js version: `<REQUIRED>`
- TypeScript version: `<REQUIRED>`
- NestJS version: `<REQUIRED>`
- TypeORM version: `<REQUIRED>`
- PostgreSQL version: `<REQUIRED>`
- Redis version: `<REQUIRED>`
- BullMQ version: `<REQUIRED>`
- Source directory: `<REQUIRED>`
- Path aliases: `<REQUIRED>`
- Deployment target: `<REQUIRED>`

## Commands

Do not invent commands. Replace each value with a command that exists in the target project.

- Install command: `<REQUIRED>`
- Development command: `<REQUIRED>`
- Type-check command: `<REQUIRED>`
- Lint command: `<REQUIRED>`
- Format check command: `<REQUIRED>`
- Unit test command: `<REQUIRED>`
- Integration test command: `<REQUIRED>`
- End-to-end test command: `<REQUIRED>`
- Production build command: `<REQUIRED>`
- Database migration generate command: `<REQUIRED>`
- Database migration run command: `<REQUIRED>`
- Database migration revert command: `<REQUIRED>`
- Database reset command: `<REQUIRED>`

If a category is intentionally unsupported, write `not supported` and explain why.

## Architecture Values

- Module directory: `<REQUIRED>`
- Shared directory: `<REQUIRED>`
- Core directory: `<REQUIRED>`
- Domain layer path: `<REQUIRED>`
- Application layer path: `<REQUIRED>`
- Infrastructure layer path: `<REQUIRED>`
- Presentation layer path: `<REQUIRED>`
- Public module API convention: `<REQUIRED>`
- Dependency injection token convention: `<REQUIRED>`

## API And Security

- Authentication model: `<REQUIRED>`
- Authorization model: `<REQUIRED>`
- Tenant or organization boundary: `<REQUIRED>`
- Request validation library: `<REQUIRED>`
- Error response shape: `<REQUIRED>`
- Pagination convention: `<REQUIRED>`
- Idempotency convention: `<REQUIRED>`
- Rate limiting convention: `<REQUIRED>`
- Secret source: `<REQUIRED>`
- Sensitive logging rules: `<REQUIRED>`

## Persistence

- Database connection configuration path: `<REQUIRED>`
- Migration directory: `<REQUIRED>`
- TypeORM entity directory: `<REQUIRED>`
- Domain entity directory: `<REQUIRED>`
- Repository port convention: `<REQUIRED>`
- Repository implementation convention: `<REQUIRED>`
- Transaction strategy: `<REQUIRED>`
- Test database strategy: `<REQUIRED>`

## Redis And BullMQ

- Redis configuration path: `<REQUIRED>`
- Redis key namespace: `<REQUIRED>`
- Cache serialization format: `<REQUIRED>`
- Cache TTL convention: `<REQUIRED>`
- Redis failure policy: `<REQUIRED>`
- BullMQ configuration path: `<REQUIRED>`
- Queue naming convention: `<REQUIRED>`
- Job payload versioning convention: `<REQUIRED>`
- Retry and backoff defaults: `<REQUIRED>`
- Worker shutdown policy: `<REQUIRED>`

## Third-Party Integrations

- Integration providers: `<REQUIRED>`
- Port naming convention: `<REQUIRED>`
- Adapter naming convention: `<REQUIRED>`
- Timeout defaults: `<REQUIRED>`
- Retry policy: `<REQUIRED>`
- Idempotency policy: `<REQUIRED>`
- Provider error translation: `<REQUIRED>`
- Test substitute strategy: `<REQUIRED>`

## Protected And Generated Files

Protected files must not be changed without explicit approval.

- Protected files: `<REQUIRED>`
- Generated files: `<REQUIRED>`
- Generated file command: `<REQUIRED>`
- Files that must not be committed: `<REQUIRED>`

## Dependency Policy

- Allowed dependency categories: `<REQUIRED>`
- Prohibited dependency categories: `<REQUIRED>`
- Approval required before adding packages: `<REQUIRED>`
- License review requirement: `<REQUIRED>`
- Security review requirement: `<REQUIRED>`

## Production Readiness Checklist

Before presenting the customized template as ready:

- All `<REQUIRED>` values are replaced or explicitly marked `not supported`.
- Commands are verified against `package.json`.
- Framework versions are checked against the lockfile.
- Authentication and authorization models are explicit.
- Database migration and rollback commands are real project commands.
- Redis and BullMQ failure behavior is documented.
- Integration timeout, retry, and idempotency policies are documented.
- Protected and generated files are documented.
- No secrets, private URLs, or realistic credentials are included.
- `backend/AGENTS.md` links to any required companion docs.
