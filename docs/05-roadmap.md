# 5. Roadmap

Phased so the business gets value early and nothing is built before it's needed.
Run Contractor Foreman in parallel until Phase 2 is solid, so you're never blocked
on unfinished software.

## Phase 0 — Foundation (setup)

Goal: a skeleton you can build on.
- Decide and lock the tech stack (see architecture doc).
- Set up monorepo, database, auth, CI, hosting, environments.
- Build the core entities: Company, Users + roles, Contacts (Directory), Projects.
- One screen that proves the stack: create a project, add contacts, log in as
  different roles.

**Done when:** you can create a project and manage people with proper permissions.

## Phase 1 — MVP: run one real job (the core loop)

Goal: manage an actual job end to end, replacing spreadsheets.
- **Estimates** → line items with cost codes, markup, client PDF.
- **Job Costing** → budget by cost code, budget-vs-actual view.
- **Daily Logs** (mobile) → narrative, weather, photos.
- **Time Cards** (mobile, GPS) → feed job cost actuals.
- **Photos & file management.**
- **Change Orders** and **Invoices** (progress + retainage).
- **First AI feature:** receipt/invoice capture → expense with suggested cost
  code (Tier 1 in the AI doc — reuses document intelligence).

**Done when:** you run a live job entirely in BuildOS and trust the job-cost
number. Pilot on one project.

## Phase 2 — Make it the daily driver

Goal: replace Contractor Foreman for your core operations.
- **Scheduling / Gantt** with critical path.
- **Client Portal** (progress, CO approval, online payment).
- **Expenses, Bills, Purchase Orders** + **QuickBooks sync**.
- **Punchlists, RFIs, Submittals.**
- **Reports** (profitability, WIP, job cost).
- **AI:** daily log assistant (voice → log) and document search/summarization.

**Done when:** all active jobs run in BuildOS; QuickBooks stays in sync;
Contractor Foreman can be cancelled.

## Phase 3 — Differentiate with AI

Goal: do things off-the-shelf tools can't.
- **Estimate-from-history** and estimate anomaly flags.
- **Risk & anomaly detection** on cost/schedule.
- **AI-assisted takeoff** (start with a third-party takeoff API).
- **Schedule optimization / what-if.**
- Natural-language reporting.

## Phase 4 — Breadth & polish

- Safety (toolbox talks, OSHA 300 incidents), equipment/vehicle logs, service
  tickets, bid management, CRM/opportunities, forms/inspections, e-signature.
- Hardening: offline sync, performance, backups, audit completeness.

## Suggested first three concrete steps

1. **Confirm the stack** (architecture doc) — or tell me your preferences and I'll
   finalize it.
2. **Scaffold Phase 0** — monorepo, database schema for the core entities, auth.
3. **Build the Estimate + Job Costing slice** — the heart of the product and the
   thing that proves the whole approach.

When you're ready, I can scaffold the repository and start on Phase 0.
