# Source Registry — Free + AI-Accessible Only

Canonical list of data sources this skill is allowed to call. Paid-only sources are listed at the bottom **for gap-flagging**, not for use.

## AI-Accessibility Grade Legend

| Grade | Meaning | Examples |
|---|---|---|
| **A** | Free API + AI agent can call directly with one identifier (email/PAT). ToS allows automated access. | OpenAlex, FRED, SEC EDGAR, World Bank |
| **B** | Free API but requires OAuth dance / API key with daily cap. AI can call once configured. | Reddit OAuth, Product Hunt, BLS, e-Stat |
| **C** | No first-party API but a community MCP server / library wraps it cleanly. | HN via Algolia, Wayback CDX |
| **D** | Web scraping required. ToS may restrict; use only via Tavily/Bright Data MCP. | GitHub Trending HTML, Indie Hackers |
| **E** | AI access blocked (CAPTCHA / member-login / ToS forbids). Do not call. | LinkedIn member data, Glassdoor reviews, Bloomberg Terminal |

Every claim derived from a B/C/D source must be cross-checked with at least one A source if the claim is decision-grade.

---

## T2 — Official Quantitative

### T2-A. United States Government

| Source | Endpoint | Auth | Free Limit | Grade | Notes |
|---|---|---|---|---|---|
| **SEC EDGAR** | `data.sec.gov/submissions/`, `data.sec.gov/api/xbrl/` | User-Agent header (email) | 10 req/sec hard cap (9 recommended) | **A** | Real-time JSON; XBRL frames for cross-company comparison. ToS: declared bots OK, botnets blocked. |
| **FRED** | `api.stlouisfed.org/fred/` | API key (free signup) | No published rate limit; be polite | **A** | 816k+ macro time series (BLS/BEA/Census aggregated). |
| **BLS Public Data** | `api.bls.gov/publicAPI/v2/` | Email registration | 50 series/query, 500 queries/day | **B** | v2.0+ requires registration. Returns up to 20yr history. |
| **US Census** | `api.census.gov/data/` | API key | High; polite use | **A** | Population, Business Patterns (NAICS sizing). |
| **BEA** | `apps.bea.gov/api/` | API key | High | **A** | GDP, industry, international transactions. |
| **USPTO PatentsView** | `api.patentsview.org/` | (none / key for higher) | Fair-use | **A** | AI-disambiguated US patents; bulk download. |
| **OpenFDA** | `api.fda.gov/` | (optional key for higher) | 240 req/min unauth, 240k/day with key | **A** | Drugs, devices, food adverse events. |
| **Data.gov** | `catalog.data.gov/api/` | (none) | Polite | **A** | Federal dataset catalog. |

### T2-B. Commonwealth & English-speaking

| Source | Endpoint | Auth | Free Limit | Grade |
|---|---|---|---|---|
| **UK Companies House** | `api.company-information.service.gov.uk/` | API key (free) | 600 req/5min | **A** |
| **UK ONS** | `api.beta.ons.gov.uk/v1/` | (none) | Polite | **A** |
| **Statistics Canada (StatCan WDS)** | `www150.statcan.gc.ca/t1/wds/rest/` | (none) | Polite | **A** |
| **Australian Bureau of Statistics (ABS)** | `data.api.abs.gov.au/` | (none) | Polite, SDMX 2.1 | **A** |
| **Stats NZ** | `statisticsnz.shinyapps.io/` + OData | (none) | Polite | **A** |

### T2-C. EU & Western Europe

