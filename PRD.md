# FinPilot — Product Requirements Document

**Status:** Proposed plan  
**Audience:** Product, design, engineering, QA  
**Target market:** Indian individuals and households managing day-to-day finances

## 1. Product summary

FinPilot will give users one place to understand their money today, anticipate cash shortfalls, and decide what to do next. It will combine a transaction ledger with explainable financial metrics, probability-based forecasts, goal and budget planning, and an AI copilot that separates observed facts from projections and suggested actions. The initial product will be a responsive web application; a phone-style payment experience and advanced investigations will be considered after the core experience works reliably.

## 2. Problem and opportunity

Financial information is scattered across accounts, statements and spreadsheets. Existing dashboards often show past spending but do not explain near-term risk or the effects of a proposed decision. Users need a simple, trustworthy answer to: What can I spend? Will I run short before the next income credit? Am I on track for a goal? What evidence supports this recommendation?

### Primary users

1. **Salaried professional:** wants a consolidated view, monthly budget and warning before a cash gap.
2. **Goal planner:** wants to understand whether a savings target is feasible and compare interventions.
3. **Household organizer:** eventually wants a shared view with permissions and private account boundaries.
4. **Evaluator/demo visitor:** needs a realistic, clearly labelled sample experience without connecting a bank.

## 3. Goals and success measures

| Goal | Proposed measure |
| --- | --- |
| Reach a useful first view quickly | A new user can import a supported CSV and see a dashboard within 5 minutes. |
| Make risk actionable | A forecast shows P10/P50/P90, confidence and first likely shortfall date when data permits. |
| Build trust | Every numeric copilot claim is traceable to ledger-derived facts or a named simulation; missing data is disclosed. |
| Support routine decisions | Users can create/edit budgets and goals, review categorization, and run at least one what-if action. |
| Protect private data | Real-user API access requires a verified identity matching the requested user ID. |

These are acceptance targets, not claims of achieved results.

## 4. MVP requirements

### P0 — required for first usable release

- Firebase account creation/sign-in and an explicit public demo mode with labelled sample data.
- CSV transaction import with size/row validation, date and amount parsing, deduplication strategy, category assignment and review controls.
- Account balances and searchable/filterable transactions; clear distinction between imported balances and inferred figures.
- Dashboard with net worth, income, expenses, recurring obligations, cash runway and a five-factor health score with component explanations.
- 90-day cash-flow forecast with P10/P50/P90, confidence and transparent low-data fallback.
- Monthly category budgets, actual spend, remaining amount and safe-to-spend estimate.
- Goals with target amount/date, progress and required monthly contribution.
- What-if simulation for a small, defined set of interventions such as raising savings/SIP, reducing discretionary spend or paying down debt.
- Copilot answers structured into facts, predictions, actions and data gaps; deterministic fallback if an AI service is unavailable.
- Responsive layouts, loading/empty/error states, accessible controls and a print-friendly statement.

### P1 — planned after MVP validation

- Household collaboration with invitations, roles and private data boundaries.
- Live Google Sheets sync, Account Aggregator/Setu and Plaid adapters, each clearly marked by real/mock status.
- Indian income-tax comparison and document/photo extraction with review before import.
- Background alerts, notifications and evidence-based security investigations.
- Multilingual and simplified explanations, voice controls, richer planning and backtests.

### Outside initial scope

- Initiating real UPI money transfers, custody, trading, regulated investment execution, filing tax returns, and claiming that sample connectors are live bank integrations.

## 5. Main user stories and acceptance criteria

| Story | Acceptance criteria |
| --- | --- |
| As a user, I import a statement. | Supported CSV yields a preview or clear error; accepted rows appear in ledger; dashboard recomputes; duplicates are handled predictably. |
| As a user, I review a transaction. | I can change category and review status; budget totals reflect the change; only my rows can be edited. |
| As a user, I inspect future cash. | I can see dated percentile paths, confidence, assumptions and any gap warning. The UI labels model estimates as estimates. |
| As a user, I set a budget. | I can create/update/delete a category limit and see current-month spend and remaining headroom. |
| As a user, I set a goal. | I can set target/date, see progress and required monthly savings, and edit/delete it. |
| As a user, I test an action. | A before/after result uses the same baseline inputs and shows changed forecast/risk with assumptions. |
| As a user, I ask the copilot. | The response distinguishes facts from predictions, shows confidence/data gaps, and never invents a numeric impact. |
| As a demo visitor, I try the product. | Sample data is clearly labelled and cannot be mistaken for a linked live institution. |

## 6. Trust, privacy and quality requirements

- Verify Firebase ID token server-side for every real-user data route and match token subject to requested user ID. Restrict Firestore client writes; server routes enforce ownership.
- Do not rely on process memory for production persistence. Encrypt/keep provider credentials server-side; do not put secrets in client bundles or documentation.
- Log important mutations and authentication denials without exposing sensitive transaction descriptions unnecessarily.
- Bound uploads and expensive AI/forecast calls; return actionable errors and graceful offline/low-data behavior.
- Make financial calculations reproducible for a fixed dataset and seed. Mark predictions, synthetic data and external sources.
- Design for mobile and desktop; meet keyboard and screen-reader basics; show INR formatting and local date context.

## 7. Dependencies and open decisions

- Firebase project/Auth/Firestore and hosting must be configured before a real-user release.
- Confirm supported bank CSV formats and deduplication key before final import UX.
- Confirm which what-if actions ship in MVP and their financial assumptions.
- Choose whether live aggregators are available for the first pilot; they remain optional and must have a manual import path.
- Financial/legal copy needs product review before public launch; the app should present education and decision support without promising outcomes.

## 8. Release criteria

The MVP is ready for a pilot when P0 stories pass end-to-end checks on a fresh user and a demo persona, unauthorized cross-user access is denied, forecast/score calculations pass deterministic tests, the frontend builds cleanly, and the deployment uses durable storage with required secrets configured.
