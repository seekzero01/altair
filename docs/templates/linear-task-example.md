# Test rejection of whitespace around API port numbers

[Template](linear-task.md) · Illustrative Linear fields only

| Priority | Labels                   | Estimate | Parent                 | Blocked by |
| -------- | ------------------------ | -------- | ---------------------- | ---------- |
| Medium   | `backend`, `reliability` | 1 point  | API startup validation | None       |

## Context

The API rejects padded ports, but its tests do not cover them. A future change
to numeric parsing could silently accept spaces in a deployment setting.

## Objective

Catch regressions that allow leading or trailing spaces in `PORT`.

## Requirements

- Cover both cases in the API environment tests with synthetic values.
- Preserve the existing error message and valid port behavior.

## Acceptance criteria

- [ ] `" 3001"` and `"3001 "` each trigger an error containing `PORT must be an integer`.
- [ ] All 12 existing cases still pass, including the default port and valid boundaries.

## Out of scope

Changes to the parser, credentials, web app, deployment configuration or dependencies.

## References

- [Port parser](../../apps/api/src/environment.ts) and [environment tests](../../apps/api/src/environment.spec.ts)
- [Startup validation](../architecture.md#validation-and-public-contracts)
- [Quality gates](../quality-gates.md)

---

### Example PR note

This rehearsal used a temporary copy of the API tests at `c9de806`. The branch
name below is illustrative. No API changes or PR were created.

- **Branch** — `test/alt-18-cover-padded-ports` from `c9de806` for the demonstration.
- **Proposed diff** — Add two inputs to the invalid port table.

```diff
-  it.each(["", "-1", "0", "65536", "3.5", "socket"])("should reject invalid PORT %j", (PORT) => {
+  it.each(["", "-1", "0", "65536", "3.5", "socket", " 3001", "3001 "])("should reject invalid PORT %j", (PORT) => {
```

- **Verification** — Run the focused suite before and after the edit. Expect
  12 then 14 passing cases. Run the [quality gates](../quality-gates.md) on the actual branch.
- **Rollback** — Remove the two added values and rerun the suite. Expect the original 12 cases to pass.

- **Final diff** — The temporary copy matched the one-line patch above.
- **Commands run** — `node_modules/.bin/vitest run src/environment.spec.ts` in the
  temporary API directory passed 12 of 12 before and 14 of 14 after the patch.
- **Failures** — None.
- **Skipped checks** — Repository lint, typecheck, full tests, build and audit
  were outside this isolated test rehearsal. Run them for the actual change.
- **Remaining risks** — The focused tests exercise the parser directly. They
  do not test how a deployment platform passes environment variables to Node.js.
