# 1. Vision & Scope

## The one-sentence vision

A single system where GC Constructors runs every job from bid to closeout —
estimates, schedules, field logs, costs, documents, and client communication —
with AI handling the tedious, error-prone parts.

## Who uses it

| User | Where they work | What they need most |
|------|-----------------|---------------------|
| Owner / PM (you) | Office + phone | Job costing, profitability, schedule status at a glance |
| Estimator | Office | Fast, accurate estimates from plans and historical data |
| Foreman / superintendent | Field (phone/tablet) | Daily logs, time cards, photos, punchlists — fast, offline-tolerant |
| Field crew | Field (phone) | Clock in/out, see today's tasks, upload photos |
| Subcontractors | Phone/email | Receive POs/subcontracts, submit invoices, get RFIs |
| Clients / owners | Web portal | See progress, approve change orders, pay invoices |
| Bookkeeper / accountant | Office | Sync to QuickBooks, manage bills/expenses, run reports |

## Design principles

1. **Mobile-first for the field.** Foremen and crews live on phones. Field
   features must work fast on a phone with spotty signal, ideally offline with
   sync. This is where most competing tools are weakest.
2. **One source of truth.** A time card entered in the field should flow into
   job costing, payroll, and the daily log without re-entry.
3. **AI assists, humans decide.** AI drafts the estimate, flags the risk,
   summarizes the documents — a person always approves anything that touches
   money or commitments.
4. **Integrate, don't reinvent.** Use QuickBooks for accounting, not a homegrown
   general ledger. Use established services for payments, e-sign, and storage.

## In scope (eventually)

The full Contractor Foreman-style module set — see
[02-feature-modules.md](02-feature-modules.md).

## Explicitly out of scope (for now)

- **Full accounting / general ledger.** Integrate with QuickBooks instead.
- **Payroll processing.** Track time and export hours; let a payroll provider
  cut checks.
- **BIM / 3D modeling.** Not a CAD tool. We consume PDFs and drawings, not model
  them.
- **Native takeoff drawing tools** in v1 — start by importing estimates, add
  AI-assisted takeoff later.

## Build vs. buy reality check

This is a large undertaking — Contractor Foreman has ~40 modules built over a
decade. The plan deliberately starts with a thin, high-value MVP and grows. A
realistic expectation: a useful internal MVP in a few months of focused work,
not a Contractor Foreman replacement on day one. Consider running the real
Contractor Foreman in parallel during early phases so the business is never
blocked on unfinished software.
