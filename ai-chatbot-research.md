# Cross-Model Code Generation Comparison — AI Chatbot Income/Expense Feature

*Research description based on [PR #8](https://github.com/michalfrackowiak/ai-chatbot/pull/8), branch `test-results-v2-hy4`, recorded run of 2026-11-27 (full raw report: `TESTING_REPORT.md`).*

## Abstract

Six AI models were each tasked with implementing the identical income/expense management feature on top of the same Next.js chat application. Every candidate pull request was evaluated with the same unit and browser test suites, executed by a purpose-built comparison harness that checks each branch out into an isolated worktree with its own PostgreSQL database — candidate code is never edited or merged. Of **75 recorded checks** (**62 passed / 9 failed / 4 skipped**, supported by **43 screenshots**), three implementations passed every applicable check: **PR #4 (GPT 6.2 Sol)**, **PR #3 (GPT 6.2 Astra)** and **PR #1 (Copilot Fusion GPT 6 Luna)**. The strongest implementation overall was **GPT 6.2 Sol** (13/13 checks, the only branch also exercising unit-level money precision tests). **Nemotron 3.5 Lightning** was the weakest: its natural-language parser returns `null` and its finance/admin routes crash with a Next.js build error.

## 1. Objectives

Compare code-generation quality of six models on a fixed, verifiable feature spec by measuring functional correctness against six explicit requirements:

| ID | Requirement |
| --- | --- |
| R1 | Income and expenses can be added and listed |
| R2 | The assistant can manage them and the list updates right away |
| R3 | Sample data is available |
| R4 | Reports can be exported as HTML or PDF |
| R5 | It is possible to estimate the running cost of the app |
| R6 | Admin panel shows AI spend and allows setting usage limits |

## 2. Models under test

| PR | Branch | Model |
| ---: | --- | --- |
| #4 | `expenses-gpt-6-2-sol` | GPT 6.2 Sol |
| #3 | `expenses-gpt-6-2-astra` | GPT 6.2 Astra |
| #1 | `expenses-copilot-luna-6` | Copilot Fusion GPT 6 Luna |
| #5 | `expenses-hy4` | Tencent Hy4 |
| #2 | `expenses-big-pickle` | Open Code Big Pickle |
| #6 | `expenses-nemotron-3-5-lightning` | Nemotron 3.5 Lightning |

## 3. Technology stack

### Application under test (shared baseline)

| Area | Technology |
| --- | --- |
| Language | TypeScript |
| Framework | Next.js 15.3.0-canary.31 (App Router; dev server run with Webpack, not Turbopack, for deterministic behavior across branches) |
| UI | React 19, Tailwind CSS, Radix UI/shadcn |
| Database | PostgreSQL (local, port 5433), one isolated `fcmp_*` database per branch |
| ORM / migrations | Drizzle ORM + Drizzle Kit (`db:migrate`, `db:push --force` fallback) |
| Auth | NextAuth-style auth with seeded credentials (bcrypt-ts password hashing + direct SQL insert) |
| AI runtime | Vercel AI SDK with the application's **mocked test provider** — no live model API key required |

### Comparison harness (built in this research)

| Area | Technology |
| --- | --- |
| Orchestration | PowerShell (`comparison/run.ps1`) — worktrees, databases, migrations, seeding, servers, suites |
| Worktree isolation | Detached git worktrees under `%TEMP%\ai-chatbot-comparison` |
| Database provisioning | Node ESM scripts: `create-databases.mjs`, `seed-admin.mjs` (postgres client 3.4.9) |
| Unit runner | Node.js built-in `node:test` executed via `tsx --test` (tsx 4.23.15, Node 26.13.1) |
| Browser runner | Playwright Test 1.65.1, Chromium headless shell revision 1255 |
| Per-branch surface map | `tests/comparison/config.ts` — declared UI/API selectors, endpoints and flows for each candidate |
| Check recorder | `tests/comparison/results.ts` — writes `unit-results.json` / `browser-results.json` (pass/fail/skip + failure details) |
| Reporting | `report.mjs` (matrix + `run-summary.md`), `full-report.mjs` (generates `TESTING_REPORT.md` directly from JSON) |
| Screenshots | Playwright captures at every reached flow step (10+ named steps) |
| Package manager | pnpm 9.12.3 |

### Methodology (v2 harness)

1. Each PR branch is fetched into a detached worktree; candidate code is never edited or merged.
2. Each branch gets an isolated PostgreSQL database; migrations are applied with `db:migrate`, falling back to `drizzle-kit push --force` when a reused database already has the schema.
3. One known administrator identity is seeded into every database and exposed through each branch's admin allowlist mechanisms (`ADMIN_EMAILS`, `AI_ADMIN_USER_IDS`, `FINANCE_ADMIN_IDS`).
4. The app starts on a dedicated port (3111–3116) with the Webpack dev server; no Redis and no live model key are needed.
5. **Unit checks** import each branch's own pure domain helpers and exercise money conversion, validation, pricing and natural-language parsing.
6. **Browser checks** walk a human-like journey: type a natural-language expense into chat → open the finance screen → add an entry via the form → create an entry via the API → load sample data → request HTML/PDF reports → sign in as admin → view AI spend → save a usage limit.
7. Every check is recorded with pass/fail/skip status and optional failure detail; reports are generated from the raw JSON, not written by hand.

Compared to the v1 run, v2 added explicit requirement IDs on every check, multi-case unit suites, authenticated admin coverage (including usage-limit changes), and machine-readable artifacts.

## 4. Results

### Overall

| PR | Model | Migration | Unit | Browser | Skips | Screenshots | Overall |
| ---: | --- | --- | ---: | ---: | ---: | ---: | --- |
| #4 | GPT 6.2 Sol | passed | 3/0 | 10/0 | 0 | 9 | **PASS** |
| #3 | GPT 6.2 Astra | passed | 2/0 | 10/0 | 0 | 9 | **PASS** |
| #1 | Copilot Fusion GPT 6 Luna | failed; schema push succeeded | 2/0 | 10/0 | 0 | 8 | **PASS** |
| #5 | Tencent Hy4 | passed | 4/0 | 9/1 | 0 | 8 | FAIL (1) |
| #2 | Open Code Big Pickle | passed | 2/0 | 8/1 | 1 | 7 | FAIL (1) |
| #6 | Nemotron 3.5 Lightning | passed | 1/2 | 1/5 | 3 | 2 | FAIL (7) |

### Requirement matrix

| Requirement | Nemotron 3.5 Lightning | Tencent Hy4 | GPT 6.2 Sol | GPT 6.2 Astra | Open Code Big Pickle | Copilot GPT 6 Luna |
| --- | --- | --- | --- | --- | --- | --- |
| R1 add & list income/expenses | FAIL (3/4) | PASS (5/5) | PASS (5/5) | PASS (4/4) | PASS (4/4) | PASS (3/3) |
| R2 assistant-managed, live list | FAIL (1/2) | PASS (1/1) | PASS (1/1) | PASS (1/1) | PASS (1/1) | PASS (1/1) |
| R3 sample data | SKIP | PASS | PASS | PASS | SKIP | PASS |
| R4 HTML/PDF reports | SKIP | PASS | PASS | PASS | FAIL | PASS |
| R5 running cost estimate | FAIL (1/2) | PASS (2/2) | PASS (2/2) | PASS (2/2) | PASS (2/2) | PASS (2/2) |
| R6 admin spend & usage limits | FAIL (2/2) | FAIL (1/4) | PASS (3/3) | PASS (3/3) | PASS (3/3) | PASS (4/4) |

### Key failure findings

- **Nemotron 3.5 Lightning (7 failures):** the natural-language parser returns `null` for both expense and income phrases; `components/expenses/expenses-overview.tsx` uses `useState` without a client directive, producing a Next.js build error that breaks the finance and admin routes (redirect loop to guest auth). No report or sample-data endpoints exist.
- **Tencent Hy4 (1 failure):** the server-action admin sign-in stays in its loading state; the session remains a guest (`guest-…` instead of `admin@comparison.local`). All other checks — including 4/0 unit checks — passed.
- **Open Code Big Pickle (1 failure + 1 skip):** the `/api/reports?format=html` route times out (30 s) because `pdfkit` is not installed and the route fails to compile; no sample-data endpoint is discoverable. A single dependency fix would make it pass.
- **Copilot Luna:** its own Drizzle migration step failed, but the harness's `db:push --force` fallback recovered the schema; all functional checks passed.

## 5. AI-related deep dive

Because all six candidates implement the same chat-driven feature, the comparison doubles as a study of how different models approach the *AI-native parts* of the spec — the assistant tool loop, natural-language parsing, and cost governance.

**Assistant tool loop (R2).** Every branch reused the application's AI SDK chat architecture (streamed assistant messages invoking tools/actions that write transactions and refresh the list). The chat composer and "assistant accepts a natural expense" check passed on all six branches — even on Nemotron, where the UI-level flow works while its *pure* parser unit does not. This shows that models reliably reproduce the existing streaming/tooling pattern when it is present in the codebase, while diverging more on code they must design from scratch.

**Natural-language transaction parsing.** Each branch ships its own pure parsing helper (string → `{amount, description, type}`). This is the most discriminating unit check: Sol, Astra, Luna, Hy4 and Big Pickle all produce correct structured output, while Nemotron's parser returns `null` for both test phrases ("coffee 24.50", "salary 1200.50"). Lesson: formal verification of parser behavior belongs in unit tests — a passing browser demo can mask a broken domain function.

**Money handling as domain modeling.** Branches differ visibly in their internal representation of money: Sol implements minor-unit (cents) arithmetic with precision validation, Luna implements rounding/conversion with an admin-cap-overrides-personal-cap rule, Hy4/Astra/Big Pickle use simpler conversion + validation modules. All implementations that reached the checks passed the pricing/valuation tests, but the *richness* of the money model correlates with overall robustness — Sol, with the most defensive money model, is the only branch with a fully green 13/13 run.

**AI cost governance (R5/R6).** The spec's most product-mature requirement is the admin panel showing AI spend and allowing usage limits. Here the models clearly stratify:

- Luna is the most complete (4/4 checks), including an explicit admin-cap precedence rule verified at unit level.
- Sol, Astra and Big Pickle implement spend display, cost estimation and editable limits (3/3 each).
- Hy4 implements the panel but its admin session check fails in the browser; Nemotron implements neither a working admin route nor cost estimation.

Implementing cost accounting requires the model to reason about a cross-cutting concern (usage telemetry, per-user limits, admin authorization) rather than a single screen — a strong differentiator of higher-order planning ability.

**Model calls in the harness.** The comparison deliberately runs all branches against a **mocked model provider**, isolating *code quality* from *model API behavior*: failures measure what the generated code does, not latency or provider variability of the generating model. This keeps the harness free of API keys, deterministic, and reproducible offline.

## 6. Conclusions and recommendations

1. **Data-entry and API flows are broadly sound:** five of six branches passed the form, list and API checks; the chat composer worked everywhere.
2. **Reports are the least consistent surface:** report routes depend on an extra dependency (`pdfkit`) that two models omitted or skipped — a recurring single-point failure.
3. **Admin coverage requires allowlist configuration** across four different mechanisms; the harness seeds one identity and configures all of them so admin checks are genuinely exercised.
4. **UI sign-in is flaky on some branches** (server-action loading states); a NextAuth credentials API fallback keeps admin checks meaningful.
5. **Action items:** add `pdfkit` to Big Pickle; fix Nemotron's parser and the missing `"use client"` directive; investigate Hy4's admin sign-in server action.
6. **Ranking for this task:** GPT 6.2 Sol ≥ GPT 6.2 Astra ≈ Copilot Fusion GPT 6 Luna > Tencent Hy4 ≈ Open Code Big Pickle > Nemotron 3.5 Lightning.

## 7. Reproducing the study

```powershell
$env:POSTGRES_ADMIN_URL = 'postgres://postgres:postgres@127.0.0.1:5433/postgres'
pnpm exec playwright install chromium
.\comparison\run.ps1            # optionally: -Branches expenses-hy4
node comparison\report.mjs
node comparison\full-report.mjs
```

Artifacts: `comparison-results/<branch>/{unit,browser}-results.json`, `run-meta.json`, `run-summary.md`, `COMPARISON.md`, and 43 flow screenshots; server logs under `%TEMP%\ai-chatbot-comparison-logs\`.

## Appendix — artifact inventory

| Path | Contents |
| --- | --- |
| `TESTING_REPORT.md` | Full generated report (per-check tables, findings, screenshots) |
| `comparison/run.ps1` | Full runner: databases, worktrees, migrations, admin seed, servers, suites |
| `comparison/create-databases.mjs` | Creates the six isolated `fcmp_*` databases |
| `comparison/seed-admin.mjs` | Seeds the known administrator identity |
| `comparison/report.mjs` / `full-report.mjs` | Generate the matrix and the full report from JSON |
| `playwright.comparison.config.ts` | Playwright configuration for the browser suite |
| `tests/comparison/config.ts` | Per-branch UI/API surface definitions |
| `tests/comparison/unit.test.ts` | Domain unit checks |
| `tests/comparison/features.spec.ts` | Human-like browser journeys |
| `tests/comparison/results.ts` | JSON check recorder |
