# Backend Example: Users Auth Feature

This Markdown example demonstrates the backend golden path without creating a runnable project.

Golden path:

```text
HTTP Controller
    -> Command
    -> Use Case
    -> Port
    -> Infrastructure Adapter
    -> Domain or Response Result
```

## Example File Layout

```text
src/
+-- modules/
|   +-- users/
|       +-- users.module.ts
|       +-- public-api.ts
|       +-- features/
|           +-- auth/
|               +-- domain/
|               |   +-- policies/
|               |       +-- can-user-login.policy.ts
|               +-- application/
|               |   +-- commands/
|               |   |   +-- login-user.command.ts
|               |   +-- ports/
|               |   |   +-- outbound/
|               |   |       +-- user-credentials.repository-port.ts
|               |   |       +-- password-hasher.port.ts
|               |   +-- use-cases/
|               |       +-- commands/
|               |           +-- login-user.use-case.ts
|               +-- infra/
|               |   +-- persistence/
|               |       +-- typeorm/
|               |           +-- repositories/
|               |               +-- typeorm-user-credentials.repository.ts
|               +-- presentation/
|                   +-- http/
|                       +-- controllers/
|                       |   +-- auth.controller.ts
|                       +-- dto/
|                       |   +-- login-request.dto.ts
|                       +-- presenters/
|                           +-- auth.presenter.ts
```

## Command

The command contains only use-case input.

```typescript
export class LoginUserCommand {
  readonly type = "users.auth.login";

  constructor(
    readonly email: string,
    readonly password: string,
    readonly requestId: string,
  ) {}
}
```

## Ports

The use case depends on application-owned capabilities, not TypeORM or provider SDKs.

```typescript
export interface UserCredentialsRepositoryPort {
  findForLogin(email: string): Promise<UserCredentials | null>;
}

export interface PasswordHasherPort {
  compare(input: {
    plainText: string;
    passwordHash: string;
  }): Promise<boolean>;
}
```

## Domain Policy

Reusable business decisions belong in a specifically named policy.

```typescript
export class CanUserLoginPolicy {
  evaluate(user: UserCredentials): boolean {
    return user.status === "active" && user.emailVerified;
  }
}
```

## Use Case

The use case coordinates business behavior and depends on ports.

```typescript
export class LoginUserUseCase {
  constructor(
    private readonly users: UserCredentialsRepositoryPort,
    private readonly passwordHasher: PasswordHasherPort,
    private readonly canUserLogin: CanUserLoginPolicy,
  ) {}

  async execute(command: LoginUserCommand): Promise<LoginUserResult> {
    const user = await this.users.findForLogin(command.email);

    if (!user || !this.canUserLogin.evaluate(user)) {
      throw new InvalidLoginError();
    }

    const passwordMatches = await this.passwordHasher.compare({
      plainText: command.password,
      passwordHash: user.passwordHash,
    });

    if (!passwordMatches) {
      throw new InvalidLoginError();
    }

    return {
      userId: user.id,
      email: user.email,
    };
  }
}
```

## Infrastructure Adapter

The TypeORM implementation stays in infrastructure and maps persistence data into application/domain shapes.

```typescript
export class TypeOrmUserCredentialsRepository
  implements UserCredentialsRepositoryPort
{
  async findForLogin(email: string): Promise<UserCredentials | null> {
    const record = await this.repository.findOne({
      where: { email },
      select: ["id", "email", "passwordHash", "status", "emailVerified"],
    });

    return record ? mapUserCredentialsRecord(record) : null;
  }
}
```

## Controller And Presenter

The controller maps HTTP input into a command and delegates to the use case.

```typescript
@Controller("auth")
export class AuthController {
  constructor(
    private readonly loginUser: LoginUserUseCase,
    private readonly presenter: AuthPresenter,
  ) {}

  @Post("login")
  async login(@Body() body: LoginRequestDto): Promise<LoginResponseDto> {
    const result = await this.loginUser.execute(
      new LoginUserCommand(body.email, body.password, body.requestId),
    );

    return this.presenter.login(result);
  }
}
```

## Ownership Notes

- Controllers do not contain business rules.
- Use cases do not depend on TypeORM, Redis, BullMQ, HTTP, or provider SDKs.
- Repository ports are owned by the application layer.
- TypeORM implementations stay in infrastructure.
- Domain policies hold reusable business decisions.
- Presenters control response shape.
