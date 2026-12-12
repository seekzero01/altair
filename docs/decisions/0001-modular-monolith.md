# 0001. Keep the HTTP API in one modular NestJS application

**Status** — Accepted

## Context

Altair will correlate deployments with metrics and use that evidence in
investigations. These features will evolve together while their boundaries
are still being defined. The [current API](../architecture.md) has one root
module and two routes.

## Decision

Deploy one NestJS HTTP application. As features arrive, group their controllers
and services into modules by business capability. A module exposes the operations
other modules need through exported providers and keeps its storage details private.

For example, an investigation module could request deployment metadata through
an operation exported by the deployment module. It should not query that module's
tables directly. The web app remains a separate HTTP client. The planned worker
will run long-running jobs in a separate process.

## Alternatives

- **One undivided module** keeps the starter API simple. Keeping every feature
  there as the API grows would obscure ownership and allow callers to depend
  on internal storage details.
- **A service per capability** allows independent releases and scaling. It also
  adds network failures, version coordination and separate deployment pipelines
  before Altair has demonstrated a need for that independence.

## Consequences

Calls between API modules stay in process. Developers can change collaborating
modules in one release and exercise them together in integration tests.
The API scales and deploys as a unit, and a process failure affects every HTTP
module. Reviewers must check imports and reject access to another module's
private providers or data.

## When to revisit

Reconsider extracting a module if production measurements show that one workload
needs independent scaling or failure isolation, or if coordinated releases
repeatedly delay changes. Record the evidence and migration plan in a new decision.
