# Altair

## Run the API and web app locally

1. Use Node.js 24.x and pnpm 11.11.0. From the repository root, run `pnpm install --frozen-lockfile`.
2. Create `apps/api/.env` (it can be empty). Run `pnpm --filter api dev`. The API defaults to `http://localhost:3001`.
3. In a second terminal at the repository root, run `API_URL=http://localhost:3001 pnpm --filter web dev`. Open `http://localhost:3000`.
