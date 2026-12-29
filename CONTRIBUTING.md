# Contributing

## Requirements

- Node.js 20.9 or newer
- Bun 1.2 or newer
- A PostgreSQL database
- A Cloudinary account if you want to test image uploads

## Local setup

1. Fork and clone the repo, then install dependencies:

   ```bash
   bun install
   ```

2. Create your env file:

   ```bash
   cp .env.example .env
   ```

   Set `DATABASE_URL` and `DIRECT_URL`. They can point at the same Postgres
   database. Set `AUTH_SECRET` to a random value (`openssl rand -hex 32`). Add
   the Cloudinary keys if you need uploads. `GEMINI_API_KEY` is optional:
   without it ID verification falls back to local OCR and the AI features are
   skipped.

3. Generate the Prisma client and apply migrations:

   ```bash
   bun run db:generate
   bun run db:deploy
   ```

   `bun run db:push` syncs the schema without migration history, which is fine
   for a throwaway local database.

4. Load the demo data:

   ```bash
   bun run db:seed
   ```

5. Start the dev server:

   ```bash
   bun run dev
   ```

   Open http://localhost:3000. `GET /api` returns a small health response.

To go back to a clean database with no demo data, run
`bun scripts/db-wipe.ts --yes`. It deletes students, projects, votes, comments,
winners, media and cycles, then creates a fresh active cycle.

## Scripts

| Command | What it does |
| --- | --- |
| `bun run dev` | Start Next.js on port 3000 |
| `bun run build` | Production build into `.next/standalone` |
| `bun run start` | Run the standalone production server |
| `bun run lint` | Run ESLint |
| `bun run test` | Unit tests for achievements and AI feedback |
| `bun scripts/e2e-test.ts` | Smoke test against a dev server it starts itself |
| `bun run db:generate` | Generate the Prisma client |
| `bun run db:push` | Push the schema to the database |
| `bun run db:deploy` | Apply committed Prisma migrations |
| `bun run db:migrate` | Create or apply a migration during development |
| `bun run db:seed` | Load demo students, projects and cycles |
| `bun scripts/db-wipe.ts --yes` | Wipe data and recreate the active cycle |
| `bun run db:studio` | Open Prisma Studio |

The e2e script starts its own dev server, so port 3000 needs to be free. It
also expects a `.env` file and a reachable database.

## Project layout

```text
src/app        Pages and API route handlers
src/components Shared UI, with shadcn primitives in src/components/ui
src/lib        Auth, cycles, AI, achievements, feedback, media and queries
prisma/        Prisma schema, migrations and seed script
scripts/       Maintenance scripts and the e2e smoke test
docs/          Architecture notes
```

`docs/architecture.md` covers the main flows: authentication, weekly cycles,
AI jobs, achievements and media.

## Making changes

- Branch from `main` and keep pull requests focused.
- Run `bun run lint` and `bun run test` before opening a PR.
- Run `bun scripts/e2e-test.ts` if you touched auth, verification, submissions,
  voting, comments, rollover, achievements or the AI jobs.
- If you change `prisma/schema.prisma`, add a migration and commit it with the
  schema change. Do not edit migrations that are already committed.
- Never commit `.env` files or secrets. `.env.example` is the only env file in
  git.
- Say what changed and why in the PR description. Add screenshots for UI work.