| Source | Endpoint | Auth | Free Limit | Grade |
|---|---|---|---|---|
| **Eurostat** | `ec.europa.eu/eurostat/api/dissemination/` | (none) | Polite, SDMX 2.1/3.0 + Catalogue | **A** |
| **ECB SDW** | `data-api.ecb.europa.eu/service/data/` | (none) | Polite | **A** |
| **Destatis (DE) GENESIS-Online** | `www-genesis.destatis.de/genesisWS/rest/2020/` | API key | Polite | **B** |
| **INSEE (FR)** | `api.insee.fr/series/BDM/V1/` | API key | Polite | **B** |
| **EPO Open Patent Services (OPS)** | `ops.epo.org/3.2/` | OAuth (free) | 4 GB/week free tier | **B** |
| **OpenCorporates** | `api.opencorporates.com/` | API key | Free tier limited; rate-limited | **B** |

### T2-D. East Asia

| Source | Endpoint | Auth | Free Limit | Grade |
|---|---|---|---|---|
| **e-Stat (Japan)** | `api.e-stat.go.jp/rest/3.0/app/` | App ID (free) | Polite | **B** |
| **EDINET (Japan filings)** | `disclosure.edinet-fsa.go.jp/api/v2/` | API key | Polite | **B** |
| **J-PlatPat** (JP patents) | (mostly UI) | — | — | **C** (use EPO OPS or WIPO Patentscope to get JP patents programmatically) |
| **NBS China** | `data.stats.gov.cn/` | (CN-only UI; spotty automation) | — | **D** (scrape; ToS unclear; consider WB/OECD for CN macro instead) |
| **CNINFO 巨潮** | (UI) | — | — | **D** |
| **CNIPA** | (use EPO OPS / WIPO Patentscope) | — | — | **C** |

### T2-E. India & Emerging

| Source | Endpoint | Auth | Free Limit | Grade |
|---|---|---|---|---|
| **MoSPI / data.gov.in** | `api.data.gov.in/resource/` | API key | Free tier | **B** |
| **MCA21 (India corp registry)** | (UI / paid bulk) | — | — | **D/E** |
| **IBGE (Brazil)** | `servicodados.ibge.gov.br/api/v3/` | (none) | Polite | **A** |
| **DANE (Colombia)** | (UI primarily) | — | — | **C** |
| **Singstat** | `tablebuilder.singstat.gov.sg/api/` | (none) | Polite | **A** |
| **DGBAS (Taiwan)** | (UI primarily) | — | — | **C** |

### T2-F. International Organizations

| Source | Endpoint | Auth | Grade |
|---|---|---|---|
| **World Bank Open Data / Data360** | `api.worldbank.org/v2/` | (none) | **A** |
| **OECD Data Explorer** | `sdmx.oecd.org/public/rest/` | (none) SDMX | **A** |
| **IMF Data Portal** | `dataservices.imf.org/REST/SDMX_JSON.svc/` | (none) | **A** |
| **BIS** | `stats.bis.org/api/v1/` | (none) | **A** |
| **WIPO Patentscope** | `patentscope.wipo.int/search/en/` (EPO OPS pulls WIPO) | — | **B** (via OPS) |
| **UN Comtrade** | `comtradeapi.un.org/data/v1/` | API key (free tier 250 calls/day) | **B** |
| **ILOSTAT** | `www.ilo.org/sdmx/rest/` | (none) | **A** |
| **WHO GHO** | `ghoapi.azureedge.net/api/` | (none) | **A** |
| **FAOSTAT** | `fenixservices.fao.org/faostat/api/v1/` | (none) | **A** |
| **Our World in Data** | github.com/owid/owid-grapher datasets via raw | (none) | **A** |

### T2-G. Global Patents (English-friendly)

> ⚠️ **2026-03-20 status change**: USPTO PatentsView (v0 + v1) was retired; replacement service on USPTO ODP requires ID.me identity verification → not viable for AI automation. **Primary patent source is now Google BigQuery `patents-public-data`**. See [api-quirks.md](api-quirks.md) for details.

