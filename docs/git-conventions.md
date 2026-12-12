# Git branching and commit messages

Use one short-lived branch per task and one commit per logical change.
For example, the branch `feat/alt-12-document-architecture` contains a
`docs` commit because the change documents an existing design.

## Branch names

```text
<type>/alt-<number>-<short-description>
```

Use lowercase letters, digits and hyphens. Start the description with a verb.
Use the Linear issue ID when one exists. For untracked work, omit the ID,
as in `docs/clarify-local-setup`.

| Prefix      | Use for                                | Example                                   |
| ----------- | -------------------------------------- | ----------------------------------------- |
| `feat/`     | Planned feature work                   | `feat/alt-31-add-deployment-history`      |
| `fix/`      | Routine bug fixes                      | `fix/alt-32-handle-duplicate-events`      |
| `hotfix/`   | Urgent production fixes                | `hotfix/alt-33-restore-webhook-delivery`  |
| `docs/`     | Documentation-only tasks               | `docs/alt-34-explain-api-setup`           |
| `refactor/` | Restructuring without behavior changes | `refactor/alt-35-extract-port-validation` |
| `chore/`    | Maintenance and tooling                | `chore/alt-36-update-pnpm`                |

## From branch to merge

Start with a clean working tree. For a new task, update `main` and create the
branch from it. Replace the sample issue ID and description with your own.

```bash
git status --short --branch
git switch main
git pull --ff-only origin main
git switch -c feat/alt-31-add-deployment-history
```

1. Keep the diff focused on the task. Split unrelated work into another branch.
2. Review and test each change before committing. Push the branch with
   `git push -u origin HEAD` when ready for review.
3. Open a pull request against `main`. Link the Linear issue, explain the
   change and include test results and any rollout or rollback steps.
4. Wait for the [quality gates](quality-gates.md) and human review. If
   squashing, check that the final commit message follows the rules below.
5. After merging, delete the merged branch and start the next task from
   an updated `main`.

For a production hotfix, first confirm which commit is deployed. If `main`
contains unreleased changes, branch from the deployed tag or commit and
coordinate the release separately. Bring the fix back to `main` and verify it
there so the next deployment retains the fix.

## Commit messages

Follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).
Consistent types help reviewers scan history and support automated changelogs.

```text
<type>(<scope>): <description>

<why the change is needed and any important trade-offs>

Refs: ALT-<number>
```

- Use a lowercase type. The scope is optional. Choose the affected area,
  such as `api`, `web`, `docker` or `github`. Omit it for repository-wide work.
- Start the description with a lowercase imperative verb such as `add`,
  `fix` or `remove`. Preserve the spelling of names such as GitHub and Next.js.
- Keep the subject to one line of at most 72 characters, including the prefix.
  Leave off the final period.
- Separate the subject, body and footer with blank lines. Explain the reason
  for the change and any consequences that are hard to infer from the diff.
  Wrap body text at 72 characters.
- Use `Refs: ALT-123` to link a related Linear issue. Keep the issue ID out of
  the subject so the change is easy to scan.

## Commit types

| Type       | Purpose                                                    |
| ---------- | ---------------------------------------------------------- |
| `feat`     | Introduce a feature                                        |
| `fix`      | Correct a bug, including an urgent production fix          |
| `refactor` | Restructure code without changing behavior                 |
| `perf`     | Improve performance                                        |
| `build`    | Change the build system or dependencies                    |
| `ci`       | Change continuous integration or deployment workflows      |
| `test`     | Add or update tests                                        |
| `docs`     | Update documentation                                       |
| `style`    | Change code formatting without affecting behavior          |
| `chore`    | Perform routine maintenance outside the other categories   |
| `revert`   | Undo a previous change and identify its commit in the body |

## Examples

Choose the type that describes the main effect of the change. A bug fix and
its regression test belong together in a single `fix` commit.

```text
feat(api): accept GitHub deployment webhooks
fix(web): resolve the dashboard hydration error
ci(github): require integration tests for pull requests
```

### Commit with a body and issue reference

```text
build(api): introduce a multi-stage Docker build

Keep build tools out of the runtime image to reduce its size
and limit the packages shipped to production.

Refs: ALT-22
```

### Breaking change

Mark incompatible public changes with `!` before the colon. Use a
`BREAKING CHANGE:` footer to tell consumers how to migrate.

```text
feat(api)!: use deployment IDs in investigation routes

Service names can match multiple deployments. An explicit deployment
ID makes each investigation link unambiguous.

BREAKING CHANGE: Replace the service name in the investigation URL
with the deployment ID returned by the deployments endpoint.
Refs: ALT-40
```

## Before committing

Stage only the files or hunks that belong to the change. Review the exact
patch Git will commit.

```bash
git status --short
git add -p
git diff --cached
git diff --cached --check
```

Use `git add -- path/to/file` for new files. Check for credentials, local
configuration, generated output and unrelated edits. Run the relevant
[verification commands](quality-gates.md) and resolve failures before committing.
