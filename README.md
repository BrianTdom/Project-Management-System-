# BuildOS — Construction Project Management Software

A construction project management platform for general contractors, modeled on
[Contractor Foreman](https://contractorforeman.com/features/) and built with AI
woven into the workflows where it actually saves time and money.

This repository currently holds the **planning and architecture** for the
project. No application code has been written yet — the goal of this phase is to
decide *what* to build, *in what order*, and *how*, before writing the first
line of product code.

## Why build this

Off-the-shelf tools like Contractor Foreman are excellent but generic. Building
in-house lets us:

- Tailor every workflow to how GC Constructors actually runs jobs.
- Own our data and avoid per-user SaaS fees that scale painfully with crew size.
- Make AI a first-class part of the product (estimating, document intelligence,
  risk detection) rather than a bolt-on.

## Planning documents

Read these in order:

| Doc | What it covers |
|-----|----------------|
| [docs/01-vision-and-scope.md](docs/01-vision-and-scope.md) | Goals, target users, what we are and aren't building |
| [docs/02-feature-modules.md](docs/02-feature-modules.md) | Full module list mapped from Contractor Foreman, prioritized |
| [docs/03-ai-opportunities.md](docs/03-ai-opportunities.md) | Where AI adds real value, ranked by ROI |
| [docs/04-architecture.md](docs/04-architecture.md) | Tech stack, data model, integrations |
| [docs/05-roadmap.md](docs/05-roadmap.md) | Phased delivery plan, MVP definition, milestones |

## Status

- [x] Research Contractor Foreman's feature set
- [x] Draft vision, module map, AI plan, architecture, and roadmap
- [ ] Decide on tech stack (recommendations in architecture doc)
- [ ] Build MVP (Phase 1 — see roadmap)
