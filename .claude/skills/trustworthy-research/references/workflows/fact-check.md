# Workflow: Fact Check / Claim Verification

User asked: "is this true", "verify this number", "fact check X", "사실 검증", "어디 출처냐".

## Shell + API standards (read first)
- **Response handling**: jq-first. No inline `python3 -c`. See [../shell-standard.md](../shell-standard.md).
- **Per-API gotchas**: [../api-quirks.md](../api-quirks.md). Sanity-check each API once before trusting any narrow query result.

## Goal
Take a specific claim and either confirm it from independent T2 origins, identify contradicting evidence, or report it as unverifiable from free sources.

## Inputs

| Input | Required? | Example |
|---|---|---|
| The exact claim | yes | "The global generative-AI market was $25B in 2024." |
| Source the claim originally appeared in (if known) | optional | Statista press release |
| Time the claim refers to | yes | "2024", "as of 2025-Q4" |
| Geographic scope | yes if implied | global / US |

If the claim is ambiguous (e.g., "AI is exploding"), ask for the specific quantitative form before proceeding.

## Step-by-step

### Step 1 — Decompose the claim

Restate as: **subject + measure + value + period + scope**.

E.g., "The global generative-AI market was $25B in 2024" decomposes to:
- subject: generative-AI software-and-services category
- measure: revenue (?)  ← clarify: revenue vs spend vs forecast?
- value: $25B
- period: calendar 2024
- scope: global

If the original source defines "market" differently (e.g., includes hardware), the entire check is off. Pull the original source first via Tavily; if it's behind a paywall, note this and proceed with what's quotable.

### Step 2 — Check the original source's lineage

Most "industry size" numbers come from one of:

| Original | How to recognize | How to trace |
|---|---|---|
| Government statistics | BEA / FRED / Eurostat citation | direct API |
| Public-company aggregation | SEC EDGAR sums | XBRL Frames API |
| Industry-association survey | AHA, RIAA, etc. | their site |
| Analyst firm proprietary | Gartner / IDC / Forrester / Statista | not free; trace to whatever they cited |

If the only lineage is "Gartner says X" with no further citation, the claim is **T4 only** — flag as unverifiable from free sources.

### Step 3 — Independent reconstruction

Build the value yourself from T2 inputs:

- **Revenue claim → SEC EDGAR XBRL**:
  ```bash
  # Per-company facts (replace 0000320193 with target CIK, padded to 10 digits)
  curl -sS -H 'User-Agent: trustworthy-research-bot research@example.com' \
    'https://data.sec.gov/api/xbrl/companyfacts/CIK0000320193.json' \
    | jq '.facts."us-gaap".Revenues.units."USD"[-8:] | map({end: .end, val: .val})'

  # Cross-company by concept (e.g., all Revenues for FY2024)
  curl -sS -H 'User-Agent: trustworthy-research-bot research@example.com' \
    'https://data.sec.gov/api/xbrl/frames/us-gaap/Revenues/USD/CY2024.json' \
    | jq '{count: (.data | length), top10: (.data | sort_by(-.val) | .[0:10] | map({cik, entityName, val}))}'
  ```
- **Population / demographic claim** → Census / Eurostat / World Bank (jq the response per [../shell-standard.md](../shell-standard.md)).
- **Patent / R&D claim** → BigQuery `patents-public-data.patents.publications` (USPTO PatentsView retired 2026-03-20). See [trend.md Step 3](trend.md) for the SQL pattern.
- **Academic-output claim** → OpenAlex (`group_by=publication_year` for time-series).
- **Funding claim** → Crunchbase News RSS top deals + manual cross-check (acknowledge incomplete; full coverage requires paid Crunchbase, out of scope).

### Step 4 — Compare

| Test | Outcome |
|---|---|
| My number within ±30% of claim | ✅ Confirmed (note the spread) |
| 30–100% off | ⚠️ Definitional difference — explain which definition each uses |
| > 100% off | ❌ Disputed — present both, recommend the user not rely on either alone |
| I cannot reconstruct from free sources | 🚫 Unverifiable — name the gap (which paid source could close it) |

### Step 5 — Cross-source confirmation

Even if my reconstruction matches, check **one more** mechanism-different source:

- If reconstructed from filings, check academic / industry surveys.
- If reconstructed from statistics, check filings.
- If reconstructed from one country, check at least one other country to see if the claim's scope is honored.

### Step 6 — Output

```markdown
### Fact Check — "<claim>"

**Decomposition**: subject=..., measure=..., value=..., period=..., scope=...

**Original lineage**: <Statista / Gartner / press release / unknown>
**T2 reconstruction**: $<reconstructed value> (±<error band>)
**Cross-mechanism check**: <result>

**Verdict**: ✅ Confirmed within X% / ⚠️ Definitional difference / ❌ Disputed / 🚫 Unverifiable

**Implication for the user**: <one sentence — can they cite the claim, with what caveat>
```

Then standard Source Table + Triangulation Matrix (rows = mechanisms tried; columns = supports / contradicts / silent).

## Anti-patterns

- **Confirming via the same source family**: Statista citing Gartner citing IDC counts as one source.
- **Counting "many news articles say X" as verification**: news cycles propagate identical numbers from one upstream.
- **Quietly adjusting the claim to make it true**: if "$25B in 2024" is really "$22B in 2023 with a forecast to $25B in 2025", state that exactly.
- **Using LLM training-data memory as a source**: never. Always fetch.
- **Calling it confirmed when only Tavily found supporting snippets**: Tavily is mechanism 10 (discovery), not a confirmer.

## Speed tier

For quick checks (user wants an answer in < 5 minutes):
- One T4 (Tavily) sweep of original source's exact phrasing.
- One T2 sweep (the most relevant of: EDGAR / FRED / Eurostat / OpenAlex / USPTO).
- One T3 sweep (the most relevant of: Wikipedia / GitHub / HN).

Three sources, one of which is T2. Verdict is **provisional** unless all three converge tightly.

## Common gotchas

- Forecast vs actual — "$X in 2024" might be a 2022 forecast that didn't hit.
- Revenue vs spend — supplier revenue ≠ buyer spend (channel margins).
- Market vs industry — "AI market" sometimes means software, sometimes includes hardware/GPU spend.
- Scope drift — "global" sometimes means "G7"; "US" sometimes means "North America."
- Currency — convert before comparing; note FX rate and date.
- **0-result misread**: an EDGAR / HN / OpenAlex narrow query that returns 0 is *unverifiable*, not *false*. Run the per-API sanity check; if it passes, the claim might still be true via a source you didn't query. State `unverifiable from queried sources` rather than `disputed`.
- **PatentsView is dead** (2026-03-20). Any reconstruction that depended on `api.patentsview.org` must be re-routed to BigQuery `patents-public-data` or EPO OPS.
- **EDGAR User-Agent format**: `<bot-name> <email>`. Anything else → 403, which can look like a flaky network rather than a header issue.
