---
name: nestjs-patterns
description: Conventions for building maintainable NestJS services — module organization, dependency injection, validation, request lifecycle, error handling, config, and testing. Use when writing or reviewing NestJS controllers, providers, modules, or tests.
---

# NestJS Patterns

Apply these when authoring or reviewing NestJS code. Prefer the framework's built-in primitives over ad-hoc solutions.

## Module organization

- Organize by **domain feature**, not by technical layer. One module per bounded concern (`UsersModule`, `BillingModule`), each owning its controllers, providers, DTOs, and entities.
- Keep `AppModule` thin: it wires feature modules and global config. No business logic.
- Export only what other modules legitimately need via `exports`. Everything else stays private to the module.
- A `SharedModule`/`CoreModule` may hold cross-cutting providers (logger, config accessors). Do not turn it into a dumping ground.

## Dependency injection

- Depend on **abstractions via injection tokens**, not concrete classes, wherever the implementation may vary (repositories, external clients, adapters):

```ts
export const PAYMENT_GATEWAY = Symbol('PAYMENT_GATEWAY');

@Module({
  providers: [{ provide: PAYMENT_GATEWAY, useClass: StripeGateway }],
})
export class BillingModule {}

// consumer
constructor(@Inject(PAYMENT_GATEWAY) private readonly gateway: PaymentGateway) {}
```

- **Avoid circular dependencies.** They signal a boundary problem. Extract the shared piece into a third module; use `forwardRef` only as a last resort and document why.
- Prefer constructor injection. Reserve `@Optional()` for genuinely optional collaborators.
- Default scope is singleton — keep providers stateless. Use request scope only when you truly need per-request state, and be aware it makes the whole dependency chain request-scoped (perf cost).

## DTOs and validation

- Every value crossing an external boundary (HTTP body, query, params) is a `class-validator` DTO. No raw `any`, no reading `req.body` directly.
- Enable a global `ValidationPipe` with `whitelist: true`, `forbidNonWhitelisted: true`, `transform: true` so unknown fields are rejected and payloads are typed.

```ts
export class CreateUserDto {
  @IsEmail() email: string;
  @IsString() @MinLength(8) password: string;
}
```

- DTOs are input contracts; do not reuse ORM entities as DTOs. Map explicitly.
- Use separate response DTOs / serialization (`ClassSerializerInterceptor` + `@Exclude`/`@Expose`) so you never leak fields like `passwordHash`.

## Request lifecycle responsibilities

Keep each concern in its dedicated primitive; do not smear logic across them:

- **Guards** — authn/authz decisions (can this request proceed?). Return boolean/throw.
- **Pipes** — validation and transformation of inputs.
- **Interceptors** — cross-cutting wrap-around behavior (logging, timing, response shaping, caching, transactions).
- **Exception filters** — translate thrown errors into consistent HTTP responses.
- **Controllers** — parse request, delegate to a service, return the result. No business rules.
- **Services** — the business logic; unaware of HTTP.

## Consistent errors

- Throw Nest `HttpException` subclasses (`NotFoundException`, `ForbiddenException`, …) from services for expected failures.
- Register a **global exception filter** producing one error envelope shape for every failure (see `api-contract-design`), and mapping unknown errors to 500 without leaking internals.
- Never `catch` just to log and rethrow silently; add context or let it propagate.

## Config and env validation

- Use `@nestjs/config` with `isGlobal: true` and a **validation schema** (Joi or a `class-validator` class) so the app fails fast at boot on missing/invalid env.

```ts
ConfigModule.forRoot({ isGlobal: true, validationSchema: envSchema, validationOptions: { abortEarly: false } });
```

- Access config through the typed `ConfigService`, never `process.env` scattered in code.

## Transactions

- Own transaction boundaries in the service layer, not the repository. Wrap a unit of work in a single transaction (TypeORM `QueryRunner`/`dataSource.transaction`, Prisma `$transaction`).
- Do not perform external side effects (emails, queue publishes) inside a DB transaction — enqueue them via an outbox (see `background-jobs-and-queues`) or fire after commit.

## Testing pyramid

- **Unit tests** dominate: instantiate a service with mocked providers via `Test.createTestingModule` and `overrideProvider`. Fast, no I/O.
- **Integration tests** for repository/DB wiring against a real (containerized) database.
- **E2E tests** with `supertest` against the compiled app for critical routes, covering guards, pipes, and the exception filter end to end.

```ts
const res = await request(app.getHttpServer()).post('/users').send(dto);
expect(res.status).toBe(201);
```

## Anti-patterns

- Business logic in controllers or in guards/interceptors.
- Reusing entities as DTOs; returning entities directly to clients.
- `forwardRef` used to paper over a bad module boundary.
- Reading `process.env` outside the config module.
- Swallowing exceptions; inconsistent error shapes across endpoints.
