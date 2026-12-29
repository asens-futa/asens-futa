# Architecture

ASENS FUTA is a Next.js App Router app backed by Prisma and PostgreSQL. Pages
are server components that read through `src/lib`, and browser actions go
through route handlers under `src/app/api`.

## Layout

| Path | Purpose |
| --- | --- |
| `src/app` | Pages, layouts and API route handlers |
| `src/components` | Shared UI, with shadcn primitives in `src/components/ui` |
| `src/lib` | Domain logic and database access |
| `prisma` | Schema, migrations and seed script |
| `scripts` | Operational scripts and the e2e smoke test |
| `docs` | Architecture notes |

Public pages include `/`, `/launchpad`, `/archive`, `/builders`,
`/builder/[matric]`, `/project/[slug]` and `/submit`. Signed-in students also
get `/settings`, with `/verify` and `/admin` (admin only) available alongside
it.

## Auth and identity

Accounts are tied to a verified student identity. There is no email flow.

1. The student uploads an ID card or 100 level document to
   `POST /api/verify-id` (8 MB max). Standard mode expects a matric number
   matching `SEN/XX/XXXX`; custom mode expects a 14 character JAMB number for
   100 level students.
2. `src/lib/verification.ts` reads the image with Gemini when `GEMINI_API_KEY`
   is set, or with `tesseract.js` otherwise. It checks the number format and
   that a full name was read. The raw image is not stored; only its SHA-256
   hash is kept on the student record.
3. A successful check returns a signed grant valid for 10 minutes. The browser
   sends that grant to `POST /api/auth/complete` with a password. The route
   creates or updates the student, hashes the password with scrypt and sets the
   session cookie.
4. Returning students sign in with matric number and password at
   `POST /api/auth/login`. `POST /api/auth/logout` clears the cookie.

Sessions are stateless JWTs in the `asens_session` cookie, signed with
`AUTH_SECRET` and valid for 90 days. The cookie is `httpOnly`, `sameSite=lax`
and `secure` in production. There is no session table and no idle timeout, so a
login lasts 90 days unless the user logs out or `AUTH_SECRET` is rotated.
`getCurrentStudent()` in `src/lib/auth.ts` verifies the cookie and loads the
current student row from the database.

Admin access comes from `Student.isAdmin`. When an account is created or
re-verified through `/api/auth/complete`, the flag is set by `isAdminMatric()`
in `src/lib/admin.ts`, which combines `ADMIN_MATRICS` with the default admin
matric number. Admins can also toggle the flag through
`PATCH /api/admin/students/[id]`.

## Weekly cycles

`src/lib/cycles.ts` runs the competition calendar. A cycle goes from Monday
00:00 WAT to the next Monday 00:00 WAT. Nigeria is UTC+1 all year, so the
conversion is a fixed offset.

`runRollover()` is idempotent and does the following for every active cycle
whose `endDate` has passed:

1. Archives the cycle and crowns the winner in a transaction. The winner is the
   approved, non-disqualified project with the most votes, with the earliest
   submission breaking ties. Voting is locked once the cycle is archived.
2. Judges the week's AI Featured Pick after the archive commits. This runs
   outside the transaction and fails soft.
3. Evaluates achievements for the closed cycle.
4. Creates and generates weekly feedback reports, again failing soft.

It then makes sure an active cycle exists for the current week, creating one if
needed. Rollover is triggered by the Vercel cron at `/api/cron/rollover`
(Sunday 23:00 UTC, which is Monday 00:00 WAT), by admins through
`POST /api/admin/rollover`, or lazily by page loads through `getActiveCycle()`.
Because it is idempotent, all three paths can be called safely.

## AI jobs

AI calls live in `src/lib/ai.ts`. `isAiConfigured()` checks for
`GEMINI_API_KEY`. When the key is missing or a call fails, the callers treat the
result as optional and the rest of the app keeps working.

- **Project explainer.** Generated when an admin approves a project or edits an
  approved project, and stored on `Project.aiSummary`. Existing projects can be
  filled in with `POST /api/admin/ai/backfill-explainers`.
