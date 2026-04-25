# Workflow: Blue-Ocean Screening (Gates 1–3 only)

User asked: "is X a blue ocean", "screen this idea", "should we go after Y", "블루오션".

## Shell + API standards (read first)
- **Response handling**: jq-first. No inline `python3 -c`. See [../shell-standard.md](../shell-standard.md).
- **Per-API gotchas**: [../api-quirks.md](../api-quirks.md). HN tags grammar, EDGAR User-Agent, BigQuery (replaces PatentsView).

## Scope

This skill executes only the **data-only** gates of a 5-gate blue-ocean validation system:

- **G1 — Intent signal** (T3, behavioral)
- **G2 — Competitive / technical signal** (T2, patents + capital + OSS)
- **G3 — Market sizing** (T2, defer to [sizing.md](sizing.md))

Gates **G4 (qualitative interviews)** and **G5 (Fake Door payment)** require T1 first-party data and are **out of scope** for this skill. Output should explicitly say "G1–G3 passed; G4–G5 needed before build."

A hypothesis that fails any of G1–G3 is **rejected** by this skill. Don't soften.

## Inputs

| Input | Required? | Example |
|---|---|---|
| Hypothesis (1 sentence) | yes | "AI-powered code review for Python monorepos" |
| Buyer | yes | "Series A–C SaaS engineering teams" |
| Geographic scope | default English-speaking | "global, US-primary" |

## Gate 1 — Intent Signal

**Question**: "Are people actively trying to solve this?"

### Free-only signals (mechanism diversity required)

| Mechanism | Source | What you measure | Threshold |
|---|---|---|---|
| Wikipedia pageviews | `wikimedia.org/api/.../pageviews/...` | Monthly views on the canonical entity article | ≥ 1,000 / mo OR ≥ 50% YoY growth |
| HN discourse | HN Algolia search by quarter | Stories + high-points comments mentioning the topic | ≥ 8 stories / quarter |
| Reddit (OAuth) | `oauth.reddit.com/r/<niche>/search` | Threads asking "how do I X" or "alternative to Y" | ≥ 5 threads with ≥ 20 comments in last 90d |

> **HN call template** (refer to [trend.md Step 5](trend.md) for full detail):
> ```bash
> curl -sS --get \
>   --data-urlencode 'query="<phrase>" <token>' \
>   --data-urlencode 'tags=(story,show_hn)' \
>   --data-urlencode 'numericFilters=points>10,created_at_i>1701388800' \
>   'https://hn.algolia.com/api/v1/search' | jq '.nbHits'
> ```
| GitHub issues across competitors | GitHub REST | Issues containing "feature request" + the topic | ≥ 10 distinct repos |
| OpenAlex publications | `api.openalex.org/works?...` | Yearly count rising | 2022→2025 ≥ ×1.5 |

**Pass condition**: ≥ 3 mechanism-different signals exceed threshold.
**Fail action**: state "G1 failed; intent signal not sufficient at free-source resolution. Could be a real but quiet niche — re-test with paid Glimpse/Exploding Topics later, or retire."

## Gate 2 — Competitive / Technical Signal

**Question**: "Who's already building this? Are they late or early?"

### Free-only signals

| Mechanism | Source | What |
|---|---|---|
| Patents | **BigQuery `patents-public-data`** (primary) → EPO OPS (fallback). USPTO PatentsView is dead 2026-03-20. | Filings YoY against keyword in title/abstract |
| OSS competitors | GitHub topic search + npm/PyPI for keywords | Repo creation rate; weekly download trend of top-3 |
| Public-company exposure | SEC EDGAR full-text search (sanity-check first) | 10-K mentions YoY |
| Funding (free path) | Crunchbase News RSS top deals + Wikipedia "List of <category> companies" pageviews | Narrative + general attention |
| Product Hunt launches | PH GraphQL with topic slug | Launches per quarter |

