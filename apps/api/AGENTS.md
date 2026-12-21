# NestJS API

- Register providers in the owning Nest module and inject services through
  constructors. Keep HTTP mapping in controllers and business rules in services.
- Bind a runtime schema to each untrusted request field or DTO. Follow the
  `@Body` example in `test/app.e2e-spec.ts`. The global pipe in
  `src/configure-api.ts` maps schema failures to HTTP 400 with `Invalid request.`
- Test service rules in colocated Vitest specs. Mock external dependencies.
  Run `pnpm --filter api test` from the repository root.
- For HTTP changes, use `configureApi` in the Supertest suite, exercise the
  `/api` prefix, assert status and response shape, and cover invalid input
  where applicable. Close the app after each test. Run
  `pnpm --filter api test:integration` from the repository root.
