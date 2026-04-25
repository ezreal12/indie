# API Quirks — endpoint-specific gotchas

Per-source rules that are easy to get wrong. Check this file before adding a new API call to any workflow, and after any 0-result / unexpected response that might not be a true zero.

---

## SEC EDGAR Full-Text Search (EFTS)

**Endpoint**: `GET https://efts.sec.gov/LATEST/search-index`

**This is correct and authoritative** — the same endpoint the official EDGAR Full-Text UI calls. A `total.value: 0` from this endpoint with a sensible query is a *real* zero, not a 404 or wrong path.

### Required headers
- `User-Agent: <project-or-bot-name> <admin-contact-email>` — non-optional. Missing/blank → **403**.
  - Example: `User-Agent: trustworthy-research-bot research@example.com`
- `Accept-Encoding: gzip, deflate` — recommended.
- `Host: efts.sec.gov` (curl sets automatically).

### Query parameters
- `q` — phrase search uses `"..."` URL-encoded as `%22...%22`. Multi-token without quotes = AND across tokens.
- `forms` — comma-separated list (`10-K,10-Q,8-K`).
- `dateRange=custom&startdt=YYYY-MM-DD&enddt=YYYY-MM-DD` — explicit date range.
- `category` — `form-type` is default; can also be `excludelist` etc.
- `ciks` — pin to specific filers.

### Response gotchas
```json
{ "hits": { "total": { "value": 10000, "relation": "gte" }, "hits": [...] } }
```
- **`total.relation` matters**: `"eq"` = exact, `"gte"` = at least N (capped). Always read both.
- `value` capped at 10,000. If `relation == "gte"`, query is too broad — narrow with phrase / dates / forms.
- 0 with `"eq"` = real zero (genuine absence of public-company exposure). 0 with broken endpoint would be HTTP 4xx, not a 200 with `total.value:0`.

### Mandatory sanity check (once per session)
```bash
curl -sS -H 'User-Agent: trustworthy-research-bot research@example.com' \
  'https://efts.sec.gov/LATEST/search-index?q=%22artificial+intelligence%22&forms=10-K' \
  | jq '.hits.total'
# expect: { "value": 10000, "relation": "gte" }
```
If this returns `{"value":0,...}` or non-200, the endpoint or your User-Agent is the problem — not your narrow query.

### Interpreting 0 results
A clean 0 from EDGAR is itself a signal:
- For **blue-ocean Gate 2**: 0 + sanity-check passed = "no public-company exposure yet" = late-cycle absence = strengthens *blue-ocean-candidate* pattern.
- For **fact-check**: 0 means "claim cannot be verified through US public filings"; trace to the original lineage.

---

## Hacker News Algolia Search

**Endpoints**:
- `https://hn.algolia.com/api/v1/search` — relevance/popularity sorted (analysis, curation)
- `https://hn.algolia.com/api/v1/search_by_date` — date-desc (real-time monitoring, time-bucket aggregation)

Same parameters; different ordering. Pick by intent.

### Phrase vs token
- `query=raspberry+pi+5+llm` → 4-token search, OR-mode partial matching → **noisy** (catches "Pi 400", "RP2040", etc.).
- `query=%22raspberry+pi%22+llm` → phrase `"raspberry pi"` AND token `llm` → **clean**.
- Always quote multi-word entity names.

### Tags grammar (this is the #1 footgun)
- `tags=story,show_hn` — **AND** (item must be both → effectively only Show HN posts).
- `tags=(story,show_hn)` — **OR** (story OR Show HN).
- Available tags: `story`, `comment`, `poll`, `pollopt`, `show_hn`, `ask_hn`, `front_page`, `author_<username>`, `story_<id>`.

If the same query gives ~2× different `nbHits` between `,` and `(...)`, you mixed up the operator — pick the one matching your intent.

### numericFilters
- Comma-separated = AND. No boolean operators (no OR/parentheses).
- Operators: `<`, `<=`, `=`, `!=`, `>=`, `>`.
- Allowed fields: `created_at_i` (Unix epoch seconds), `points`, `num_comments`.
- Example: `numericFilters=points>10,created_at_i>1672531200,num_comments>5`.

### Pagination
- `hitsPerPage` default 20, max 1000.
- `page=N` (0-indexed). For full time-bucket sweep, loop pages until `page >= nbPages`.

### Recommended default for trend research
```bash
curl -sS --get \
  --data-urlencode 'query="<exact phrase>" <token>' \
  --data-urlencode 'tags=(story,show_hn)' \
  --data-urlencode 'numericFilters=points>10,created_at_i>1672531200' \
  --data-urlencode 'hitsPerPage=50' \
  'https://hn.algolia.com/api/v1/search' | jq .
```

---

## OpenAlex

**Endpoint**: `https://api.openalex.org/works`

### Polite pool
- `mailto=<email>` query param → much higher daily quota (100,000 req/user/day).
- Without `mailto`, you share an anonymous bucket and get rate-limited fast.

### Group-by for trend
- `group_by=publication_year` returns `{key, count}` buckets directly. No client-side aggregation needed.
- `filter=publication_year:2020-2026` to bound the range.

