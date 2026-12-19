# Master prompt: move Library Navigator off Firebase, run it locally, test it, deploy on Vercel

You are working on **Library Navigator**, a college library app in the GitHub repository
`sanjayvasudevan-c/Library-CIT`. The app lives in `library-app/`. Work on the branch `local-backend-plan`, which already
holds three planning files you must read first:

- `library-app/FEATURE-STATUS.md`: every feature, built, partial or parked, with the commits that added it.
- `library-app/MIGRATION-PLAN.md`: the target stack, order of work and open decisions.
- `library-app/FEATURES.md` and `library-app/FUTURE.md`: the feature table and the list of parked (paid-plan) features.

## The goal

The owner cannot upgrade the Firebase project to the paid Blaze plan, so Firebase is being dropped. You will:

1. Get **every** feature in the app working on a local backend and a local database (built, partial and parked
   features alike; trimming happens later).
2. Keep the **frontend as it is**. Do not redesign or restyle screens, change navigation or remove screens. Change
   only the data and auth layer (`frontend/src/services/`, `frontend/src/config/`, `App.tsx` wiring if needed) so
   the existing screens talk to the new backend and the owner can operate everything from the UI.
3. Remove Firebase completely.
4. Test everything in a real browser, run security checks, and write a report.
5. Prepare and, once the owner settles the hosting decisions, perform the deploy to Vercel.

## Facts about the codebase (check them, do not trust blindly)

- Frontend: Expo SDK 58, React Native 0.88, React 19, TypeScript, NativeWind 4, `react-native-web`. It runs on Android,
  iOS and web from one codebase. The browser build is **Expo web** (`npx expo start --web` for dev,
  `npx expo export --platform web` for a static build in `dist/`).
- Roles: `student` (3D map), `admin` (catalog), `editor` and `club_owner` (CMS screens). `App.tsx` picks the screen by
  role.
- Backend: Python 3.12, FastAPI, Pydantic, in `library-app/backend/`. 47 route handlers. Entry `backend/main.py`;
  `backend/admin_local.py` is a loopback-only admin tool with commands `serve`, `run-due`, `publish-pending`,
  `recompute-roadmaps`, `shelf-model`, `weekly-draft-offline`.
- Firebase today: Firebase Auth (email/password, email verification, custom claims for roles); Cloud Firestore (45
  collections in `firestore.rules.tmpl`, 25 frontend files import `firebase/*`, 6 use `runTransaction`, 3 use
  `onSnapshot`); packs and ambient audio stored as Firestore bytes documents; Firebase Storage, Cloud Functions
  (`functions/`, a sign-up domain guard) and Cloud Scheduler only in the parked "full" edition; web Analytics;
  emulators for tests. Backend Firebase use: `app/firebase.py`, `app/auth.py`, `app/cms/firestore_store.py`,
  `app/cms/deps.py`, `app/catalog/plan.py`, `app/api/v1/admin.py`, `app/samples/steps.py`.
- The backend already has a store port: `app/cms/store.py` defines `CmsStore` (a Protocol), an in-memory
  `MemoryStore` for tests and `FirestoreStore`. Add a SQL implementation behind the same port rather than rewriting
  callers.
- An `EDITION` flag (`free` / `full`, `EXPO_PUBLIC_EDITION` in the app) switches paid features on and off. After the
  migration everything runs, so the flag goes away.
- Data: the Excel register (4,223 titles, 22,840 copies) and import scripts in `backend/scripts/`
  (`import_catalog.py`, `first_load.py`, `seed_content.py`, `seed_placement.py`, `load_samples.py`), sample content in
  `seed/`, book summaries in `../books/` and `../data/`.
- There is a dev-only Test console (`frontend/src/features/console/`) that lists every feature and how to try it, and a
  sample-data loader. Use it.
- Known gaps from the commits: `AuthScreen.tsx` has no sign-up path although `authService.ts` has a registration
  function; `features/reels/GenerateFromBook.tsx` is not mounted; reviews moderation is not built; availability
  refreshes about every 2 minutes, not live.
- A Firebase web config (API key and project id) is hard-coded in `frontend/src/config/firebase.ts`. It goes away with
  Firebase; also remove it from git history only if the owner asks.
- Expo Go fixes from `sanjayvasudevan-c/books-summary` branch `sanjay-code/own-firebase` (commit `2f5c507`: pin
  `react-native-worklets` to 0.13.0 to match Expo Go, LAN host for local services) never reached this branch. Bring
  over the version pins only.

