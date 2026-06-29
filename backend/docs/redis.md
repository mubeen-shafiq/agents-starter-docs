# Redis

Redis is infrastructure. Domain and application code must not depend on ioredis types.

## Access Pattern

Access Redis through explicitly named capabilities, such as:

- feature-specific cache port
- distributed-lock port
- rate-limit adapter
- session-store port
- queue adapter

Do not expose raw Redis commands across the application.

## Required Decisions

Every Redis use must define:

- key format
- namespace
- value schema
- serialization format
- TTL
- invalidation behavior
- cache-miss behavior
- Redis-unavailable behavior
- ownership
- whether stale values are acceptable

Example key pattern:

```text
<application>:<environment>:<module>:<resource>:<identifier>:<version>
```

## Failure Behavior

Do not cache data without an expiration or invalidation strategy.

Do not store sensitive plaintext values unless explicitly required and reviewed.

Do not use Redis as the authoritative source for durable business state unless the architecture explicitly defines it that way.

Use pipelining or batch operations where several independent Redis commands can be issued together.

## Locks

Do not use distributed locks without defining:

- lock ownership
- lease duration
- renewal behavior
- release safety
- failure recovery
- idempotency fallback
