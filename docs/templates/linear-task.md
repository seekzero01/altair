# Altair engineering task

Use the [Linear template](https://linear.app/userelay/settings/teams/ALT/templates/issue/4be98ef3-9882-47c9-8013-2d8c7ef2b578/edit)
or copy the six sections below. See the [worked example](linear-task-example.md).

**Title** — Start with an action verb and an object. Add context only when useful.
For example, use “Fix duplicate deployment events” and leave type prefixes like
`[BUG]` to Linear labels.

## Context

What problem exists today and who is affected?

## Objective

Describe one observable outcome. For small tasks, keep only the objective and acceptance criteria.

## Requirements

List the behavior, permitted scope and technical constraints. Leave implementation choices open where possible.

## Acceptance criteria

- [ ] Given a specific input or starting state, what result proves success?
- [ ] Which edge case or existing behavior must verification cover?

## Out of scope

What should remain unchanged or be handled separately?

## References

Link relevant code, docs and any spec in docs/specs/. Add the branch and PR when available. Use Linear’s Blocks and Blocked by for dependencies.

---

### Using Linear

- Aim for one independently testable outcome per issue, usually a few hours to
  two working days. Split larger deliverables into a parent and subtasks, each
  with its own acceptance criteria and a separate PR when practical.
- Set priority, estimate, parent and milestone in their native fields when relevant.
  Choose available labels for type, domain or quality, such as `improvement`,
  `backend` or `reliability`. These are examples.
- **Ready** — The objective, requirements and checks are clear, the scope is
  manageable and blocking dependencies are resolved.
- **Done** — Acceptance criteria and [quality gates](../quality-gates.md) pass,
  review is complete, the PR is merged and affected docs are current.

### Optional implementation note for the PR

- **Branch and proposed diff** — Identify the base revision and show the patch before editing.
- **Verification and rollback** — State the expected results and how to undo and verify the change.
- **Final diff** — Link the PR and explain any scope changes.
- **Commands run** — Record actual results, failures, retries and skipped checks with reasons.
- **Remaining risks** — Identify any follow-up or unverified behavior.
