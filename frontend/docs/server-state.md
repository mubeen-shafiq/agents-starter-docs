# Server-State Management

Use the approved server-state library for remote data. Do not duplicate server state in local component state or a global client store without a verified requirement.

## Query Ownership

Query hooks belong to the feature that consumes the operation.

Recommended structure:

```text
features/profile/queries/
+-- profile-query-keys.ts
+-- profile-query-options.ts
+-- use-profile-query.ts
```

Every variable that affects returned data must appear in the query key.

Example:

```typescript
export const profileQueryKeys = {
  all: ["profile"] as const,
  detail: (userId: string) => [...profileQueryKeys.all, userId] as const,
};
```

Pass cancellation signals to repository calls when the HTTP client supports them.

## Query Configuration

Define global defaults intentionally in `core/query`.

For important queries, decide:

- query key
- stale time
- retry behavior
- refetch behavior
- enabled condition
- placeholder or initial data
- pagination
- transformation
- error behavior

Do not disable retries, refetching, or caching globally to solve one local issue.

## Mutations

Mutation hooks belong in the owning feature.

A mutation hook may:

- call a repository mutation
- own pending and error lifecycle
- update or invalidate affected cache entries
- handle optimistic updates when rollback behavior is clear
- expose feature-level callbacks

Do not invalidate every query after every mutation. Update or invalidate only affected cache entries.

## Page Coordination

Navigation, notifications, and page-level orchestration normally belong in feature hooks or pages, not repositories.

For each mutation, define:

- duplicate-submission behavior
- disabled state
- pending state
- error presentation
- success behavior
- cache update or invalidation
- navigation behavior
