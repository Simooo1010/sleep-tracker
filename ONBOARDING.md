# ONBOARDING — Sleep Tracker

Written from read-only reconnaissance (2026-11-29). I did not connect to any database and did not open any `.env` file.
The sources of truth are still `CLAUDE.md`, `MEMORY.md` and `docs/` (all in Italian). Read those first.

## 1. What the app does, and who it is for

It is a personal sleep tracker for **one user**, the repo owner. The UI is in Italian. The main problem it solves: the user forgets to log their sleep. So the app collects data **passively** and only asks the user to confirm.

- iPhone Shortcuts/automations (alarm, a fixed morning gesture, the "Riposo" Focus mode) send events to `POST /api/events`. The guide is in `docs/COMANDI_IOS.md`.
- The app rebuilds and estimates each night from those events (`app/src/domain/`: reconstruction, estimate, baseline, deviations, drift, naps, sleep balance, social jetlag, correlations, forecast). Every value carries a provenance label: automatico / confermato / stimato / mancante.
- Screens (`app/src/app/`): Notte (`/`, morning confirmation), Sera (`/sera`, evening check with tiredness/mood, free-text exceptions and a day note), Regolarità (`/regolarita`), Grafici (`/grafici`, charts plus AI insights), Storico (`/storico`), Segnali (`/segnali`), Impostazioni (`/impostazioni`, API tokens for the Shortcuts), Login (`/login`).
- AI insights come from a separate **AI gateway**. If every provider fails, the gateway falls back to rule-based insights. The app also has its own local fallback.
- Out of scope: native iOS app, wearables, NFC (excluded from v1).

Product docs: `docs/PROJECT.md`. Decision log: `docs/DECISIONS.md`.

## 2. Stack and structure

Monorepo, no root `package.json`. It holds two independent npm projects plus docs.

| Path | What it is |
|---|---|
| `app/` | Next.js **16.4** (App Router) + React 19.3 + TypeScript 5.9 + Zod 4. Installable PWA. Supabase via `@supabase/supabase-js`. Node `>=22.18 <23`. |
| `app/src/app/` | Routes/pages, `layout.tsx`, server actions (`actions.ts`), `api/events/route.ts` (ingestion endpoint). |
| `app/src/proxy.ts` | Request proxy (the Next 16 equivalent of middleware): auth gate. |
| `app/src/domain/` | Pure sleep logic (well unit-tested). |
| `app/src/server/` | Repositories (`repo-supabase.ts`, `memory-repo.ts`, `repo-factory.ts`), ingestion, mutations, tokens, insights client, page view models (`pages/`, `views/`), demo seed. |
| `app/src/lib/` | Auth (password, signed cookie, pepper), clock, theme. |
| `app/src/components/`, `app/src/styles/` | UI components (CSS modules). `tokens.css`/`bundle.css` are **copied** from `docs/design/`. |
| `app/test/` (Vitest), `app/e2e/` (Playwright) | Tests. |
| `app/supabase/migrations/` | App DB schema. |
| `gateway/` | AI gateway: plain TypeScript, OpenAI-compatible, provider fallback. Vercel entry `gateway/api/gateway.ts`, logic in `gateway/src/` (`index.ts` exports `createHandler()`), providers in `gateway/providers.config.json`. |
| `docs/` | PROJECT, DECISIONS, DESIGN, AI_GATEWAY, COMANDI_IOS, and `docs/design/` (tokens, components, logo, prototypes). |
| `.github/workflows/app.yml` | CI for `app/` only. |

## 3. Install, run, build, lint, test

### App (`cd app`)
```bash
npm ci
npm run dev          # next dev
npm run build        # next build
npm run start        # next start
npm run typecheck    # next typegen && tsc --noEmit
npm run lint         # eslint --max-warnings=0 .
npm run test         # vitest run (unit)
npm run e2e          # playwright test (projects: iphone, desktop, uhd, auth)
npm run check        # typecheck + lint + test
npm run sync:design  # copy design files from docs/design into the app
npx playwright install --with-deps chromium   # one-time, needed for E2E (as in CI)
```
For local work without Supabase: `APP_DATA_MODE=memory APP_SEED=demo APP_AUTH=off npm run dev` gives an in-memory repo with a 60-day demo dataset and no login. All three switches are ignored when `NODE_ENV=production`. Playwright starts its own dev servers in this mode (`app/playwright.config.ts`).

