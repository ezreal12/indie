# Workflow: Trend Research

User asked: "what's trending in X", "rising topics", "트렌드 조사", "is X heating up".

## Shell + API standards (read first)
- **Response handling**: jq-first. No inline `python3 -c`. See [../shell-standard.md](../shell-standard.md).
- **Per-API gotchas** (rate limits, auth, sanity checks): [../api-quirks.md](../api-quirks.md). Run the relevant **sanity-check call once** before trusting any narrow query result.

## Goal
Identify whether a topic, keyword, or category is genuinely rising — or just plausibly buzzing in one channel — across at least 4 mechanism-different free sources.

## Inputs

| Input | Required? | Example |
|---|---|---|
| Topic / keyword | yes | "AI code review" |
| Time window | default 24 months | 2024-01 → 2026-04 |
| Geographic scope | default English-speaking | "global, US/UK/CA/AU/NZ" |
| Domain hint | optional | "B2B DevTools", "consumer health" |

If any required input is missing, ask one clarifying question.

## Step-by-step

### Step 1 — Discovery (T4, capped at 5 minutes)
Tavily search with the topic + "rising 2025 2026" — extract 3–5 concrete sub-keywords or product names. **Write them down**. Tavily output is *not* evidence; it's seed for the next steps.

### Step 2 — Mechanism 3 (Academic) — OpenAlex
```
GET https://api.openalex.org/works?search=<topic>
    &filter=publication_year:2020-2026
    &group_by=publication_year
    &mailto=<configured email>
```
Plot count by year. Calculate ratio `2025 / 2022`. ≥ 2.0 → rising signal. Persist as T2.

### Step 3 — Mechanism 2 (Patents) — BigQuery `patents-public-data`

> ⚠️ USPTO PatentsView v0/v1 was retired 2026-03-20. Do not retry those endpoints. The replacement is **BigQuery `patents-public-data.patents.publications`** (Google + IFI Claims, CC BY 4.0, ~76M global publications).

**Prereq**: `gcloud` SDK installed, a GCP project, and a service account key exported via `GOOGLE_APPLICATION_CREDENTIALS`. First-run setup is documented in [../api-quirks.md](../api-quirks.md).

**Free tier**: 1 TB/mo of BigQuery query data. A typical trend query scans <0.5 GB.

```bash
KEYWORD="<topic>"   # e.g., "raspberry pi"
YEAR_FROM=2018
YEAR_TO=2025

bq query --use_legacy_sql=false --format=json --max_rows=50 "$(cat <<SQL
SELECT
  CAST(FLOOR(filing_date / 10000) AS INT64) AS year,
  COUNT(DISTINCT publication_number) AS patent_count
FROM \`patents-public-data.patents.publications\`,
     UNNEST(title_localized) AS t,
     UNNEST(abstract_localized) AS a
WHERE t.language = 'en' AND a.language = 'en'
  AND (LOWER(t.text) LIKE '%${KEYWORD}%' OR LOWER(a.text) LIKE '%${KEYWORD}%')
  AND filing_date BETWEEN ${YEAR_FROM}0101 AND ${YEAR_TO}1231
GROUP BY year ORDER BY year ASC
SQL
)" | jq --arg kw "$KEYWORD" '{
  source: "bigquery:patents-public-data.patents.publications",
  tier: "T2",
  citation: "Google Patents Public Data + IFI Claims, CC BY 4.0",
  keyword: $kw,
  series: [.[] | {year: .year, count: .patent_count}]
}'
```

