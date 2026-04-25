# Workflow: Market Sizing (TAM / SAM / SOM)

User asked: "how big is X market", "TAM/SAM/SOM for Y", "시장 규모", "what's the addressable market".

## Shell + API standards (read first)
- **Response handling**: jq-first. No inline `python3 -c`. See [../shell-standard.md](../shell-standard.md).
- **Per-API gotchas**: [../api-quirks.md](../api-quirks.md). EDGAR User-Agent is mandatory; `total.relation` matters; sanity-check before trusting 0 results.

## Goal
Produce TAM (Total Addressable Market), SAM (Serviceable Available Market), and SOM (Serviceable Obtainable Market) using **two independent approaches** (top-down + bottom-up) and check the spread.

## Inputs

| Input | Required? | Example |
|---|---|---|
| Product / category | yes | "AI code-review SaaS for engineering teams" |
| Buyer definition | yes | "software companies with ≥10 engineers" |
| ARPU / unit price | yes (estimate ok) | "$30/seat/month" |
| Geographic scope | default English-speaking | "US/UK/CA/AU/NZ" |

If the user can't provide ARPU, propose a placeholder (e.g., "use median competitor pricing of free-tier comparables") and note the assumption.

## Two-pronged approach

### Top-down (start from a published total, narrow down)
For "global cloud SaaS spend" → IDC/Gartner/Statista numbers (T4) → trace to T2 origin if possible (industry-association or central-bank surveys). Then take the % attributable to your sub-category.

### Bottom-up (build up from population × penetration × price)
Population of the buyer × estimated penetration × ARPU × time period.

Both should land within 30%. If not, a definition is wrong somewhere.

---

## Step-by-step (Bottom-up first, T2-rooted)

### Step 1 — Buyer-population sizing

Pick the right population source:

| Buyer | Source | API |
|---|---|---|
| US engineering teams | BLS OEWS (Software Developers, occupation 15-1252) | `api.bls.gov/publicAPI/v2/timeseries/data/OEUS000000054150000004` (employment) |
| US small businesses | US Census Business Patterns | `api.census.gov/data/2022/cbp` |
| US households | US Census ACS | `api.census.gov/data/2023/acs/acs5` |
| EU workforce by occupation | Eurostat LFS | `ec.europa.eu/eurostat/api/dissemination/sdmx/2.1/data/lfsa_egan22d/` |
| UK workforce | ONS API | `api.beta.ons.gov.uk/v1/datasets/` |
| Global software developers | Stack Overflow Developer Survey + GitHub user count proxy | downloadable CSV |
| Global by country: industry employment | ILOSTAT | `www.ilo.org/sdmx/rest/data/DF_EMP_TEMP_SEX_AGE_EC_NB/` |
| Patent filings as B2B-buyer proxy (innovation-active firms) | USPTO PV / EPO OPS | as in trend.md |
| Public-company population by SIC | SEC EDGAR + Census | combine |

**Pick at least two** so the population estimate itself is triangulated.

### Step 2 — Penetration estimate

This is the noisy part. Three free signals:

1. **OSS adoption** — for DevTools, GitHub topic search + npm/PyPI download share. E.g., `npm i @org/competitor-pkg` weekly downloads → active adopters.
2. **Public-company mention rate** — SEC EDGAR full-text search for the category in 10-K Risk Factors / Operations sections. % of filers mentioning the category ≈ enterprise penetration.
   ```bash
   curl -sS -H 'User-Agent: trustworthy-research-bot research@example.com' \
     "https://efts.sec.gov/LATEST/search-index?q=%22<category>%22&forms=10-K&dateRange=custom&startdt=2024-01-01&enddt=2026-04-25" \
     | jq '{filings: .hits.total.value, relation: .hits.total.relation,
            unique_filers: [.hits.hits[]._source.ciks[]] | unique | length}'
   ```
   Run the sanity check from [../api-quirks.md](../api-quirks.md) once before trusting a 0 from a narrow query.
