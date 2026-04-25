# Triangulation Rules

A claim is **decision-grade** only when at least **three independent sources with different mechanisms** agree. This file defines what "different mechanisms" means and how to score agreement.

## Why mechanism diversity matters

Three Tavily searches are not three sources — they're one mechanism (search engine indexing) queried three times. If Tavily's index is biased or stale, all three are biased the same way. Real triangulation pulls from sources whose biases cannot correlate.

## Mechanism categories

Pick at least three from different rows for any decision-grade claim.

| # | Mechanism | What it measures | Example sources |
|---|---|---|---|
| 1 | **Public filings** | Real money + legal accountability | SEC EDGAR, Companies House, EDINET |
| 2 | **Patents** | Lab/legal commitment to a technology | USPTO PatentsView, EPO OPS, WIPO Patentscope |
| 3 | **Academic publication** | Researcher attention and validation | OpenAlex, Semantic Scholar, Crossref |
| 4 | **Government statistics** | Population & economic ground truth | FRED, BLS, Eurostat, World Bank, OECD, IMF |
| 5 | **Open-source activity** | Practitioner adoption of code | GitHub stars/issues/PRs, npm/PyPI downloads, OSS Insight |
| 6 | **Web archive footprint** | Site existence & change-over-time | Wayback CDX, Common Crawl |
| 7 | **Public encyclopedia attention** | General-public awareness | Wikipedia pageviews, Wikidata edits |
| 8 | **Tech-discourse community** | Engineer / founder mind-share | Hacker News, Product Hunt, Reddit r/programming, Indie Hackers |
| 9 | **Practitioner curated reviews** (free path) | Buyer pain (when accessible) | GitHub issues against competitors, HN comments by users |
| 10 | **Discovery curation** (T4) | Aggregated journalism / blog narrative | Tavily — never alone, only as 4th confirmation |

Two sources from the same row count as **one** for triangulation. Example: USPTO + EPO is still one mechanism (patents). You need patents + (filings OR statistics OR academic OR OSS).

## Decision-grade rule

A claim Q is **decision-grade** if and only if:
1. ≥ 3 sources from ≥ 3 different mechanism rows agree on Q,
2. At least 1 of those 3 is a Tier-2 (government / filings / patents / academic),
3. None of the 3 contradicts the others (within 30% deviation when the claim is numeric),
4. At least 2 of the 3 have `freshness_days ≤ 90`.

If any condition fails, the claim is **exploratory** and must be labeled as such in the output.

## Scoring conflicts

When sources disagree numerically:

| Spread | Treatment |
|---|---|
| ≤ 30% | Treat as agreement; report range. |
| 30–100% | Likely definitional difference. Inspect each source's measure (e.g., "market size" might mean revenue vs. # of users). Report both with definitions. |
| > 100% | Discard the outlier with weakest mechanism, or discard the claim entirely. |

When sources disagree on direction (one says "rising", another says "flat"):

1. Check time windows — they may be measuring different periods.
2. Check geographic_scope — one may be US, another global.
3. Check freshness — older sources lose weight at `1 / (1 + days/90)`.

If after normalization they still disagree, the claim is **contested** and the output must say so.

## Worked example

**Hypothesis**: "AI code-review tools are a rising category in 2024–2026."

| Mechanism | Source | Signal | Freshness |
|---|---|---|---|
| 3 Academic | OpenAlex `concept:"code review" AND keyword:"deep learning"` work count by year | 2022→2025 ×3.4 | 30d |
| 2 Patents | USPTO PatentsView CPC G06F8/72-related filings | 2022→2025 ×2.1 | 30d |
| 5 OSS | GitHub topic:`code-review` + topic:`ai` repo creation | 2022→2025 ×4.7 | 7d |
| 8 Discourse | HN Algolia `query="code review" AND tags=story` per quarter | 2022→2025 ×2.9 | 1d |
| 1 Filings | SEC EDGAR full-text search of 10-Ks for "AI code review" | "AI code review" appears in 31 10-Ks 2024 (vs 2 in 2022) | 90d |

Five mechanisms, all rising. **Decision-grade.** ✓

**Counter-example**: "Plant subscription is a rising category."

| Mechanism | Source | Signal |
|---|---|---|
| 7 Wikipedia pageviews | "Plant subscription box" | flat |
| 8 Discourse | HN | 2 stories total |
| 5 OSS | n/a (not code-relevant) | n/a |
| 2 Patents | USPTO classes related | flat |

Two mechanisms (Wikipedia + Patents) disagree with the user's hunch. **Exploratory at best, more likely false.** Skill must report this honestly, not paper over it with Tavily-friendly headlines.

## Tavily handling

Tavily counts as Mechanism 10 only. It can be the 4th or 5th confirmation, never the 1st. If only Tavily supports a claim:

- Output: "Discovery-stage signal only. No T2/T3 corroboration found among <list of sources tried>. Claim is unverified."

## Memory MCP entry shape

When you persist a claim:

```json
{
  "name": "claim-ai-code-review-rising-2024-2026",
  "entityType": "research-finding",
  "observations": [
    "claim: AI code-review tools are a rising category 2024–2026",
    "tier: decision-grade",
    "geographic_scope: global, English-speaking primary",
    "mechanisms: academic, patents, OSS, discourse, filings",
    "sources: OpenAlex; USPTO PatentsView; GitHub topic search; HN Algolia; SEC EDGAR full-text",
    "freshness_days: 30",
    "retrieved_at: 2026-04-25",
    "spread: convergent (×2.1 to ×4.7 across 2022→2025)",
    "contradictions: none"
  ]
}
```

A claim that fails decision-grade criteria still gets persisted — but `tier: exploratory` and `contradictions:` filled in. This prevents re-running the same research blindly.

## Anti-patterns explicitly banned

- Three Tavily queries → one mechanism, not three.
- Crunchbase + PitchBook + CB Insights → all funding-DB; one mechanism.
- USPTO + EPO + WIPO → all patents; one mechanism.
- "Source 1 says X, source 2 says X" without citing the actual mechanism each represents.
- Memory MCP entries without `tier`, `geographic_scope`, `retrieved_at`.