> **EDGAR call template**:
> ```bash
> # Sanity check (once per session):
> curl -sS -H 'User-Agent: trustworthy-research-bot research@example.com' \
>   'https://efts.sec.gov/LATEST/search-index?q=%22artificial+intelligence%22&forms=10-K' \
>   | jq '.hits.total'
> # Real query:
> curl -sS -H 'User-Agent: trustworthy-research-bot research@example.com' \
>   "https://efts.sec.gov/LATEST/search-index?q=%22<phrase>%22&forms=10-K&dateRange=custom&startdt=2022-01-01&enddt=2026-04-25" \
>   | jq '{total: .hits.total.value, relation: .hits.total.relation}'
> ```

**Patterns**:
- High patents + high funding + high OSS + high search = **late blue ocean / early red ocean**. Differentiation only.
- Low patents + rising OSS + rising search = **genuine blue ocean candidate**. Move.
- High patents + low public attention = **technical hard problem with weak commercial pull**. Reconsider buyer.
- Everything flat = **dead category or not yet awakened**. Decide which.
- **EDGAR 0 mentions + sanity-check passed + rising OSS/discourse** = **public-company exposure absent yet**, late-cycle saturation has not started → reinforces *blue-ocean-candidate* pattern. Do **not** demote G2 because of EDGAR=0 alone.

**Pass condition**: at least one strong signal (patents OR OSS OR funding) is present, **and** the pattern is "blue-ocean candidate" or "late blue ocean with explicit differentiation path the user can articulate."

**Fail action**: state which pattern matched and the implication.

## Gate 3 — Market Sizing

Defer to [sizing.md](sizing.md). The hypothesis must produce:

- TAM (English-speaking primary scope) ≥ user's minimum (default $1B/yr if unspecified)
- SAM ≥ TAM × 0.1
- SOM (3 yr) ≥ user's revenue target (ask explicitly if not given)
- Bottom-up and top-down within 30%

**Pass condition**: all four met, with citations.

## Output

```markdown
### Blue-Ocean Screening — <hypothesis>, <date>

**Inputs**: buyer=<...>, scope=<...>, target SOM=<...>

| Gate | Verdict | Evidence summary |
|---|---|---|
| G1 Intent | ✅ Pass / ❌ Fail | <2-line summary> |
| G2 Competitive | ✅ Pass / ❌ Fail | <2-line summary> |
| G3 Sizing | ✅ Pass / ❌ Fail | <2-line summary> |

**G1–G3 verdict**: ✅ Proceed to G4 (interviews) / ❌ Retire

**Required next step (out of this skill's scope)**:
- G4 — qualitative validation with ≥ 5 in-buyer-segment interviews using the Mom Test.
- G5 — Fake Door payment-intent test with ≥ $100 ad spend.

(This skill cannot execute G4–G5. Hand off to whatever first-party-data process the user has.)
```

Then standard Source Table + Triangulation Matrix.

## Common pitfalls

- **Lumping the category broadly to make G3 pass** — define the buyer narrowly enough that "AI tools for engineers" doesn't trivially clear $100B. The hypothesis should fit the SOM, not vice versa.
- **Confusing OSS popularity with commercial demand** — a popular library can have zero willingness-to-pay. Note this and flag.
- **Treating Crunchbase News headlines as "the funding picture"** — RSS captures only the largest deals. Smaller raises are invisible without paid Crunchbase. Acknowledge in citations.
- **Reading absence as blue ocean** — sometimes nobody is building it because nobody wants it. Always ask: what specific T2/T3 signal would I expect to see if there were latent demand, and is it there?
- **Misreading EDGAR 0 as "API broken"** — run the sanity-check call. A clean 0 from EDGAR is a real, interpretable signal (see Gate-2 patterns above). Demoting G2 because "the patent/filings number is 0" without the sanity check is a false negative.
- **HN tag operator confusion** — `tags=story,show_hn` (AND) vs `tags=(story,show_hn)` (OR) silently doubles or halves `nbHits`. Default to OR for "stories or launches" intent.
- **Patent gap = unknown, not 0** — if BigQuery is unavailable and EPO OPS OAuth is not set up, the patents column is `gap` not `0`. Recording it as 0 fakes a stronger blue-ocean signal than the data supports.

## When to revisit (post-build)

`freshness_days > 90` for any G1–G3 evidence → re-fetch before each major commitment (e.g., before fundraising, before scaling sales).