## How to work

- Make a working branch off `local-backend-plan` (for example `local-backend`) and commit after each step below, with
  a clear message. Never push to `main` or `final-branch`, never force-push.
- Keep the app runnable and the tests green after every step. If a test exists for Firestore behaviour, port it to
  the new backend rather than deleting it.
- Keep a running log in `library-app/MIGRATION-LOG.md`: what you changed, what you found, what failed, what you
  decided and why.
- Install only well-known packages from the official registries. List every new dependency in the log.
- Do not put secrets in the repo. Use `.env` files that are git-ignored, and commit a `.env.example`.
- Ask the owner before anything that costs money, creates an account, or deploys.

## Step 1: Baseline

1. Clone the repo, check out `local-backend-plan`, create your working branch.
2. Install the frontend (`cd library-app/frontend && npm ci`) and backend (`pip install -r backend/requirements.txt`).
3. Run `npx tsc --noEmit`, `npx jest`, and `pytest` in `backend/`. Record the counts (pass, fail, skip) in the log.
4. Start the app on the Firebase emulators the way it runs today (`firebase emulators:start` plus `npx expo start
   --web`) if the tools are available, and note what works. If the emulators cannot run, note that and move on.

## Step 2: Feature inventory from the commits

1. Read `git log --stat` on the branch and `FEATURE-STATUS.md`. For every feature, open the code it names and confirm
   it is there.
2. Produce `library-app/FEATURE-INVENTORY.md`: one row per feature with role(s), screens, services, backend routes,
   Firestore collections it reads and writes, and status (works / partial / parked / missing). This table is the test
   checklist for Step 9.
3. Also list every Firestore collection with its fields (from `SCHEMA.md`, the rules, the importers and the
   repositories) and who may read and write it (from `firestore.rules.tmpl`).

## Step 3: Database and schema

1. Add `docker-compose.yml` at `library-app/` with PostgreSQL 16 (named volume, port 5432) and, optionally, Adminer for
   inspection.
2. Add SQLAlchemy 2 models and Alembic migrations under `backend/app/db/`. Use real tables and columns for the core
   data (users, titles, books/copies, availability, loans, active requests, borrow locks, book custody, reviews,
   read later, notifications, shelves, placement, reshelve tasks, book requests and votes, roadmaps, config, audit
   log). For CMS documents with many shapes (clubs, posts, reels, weekly issues, title content) a table with typed key
   columns plus a JSONB body is acceptable. Add the indexes the paged catalog queries need
   (`firestore.indexes.json` lists them).
3. Write seed commands that reuse the existing scripts: import the Excel register, load `seed/` content, topics,
   shelf config, sample accounts (one per role) and demo loans in every state. One command, idempotent:
   `python backend/scripts/seed_local.py`.
4. Store pack files and ambient audio on disk under `PACKS_DIR` (git-ignored), keeping the manifest, versioning,
   SHA-256 and last-5 history behaviour.

## Step 4: Backend

1. Auth: add `POST /v1/auth/register`, `/login`, `/refresh`, `/logout`, `/verify-email`, `/resend-verification`,
   `/forgot-password`, `/reset-password`, and `GET /v1/auth/me`. Hash passwords with argon2 (or bcrypt). Issue a
   short-lived JWT access token and a rotating refresh token. Enforce the college domain (`COLLEGE_DOMAIN`) and email
   verification exactly as `authPolicy.ts` and `app/auth.py` do now. Locally, verification and reset links print to
   the backend console. Replace `verify_firebase_token` so `CurrentUser` (uid, email, role, club_id) comes from the
   JWT. Port `set_role.py` to the database.
2. Replace every `firebase_admin` use with the database: add a SQL `CmsStore`, and move `catalog/plan.py`,
   `samples/steps.py`, `api/v1/admin.py` and pack storage onto it.
3. Every write the frontend does straight to Firestore today must become an API route that enforces the same rule
   from `firestore.rules.tmpl` (own data only, admin-only edits, draft-only CMS writes for editors and club owners,
   reference copies not borrowable, one renewal, vote once, rate limits). Turn each Firestore transaction into one SQL
   transaction with row locks: borrow request and approve, return, renew, confirm placement, book requests and votes.
4. Remove the free/full gating: mount every router in `backend/main.py` (v1, admin, loans, lanes, internal jobs). Keep
   dev-only routes behind `APP_ENV=development`. Internal job routes need a shared secret header.
