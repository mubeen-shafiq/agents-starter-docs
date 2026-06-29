# API Repositories

Repositories own frontend API communication and DTO mapping.

They are plain TypeScript functions by default. Use an object or class only when the project already has that convention or shared instance configuration is required.

## Responsibilities

A repository may:

- Build endpoint paths.
- Pass query parameters.
- Send request bodies.
- Call the shared HTTP client.
- Receive transport DTOs.
- Map DTOs into frontend entities.
- Normalize feature-specific API details.

A repository must not:

- Call React hooks.
- Use query or mutation hooks.
- Read React context.
- Show notifications.
- Navigate routes.
- Render UI.
- Store component state.
- Invalidate caches.
- Read form state.

## DTOs And Entities

Use DTOs for transport contracts and entities for frontend application models.

Create an explicit mapper when:

- API field names differ from frontend names.
- Dates require parsing.
- Nullable fields need normalization.
- Several API fields become one UI value.
- Provider-specific values should not leak into components.
- The frontend needs a stable shape across API changes.

Example:

```typescript
export type UserResponseDto = {
  id: string;
  email: string;
  display_name: string | null;
};

export type User = {
  id: string;
  email: string;
  displayName: string;
};

export function mapUserDto(dto: UserResponseDto): User {
  return {
    id: dto.id,
    email: dto.email,
    displayName: dto.display_name ?? dto.email,
  };
}
```

Do not create a mapper when the API response is already the exact stable internal shape and no transformation is needed.

## Placement

Use module-level repositories for resources shared by several features:

```text
modules/users/repositories/users.repository.ts
```

Use feature-level repositories for feature-specific API calls:

```text
modules/users/features/auth/repositories/auth.repository.ts
```

Avoid one application-wide repository containing unrelated endpoints.

## Error Handling

The shared HTTP client should normalize raw transport errors into a safe application error shape.

Repositories may translate feature-specific error details, but UI presentation belongs in feature hooks or components.