CI (`app.yml`) runs `npm ci` → `npm run check` → `npm run build` → `npm run e2e` with Node 22.

### Gateway (`cd gateway`)
```bash
npm install                # .npmrc sets legacy-peer-deps
npm run check              # typecheck + test
npm run test               # vitest run
npm run typecheck
npm run dev:server         # local server, same entry as Vercel (PORT, default 8787)
npm run dev:fake-upstream  # fake provider for local testing
npm run smoke:live         # real providers; needs real keys; never in CI
npm run add-provider -- --id <id> --baseUrl <url> --model <model> --env <ENV_NAME>
```
The gateway has no lint script and no build step (Node runs the `.ts` files directly via type stripping).

## 4. Data

- **Provider:** Supabase Postgres (project `sleep-tracker`, eu-central-1). Every access goes through the server with the **service role key**. RLS is enabled with **no policies**, so the anon key can read nothing.
- **App schema:** `app/supabase/migrations/`
  - `20261024220000_init_schema.sql`: 10 tables. `events` (raw Shortcut events, unique `idempotency_key`), `nights` (PK `night_date`, bed/wake times plus provenance), `naps`, `evening_checks` (PK `date`), `exception_types` (slug + label), `night_exceptions` (night ↔ exception), `questions_log`, `settings` (key/jsonb), `insights_cache`, `api_tokens` (HMAC hash only).
  - `20261025120000_night_exceptions_slug_idx.sql`: index (recorded as applied).
  - `20261025180000_evening_day_note.sql`: adds `evening_checks.day_note` (additive).
- **Gateway schema:** `gateway/supabase/migrations/20261024120000_ai_gateway_log.sql` (metadata-only log; per the README it is applied by hand).
- The data model lives in `app/src/server/repo-supabase.ts` (Supabase) and in `memory-repo.ts` (dev/E2E twin). `app/src/server/types.ts` defines the repo contract.
- Domain conventions (`docs/DECISIONS.md`): fixed timezone Europe/Rome. "Night date" = the local day of waking up. The bed-time axis is minutes counted from 18:00.

## 5. Configuration (env var names only)

**App** (`app/`):
- `NEXT_PUBLIC_SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`: Supabase access.
- `APP_LOGIN_PASSWORD`: single-user password (≥12 chars). Auth is fail-closed. Cookie keys and the pepper are derived from it.
- `INGEST_TOKEN_PEPPER`: optional explicit pepper for API token hashes.
- `GATEWAY_URL`, `GATEWAY_SECRET`: AI gateway. Without them the app uses rule-based insights.
- Dev/test only: `APP_DATA_MODE` (`memory`), `APP_SEED` (`demo`), `APP_AUTH` (`off`), `APP_FIXED_NOW`, `DEMO_INGEST_TOKEN`, `NEXT_DIST_DIR`, `E2E_PORT`, `E2E_AUTH_PORT`, `CI`, `NODE_ENV`.

**Gateway** (`gateway/`):
- Required: `GATEWAY_SECRET`, `GROQ_API_KEY`.
- Optional: `OPENROUTER_API_KEY`, `GATEWAY_PROVIDERS_JSON` (config override), `GATEWAY_RATE_LIMIT_RPM`, `GATEWAY_LOG`, `SUPABASE_URL` + `SUPABASE_SERVICE_ROLE_KEY` (DB log only when both are set), `PORT`/`HOST` (local server), `FAKE_MODE` (fake upstream).
- Other key names referenced in `providers.config.json` (disabled or excluded providers): `MISTRAL_API_KEY`, `CEREBRAS_API_KEY`, `GEMINI_API_KEY`, `GITHUB_MODELS_TOKEN`.

Secrets live only in the Vercel/Supabase env, never in the repo. `GATEWAY_SECRET` is marked sensitive and cannot be read back.

## 6. Deploy

