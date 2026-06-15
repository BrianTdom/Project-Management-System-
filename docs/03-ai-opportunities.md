# 3. AI Opportunities

AI should target the work that is **slow, repetitive, or easy to get wrong** —
not gimmicks. Ranked roughly by value-to-effort.

## Tier 1 — High value, achievable early

### 1. Document intelligence
The single biggest win. Construction drowns in PDFs: plans, specs, contracts,
submittals, invoices, RFIs.
- **Auto-extract** key facts from contracts and subcontracts (scope, value,
  dates, retainage %, key clauses).
- **Summarize** long specs and meeting minutes.
- **Search across all project documents** in plain English ("what does the spec
  say about waterproofing the foundation?").
- **Classify and file** uploaded documents automatically.
- *How:* Claude API (Anthropic) for text/PDF understanding. Store embeddings for
  semantic search.

### 2. Receipt & invoice capture
- Photograph a receipt or upload a supplier invoice → AI reads vendor, amount,
  date, line items, and suggests the cost code → one tap to post as an
  expense/bill.
- *How:* Vision model (Claude) → structured fields → human confirms → posts to
  job cost and syncs to QuickBooks.

### 3. Daily log assistant
- Foreman speaks or types a few notes → AI drafts a complete, professional daily
  log (work performed, crew, delays), auto-attaches weather and photos.
- Voice-to-text in the field is a big adoption driver — crews won't type long
  entries.

### 4. Estimate drafting from history
- New estimate → AI suggests line items and unit costs based on your past
  similar jobs ("you usually include X for a job like this").
- Flags line items that look unusually high or low vs. history.

## Tier 2 — High value, more effort

### 5. AI-assisted takeoff
- Upload plan PDFs → computer vision detects and measures areas, counts
  fixtures, produces quantity takeoffs to seed an estimate.
- *How:* This is the hardest AI feature (computer vision on drawings). Consider a
  third-party takeoff API initially rather than building from scratch.

### 6. Schedule optimization & "what-if"
- Generate a draft schedule from scope; run scenarios ("if the slab slips a
  week, what's the impact?"); flag critical-path risks.

### 7. Risk & anomaly detection
- Watch job costs, schedule slips, and change-order patterns; flag jobs trending
  over budget or behind *before* it's obvious.
- "This job's labor cost is 18% over budget at 40% complete — similar to two
  past jobs that lost money."

## Tier 3 — Nice to have

- **Natural-language reporting:** "Show me jobs over budget this quarter."
- **RFI/submittal draft replies** from spec context.
- **Client communication drafts** (progress update emails).
- **Bid leveling:** compare sub bids and normalize scope differences.

## Recommended approach

1. Start with **Tier 1 #1–#3** — they reuse one capability (a vision/language
   model reading documents into structured data) and deliver visible value fast.
2. Keep a human in the loop for anything touching money or commitments.
3. Design the data model so AI features have clean historical data to learn from
   — the estimate-from-history and risk-detection features are only as good as
   the structured job data you've accumulated.

## Build note

The Claude API is well-suited to the document-intelligence and extraction
features here. See [04-architecture.md](04-architecture.md) for where the AI
services sit in the system.