| Source | Endpoint | Auth | Grade | Notes |
|---|---|---|---|---|
| **Google BigQuery `patents-public-data`** | `bq query` against `patents-public-data.patents.publications` | GCP service account (free creation) | **A** | 76M+ global publications (Google + IFI Claims, CC BY 4.0). 1 TB/mo free query quota — typical trend query <0.5 GB. Direct `GROUP BY year` for yearly counts. **Primary source for patent trends.** |
| **EPO OPS** | `ops.epo.org/3.2/rest-services/` | OAuth2 consumer key/secret (free, 1–2 business days) | **B** (4 GB/week) | XML responses; covers EU + INPADOC + national families. CQL syntax `pd within "2020 2025"` for date range. **Primary fallback when BigQuery unavailable.** |
| **Lens.org Public API** | `api.lens.org/` | Manual approval (academic/institutional) | **C** | 14-day trial, then quota review. Not suitable for AI automation. |
| **WIPO Patentscope** | (via EPO OPS INPADOC) | — | **B** | Coverage path through OPS, not standalone. |
| ~~USPTO PatentsView~~ | ~~`api.patentsview.org/`~~ | — | **deprecated 2026-03-20** | Endpoints retired. ODP successor requires ID.me KYC → unusable for automation. **Do not retry.** |

### T2-H. Academic & Research

| Source | Endpoint | Auth | Free Limit | Grade |
|---|---|---|---|---|
| **OpenAlex** | `api.openalex.org/` | `mailto=` polite pool (no key); optional API key | 100,000 req/user/day (polite pool) **OR** $1/day free w/ key (singleton unlimited, list 10k, search 1k) | **A** |
| **Semantic Scholar** | `api.semanticscholar.org/graph/v1/` | optional key | 100 req/5min (anon), much higher with key | **A** |
| **Crossref** | `api.crossref.org/` | `mailto=` polite | 50 req/sec polite pool | **A** |
| **arXiv** | `export.arxiv.org/api/query` | (none) | Polite (3 sec between calls recommended) | **A** |
| **PubMed E-Utilities** | `eutils.ncbi.nlm.nih.gov/entrez/eutils/` | API key (free; raises 3→10 req/sec) | 10 req/sec with key | **B** |
| **OpenCitations** | `opencitations.net/index/coci/api/v1/` | (none) | Polite | **A** |
| **CORE** | `api.core.ac.uk/v3/` | API key | Polite, generous | **B** |

---

## T3 — Real-time Behavioral Signals (Free)

### T3-A. Search & Trends

| Source | Free? | AI access | Grade | Notes |
|---|---|---|---|---|
| **Google Trends** | Yes (web UI) | No official API | **D** | Use `pytrends` (unofficial; ToS gray area; unstable). Or rely on Tavily MCP for narrative confirmation. **For decision-grade trend claims, prefer T2 evidence (OpenAlex publication count, USPTO filings).** |
| **Google Search Console** | Yes (own sites only) | OAuth | **B** | Self-only; not for competitor research. |
| **Bing Webmaster Tools API** | Yes | API key | **B** | Self-only. |
| **Wikipedia Pageviews** | Yes | `wikimedia.org/api/rest_v1/metrics/pageviews/` | **A** | Strong proxy for general-public attention; absolute numbers. |
| **Wikidata Query Service** | Yes | SPARQL | **A** | Entity relations; market participants. |

### T3-B. Web Archive / Web Footprint

| Source | Endpoint | Auth | Grade |
|---|---|---|---|
| **Wayback Machine CDX** | `web.archive.org/cdx/search/cdx` | (none) | **A** (60 req/min cap → 429) |
| **Wayback Availability API** | `archive.org/wayback/available` | (none) | **A** |
| **Common Crawl** | `commoncrawl.org/the-data/get-started/` | (S3 / HTTP) | **A** (massive; use index.commoncrawl.org for queries) |

### T3-C. Developer & Open-Source Signals

