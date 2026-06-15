# 2. Feature Modules

This is the full module set, mapped from
[Contractor Foreman's feature list](https://contractorforeman.com/features/),
grouped by area and tagged with a build priority:

- **P1** — MVP. Core loop that makes the tool usable for real jobs.
- **P2** — Fast follow. Strong value, build right after MVP.
- **P3** — Later. Valuable but not blocking early use.

## A. Projects & Scheduling

| Module | Priority | Notes |
|--------|:--------:|-------|
| Projects (unlimited) | P1 | The container everything hangs off of. Status, budget, dates, team. |
| Scheduling / Gantt | P2 | Tasks, dependencies, critical path (CPM). Start simple (task list + dates), add Gantt later. |
| Calendar | P2 | Shared calendar; sync to Google/Outlook 365. |
| To-Do's & Notes | P1 | Lightweight task tracking per project. |
| Checklists | P3 | Reusable templates (e.g., closeout checklist). |
| Punchlists | P2 | Photo-driven, assignable, with status. |

## B. Financials

| Module | Priority | Notes |
|--------|:--------:|-------|
| Estimates | P1 | Line items, cost codes, markup, client-facing PDF. Core of winning work. |
| Job Costing | P1 | Budget vs. actual by cost code. The number you care about most. |
| Invoices | P1 | Progress invoicing, retainage/retention, AIA G702/G703, online payment. |
| Change Orders | P1 | Often where margin is made or lost; client approval flow. |
| Expenses | P2 | Receipt capture (AI can read receipts — see AI doc). |
| Bills (A/P) | P2 | Subcontractor/supplier bills; sync to QuickBooks. |
| Purchase Orders | P2 | To suppliers; tie to job cost. |
| Bid Management | P2 | Send bid invites to subs, collect responses. |
| Sub-Contracts | P2 | Formal sub agreements with scope and value. |
| Opportunities / CRM | P3 | Sales pipeline before a job becomes a project. |
| Reports | P2 | Profitability, WIP, aging, job cost reports. |

## C. Field Operations

| Module | Priority | Notes |
|--------|:--------:|-------|
| Daily Logs | P1 | Weather (auto-pulled), crew, work done, delays, deliveries, photos. |
| Time Cards (GPS) | P1 | Employee/crew time with geolocation; feeds costing + payroll export. |
| Crew Scheduling | P2 | Who's on what job today. |
| Photos & File Management | P1 | Job photo gallery, documents; the field generates tons of these. |
| Service / Work Orders | P3 | For service/repair-style jobs. |
| Equipment & Vehicle Logs | P3 | Track owned assets and usage. |

## D. Documents & Communication

| Module | Priority | Notes |
|--------|:--------:|-------|
| RFIs | P2 | Request for information workflow with subs/architects. |
| Submittals | P2 | Material/product approvals. |
| Forms & Inspections | P3 | Custom forms; field inspections. |
| Correspondence | P3 | Logged communication trail. |
| Project & Team Chat | P3 | In-app messaging. |
| Client Portal | P2 | Clients view progress, approve COs, pay invoices. Big trust/closeout win. |
| Directory | P1 | Contacts: clients, subs, suppliers, employees. Foundational data. |

## E. Safety & Compliance

| Module | Priority | Notes |
|--------|:--------:|-------|
| Safety Meetings | P3 | Toolbox talks, attendance. |
| Incidents (OSHA 300) | P3 | Incident logging and OSHA reporting. |
| Employee Write-ups | P3 | HR documentation. |

## F. System / Platform

| Module | Priority | Notes |
|--------|:--------:|-------|
| Users, roles & permissions | P1 | Owner, PM, foreman, crew, sub, client — each sees the right things. |
| Audit Log | P2 | Who changed what, when. |
| Mobile app | P1 | Field features must be excellent on a phone. |
| Notifications | P2 | Email/push for approvals, assignments, overdue items. |
| Integrations | P2 | QuickBooks, Microsoft 365, payments, weather, e-sign. |

## The MVP loop (all P1)

The smallest set that lets you run a real job end to end:

```
Directory (people) → Project → Estimate → (win) → Job Costing budget
   → Daily Logs + Time Cards + Photos from the field (mobile)
   → Change Orders → Invoices → see budget vs. actual
```

Everything else builds outward from this loop.
