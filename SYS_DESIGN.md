# FinPilot — System Design

**Status:** Proposed architecture  
**Purpose:** Design baseline for the MVP and subsequent integrations

## 1. Design principles

The system will keep financial calculations deterministic and inspectable. AI will explain and route decisions using verified outputs, rather than serve as the source of ledger numbers. Every user-owned data operation will be authorized server-side. The MVP will work from manual/CSV data, with live connectors added behind explicit adapters. Interfaces will distinguish real data, sample data, estimates and unavailable information.

## 2. Component view

```mermaid
flowchart LR
  U[Browser] --> W[Next.js App Router UI]
  W --> A[Firebase Authentication]
  W --> C[Typed API client]
  C --> G[FastAPI gateway]
  G --> V[Token verification and rate limits]
  G --> S[Firestore store]
  S --> F[(Firestore)]
  G --> I[Ingestion and categorization]
  G --> X[Analytics and forecast]
  G --> P[Planning and simulation]
  G --> R[Copilot orchestrator]
  R --> X
  R --> P
  R --> M[Optional model and web providers]
  G --> J[Optional background jobs]
```

### Planned technology choices

- Next.js 16 App Router, React 19, TypeScript and Tailwind CSS 4 for the browser experience. Recharts for forecast/spend visualizations; accessible Radix-based UI primitives.
- Python 3.12, FastAPI and Pydantic 2 for the API and response contracts. pandas/NumPy for financial aggregation and simulation.
- Firebase Authentication for identity and Firestore for durable records. SQLModel classes may validate documents; they do not imply a SQL database.
- NVIDIA hosted language models for online copilot; rule-based local fallback. Optional Gemini/NVIDIA vision for document/photo tasks, and optional Firecrawl/Tavily for current web information.
- Vercel combined frontend/backend deployment for a compact pilot, with a containerized backend option for memory-heavy OCR/image models. Inngest may handle longer evidence investigations later.

## 3. Request and trust boundaries

1. The browser signs in through Firebase and obtains an ID token.
2. The typed API client sends `Authorization: Bearer <token>` for real-user calls.
3. FastAPI validates signature, expiry, issuer/audience and that token subject matches the requested user ID. Public demo IDs are an explicit exception; they must be labelled as shared examples.
4. Routes read/write only rows scoped to the verified user ID. Household routes require membership and role checks for cross-user aggregation.
5. The server uses Firestore Admin credentials. Because Admin bypasses Firestore rules, API authorization is the primary data boundary. Client Firestore access, if used, remains read-only and ownership scoped.
6. Secrets for AI, connectors and email stay on the server. Browser config contains only Firebase public web settings.

## 4. Data model

| Entity | Important fields/relationships |
| --- | --- |
| User identity | Firebase UID is the stable tenant key. Profile/preferences keyed by UID. |
| Account | ID, user ID, type, balance, currency; may link to imported transactions. |
| Transaction | ID, user/account IDs, date, signed amount, merchant, category, review state, source metadata. |
| Categorization rule | User ID, match type/pattern, category/tags, priority. |
| Income/debt | User ID plus schedule, amount, rate/repayment as applicable. |
| Budget | User ID, category, monthly limit, optional rollover policy. |
| Goal | User ID, target, date, current amount, optional funding account. |
| Snapshot/insight | User ID, computation time, derived data/version and recommendation explanation. |
| Household/member/invite | Household owner, membership role, hashed invite token and expiry. Planned after MVP. |
| Audit/event | Actor/user, action, timestamp, outcome and minimal diagnostic context. |

Collections will use stable IDs and user ID indexes. Transactions are the primary event record; spending is a negative amount, income positive. Derived snapshots are rebuildable from source rows. Imported source IDs or a stable content fingerprint will support deduplication. Firestore writes may be batched; cross-batch import failure needs a recovery/idempotency strategy.

## 5. Data and computation flows

### Import to dashboard

`CSV upload -> validate size/type/rows -> parse dates/amounts -> normalize merchant -> deduplicate -> apply user rules/default category -> persist accounts/transactions -> invalidate cached snapshot -> recompute dashboard -> return before/after diff -> refresh UI.`

Dashboard computation will build a user-scoped transaction frame, derive recurring obligations and trailing income/spending, calculate debt ratio/savings rate/emergency runway, then create a 90-day cash forecast. Spendable cash starts from checking/savings; net worth includes all asset and liability accounts. The health score is a weighted five-component calculation: cash flow 30%, debt pressure 25%, savings 20%, emergency fund 15%, spending consistency 10%. Each component returns an explanation and input coverage.

### Forecast and what-if

Known recurring cash flows will be placed on future days. Nonrecurring daily residual spending will be bootstrapped from sufficient history; P10/P50/P90 balances will be computed per date using a fixed seed for repeatable verification. Low-data cases will use a labelled approximation and lower confidence. What-if simulation will change a defined input, rerun the same baseline horizon/seed, and return before/after metrics and assumptions. Forecasting should not silently treat an investment account as immediately spendable cash.

### Copilot answer

`Question -> classify/resolve intent -> retrieve user-scoped facts and optional external sources -> call deterministic analytics/simulator -> compose structured AnswerContract -> validate numbers, confidence and sources -> render facts, predictions, recommendations and data gaps.` Online model errors should return an honest failure or an explicitly selected offline rules answer. Provider calls have timeouts and rate limits. Sensitive data sent to an external model is governed by an explicit user setting and documented policy.

## 6. API boundaries

The MVP will expose resource-oriented paths under `/api`: dashboard, accounts, transactions, import, budgets, goals, simulate, chat and health. Request/response shapes are defined in Pydantic and mirrored in TypeScript. Each real-user route calls the common auth dependency. Mutations return the saved resource or a recompute diff; validation errors use 4xx responses with actionable messages. OpenAPI at `/docs` supports contract review. Later route groups add household, tax, connectors, OCR, evidence investigations and background jobs.

## 7. Caching, updates and observability

A short browser GET cache will reduce duplicate requests and clear on successful writes. The backend store may cache reads by collection/query and invalidate on writes; cross-instance freshness will use a shared version marker or short TTL. The dashboard snapshot is derived data and must be invalidated when ledger/budget/goal inputs change. Audit logs record mutations and denied access. Health checks, structured errors, provider latency and import/forecast timing should be observable without logging raw financial data. Rate limits bound chat and uploads.

## 8. Deployment and failure behavior

Vercel will route the Next.js frontend and FastAPI function under one origin. Production must have Firestore credentials and an explicit allowed origin; process-memory fallback is development/demo only. Heavy OCR/image models may run on a container service when serverless limits are unsuitable. External AI/web/connector outages must leave ledger, budgets and deterministic analytics usable. Longer investigations can use Inngest with authenticated stage calls and idempotent job IDs.

## 9. Security and verification plan

Test unauthorized/mismatched user IDs, household role boundaries, upload limits and malformed input. Unit-test scoring, forecast reproducibility and simulation deltas with fixed datasets. Integration-test import -> persisted ledger -> dashboard recompute. Run frontend lint/build and browser checks for sign-in, upload, budgeting and mobile layouts. Keep secrets in environment configuration; never commit credentials or real user data. Review provider-specific privacy and financial copy before pilot launch.