| Source | Endpoint | Auth | Free Limit | Grade |
|---|---|---|---|---|
| **GitHub REST** | `api.github.com/` | PAT | 5,000 req/h auth (60/h unauth) | **A** |
| **GitHub GraphQL** | `api.github.com/graphql` | PAT (required) | 5,000 points/h | **A** |
| **GH Archive** | `gharchive.org/` (BigQuery: `githubarchive.year.YYYY`) | Google Cloud | BigQuery free 1TB/mo | **B** |
| **OSS Insight** | `ossinsight.io/api/` | (none for public queries) | Polite | **A** |
| **npm registry** | `registry.npmjs.org/` + `api.npmjs.org/downloads/` | (none) | Polite | **A** |
| **PyPI BigQuery** | `bigquery-public-data.pypi.file_downloads` | Google Cloud | BigQuery free | **B** |
| **PyPI JSON** | `pypi.org/pypi/<pkg>/json` | (none) | Polite | **A** |
| **Crates.io** | `crates.io/api/v1/` | (none) | Polite | **A** |
| **Packagist (PHP)** | `packagist.org/packages/list.json` | (none) | Polite | **A** |
| **Stack Overflow API** | `api.stackexchange.com/2.3/` | optional key | 300/day anon, 10k/day key | **B** |
| **Stack Overflow Developer Survey** | downloadable CSV (annual) | (none) | — | **A** (snapshot, not real-time) |

### T3-D. Communities (Inde-hacker / Tech Discourse)

| Source | Endpoint | Auth | Free Limit | Grade |
|---|---|---|---|---|
| **Hacker News (Firebase)** | `hacker-news.firebaseio.com/v0/` | (none) | Polite | **A** |
| **HN Search (Algolia)** | `hn.algolia.com/api/v1/` | (none) | 10,000 req/h per IP | **A** |
| **Product Hunt v2** | `api.producthunt.com/v2/api/graphql` | OAuth Developer Token (free, no expiry) | Rate-limited; generous | **B** |
| **Reddit (OAuth)** | `oauth.reddit.com/` | OAuth client | ~60 req/min auth (free); 100/min upper cap; **commercial use of free tier prohibited** for some patterns | **B** for read-only research (one-off queries) → **C** for sustained pipelines (use Pullpush/Reddscan as fallback within ToS) |
| **Reddit (unauth)** | `reddit.com/.json` | none | 10 req/min IP | **C** (do not rely; use OAuth) |
| **Pullpush.io** | `api.pullpush.io/` (Pushshift mirror) | (none) | Polite | **C** (unstable, free, ToS-gray) |
| **Mastodon (any instance)** | `mastodon.social/api/v1/` | OAuth (per instance) | Generous | **A** |
| **Bluesky AT Protocol** | `bsky.social/xrpc/` | App password | Generous | **A** |
| **Lemmy** | `<instance>/api/v3/` | (none) | Polite | **A** |
| **Indie Hackers** | (UI primarily) | none | — | **D** (scrape via Tavily; respect ToS) |
| **Discord (public)** | `discord.com/api/v10/` | Bot token (per server) | Generous in joined servers | **B** (server-specific) |

### T3-E. Social & Video (Public)

| Source | Auth | Free Limit | Grade |
|---|---|---|---|
| **YouTube Data API v3** | API key | 10,000 quota units/day | **B** |
| **TikTok Research API** | Application required | Limited (academic priority) | **B/E** for non-academic |
| **TikTok Creative Center** | UI primarily | none | **D** (Tavily-mediated reads) |
| **X / Twitter API** | API key | Free tier extremely limited (was discontinued 2023; Basic $100/mo) | **B (paid)** → **out of scope** under "free only" rule. Use HN/Bluesky/Mastodon as substitutes for tech discourse. |

### T3-F. Reviews & Buyer Signals (Free Path)

> All major B2B review sites (G2, Capterra, TrustRadius) require paid vendor or partner contracts for API. **Out of scope** under free-only rule. Use these free substitutes:

