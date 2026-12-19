# Feature status: what is built and what is not (19 Dec 2026)

Read from the git history of `final-branch` (190 commits, latest `6781393`, 13 Dec 2026), which is the same commit in
`sanjayvasudevan-c/Library-CIT` and `Raghunath-Balaji/Library-CIT`, plus the side branches listed at the end.

"Built" means the code and its unit or emulator tests are in the repo. Nothing below has run on a real Firebase
project, a real phone, or a deployed server, and the GitHub Actions CI file has never run.

## Built (on final-branch)

| Area | What exists | Commits |
|---|---|---|
| Baseline app | MVP from `main` (3D map, QR scan, catalog, Firebase adapter) imported | `0e13677`, `a9cd50b` |
| Sign in and roles | College-domain email, verification gate, role from custom claim (student, admin, editor, club_owner) | `c2db048`, `a856899`, `ee1b700`, `92b5746` |
| Access rules | Firestore and Storage rules from one template, allow/deny tests for every rule, free/full blocks | `033923e`, `332447a`, `9eab3e8`, `c1792c6` |
| Lending fixes and privacy | Collision-safe ids, atomic duplicate-request guard, borrower history moved to admin-only `bookCustody` | `4d9759e`, `b328888` |
| Catalog import | Excel register (4,223 titles, 22,840 copies) normalised and imported, idempotent, dry run | `2c23256`, `2741900`, `b91b668`, `03651bf` |
| Packs | Versioned compressed catalog packs, manifest, local cache, local search, last-5 history and rollback | `bcb9531`, `063363e`, `5c975a0`, `9a1c5f3`, `3ccdfa5` |
| Availability | Per-department availability written inside lending transactions; reference copies not issuable | `13a2c2f`, `8e80852` |
| QR labels | Own QR encoder, accession copy ids, printable A4 label sheets | `d70b302`, `d718e27` |
| Reviews | Per-title reviews at `titles/{t}/reviews/{uid}` | `36b9177` |
| Shelf placement (V3) | Allocator rules R1 to R8, confirm-placement transaction, reshelve tasks, shelf audit, nightly model | `85c934e` to `2eca5c0` |
| Admin CMS (V4) | Field-spec engine (TS and Python parity), clubs, articles, events, reels, roadmaps, Tech Weekly, settings, publish, schedule, rollback, bulk import | `8f3ec3b` to `7eeba53` |
| Topics | Fixed 364-topic vocabulary and tagger | `88c62eb`, `9de002c` |
| Explore and search (V5) | On-device search and title info | `4a06913`, `2cff5b0` |
| Renew and notices (V11) | One renewal, due and overdue notices, notifications screen, push token registration | `6ee4ba9`, `da3fe7e`, `ef25f1f`, `a49f69f` |
| Dashboard (V10 subset) | XP, levels, streak, badges, opt-in leaderboard, notification switches | `7b2f973`, `82ee8b4` |
| Test console | Dev-only screen listing every feature, sample-data loader, emulator-only dev routes | `d1e02b0` to `cb4f147` |
| Club hub and Tech Weekly (V6) | Student screens, editor, draft job with offline fixtures | merge `7360738` |
| Reels and ambient sound (V7) | Ten card types, sessions of 10, quiet hours, four CC0 loops | merge `541a1a7` |
| Roadmaps and book requests (V8) | Staged paths, suggestions, custom stages, request and vote, admin insights | merge `28752d4` |
| Assistant (V9) | Key-free assistant: intent classifier, BM25 retrieval, guard; optional MiniLM ONNX | merge `9829578` |
| Free edition (F1 to F26) | `EDITION` flag, packs and ambient loops stored as Firestore bytes docs, on-device renew, notices, stats, book requests and assistant, `admin_local.py` loopback admin tool, no-billable-call tests | `a3e7945` to `779bc20` |
| Repo cleanup | Old MVP and AI planning docs removed, `FEATURES.md` added | `e1c630d`, `ef96a6f`, `6781393` |

## Partly built

| Feature | Gap | Source |
|---|---|---|
| Explore and search | Marked partial | `FEATURES.md` |
| Title info | Summaries exist for only 116 of about 4,223 titles | `FEATURES.md`, problems list |
| Dashboard | Leaderboard needs a server job | `FEATURES.md` |
| Reels in the CMS | `features/reels/GenerateFromBook.tsx` is written but not mounted | `FEATURES.md` |
| Sign up | `authService.ts` has a registration function; `AuthScreen.tsx` has no sign-up path | code read |

## Not built

- Reviews moderation (helpful votes, hide or unhide).
- Live status push to open screens (availability refreshes about every 2 minutes).

## Parked behind the paid (Blaze) plan

Cloud Run API, Cloud Scheduler jobs, server reminders, Expo push, Brevo email, nightly stats and leaderboard,
Firebase Storage, sign-up blocking function, server assistant API, MiniLM model, paid LLM settings, Tech Weekly live
drafts, search-miss insights, server rate limiter, server routes for requests/renew/custom stage, assistant usage
stats, Secret Manager. Full list with files: `FUTURE.md`.

With a local backend these stop needing Blaze, so the migration turns most of them back on.

## Work outside final-branch

| Branch | What it holds | In final-branch? |
|---|---|---|
| `books-summary:sanjay-code/own-firebase` (`2f5c507`) | Firebase config from `EXPO_PUBLIC_FIREBASE_*`, Expo Go SDK 58 pins (worklets 0.13.0), LAN emulator host | No. Firebase part is moot after migration; the Expo Go pins are worth carrying over |
| `Raghunath-Balaji/Library-CIT:devmain` (`2ff5397`) | Raghunath's line from the MVP: Binder screen, Roadmaps screen with 3D rotate, Explore page, `recommendationService`, `exploreService`, refactored mock data and a large prod `books.json` | No. It forks from `main`, not from final-branch, so it overlaps with V5 and V8 screens |
| `books-summary:sanjay-code/v6`, `v7`, `v8`, `v9a` | Lane work in progress | Yes, superseded by the merges above |

## Firebase services in use today

| Service | Used for | Where |
|---|---|---|
| Firebase Auth | Email/password sign in, email verification, custom claims for roles, ID tokens to the API | `frontend/src/services/authService.ts`, `backend/app/auth.py`, `backend/scripts/set_role.py` |
| Cloud Firestore | Every collection (45 matched in the rules), 6 files use transactions, 3 use live listeners | 25 frontend files import `firebase/*`; backend `cms/firestore_store.py`, `catalog/plan.py`, `samples/steps.py` |
| Packs in Firestore bytes | Free-edition pack and ambient storage | `services/packs/firestorePackSource.ts`, `backend/app/packs/` |
| Firebase Storage | Full edition only (parked) | `backend/app/packs/storage.py`, `storage.rules.tmpl` |
| Cloud Functions | Optional `beforeUserCreated` domain guard (parked) | `functions/` |
| Analytics | Web only | `frontend/src/config/firebase.ts` |
| Emulators | All tests that touch data | `firebase.json`, `jest.emulator.config.js`, `package.json` scripts |