5. Serve packs and ambient files from `GET /v1/packs/manifest` and `GET /v1/packs/{name}` with cache headers.
6. Make scheduled jobs (morning, nightly, weekly: reminders, stats and leaderboard, publish due, roadmap recompute,
   shelf model, Tech Weekly draft from offline fixtures) runnable by `admin_local.py` commands and by HTTP routes for a
   cron later.
7. CORS from settings; allow the Expo web dev origin and the LAN origin.
8. Port the backend tests to a test database (pytest fixture that creates and drops a schema). Port the Firestore
   rules tests (`jest.rules.config.js`) into API permission tests: same allow/deny cases, now as HTTP calls.

## Step 5: Frontend (no visual changes)

1. Replace `frontend/src/config/firebase.ts` with an API config (`EXPO_PUBLIC_API_URL`). Extend
   `services/apiClient.ts` to attach the access token, refresh it on 401, and store tokens with AsyncStorage (native)
   or localStorage (web).
2. Rewrite `services/authService.ts` against the auth routes, keeping its exported functions and return shapes so
   `AuthScreen.tsx` and `App.tsx` do not change. Roles come from `/v1/auth/me`.
3. Rewrite each of the 25 files that import `firebase/*` to call the API, keeping their exported function names and
   types. Replace the 3 `onSnapshot` listeners with polling at today's refresh interval. Point the pack source
   (`services/packs/`) at the pack endpoints.
4. Wire the two missing UI hooks with the smallest change that uses existing components: a "Create account" path on
   `AuthScreen.tsx` that calls the existing registration function, and mount `GenerateFromBook.tsx` in the CMS reel
   editor where its comment says it belongs. Log both in `MIGRATION-LOG.md` as the only screen-level changes.
5. Remove the `EDITION` checks so every feature shows. Turn on the Test console in development.
6. Keep the Expo web build working: the QR scanner web path uses `getUserMedia` with manual entry; the 3D map loads
   three.js r128 from cdnjs in a WebView or iframe.
7. Apply the Expo Go version pins from commit `2f5c507`.

## Step 6: Turn the parked features on

Using `FUTURE.md` as the list, make each parked feature run against the local backend: server reminders and the
notifications collection, nightly stats and the monthly leaderboard, server assistant API (baseline BM25 and intent
model; the MiniLM ONNX model is optional and stays off unless its files are present), requests, renew and
custom-stage server APIs, search-miss insights, rate limiter, Tech Weekly drafts from the offline fixture source,
assistant usage stats, notification preference switches. Email and push send to a console logger by default, behind
settings for a real provider later. Store fees, EAS and paid LLM settings stay off; note them in the log.

## Step 7: Remove Firebase

Delete `firebase.json`, `firebase.full.json`, `firestore.rules.tmpl`, `storage.rules.tmpl`, `firestore.indexes.json`
(after its indexes are in Alembic), `functions/`, `scripts/build-rules.cjs`, the emulator Jest configs and scripts,
`firebase` from `package.json`, `firebase-admin` from `requirements.txt`, and the free-edition audit that checks
Firebase configs. Update CI under `infra/ci` to run Postgres as a service. Then run
`grep -ri firebase library-app --exclude-dir=node_modules` and make sure only historical docs mention it.

## Step 8: Run it all locally

1. Add `library-app/README-LOCAL.md` and one start command (a `Makefile` or `scripts/dev.sh`) that starts Postgres,
   runs migrations and the seed, starts the API on port 8000, and starts Expo web.
2. Document the sample accounts for each role, how to reach the app from a phone on the same Wi-Fi (LAN IP in
   `EXPO_PUBLIC_API_URL`), and how to reset the database.
3. Confirm a fresh clone can follow `README-LOCAL.md` and reach a working app.

## Step 9: Browser testing

1. Add Playwright (`library-app/e2e/`) against the Expo web build with a seeded database.
2. Write one test per row of `FEATURE-INVENTORY.md`, for every role that can use it. At least: register, verify,
   log in and out, password reset, role routing; 3D map loads and shelves open; explore, search and title info; QR
   checkout by manual code entry, approve, return, renew (and refused renew when overdue or reserved); notices;
   read later; reviews; dashboard XP, streak, badges and leaderboard; admin catalog, add book, labels sheet, shelf
   suggestion, confirm placement, reshelve tasks, shelf audit; catalog import from the register; CMS create, draft,
   approve, publish, schedule, unpublish, roll back a pack, team roles, loan-rules settings; club hub, articles,
   podcasts, events; Tech Weekly issue and editor; reels sessions, card types, quiet hours, ambient sound muted by
   default; roadmaps with live availability and custom stages; book requests and votes, admin status and insights;
   assistant answers and its guard; Test console.