There are two separate **Vercel** projects connected to the same repo:
- `sleep-tracker`: **Root Directory `gateway`**. Config in `gateway/vercel.json`: `framework: null`, `npm ci`, a single function `api/gateway.ts` (`maxDuration` 60, bundles `providers.config.json`, Fluid compute), and a rewrite from `/v1/*` to `/api/gateway?route=*`. Production URL: `https://sleep-tracker-simone-dr-s-projects.vercel.app` (`/v1/health`, `/v1/insights`, `/v1/chat/completions`, Bearer auth).
- `sleep-tracker-app`: **Root Directory `app`**. There is no `vercel.json`, so Vercel uses its Next.js defaults. Preview deployments are disabled (per `MEMORY.md`).

Flow: branch → draft PR → merge. Never push directly to `main`. CI skips draft PRs.

## 7. Rules for agents and code style

- `CLAUDE.md` is mandatory. Key rules:
  - Work happens in phases (plan → design system → UI mockup → code → test → deploy).
  - Split tasks into very small units, each with its own files, with shared contracts/types defined first, and one subagent per unit.
  - Subagent effort is at most `high`.
  - `MEMORY.md` and `docs/` must be updated whenever something changes.
  - No secrets in the repo. Destructive actions need confirmation.
- `app/AGENTS.md`: this Next.js version has breaking changes. Read `node_modules/next/dist/docs/` before writing Next code. The block is regenerated by `next dev`.
- AI: always go **through the gateway**, never call a provider directly. Send only aggregate statistics. The only exception is the sanitized `dayContext` (`docs/AI_GATEWAY.md` §6, §8).
- UI: follow `docs/DESIGN.md`, `docs/design/tokens.css` and `docs/design/system/`. Do not invent colors, fonts or components. On phone, show one data point per screen and one filled button per screen. Never use color alone to carry meaning. Use `rem`, vector assets, and a centered max-width layout (4K support).
- Do not hand-edit `app/src/styles/tokens.css`/`bundle.css` or the copied icons. Edit `docs/design/` and run `npm run sync:design`. A unit test (`test/design-sync.test.ts`) fails when they drift.
- Code style: ESLint flat config (JS + typescript-eslint recommended, Next core-web-vitals, react-hooks) with zero warnings allowed. TypeScript strict-ish via `tsc --noEmit`. ESM everywhere. Dependencies are pinned to exact versions. Comments and UI strings are in Italian.

## 8. Risks for future changes

- **Pending production steps** (per `MEMORY.md`): migration `20261025180000_evening_day_note.sql` may not be applied to Supabase yet, and the gateway may not be redeployed with `dayContext` support. Until then the production gateway answers 400 to `dayContext` and the app falls back to rule-based insights. Check this before relying on the day note in production.
- **Migrations are applied by hand** (via Supabase MCP or the dashboard). Nothing in CI or deploy applies them, so code and schema can drift. `repo-supabase.ts` must match the SQL.
- **Two repo implementations** (`repo-supabase.ts` and `memory-repo.ts`): E2E runs only against the in-memory repo. Real Supabase behavior is covered only by unit tests with mocks (`test/server/repo-supabase.test.ts`), so schema-level bugs can slip through.
- **CI gaps:** there is no workflow for `gateway/` (its tests only run locally). The `push` trigger in `app.yml` targets `main`, but the working base branch appears to be `claude/clever-hawking-s5b26t`.
- **Auth is derived from `APP_LOGIN_PASSWORD`:** changing the password changes the cookie keys and, unless `INGEST_TOKEN_PEPPER` is set, the token pepper. That logs out all sessions and **invalidates every iPhone Shortcut token**.
- **Privacy-sensitive code:** `gateway/src/privacy.ts`, the `dayContext` sanitization in the app, and the insights prompt. Known limitation: proper names are not redacted.
- **Time/date logic** (Europe/Rome, DST, night date = wake day, 18:00 axis) runs through all of `src/domain/`. It is fragile around DST changes and midnight.
- **Next 16 APIs** differ from older Next (`proxy.ts` instead of `middleware.ts`, `next typegen`). Follow `app/AGENTS.md`.
- Free-tier limits (Vercel Hobby, Supabase Free, Groq free tier) are a hard constraint: the owner wants everything free.
- Some notes in `MEMORY.md` are stale (for example, `docs/COMANDI_IOS.md` is listed as "to be written" but exists). Verify against the code.