| Substitute | Endpoint | Grade | Captures |
|---|---|---|---|
| **HN comments + Algolia search by product name** | `hn.algolia.com/api/v1/search?query=<product>&tags=comment` | **A** | Engineer-side opinion |
| **Reddit r/<niche> threaded discussions** | OAuth | **B** | Practitioner pain |
| **GitHub issues for OSS competitors** | GitHub REST | **A** | DevTools competitive features/pain |
| **Wikipedia pageviews of competitor pages** | Pageviews API | **A** | General-public mindshare |
| **Common Crawl mentions of competitor brand** | CC index | **B** | Long-tail web mentions |

---

## T4 — Discovery (Already Installed)

| Source | MCP | Grade | Use |
|---|---|---|---|
| **Tavily** | `mcp__tavily__tavily_search`, `tavily_extract`, `tavily_crawl` | **A** | Discovery only — never the only source for a quant claim. |
| **Context7** | `mcp__context7__*` | **A** | Library docs for tooling, not market research. |

---

## MCP Servers — Existing Free / Community

| MCP | Covers | Grade | Install path |
|---|---|---|---|
| **Tavily** | discovery web search | A | already installed in this project |
| **SEC EDGAR (community: Josh Floth `flothjl-edgar-sec`)** | SEC filings | A | `npx @flothjl/edgar-sec-mcp` |
| **HN MCP (HackerBook etc.)** | HN archive | A | community npm |
| **OpenAlex MCP** | academic | needs to be built (50–200 LOC) | use `mcp-builder` skill |
| **FRED MCP** | US macro | needs build | use `mcp-builder` skill |
| **EPO OPS MCP** | global patents | needs build | use `mcp-builder` skill |
| **Wayback Machine MCP** | web archive | community / build | check before building |
| **GitHub MCP (official)** | GitHub | A | `mcp-server-github` |
| **Memory MCP** | memory backup | A | already installed |

When this skill needs a source that has no MCP yet, it (a) calls the API directly via curl/python in `Bash` if available, OR (b) recommends spawning the `mcp-builder` skill to build a thin MCP wrapper before continuing.

---

## Out-of-Scope (Paid — flag as gap, do not invent substitutes)

| Source | What it gives | Free fallback in this skill |
|---|---|---|
| Crunchbase paid API | Authoritative funding rounds | News-side: Crunchbase News RSS (free) for top deals; for global picture say "not available without paid Crunchbase" |
| PitchBook / CB Insights | Private market depth | None — flag gap |
| Similarweb / SEMrush / Ahrefs (paid) | Competitor traffic & SEO | Wikipedia pageviews (general attention) + Common Crawl (long-tail mentions) + GitHub stars (DevTools) — clearly weaker |
| Sensor Tower / data.ai / AppMagic | Mobile app market | Apple App Store / Google Play public chart pages via Tavily — narrative only |
| BuiltWith / Wappalyzer (paid tier) | Tech-stack detection at scale | Wappalyzer free browser extension (single-site) — manual; or HTTP fingerprinting via Common Crawl |
| Bloomberg / FactSet | Financial markets depth | FRED + SEC EDGAR + IMF + ECB SDW — covers macro + filings; intraday-quote depth is the gap |
| Glassdoor / LinkedIn Talent | Talent-market signals | BLS OEWS (US occupations + wages, free) + Eurostat LFS + Levels.fyi public dataset — bounded |
| TrustRadius / G2 / Capterra | B2B reviews | HN + Reddit + GitHub issues (substantively narrower) |

When the user asks something only a paid source answers cleanly, say so. Don't fake it.

---

## Update Discipline

Before adding a new source to this registry:
1. Confirm grade A/B/C with explicit ToS check.
2. Note rate limit and free-tier ceiling.
3. State whether MCP exists or needs building.
4. Cite the source-of-truth doc (developer page URL).

Before removing or downgrading a source:
1. Note the date and reason.
2. Check whether downstream workflow files reference it; update them.
