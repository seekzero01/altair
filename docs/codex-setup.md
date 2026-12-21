# First Codex session in Altair

## Prepare a clean checkout

Install Git, Node.js 24 and [pnpm](https://pnpm.io/installation). Use
pnpm 11.11.0 as pinned in the root [package.json](../package.json).
From the root of a fresh clone, check that Git reports no changes and
the versions match before installing dependencies.

```sh
git status --short
node --version
pnpm --version
pnpm install --frozen-lockfile
```

If registry access fails, check connectivity and request access as needed.
Keep signature checks enabled and leave the lockfile intact.

## Install and sign in

Install the [Codex CLI](https://developers.openai.com/codex/cli/)
as your user. Reopen the terminal if needed to refresh your PATH.

```sh
curl -fsSL https://chatgpt.com/codex/install.sh | sh
codex --version
codex login
codex login status
```

Choose ChatGPT and complete [sign-in](https://developers.openai.com/codex/auth/)
in the browser. Skip `codex login` if already signed in. Keep credentials
in the CLI's user-level storage, outside Git. Never paste tokens into prompts,
logs or tracked files.

Run `codex` at the repository root to start an interactive session.
Keep writes scoped to the workspace and command network access restricted.
Review requests for extra permissions individually.

## Check instruction loading

Codex [loads instructions](https://developers.openai.com/codex/guides/agents-md/)
from the repository root down to the starting directory. Start a fresh
session for each directory. From the root, run these read-only checks.

```sh
prompt='First identify the repository instructions supplied at startup and a distinctive rule from each. Do not open or search for instruction files. Then read only the architecture overview and relevant package manifests to name the architecture path, active app boundaries and applicable pnpm checks from the root. No edits or tests. Limit the answer to 140 words.'
for dir in . apps/web apps/api; do
  echo "$dir"
  codex exec --ephemeral --sandbox read-only -C "$dir" "$prompt" || break
done
```

Compare the answers with [architecture](architecture.md) and
[quality gates](quality-gates.md). If a rule is missing, check the starting
directory and any `AGENTS.override.md` in the same directory as the missing
instructions, then start a new session.

## ALT-14 verification

On 2026-12-21, a clean clone of `c6d9e3d` passed the frozen install with
Node.js 24.14.1 and pnpm 11.11.0. After adding the API instructions,
three fresh Codex CLI 0.179.0 sessions used an existing ChatGPT login.
The following results cover repository instructions only.

- **Root** loaded `AGENTS.md` and identified the ban on importing API
  implementation code into the web app.
- **Web** loaded the root rules and `apps/web/AGENTS.md`. It identified
  the requirement to read the installed Next.js docs before writing code.
- **API** loaded the root rules and `apps/api/AGENTS.md`. It identified
  runtime schema validation and both filtered API test commands.

All three named `docs/architecture.md`, distinguished the Next.js HTTP
client from the NestJS API, and placed business rules in services.
They identified `pnpm lint`, `pnpm format`, `pnpm typecheck`, `pnpm test`,
`pnpm test:integration` and `pnpm build`. The worker, database and shared
contracts are planned components.