3. Add permission tests in the browser: a student cannot reach admin or CMS screens or routes, an editor can only
   draft, a club owner only touches their own club.
4. Take a screenshot per feature into `library-app/report/screenshots/`. Record failures, fix them, and rerun until
   the suite passes. Run on Chromium; also run once on a phone-sized viewport.

## Step 10: Security checks

Run and record each, then fix what you can and list the rest with severity:

1. Dependency audit: `npm audit` (frontend) and `pip-audit` (backend).
2. Static analysis: `bandit -r backend/app` and an ESLint security pass (or Semgrep with the default rules) on the
   frontend.
3. Secrets scan of the working tree and git history with `gitleaks` (note the old Firebase web config in history).
4. API checks with tests: every route requires a valid token unless it is meant to be public; role checks on every
   admin, CMS and internal route; users cannot read or change another user's loans, read later, notifications,
   reviews or private roadmap progress; IDOR attempts by changing ids; SQL injection attempts on search and filter
   parameters; rate limits on login, register, reset and requests; JWT expiry, tampering and refresh-token reuse;
   password policy and hashing; CORS allows only configured origins; security headers on the web build and API.
5. Data protection: borrower identity stays admin-only (the old `bookCustody` rule); no student sees other students'
   uids in requests or the leaderboard (commit `d6872e0`); hub links open only http(s) (commit `3a69f96`).
6. Run OWASP ZAP baseline against the local web app and API if it is available.

## Step 11: Report

Write `library-app/report/TEST-AND-SECURITY-REPORT.md` (and an HTML or PDF copy) with:

1. Summary: what now runs locally, what does not, and the Firebase removal status.
2. Feature table from `FEATURE-INVENTORY.md` with the browser result for each row and a screenshot link.
3. Test counts before and after (Jest, pytest, Playwright).
4. Security findings: tool, finding, severity, fixed or open, and the fix.
5. Known limits and anything you changed on a screen, with the reason.
6. Every decision you made, and every question still waiting on the owner.

Commit the report and push the working branch.

## Step 12: Deploy to Vercel (stop and ask first)

Before deploying, present these choices to the owner and wait for answers. Do not pick for them:

1. Hosted database: a local Postgres cannot be reached from Vercel. Options: Neon or Vercel Postgres, Supabase, or
   another hosted Postgres. Free tiers exist; confirm limits with the owner.
2. Backend hosting: FastAPI can run on Vercel as Python serverless functions, but requests are short-lived (time limit,
   no background loop) and the bundle has a size limit, so heavy jobs (first catalog import, the MiniLM model) do not
   fit. Options: API on Vercel with heavy jobs run from `admin_local.py`, or API on another host (Render, Railway,
   Fly) with only the web app on Vercel.
3. Pack and audio files: Vercel's file system is read-only at runtime. Options: Vercel Blob, the database, or
   building packs into the static web bundle at deploy time.
4. Scheduled jobs: Vercel Cron on the free plan runs at most once a day; decide which jobs move to the owner's
   computer.
5. Email provider for verification and reminders, if any.

After the owner answers:

1. Build the web app with `npx expo export --platform web` and add `vercel.json` (output directory `dist`, SPA rewrite
   to `index.html`, security headers). If the API goes on Vercel, add `api/index.py` exposing the FastAPI app and
   route `/v1/*` to it.
2. Set environment variables in Vercel (database URL, JWT secret, college domain, allowed origins, internal job
   secret). Never commit them.
3. Run Alembic migrations and the seed against the hosted database.
4. Deploy a preview first, run the Playwright suite against the preview URL, then promote to production only with the
   owner's yes.
5. Add the deploy steps, URLs and rollback steps to `README-LOCAL.md` and the report.

## Definition of done

- No Firebase package, config or call left in the app, backend or tests.
- `README-LOCAL.md` gets a fresh clone to a working app with every feature visible from the existing screens.
- All Jest, pytest and Playwright tests pass; screenshots exist for every feature.
- Security report written, with fixed and open findings.
- Working branch pushed; nothing pushed to `main` or `final-branch`.
- Vercel deploy done only after the owner's answers in Step 12.
