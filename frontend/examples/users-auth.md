# Frontend Example: Users Auth Feature

This Markdown example demonstrates the frontend golden path without creating a runnable project.

Golden path:

```text
Route
    -> Feature Page
    -> Mutation Hook
    -> API Repository
    -> DTO Mapper
    -> Internal Entity
    -> Feature Component
    -> Shared UI
```

## Example File Layout

```text
src/
+-- app/
|   +-- login/
|       +-- page.tsx
+-- modules/
|   +-- users/
|       +-- features/
|           +-- auth/
|               +-- components/
|               |   +-- login-form.tsx
|               +-- mutations/
|               |   +-- use-login-mutation.ts
|               +-- pages/
|               |   +-- login-page.tsx
|               +-- repositories/
|               |   +-- auth.repository.ts
|               |   +-- dto/
|               |   |   +-- login-response.dto.ts
|               |   +-- mappers/
|               |       +-- auth.mapper.ts
|               +-- schemas/
|               |   +-- login.schema.ts
|               +-- types/
|               |   +-- authenticated-user.ts
|               +-- index.ts
+-- shared/
    +-- ui/
        +-- button.tsx
        +-- input.tsx
```

## Route

The route stays thin and imports the feature page.

```tsx
import { LoginPage } from "@/modules/users/features/auth";

export default function Page() {
  return <LoginPage />;
}
```

## Entity, DTO, And Mapper

The DTO reflects the API response. The entity is the frontend shape.

```typescript
export type LoginResponseDto = {
  user: {
    id: string;
    email: string;
    display_name: string | null;
  };
};

export type AuthenticatedUser = {
  id: string;
  email: string;
  displayName: string;
};

export function mapAuthenticatedUserDto(
  dto: LoginResponseDto,
): AuthenticatedUser {
  return {
    id: dto.user.id,
    email: dto.user.email,
    displayName: dto.user.display_name ?? dto.user.email,
  };
}
```

## Repository

The repository owns transport and mapping. It does not navigate, show notifications, or touch query cache.

```typescript
export type LoginInput = {
  email: string;
  password: string;
};

export async function login(input: LoginInput): Promise<AuthenticatedUser> {
  const response = await httpClient.post<LoginResponseDto>("/auth/login", input);

  return mapAuthenticatedUserDto(response);
}
```

## Mutation Hook

The mutation hook owns mutation lifecycle and cache behavior.

```typescript
export function useLoginMutation() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: login,
    onSuccess: (user) => {
      queryClient.setQueryData(["auth", "current-user"], user);
    },
  });
}
```

## Feature Page And Component

The page coordinates feature behavior. The form renders UI and calls feature callbacks.

```tsx
export function LoginPage() {
  const loginMutation = useLoginMutation();

  return (
    <LoginForm
      isPending={loginMutation.isPending}
      error={loginMutation.error}
      onSubmit={(values) => loginMutation.mutate(values)}
    />
  );
}
```

```tsx
export function LoginForm(props: LoginFormProps) {
  return (
    <form onSubmit={props.onSubmit}>
      <Input name="email" type="email" autoComplete="email" />
      <Input name="password" type="password" autoComplete="current-password" />
      <Button type="submit" disabled={props.isPending}>
        Sign in
      </Button>
    </form>
  );
}
```

## Ownership Notes

- Login API details stay in the auth repository.
- Cache updates stay in the mutation hook.
- Route composition stays in the route file.
- Business-specific UI stays in the auth feature.
- Shared UI primitives stay in `shared/ui`.
- API DTOs do not leak through the component tree.
