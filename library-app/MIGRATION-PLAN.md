# Plan: drop Firebase, run locally, then deploy on Vercel (19 Dec 2026)

## Why

The Firebase project cannot move to the Blaze plan, so Cloud Run, Scheduler, Storage and the blocking function stay
off, and the free (Spark) edition pushes server work onto the device. The new direction replaces every Firebase
service with our own backend and database, runs the whole app on one computer, and then deploys it to Vercel.

This replaces the free/full `EDITION` split described in `FEATURES.md` and `FUTURE.md`. Those files stay as a record.

## Rules for the migration

1. Add every feature first (built, partial and parked, see `FEATURE-STATUS.md`). Trimming comes later.
2. Keep the frontend as it is. Screens, components, styles and navigation do not change. Only the data and auth
   layer under `frontend/src/services/` and `frontend/src/config/` changes, so the screens talk to our backend.
3. No Firebase package or call stays in the app, backend or tests at the end.
4. Every step leaves the app runnable and its tests passing.

## Target stack

| Layer | Today | After |
|---|---|---|
| App | Expo 58 (Android, iOS, web) | Same. Expo web (`npx expo export --platform web`) is the browser build |
| Login | Firebase Auth, custom claims | Backend auth: email + password, argon2 hashes, signed JWT access token plus refresh token, role column, college-domain check, email verification by a token link (printed to the console locally) |
| Database | Cloud Firestore | PostgreSQL 16 (Docker locally), SQLAlchemy 2 + Alembic migrations |
| Access rules | `firestore.rules.tmpl` | The same allow/deny rules enforced in FastAPI dependencies, per route; the rules tests become API tests |
| Transactions | Firestore `runTransaction` (6 files) | SQL transactions with row locks (`SELECT ... FOR UPDATE`) in the backend |
| Live updates | `onSnapshot` (3 files) | Polling the API (same refresh times as today) |
| Packs and ambient audio | Firestore bytes docs / Storage | Backend endpoints serving files from a local folder (`PACKS_DIR`), same manifest and SHA-256 check |
| Server jobs | Cloud Scheduler (parked) | `admin_local.py` commands locally; Vercel Cron on deploy |
| Email and push | Brevo / Expo push (parked) | Console log locally; real senders behind settings later |
| Analytics | Firebase Analytics (web) | Removed |
| Tests | Jest, emulators, pytest | Jest, pytest against a test Postgres, Playwright in the browser |

## Order of work

1. Branch and baseline: record what runs and which tests pass today.
2. Feature inventory from the commits (see `FEATURE-STATUS.md`), checked against the code.
3. Database schema: one table (or JSONB document table) per Firestore collection, with Alembic migrations and
   seed loaders reusing `seed/`, `backend/scripts/` and the Excel register.
4. Backend: replace `firebase_admin` with SQLAlchemy behind the existing `CmsStore` port and the other store
   modules; add auth routes; turn the client-side Firestore writes into API routes; mount every router (no edition
   gating).
5. Frontend: replace `config/firebase.ts` and the 25 files that import `firebase/*` with calls through
   `services/apiClient.ts`. No screen changes.
6. Turn parked features back on against the local backend (reminders, stats and leaderboard, server assistant,
   requests/renew APIs, Tech Weekly drafts with offline fixtures, search-miss insights, rate limiter).
7. Remove Firebase: packages, configs, rules templates, `functions/`, emulator scripts, the committed web config.
8. Run everything locally with one command (`docker compose up` or a script) and the Expo web build.
9. Browser testing with Playwright for every feature and role.
10. Security checks and fixes.
11. Report.
12. Vercel deploy, after the hosting decisions below.

## Decisions for the owner (not settled here)

1. Hosted database for Vercel. Vercel has no database of its own that runs locally. Options: Neon or Vercel Postgres
   (Postgres, closest match), Supabase (Postgres), or Turso (SQLite). A local Postgres file cannot be used from Vercel.
2. Backend hosting. FastAPI can run on Vercel as Python functions, but each request is short-lived: no background
   loop, a per-request time limit, and a bundle size limit, so the MiniLM ONNX model and long imports (first catalog
   load) do not fit. Options: keep the API on Vercel and run heavy jobs from `admin_local.py` on the owner's
   computer, or host the API on a server elsewhere (Render, Railway, Fly) and only the web app on Vercel.
3. Pack and audio files on Vercel. The deployed file system is read-only; packs need Vercel Blob, the database, or
   rebuilding into the static web bundle at deploy time.
4. Scheduled jobs. Vercel Cron on the free Hobby plan runs at most once a day, so the morning, nightly and weekly jobs
   must fit that or run from the owner's computer.
5. Phones. Expo Go and native builds keep working against the API by URL, but a phone cannot reach `localhost`; it
   needs the computer's LAN IP locally or the deployed API URL.
6. Raghunath's `devmain` screens (Binder, Roadmaps 3D, Explore page). Not part of this frontend; merging them is a
   separate choice.
7. Real email for verification and reminders (which provider, if any).