### Search precision
- `search=...` is fuzzy by default (across title/abstract). Two-word terms acceptable.
- For more precise: `filter=concepts.id:Cxxxxxxxxx` (use OpenAlex concept ID).
- Always sanity-check the first 3 hits' titles to confirm you're getting the topic you meant.

### Rate-limit headers
Newer key-based mode returns daily-budget headers. The free polite pool returns standard headers; honor `Retry-After` if present.

---

## GitHub Search API

**Endpoint**: `https://api.github.com/search/repositories?q=...`

### Auth tiers (huge difference)
- **Unauthenticated**: 60 req/h overall, **10 req/min** for search specifically. Worthless for serial year-bucket loops.
- **Authenticated PAT**: 5,000 req/h (REST), 30 req/min for search.
- **GitHub App (Enterprise)**: 15,000 req/h.

When looping year-by-year (`created:YYYY-01-01..YYYY-12-31`), **always use a PAT** if available; otherwise insert `sleep 7` between calls.

### Query syntax
- `q=topic:<slug>` — search by repository topic (cleaner than free text).
- `q=raspberry+pi+llm+created:2024-01-01..2024-12-31` — combine token search with time filter.
- `q=raspberry+pi+5+llm in:readme` — restrict to README content.
- Multi-word phrases: `q=%22raspberry+pi%22+llm`.

### Response gotchas
- `total_count` capped at 1000 results returned via pagination, but `total_count` field shows the true count up to several thousand.
- Some repos have empty `description` → null, not empty string. Use `(.description // "")` in jq.

---

## Wikipedia Pageviews API

**Endpoint**: `https://wikimedia.org/api/rest_v1/metrics/pageviews/per-article/<project>/<access>/<agent>/<article>/<granularity>/<start>/<end>`

### Path params (all required, no defaults)
- `<project>`: `en.wikipedia` (not `en.wikipedia.org`).
- `<access>`: `all-access` (or `desktop` / `mobile-web` / `mobile-app`).
- `<agent>`: `all-agents` (excludes spider/automated by default with `user`).
- `<article>`: URL-encoded title with underscores. `Raspberry_Pi_5`, not `Raspberry Pi 5`.
- `<granularity>`: `daily` or `monthly`.
- `<start>`/`<end>`: `YYYYMMDDHH` (10 digits). For monthly use first-of-month at hour 00.

### Quirks
- 404 if article title is misspelled or page didn't exist in that range.
- For redirected article (e.g., `Raspberry_Pi_5` redirects to `Raspberry_Pi#Pi_5`), use the *target* article name.
- The `views` field is integer count, no decimals.
- Recent month is partial; the latest month often shows much smaller counts because data isn't fully aggregated yet.

### User-Agent
Wikipedia/Wikimedia REST asks for an identifying User-Agent: `<project-or-tool>/<version> (<contact>)`. Not strictly enforced like SEC EDGAR but recommended.

---

## USPTO PatentsView (DEPRECATED 2026-03-20)

**Status**: All endpoints (`api.patentsview.org`, `search.patentsview.org`) are **gone** as of 2026-03-20. Migration to ODP at `data.uspto.gov` requires ID.me identity verification — not viable for AI automation.

**Replacement (free + automation-friendly)**: Google BigQuery `patents-public-data.patents.publications` — see [source-registry.md](source-registry.md) and [workflows/trend.md](workflows/trend.md).

**Replacement (no GCP)**: EPO OPS (OAuth, free 4 GB/week) — covers global filings via INPADOC. 1–2 business-day setup for OAuth credentials.

Do not retry PatentsView endpoints. Do not "wait for restoration" — USPTO has stated no timeline for re-launch.

---

## Reddit

**Endpoint**: `https://oauth.reddit.com/...` (OAuth required)

### Free tier
- 60–100 req/min OAuth-authenticated. Free tier OK for **research** queries (one-off reads), restricted for **commercial** sustained pipelines.
- Unauthenticated: 10 req/min — too low for any serial work.
- Pushshift: dead since 2023. Pullpush.io / Reddscan are unstable mirrors; treat as ToS-gray fallbacks only.

### Sanity check
A correctly-OAuth'd request to `/r/popular/about.json` should return 200 with `kind: "t5"`. 401/403 = bad token.

---

## Per-API sanity-check matrix

Run once at the start of any research session that depends on the API. If a sanity check fails, the data from that API in this session is unreliable.

| API | Sanity-check call | Expected |
|---|---|---|
| OpenAlex | `…/works?search=machine+learning&mailto=<x>` | `meta.count > 1_000_000` |
| GitHub | `…/search/repositories?q=stars:>1000` (auth'd) | `total_count > 100_000` |
| HN Algolia | `…/v1/search?query=python` | `nbHits > 5000` |
| SEC EDGAR | `…/search-index?q=%22artificial+intelligence%22&forms=10-K` | `hits.total.value:10000, relation:"gte"` |
| Wikipedia Pageviews | `…/Wikipedia/monthly/2024010100/2024020100` | `items[0].views > 1_000_000` |
| World Bank | `https://api.worldbank.org/v2/country/all?format=json&per_page=5` | non-empty |
| BigQuery (with creds) | `bq query 'SELECT 1'` | `1` |
