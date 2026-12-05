# Project guidance

## Project overview

GpsLocationTracer is a pnpm TypeScript monorepo for a self-hosted Google Maps location history tracker. The main applications are the Next.js web app (`apps/web`) and the polling worker (`apps/worker`). Shared packages provide database access and migrations (`packages/db`), Google Maps cookie/RPC handling (`packages/gmaps-client`), and alert delivery (`packages/notifications`). PostgreSQL with PostGIS stores location history.

## Repository conventions

- Use pnpm and preserve the workspace package boundaries. Shared behavior belongs in the relevant `packages/*` package rather than being duplicated across apps.
- Follow the existing TypeScript, React, Next.js App Router, Drizzle ORM, and SQL migration patterns in nearby files.
- Keep Google Maps endpoint parsing and session cookie handling isolated in `packages/gmaps-client`; do not log or expose cookie contents, session secrets, or credentials.
- Treat location data as sensitive. Preserve authentication, encrypted cookie storage, and server-side filtering when changing data flows.
- When changing the database schema, update `packages/db/src/schema.ts` and add a Drizzle migration using the existing migration workflow. Do not edit generated migration metadata by hand unless the change specifically requires it.
- Keep the poller's default interval and jitter behavior intact unless the task calls for changing it.
- Keep offline map assets and Range support working when changing map or tile serving code. Large generated map assets in `tiles/` are not source files.
- Do not commit `.env` files, exported cookies, credentials, database backups, or generated tile files.

## Common commands

Run these from the repository root:

- `pnpm install` — install workspace dependencies.
- `pnpm dev:web` — start the web app.
- `pnpm dev:worker` — start the polling worker.
- `pnpm --filter @app/worker sync-once` — run one worker sync.
- `pnpm build` — build the web app.
- `pnpm typecheck` — typecheck every workspace package.
- `pnpm db:generate` — generate a Drizzle migration after schema changes.
- `pnpm db:migrate` — apply database migrations; requires a valid `DATABASE_URL` and an available PostgreSQL/PostGIS database.

## Change verification

- Run `pnpm typecheck` for TypeScript changes when dependencies are installed.
- Run `pnpm build` for web UI, routing, or build configuration changes.
- Database changes should be checked against the generated migration and applied to a disposable/local database when available.
- No test script is currently defined at the root or in workspace package manifests; do not assume a test command exists.
