# Altair architecture

Altair aims to connect deployments to changes in operational metrics and help
engineers investigate regressions. The current implementation provides a web
starter page and an HTTP API. Deployment ingestion and analysis are planned.

## Running components

- **Web** (`apps/web`). Next.js renders the [home page](../apps/web/src/app/page.tsx)
  and forwards unmatched API requests. The page currently makes no API calls.
  Web code consumes public HTTP responses and must not import API implementation code.
- **API** (`apps/api`). NestJS runs as a separate process. The
  [root module](../apps/api/src/app.module.ts) wires the controller and service
  together. Controllers handle HTTP input and responses. Services own business rules.

## How a request reaches the API

1. A client requests `GET /api/health` from the web origin.
2. If no web route matches, the [Next.js fallback rewrite](../apps/web/next.config.ts)
   forwards the request to `${API_URL}/api/health`, preserving the prefix.
3. NestJS applies the [global `api` prefix](../apps/api/src/configure-api.ts).
   The [health handler](../apps/api/src/app.controller.ts) returns HTTP 200
   with `{"status":"ok"}`. This checks liveness only. It makes no downstream calls.

The other route, `GET /api`, calls [AppService](../apps/api/src/app.service.ts)
and returns `Hello World!`. The [HTTP integration tests](../apps/api/test/app.e2e-spec.ts)
exercise NestJS directly, so they do not verify the Next.js rewrite.

## Validation and public contracts

- **Startup.** Before listening, the API [validates its environment](../apps/api/src/environment.ts).
  The port defaults to 3001. Optional Observe credentials must be supplied together.
- **Requests.** Treat input as untrusted even when it arrives through the web app.
  Bind a runtime schema to each external input that needs validation. The global
  validation pipe returns HTTP 400 with `Invalid request.` on schema failure.
  The integration suite demonstrates this with a test-only route.
- **Responses.** Define the public fields explicitly. Keep database records,
  internal errors and secrets out of responses. When changing a response, check
  existing consumers and test the HTTP status and response shape.

## Planned components

These paths describe intended ownership. None is part of the current request flow.

| Path                 | Intended responsibility                                                         |
| -------------------- | ------------------------------------------------------------------------------- |
| `apps/worker`        | Run asynchronous processing outside the HTTP server and validate incoming jobs. |
| `packages/database`  | Manage PostgreSQL access and Prisma migrations for server-side code.            |
| `packages/contracts` | Share public request and response schemas independently of NestJS and Prisma.   |

## Architecture decisions

See [ADR 0001](decisions/0001-modular-monolith.md) for the API boundary.
For a new decision, copy the [decision template](decisions/template.md) to
`docs/decisions/NNNN-short-title.md`, use the next available number and link
the record here. Update this overview when the implementation changes.

See [quality gates](quality-gates.md) for verification commands.
