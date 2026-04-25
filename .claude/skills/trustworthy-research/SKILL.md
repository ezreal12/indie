---
name: trustworthy-research
description: Use when conducting trend research, market sizing, blue-ocean screening, competitive mapping, or fact-checking with neutral/citable sources. Triggers on Korean phrases like "트렌드 조사", "시장 조사", "블루오션", "사실 검증", "근거 기반 자료", and English phrases like "trend research", "market sizing", "competitor analysis", "fact check", "evidence-based research". Performs Tier-discipline (T2 official + T3 behavioral signals + T4 discovery) over free, AI-accessible global data sources, with mandatory triangulation across 3 independent sources before any claim is decision-grade. T1 (interviews/Fake Door) and paid APIs are out of scope.
---

# Trustworthy Research (Global, Free-Sources-Only)

Evidence-based research over free, AI-accessible data sources. Use this skill when the user asks for trend / market / blue-ocean / competitor / fact-check research and wants citable sources rather than vibes.

## Scope

| In scope | Out of scope |
|---|---|
| T2 official quantitative (gov / international orgs / public filings / patents / academic) | T1 user interviews / Fake Door (handled separately) |
| T3 behavioral signals over **free** APIs (search trends via legitimate channels, GitHub, HN, PH, Reddit OAuth, Wayback) | Paid APIs (Crunchbase paid tier, Similarweb, SEMrush, Ahrefs, Sensor Tower, BuiltWith, etc.) |
| T4 discovery via Tavily MCP (already installed) | Decision-grade reliance on T4 alone |
| Triangulation across 3 independent mechanisms | Single-source claims |
| 5-Gate blue ocean **G1–G3 only** (intent / competitive / sizing) | G4–G5 (qualitative + payment validation — needs T1) |

## Operating Rules

1. **Tier discipline** — every factual claim carries a tier tag. See [references/citation-standard.md](references/citation-standard.md).
2. **Triangulate before deciding** — three sources with **different mechanisms** must agree (search-volume + patent + funding ≠ three Tavily searches). See [references/triangulation-rules.md](references/triangulation-rules.md).
3. **English-speaking primary, then by market size** — US/UK/CA/AU/NZ first, then EU + Japan/China + India + others. State the geographic_scope in every memory entry.
4. **Free + AI-accessible only** — paid APIs are not invoked. If a paid source is the only path, report the gap explicitly rather than substituting weaker evidence.
5. **Memory MCP backup** — store every retrieved finding via `mcp__memory__create_entities` with `tier`, `geographic_scope`, `retrieved_at`, `freshness_days`. **Run the write-side healthcheck below before trusting the store** — read can succeed silently against a missing file.
6. **Tavily for discovery only** — no decision-grade quantitative claim cites Tavily as primary; trace to T2 source.

## Workflows (route by user intent)

| User said | Load workflow |
|---|---|
| "트렌드 조사", "what's trending in X", "rising topics" | [references/workflows/trend.md](references/workflows/trend.md) |
| "시장 규모", "TAM/SAM/SOM", "market size", "how big is X" | [references/workflows/sizing.md](references/workflows/sizing.md) |
| "블루오션", "blue ocean", "is X a good opportunity", "screen this idea" | [references/workflows/blue-ocean.md](references/workflows/blue-ocean.md) (Gates 1–3 only) |
| "is X true", "verify this claim", "fact check", "사실 검증" | [references/workflows/fact-check.md](references/workflows/fact-check.md) |
| Mixed / unclear | Ask one clarifying question, then route. |

If the user asks something the workflows don't cover (e.g., "competitor mapping for AI coding tools"), compose: pull `source-registry.md` for relevant tier-2/3 sources, follow triangulation rules, cite tiers.

## Always Pull These Reference Files

- [references/source-registry.md](references/source-registry.md) — the single source of truth on which APIs to call, with AI-accessibility grades (A–E), free-tier limits, MCP server availability, and ToS notes.
- [references/triangulation-rules.md](references/triangulation-rules.md)
- [references/citation-standard.md](references/citation-standard.md)
- [references/shell-standard.md](references/shell-standard.md) — jq-first response handling. Inline `python3 -c` is banned (f-string + shell quoting failure mode).
- [references/api-quirks.md](references/api-quirks.md) — per-API gotchas (User-Agent, total.relation, tags grammar, sanity-check matrix). Consult before adding any new call.

Workflow files are loaded on demand based on the routing table above.

## Memory MCP Pre-flight Healthcheck (mandatory)

`@modelcontextprotocol/server-memory` returns an **empty graph silently** when its backing file is missing, but throws **ENOENT on write**. Always test write before relying on the store, otherwise findings silently disappear while `read_graph` reports "nothing here".

```
Step A. Load schemas:
        ToolSearch query "select:mcp__memory__read_graph,mcp__memory__create_entities,mcp__memory__search_nodes"

Step B. Read probe (must succeed, may return empty):
        mcp__memory__read_graph()

Step C. Write probe (MUST succeed):
        mcp__memory__create_entities([{
          "name": "skill-healthcheck-<unix-ts>",
          "entityType": "diagnostic",
          "observations": ["healthcheck"]
        }])

If C fails with ENOENT:
  - Inspect MEMORY_FILE_PATH in .mcp.json (project) and .claude.json (user).
  - Common cause: hard-coded absolute path from a different machine (e.g., another user's home directory) committed at repo init.
  - Fix the path, mkdir the parent if missing, restart Claude Code (env is injected at MCP server spawn).
  - Do not proceed with research while writes fail — silent loss.
```

When persisting findings, follow the entity schema in [references/triangulation-rules.md](references/triangulation-rules.md) (`tier`, `geographic_scope`, `retrieved_at`, `freshness_days`, `source_url`).

## Output Format

Every research deliverable produced by this skill ends with two mandatory blocks:

### Source Table (Tier × Region × Freshness)
```
| Claim | Tier | Source | Region | Retrieved | Freshness (days) |
|---|---|---|---|---|---|
| ... | T2 | OpenAlex /works?... | global | 2026-04-25 | 0 |
```

### Triangulation Matrix
```
|                          | Search vol | Patent | Funding | OSS | Reviews |
| Hypothesis: AI code rev. |     ✓      |   ✓    |    ✓    |  ✓  |    ?    |
```
Three or more checkmarks across **mechanism-different** columns = decision-grade. Two or fewer = exploratory only; flag explicitly.

## When to Refuse / Flag a Gap

- The only available evidence is paid (Crunchbase Premium, Similarweb, etc.) → **Do not invent a free substitute that doesn't actually answer the question.** State: "This question requires <paid source X>. Free alternatives we tried (<list>) are insufficient because <reason>. Recommend either (a) accept lower-confidence T3 proxies, or (b) buy a one-month <X>."
- Source ToS forbids automated access (LinkedIn member data, Glassdoor, etc.) → do not scrape; report the gap.
- Memory MCP write fails → keep going but flag in the final report so the user knows the finding wasn't persisted.

## Maintenance

- `freshness_days > 90` for any cited claim → re-fetch before reuse.
- Source registry is the canonical doc. When a new free source becomes available (or an old one goes paid/dies), update [references/source-registry.md](references/source-registry.md) first, not this file.
