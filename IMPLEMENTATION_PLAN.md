# FinPilot — Implementation Plan

**Status:** Proposed delivery plan  
**Planning unit:** Sequential milestones with testable exit criteria; dates and owners to be assigned by the team

## 1. Delivery approach

Build a narrow, complete vertical slice first: authenticated user -> imported transaction -> persisted ledger -> recomputed dashboard -> visible result. Extend that slice into budgets, goals, forecast, simulation and copilot. Keep sample data and optional providers behind explicit interfaces so the core works without live banking or AI credentials. Treat every milestone's exit criteria as a gate for the next one.

## 2. Milestones

### M0 — Foundations and contracts

**Work**
- Establish Next.js frontend, FastAPI backend, environment templates, local run commands and CI checks.
- Set up Firebase Auth/Firestore for development and emulator tests.
- Define Pydantic contracts and matching TypeScript types for account, transaction, budget, goal, dashboard, forecast, simulation and copilot answer.
- Define source labels (`manual`, `csv`, `demo`, later provider) and signed amount/currency/date conventions.
- Agree on supported CSV formats, duplicate policy, forecast low-data threshold and what-if parameters.

**Exit:** Both services start locally; `/api/health` works; a signed-in request is authorized and a mismatched UID request is denied; contracts are reviewed.

### M1 — Identity, storage and ingestion

**Work**
- Implement Firebase email/password and Google sign-in plus explicit demo persona entry.
- Implement shared backend auth dependency matching token subject to requested user ID.
- Implement Firestore row store with user-scoped queries and durable production config; use memory only for local/demo fallback.
- Add account and transaction CRUD, CSV parser/validator, categorization rules, review state, upload bounds and deduplication.
- Seed labelled synthetic personas for demos.

**Exit:** A new user imports a statement, sees persistent rows after restart, and cannot access another user's rows. Repeat import follows the agreed duplicate policy. Invalid files fail clearly.

### M2 — Financial dashboard and forecast

**Work**
- Build the user-scoped dashboard snapshot from accounts and transactions.
- Detect recurring income/obligations; compute net worth, trailing income/expense, debt and savings measures.
- Implement five-factor health score with per-factor explanation.
- Implement 90-day cash forecast with dated P10/P50/P90, confidence and labelled low-data approximation.
- Build responsive dashboard cards/charts and empty/loading/error states.

**Exit:** Fixed datasets produce verified, repeatable values. A fresh user sees an honest empty state; a demo/imported user sees a forecast with assumptions. Dashboard values reconcile with ledger data.

### M3 — Budgets, goals and what-if

**Work**
- Add budget create/edit/delete and current-month category spend/safe-to-spend calculations.
- Add goal create/edit/delete, progress and monthly pace calculation.
- Add two what-if actions (reduce discretionary spend and increase savings/SIP), each using the same baseline and fixed forecast seed.
- Show clear before/after metrics and inputs on mobile and desktop.

**Exit:** Editing a transaction changes affected budget totals. Goal pace updates after target/date changes. Scenario differences match deterministic tests and explain assumptions.

### M4 — Grounded copilot and statement

**Work**
- Implement the `AnswerContract` rendering for facts, predictions, recommendations and data gaps.
- Build a read-only tool layer over user-scoped financial metrics and scenario results.
- Add online model routing with schema validation, bounded calls and explicit provider failure handling; add offline deterministic responses.
- Produce a print-friendly monthly statement from the same dashboard data.

**Exit:** Copilot cannot produce an unverified numeric impact; a model outage is handled honestly. Statement prints cleanly and reconciles with dashboard numbers.

### M5 — Pilot hardening and release

**Work**
- Run end-to-end tests for fresh account, demo, import, review, budget, goal, simulation and chat.
- Review auth on all real-user routes, Firestore rules, upload/rate limits, audit events and error responses.
- Check keyboard/mobile usability, INR/date formatting, confidence labels and synthetic/live source labels.
- Configure production Firestore, CORS, secrets, observability and backups/retention policy.
- Prepare a pilot checklist and record known limitations.

**Exit:** All MVP acceptance steps pass in deployed pilot environment, frontend builds cleanly, focused backend tests pass, and no real-user data depends on process memory.

## 3. Workstreams and dependencies

| Workstream | Depends on | Deliverable |
| --- | --- | --- |
| Product/design | M0 decisions | User flow, screen states, wording for confidence and data provenance. |
| Backend foundation | Firebase setup, contracts | Auth, store, schemas, route conventions and audit/rate limits. |
| Ingestion | Storage and transaction contract | CSV import, categorization, review, deduplication. |
| Analytics | Reliable ledger inputs | Dashboard snapshot, score and forecast. |
| Planning | Forecast and baseline data | Budget/goal math and what-if comparison. |
| Copilot | Verified analytics/tools | Grounded structured answers and offline fallback. |
| Frontend | Contracts and route availability | Responsive pages, caching/refresh and statement. |
| QA/release | Each vertical slice | Tests, security checks and pilot sign-off. |

## 4. Proposed repository boundaries

- `frontend/app` for pages; `frontend/components` for reusable views; `frontend/lib/api.ts`, `types.ts`, `hooks.ts` for transport/contracts/loading.
- `backend/app/api` for thin HTTP routes; `backend/app/core` for auth/config/store/audit; `backend/app/ingest` for import/snapshot; `analytics`, `forecast`, `simulate`, `recommend` and `copilot` for business logic.
- `backend/tests` for focused unit and route tests; demo fixtures separate from user data.
- Environment files ignored by Git. Deployment config contains references to variable names, never values.

## 5. Testing strategy

| Level | Priority checks |
| --- | --- |
| Unit | CSV normalization, category rules, score components, forecast fixed-seed output, budget/goal formulas, scenario delta. |
| API | Firebase UID mismatch denial, user-scoped CRUD, malformed/oversized upload, rate limits, typed response contracts. |
| Integration | Import -> store -> snapshot -> budget/forecast -> frontend refresh; persistence after service restart. |
| UI | Sign-in/demo, import errors, transaction review, budget/goal edits, scenario compare, chat fallback, print statement, mobile navigation. |
| Deployment | Health endpoint, Firestore connection, CORS, secret presence, provider-offline fallback, logs without sensitive payloads. |

## 6. Risks and mitigations

- **Inconsistent bank CSVs:** start with documented formats, show preview/errors, add adapters incrementally.
- **Sparse history:** lower confidence and label approximation; do not present a narrow forecast as certainty.
- **Cross-user access through Admin SDK:** centralized UID verification plus ownership checks and route tests.
- **Firestore cache staleness:** invalidate on writes and use short cross-instance TTL/version markers.
- **AI hallucinated numbers:** feed verified tool outputs, enforce a structured schema, and omit unsupported impact claims.
- **Provider availability/cost:** make connectors and model services optional; bound request time and offer deterministic core behavior.
- **Serverless resource limits:** keep OCR/local image models out of the MVP path or deploy heavy processing on a container worker.

## 7. After-MVP roadmap

Stage live Google Sheets and bank aggregators, household collaboration, Indian tax analysis, OCR/photo capture, multilingual/voice guidance, background alerts and evidence investigations only after the core pilot is reliable. Each integration should be identified as live, sandbox, mock or synthetic in the UI and documentation.