Compute ratio `count[YEAR_TO] / count[YEAR_FROM+3]` (skip the keyword's first appearance years if sparse). ≥ 1.5 → rising signal.

**Fallback (no GCP)** — EPO OPS (OAuth, free 4 GB/week, 1–2 business-day setup):
```bash
# After OAuth token in $EPO_TOKEN
curl -sS -H "Authorization: Bearer $EPO_TOKEN" -H "Accept: application/json" \
  "https://ops.epo.org/3.2/rest-services/published-data/search?q=ti%3D%22${KEYWORD}%22%20and%20pd%20within%20%22${YEAR_FROM}%20${YEAR_TO}%22" \
  | jq '.["ops:world-patent-data"]["ops:biblio-search"]["@total-result-count"]'
```
EPO returns total counts per query; loop one year at a time and aggregate client-side.

**No-tools fallback**: skip the patents mechanism this session and explicitly mark the matrix column as `gap` in the output. Decision-grade still possible if other 3 mechanisms agree.

### Step 4 — Mechanism 5 (OSS) — GitHub
```
GET https://api.github.com/search/repositories?q=<topic>+created:2022-01-01..2025-12-31&sort=stars
```
Bucket by `created_at` year. Pull `stargazers_count` totals.

```
GET https://api.github.com/search/repositories?q=topic:<slug>&sort=updated
```
…to find the named topic if one exists.

### Step 5 — Mechanism 8 (Discourse) — HN Algolia

> Read [../api-quirks.md#hacker-news-algolia-search](../api-quirks.md) — phrase quoting (`%22...%22`), tags grammar (`,` = AND vs `(...)` = OR), `numericFilters`.

**Decision tree**:
- Multi-word entity name (e.g., "raspberry pi", "stable diffusion") → wrap with `%22...%22` (URL-encoded `"..."`).
- Want analysis (top stories, popularity) → `/api/v1/search`.
- Want time-bucketed counts (per quarter / per year) → `/api/v1/search_by_date` and paginate.
- Default tag combo for stories+show_hn launches: `tags=(story,show_hn)` (OR). Tighten with `points>10` to cut noise.

**Trend bucket query** (count by year):
```bash
curl -sS --get \
  --data-urlencode 'query="<exact phrase>" <token>' \
  --data-urlencode 'tags=story' \
  --data-urlencode 'numericFilters=created_at_i>1640995200' \
  --data-urlencode 'hitsPerPage=1000' \
  'https://hn.algolia.com/api/v1/search_by_date' \
  | jq '{
      total: .nbHits,
      by_year: ([.hits[].created_at[0:4]] | group_by(.) | map({year: .[0], count: length}))
    }'
```

**Top-stories query** (narrative pull):
```bash
curl -sS --get \
  --data-urlencode 'query="<exact phrase>" <token>' \
  --data-urlencode 'tags=(story,show_hn)' \
  --data-urlencode 'numericFilters=points>10' \
  --data-urlencode 'hitsPerPage=30' \
  'https://hn.algolia.com/api/v1/search' \
  | jq '[.hits | sort_by(.points) | reverse | .[0:8] | .[] | {points, date: .created_at[0:10], title}]'
```

**Comment substance** (qualitative pain quotes):
```bash
curl -sS --get \
  --data-urlencode 'query="<exact phrase>" <token>' \
  --data-urlencode 'tags=comment' \
  --data-urlencode 'numericFilters=num_comments>0' \
  --data-urlencode 'hitsPerPage=20' \
  'https://hn.algolia.com/api/v1/search'
```

**Validate**: open the top 3 results' titles. If 2+ are unrelated topics (RP2040 vs Pi 5, etc.), your phrase quotes are wrong → fix and re-run.

### Step 6 — Mechanism 7 (Wikipedia) — Pageviews
```
GET https://wikimedia.org/api/rest_v1/metrics/pageviews/per-article/en.wikipedia/all-access/all-agents/<Article_Title>/monthly/2022010100/2026040100
```
If a Wikipedia article exists for the topic, plot pageviews. If no article exists, note the absence (itself a signal: nascent topic).

### Step 7 — Mechanism 1 (Filings) — SEC EDGAR Full-Text Search

> Read [../api-quirks.md#sec-edgar-full-text-search-efts](../api-quirks.md). User-Agent header is **non-optional** (missing → 403). Always run the **sanity-check** call once per session before trusting a 0 from a narrow query.

**Sanity check** (run once):
```bash
curl -sS -H 'User-Agent: trustworthy-research-bot research@example.com' \
  'https://efts.sec.gov/LATEST/search-index?q=%22artificial+intelligence%22&forms=10-K' \
  | jq '.hits.total'
# expect: { "value": 10000, "relation": "gte" }
```

**Trend query**:
```bash
curl -sS -H 'User-Agent: trustworthy-research-bot research@example.com' \
  "https://efts.sec.gov/LATEST/search-index?q=%22<topic>%22&forms=10-K&dateRange=custom&startdt=2022-01-01&enddt=2026-04-25" \
  | jq '{
      total: .hits.total.value,
      relation: .hits.total.relation,
      sample: [.hits.hits[0:5][] | {date: ._source.file_date, filer: ._source.display_names[0], form: ._source.form}]
    }'
```

**Interpreting**:
- `total.value` is the count of filings (not unique filers). For unique-filer count, paginate and dedupe `_source.ciks` client-side.
- `relation == "gte"` and `value == 10000` → query too broad; tighten with phrase or dates.
- `value == 0` (after sanity check passes) → real zero. **Not** a broken endpoint. Public-company exposure absent — record as `N/A` for non-US-listed topics, otherwise as a Gate-2 "blue-ocean candidate" reinforcing signal.

### Step 8 — Triangulate
Build the mechanism × ratio table:

| Mechanism | Source | 2022 | 2025 | Ratio | Note |
|---|---|---|---|---|---|
| Academic | OpenAlex | 1,200 | 4,080 | ×3.4 | global |
| Patents | USPTO PV | 14 | 30 | ×2.1 | US only |
| OSS | GitHub | 312 | 1,460 | ×4.7 | global |
| Discourse | HN Algolia | 8 stories/Q | 23 stories/Q | ×2.9 | English |
| Wikipedia | Pageviews | 4k/mo | 11k/mo | ×2.8 | en.wp |
| Filings | EDGAR FT | 2 mentions | 31 mentions | ×15 | US public |

If ≥ 4 mechanism-different rows show ratio ≥ 1.5, **decision-grade rising**.
If 2–3, **exploratory rising**.
If ≤ 1 or contradictions, **not rising / contested**.

### Step 9 — Output
Apply [citation-standard.md](../citation-standard.md):
- Source Table
- Triangulation Matrix
- Verdict line
- Memory MCP persistence: `claim-<topic>-rising-<date>`

## Common pitfalls

- **Keyword variants**: "AI code review" vs "AI code reviewer" vs "automated code review" — pull all variants and union the counts; report the union.
- **Synonym drift**: "LLM" pre-2022 was rare even when transformers existed. Anchor by 2022 baseline, not earlier.
- **Tooling vs phenomenon**: GitHub spike may reflect a single popular OSS project, not category growth. Inspect the top-10 repos qualitatively.
- **Wikipedia article naming**: try multiple titles (en.wikipedia API + Wikidata search). Recent month is often partial (small count) — exclude from year-on-year ratio.
- **EDGAR sanity-check first**: a 0 result from a narrow query is meaningful only after verifying the endpoint is alive with a known-broad sanity-check call. Never report "EDGAR exposure absent" without that check.
- **HN tags grammar**: `tags=story,show_hn` is **AND** (only Show HN posts that are also stories — basically Show HN only). For union of both use `tags=(story,show_hn)`. Mismatched operator silently halves or doubles `nbHits`.
- **HN phrase quoting**: multi-word entity names without `%22...%22` URL-encoded quotes degrade to per-token OR-mode and pull unrelated topics. Always quote.
- **GitHub unauth rate**: serial year-bucket loops require either a PAT (`-H "Authorization: Bearer $GH_TOKEN"`) or `sleep 7` between calls. Unauthenticated search is 10 req/min hard.
- **OpenAlex polite pool**: always include `mailto=<email>`. Anonymous bucket is shared and rate-limited fast.
- **PatentsView is dead** (2026-03-20). Use BigQuery `patents-public-data` (Step 3). Do not retry `api.patentsview.org` — 301 redirect to a transition page returns empty bodies.

## Free-source fallbacks (when a primary fails)

| Primary | Failed because | Free fallback |
|---|---|---|
| OpenAlex | API quota exhausted | Crossref `/works?query=...&filter=from-pub-date:2022` |
| GitHub search | rate-limited | OSS Insight `/api/v1/keywords/<slug>` |
| HN Algolia | down | HN Firebase + recursive fetch (slow) |
| Wikipedia | article doesn't exist | Wikidata SPARQL on entity properties |
| USPTO PV | timing out | Lens.org `/patents` search (free academic tier) |

## Out of scope (do not invent free substitutes)

- Google Trends absolute volume → only relative; don't overweight.
- Crunchbase paid funding rounds → use Crunchbase News RSS for top-deal narrative only.
- Sensor Tower app downloads → none free. Note gap if mobile-app trend.