- **Featured Pick.** At rollover, eligible projects for the closed cycle are
  judged with a weighted rubric. The input is blinded: no builder identity,
  votes, comments or URLs. A project needs a weighted score of at least 60 to
  be published. The pick has its own lifecycle on the cycle row and is
  idempotent by default, so repeated rollovers cannot replace it. Admins can
  retry, force a re-judge or retract a pick through
  `/api/admin/featured-pick/[cycleId]`.
- **Weekly feedback.** After a cycle closes, one private report is created per
  project per cycle. Rows move through `PENDING`, `GENERATING`, `COMPLETED` and
  `FAILED`. Reports are generated with bounded concurrency, store the evidence
  shown to the model, and can be retried from the admin UI through
  `/api/admin/projects/[id]/feedback/retry`. Only the project owner and admins
  can read them.

## Achievements

`src/lib/achievements` is split into pure definitions, pure evaluation and the
persistence service. Rules are deterministic and based only on database rows:
approved projects, cycle participation, published Featured Picks and comments
on other builders' projects. There is no AI in this path.

Awards are insert-only. Each row snapshots the title, description and
definition version at award time, and the unique `(studentId, achievementKey)`
constraint stops duplicate rows across concurrent requests. Awards are
evaluated on project submission and approval, on comments, after a Featured
Pick is published, during rollover and through
`POST /api/admin/achievements/backfill`.

## Media

Uploads go through `POST /api/media`. Images are compressed in the browser,
limited to 2 MB, and must be PNG, JPEG or WebP. `src/lib/media.ts` uploads them
to Cloudinary and returns the secure URL, which is stored in the existing media
fields. The older Postgres byte storage is still served by
`GET /api/media/[id]` for records that predate Cloudinary.

## Data model

`prisma/schema.prisma` is the source of truth. The main models are:

- `Student`: verified identity, profile fields, password hash, admin flag and
  id card hash.
- `Cycle`: one week, with month, year, week number, dates and Featured Pick
  fields.
- `Project`: submission tied to a builder and cycle, with votes, comments and
  moderation flags.
- `Vote`, `Comment`, `WinnerBadge`.
- `Media`: legacy binary storage.
- `BuilderAchievement`: snapshotted achievement awards.
- `WeeklyFeedbackReport`: private end-of-week AI report per project and cycle.

Migrations are committed under `prisma/migrations`. `src/lib/env.ts` re-reads
`.env` and repairs missing or non-Postgres `DATABASE_URL` and `DIRECT_URL`
values before Prisma connects, which keeps scripts working when a shell exports
a stale database URL.

## API map

| Area | Routes |
| --- | --- |
| Health | `GET /api` |
| Auth | `POST /api/auth/login`, `/api/auth/complete`, `/api/auth/logout`, `/api/auth/password` |
| Verification | `POST /api/verify-id` |
| Profile | `GET` and `PATCH /api/me` |
| Projects | `GET` and `POST /api/projects`, `PATCH` and `DELETE /api/projects/[id]` |
| Voting and comments | `POST /api/projects/[id]/vote`, `GET` and `POST /api/projects/[id]/comments` |
| Feedback | `GET /api/projects/[id]/feedback` |
| Media | `POST /api/media`, `GET /api/media/[id]` |
| GitHub lookups | `GET /api/github-repo`, `/api/github-user` |
| Admin | `/api/admin/projects/[id]`, `/api/admin/students/[id]`, `/api/admin/rollover`, `/api/admin/featured-pick/[cycleId]`, `/api/admin/achievements/backfill`, `/api/admin/ai/backfill-explainers`, `/api/admin/projects/[id]/feedback/retry` |
| Cron | `GET` and `POST /api/cron/rollover` with `Authorization: Bearer <CRON_SECRET>` |
| Images | `/api/og/project/[slug]`, `/api/og/builder/[matric]`, `/api/winner-card/[cycleId]` |

## Tests

Unit tests run with `bun run test` and live in
`src/lib/achievements/__tests__` and `src/lib/__tests__`. The e2e script in
`scripts/e2e-test.ts` starts the dev server, exercises the main pages and API
flows and prints a pass/fail summary. It forces AI off by default so runs are
deterministic; set `E2E_WITH_GEMINI=1` to test the Gemini path.
