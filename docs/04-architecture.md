# 4. Architecture

This is a recommendation, not a final decision. The goal is a stack that one
small team (or you + AI pair-programming) can build and maintain, that runs great
on mobile, and that makes AI integration straightforward.

## Recommended stack

| Layer | Choice | Why |
|-------|--------|-----|
| Web frontend | **React + TypeScript** (Next.js) | Huge ecosystem, fast to build, good AI tooling support. |
| Mobile (field) | **React Native (Expo)** | Share logic with web; one codebase for iOS + Android. Field UX is critical. |
| Styling | **Tailwind CSS** + a component library | Consistent, fast UI development. |
| Backend API | **TypeScript (NestJS)** or **Python (FastAPI)** | Pick one language to reduce context-switching. TS lets you share types front-to-back; Python is stronger if heavy ML/CV work grows. **Recommendation: TypeScript** for the core app, with small Python services only if/when CV takeoff demands it. |
| Database | **PostgreSQL** | Relational data (jobs, costs, line items) fits SQL perfectly. Strong, free, scalable. |
| File/photo storage | **S3-compatible object storage** | Photos and PDFs don't belong in the DB. |
| Search / AI memory | **Postgres + pgvector** | Embeddings for document search live next to your data — no extra system early on. |
| AI | **Claude API (Anthropic)** | Document intelligence, extraction, summarization, drafting (see AI doc). |
| Auth | **Managed auth** (e.g., Auth0/Clerk/Cognito) | Don't hand-roll authentication. |
| Hosting | Managed cloud (Vercel for web + a container host for the API, or a single cloud like AWS) | Start simple; scale later. |

### Why a monorepo
Keep web, mobile, API, and shared types/validation in one repository so a change
to, say, the "Estimate" shape updates everywhere at once. Tools: a TS monorepo
(Turborepo/pnpm workspaces).

## High-level shape

```
┌─────────────┐   ┌─────────────┐   ┌──────────────┐
│  Web app    │   │ Mobile app  │   │ Client portal│
│ (office/PM) │   │  (field)    │   │  (owners)    │
└──────┬──────┘   └──────┬──────┘   └──────┬───────┘
       └─────────────────┼─────────────────┘
                         │  REST/GraphQL API
                  ┌──────▼───────┐
                  │   Backend    │
                  │   API        │
                  └──┬───┬───┬───┘
        ┌────────────┘   │   └────────────┐
   ┌────▼────┐   ┌───────▼──────┐   ┌─────▼──────┐
   │Postgres │   │ Object store │   │ AI services│
   │+pgvector│   │ (photos/PDF) │   │ (Claude)   │
   └─────────┘   └──────────────┘   └────────────┘
        │
        └── Integrations: QuickBooks, MS365, payments, weather, e-sign
```

## Core data model (first pass)

The relationships that matter most early:

```
Company
 └─ Users (role: owner | pm | foreman | crew | sub | client)
 └─ Contacts (Directory: clients, subs, suppliers, employees)
 └─ Projects
     ├─ Budget (CostCodes → budget lines)
     ├─ Estimates → EstimateLineItems (cost code, qty, unit cost, markup)
     ├─ ChangeOrders → lines (adjust budget + contract value)
     ├─ Invoices → InvoiceLines (progress %, retainage)
     ├─ DailyLogs (date, weather, narrative) → Photos
     ├─ TimeCards (user, date, hours, GPS, cost code) → feeds JobCost
     ├─ Tasks / Schedule (dates, dependencies)
     ├─ Documents (file ref, type, AI-extracted metadata, embedding)
     └─ Punchlist / RFIs / Submittals
 └─ JobCost view: budget vs. actual rolled up by CostCode
       (actuals = time cards + expenses + bills + POs)
```

**Cost codes are the backbone.** Estimates, budgets, time cards, expenses, and
invoices all reference a shared cost code list so budget-vs-actual works. Design
this early; it's painful to retrofit.

## Integrations (and what this environment already offers)

These external connections mirror what Contractor Foreman relies on. Notably,
several are already available as live tools in this workspace, which makes them
easy to prototype against:

| Need | Service | Available here now? |
|------|---------|---------------------|
| Accounting (A/P, A/R, GL) | **QuickBooks Online** | ✅ QuickBooks tools connected |
| Accounting (alt) | **Xero** | ✅ Xero tools connected |
| Email / calendar / files | **Microsoft 365** | ✅ MS365 tools connected (Outlook, SharePoint) |
| Document/image processing | **Adobe** | ✅ Adobe tools connected (PDF, image) |
| Payments | Stripe / similar | Add later |
| E-signature | DocuSign / similar | Add later |
| Weather (for daily logs) | Weather API | Add later |
| Photo capture | CompanyCam-style or native | Built-in mobile camera first |

Practical implication: an early prototype could pull real estimates/invoices into
QuickBooks via the connected integration and search project email/files via
Microsoft 365 — useful for validating the data model before building full UI.

## Non-functional priorities

- **Offline tolerance on mobile** — field has bad signal; queue and sync.
- **Role-based access** — subs and clients must only see their slice.
- **Audit trail** — money and commitments need a change history.
- **Backups** — this becomes the system of record for the business.
