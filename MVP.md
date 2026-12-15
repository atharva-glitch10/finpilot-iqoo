# FinPilot — MVP Definition

**Status:** Proposed scope  
**Release intent:** A useful, secure personal finance pilot based on user-entered and imported data

## 1. MVP promise

A user will be able to bring in a bank statement, understand current finances, see a cautious 90-day cash outlook, set a budget and goal, test a simple change, and ask a copilot for an explanation grounded in those numbers. Demo users will be able to experience the same flow with clearly labelled synthetic data.

## 2. Target scenario

A salaried professional imports 3–12 months of CSV transactions and enters current account balance. FinPilot categorizes transactions, identifies recurring bills and income, shows a dashboard, alerts to possible low-cash days, and lets the user compare the effect of reducing discretionary spend or increasing savings. The user can inspect the evidence behind each recommendation.

## 3. In-scope feature slices

| Slice | User-visible behavior | Definition of done |
| --- | --- | --- |
| Identity/demo | Sign up/in with Firebase or choose a labelled demo persona. | Real data is available only to its verified owner; demo is clearly public/sample. |
| Data entry | Import a supported CSV; manually add/edit an account or transaction. | Validation, ownership and duplicate behavior are documented; errors are understandable. |
| Review/ledger | Search/filter transactions; correct category; mark reviewed. | Edits persist and dependent totals refresh. |
| Dashboard | Show accounts, net worth, income/spend, recurring items, health score and explanations. | Values derive from user rows and show empty/low-data states. |
| Forecast | Show 90-day P10/P50/P90 cash paths, confidence and possible shortfall. | Fixed inputs/seed produce stable output; approximation is labelled. |
| Budgets | Create/edit/delete monthly category limits and view actual/remaining spend. | Current-month totals match ledger rows. |
| Goals | Create/edit/delete a target with amount/date and required monthly contribution. | Progress and pace update after edits. |
| What-if | Compare baseline with at least two actions: lower discretionary spend and raise savings/SIP. | Result shows assumptions and before/after cash outlook. |
| Copilot | Ask about spending, risk or a proposed change. | Facts are ledger-derived; predictions have confidence/basis; missing data is disclosed. Offline rules answer basic questions. |
| Statement | Print a concise monthly health summary. | Print layout is legible and excludes navigation chrome. |

## 4. Not in MVP

Live bank connection, Setu/Plaid production onboarding, household sharing, real payment initiation, automated tax filing, OCR/photo import, autonomous fraud blocking, agent orchestration, voice operation and broad multilingual support. These can remain in a later roadmap or be explored as clearly labelled prototypes. A phone payment simulation must never appear to move real money.

## 5. Core data contracts

- **Account:** user ID, name/type, currency, current balance.
- **Transaction:** user/account IDs, signed amount, date, merchant, category, source and review state.
- **Budget:** user ID, category, monthly limit and current spend derived from transactions.
- **Goal:** user ID, target amount/date, current amount and calculated monthly pace.
- **DashboardSnapshot:** account totals, income/expense summary, five health components, recurring obligations, forecast and recommendations.
- **AnswerContract:** observed facts, predictions with confidence/basis, proposed actions with measured impacts, data gaps, sources and narrative.

Backend schemas and frontend types will agree on field names, units, date format and nullability. The API will never use model-generated text as a replacement for a ledger calculation.

## 6. MVP acceptance walkthrough

1. New user signs in; no other user's data can be retrieved by changing a URL/user ID.
2. User imports a supported CSV. Invalid rows receive a clear response; accepted transactions are visible and do not duplicate on a repeat import under the chosen deduplication policy.
3. User corrects a transaction category. Budget totals and dashboard reflect the edit without a full page reload.
4. User creates a category budget and a goal. Both persist after refresh.
5. Dashboard shows a health score with five component explanations and a dated forecast with confidence/assumptions.
6. User runs a what-if action and sees baseline versus changed forecast using consistent inputs.
7. User asks a question about their finances. The answer labels facts, predictions, recommendations and gaps; a model outage still leaves a usable deterministic experience.
8. User prints a statement. It is readable on A4/Letter and contains no app navigation.
9. Demo persona repeats the main path and is visibly described as synthetic data.

## 7. Quality gates

- Automated tests for token/user isolation, CSV import, budget math, health score, forecast reproducibility and simulation deltas.
- Frontend lint/type/build checks plus manual mobile and desktop walkthrough.
- Durable Firestore persistence in pilot environment. No production dependence on process memory.
- Upload and chat limits; bounded runtime for forecast; clear provider errors.
- No credentials, private keys, or personal financial records committed to Git.

## 8. Assumptions and decisions to settle

The first release will use CSV as the universal ingestion path. The team must select supported CSV formats, balance entry behavior, import deduplication key, low-data forecast threshold, what-if action parameters and the exact copy used for confidence and financial guidance. These decisions should be resolved before the implementation of their affected flows is considered complete.