3. **Competitor count** (count, not share) — Crunchbase News RSS + GitHub repo creation rate + Product Hunt launches in the category.

Penetration = (active competitors' rough seat count, sourced from their public statements / GitHub / blog) ÷ buyer population.

Be explicit that this is an estimate. Bracket low / mid / high (e.g., 1% / 5% / 15%).

### Step 3 — ARPU triangulation

If user gave ARPU, validate via:
- Public competitors' pricing pages (visit via Tavily extract or browser MCP).
- Public-company segment ARPU from 10-K (SEC EDGAR XBRL: revenue / customer count when both disclosed).
- HN / Reddit threads where users mention what they pay (qualitative; just sanity check).

### Step 4 — Bottom-up arithmetic

```
TAM   = global buyer pop × max realistic penetration × ARPU × 12
SAM   = TAM × (geographic_scope share) × (sub-segment share)
SOM   = SAM × (3-yr realistic share, default 1–3%)
```

State every multiplier with its source.

### Step 5 — Top-down sanity check

Pick one published industry total (T4-quality is acceptable for this cross-check, never as primary):
- IDC / Gartner / Statista press release with a global $XB number for the parent category.
- Annual reports of dominant public players (SEC EDGAR — sum their addressable-market disclosures).

Take % attributable to the sub-category from a defensible heuristic (e.g., DevTools-spend within total IT-services-spend, BEA category).

If top-down and bottom-up TAMs are within 30%, **converged**. Use the average.
If not, find the disagreement: usually buyer definition or sub-category share. Fix and re-run, or report both numbers.

### Step 6 — Output

```markdown
### Market Sizing — <category>, <geographic_scope>, retrieved <date>

**Bottom-up**:
- Buyer pop: <N> (BLS OEWS + Eurostat LFS, T2)
- Penetration: <low%–high%> (GitHub topic + EDGAR mention-rate, T2/T3)
- ARPU: $<X>/seat/month (top-3 competitor pricing pages, T4)
- TAM: $<X> B/yr  | SAM: $<Y> B/yr  | SOM (3y, 2%): $<Z> M/yr

**Top-down sanity**:
- Parent category global: $<T> B (IDC press release, T4)
- Sub-category share: <p%>  (BEA sector share, T2)
- Implied sub-TAM: $<T'> B/yr

**Convergence**: bottom-up TAM $<X>B vs top-down $<T'>B → spread <s>%.
**Verdict**: ✅ converged / ⚠️ definitional difference / ❌ contested.
```

Then the standard Source Table + Triangulation Matrix from [citation-standard.md](../citation-standard.md).

## Common pitfalls

- **Mixing seats and companies** — TAM in seats × ARPU per seat ≠ TAM in companies × company-level ARPU. Pick one denominator.
- **Counting the same buyer twice** — engineering teams that buy 2 different code-review products both count, so don't sum competitor revenues to get TAM.
- **Statista as primary** — never. Always trace to T2 origin. If you can't, mark the figure as T4 and exclude from decision-grade.
- **Stale ARPU** — public pricing pages change quarterly. Re-fetch when `freshness_days > 90`.
- **Assuming penetration upper-bound = 100%** — most categories saturate well below.
- **EDGAR User-Agent missing → 403**, not "0 results". If you get a 403/empty body, your User-Agent is malformed.
- **EDGAR `total.relation == "gte"`** with `value:10000` means the search is too broad — narrow with phrase + dates before quoting the number.
- **PatentsView is dead (2026-03-20)** — patent-based penetration proxies must use BigQuery `patents-public-data` or EPO OPS, not `api.patentsview.org`.

## Out of scope (gap-flag, don't substitute)

- Crunchbase / PitchBook funding totals as TAM proxy → only in narrative; never cited as TAM source.
- Sensor Tower app revenue as mobile TAM → no free path; flag.
- Bloomberg analyst consensus → no free path; flag.
