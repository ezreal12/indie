# Citation Standard

Every factual claim in any deliverable produced by this skill must carry a tier tag and source. No exceptions.

## Inline tag format

Insert directly after the claim:

```
Global plant-subscription publication count grew ×3.4 from 2022 to 2025
[T2: OpenAlex /works?filter=concepts.id:C2778407487&group_by=publication_year, retrieved 2026-04-25, scope: global].
```

Tag fields, in order:
1. **Tier** — `T1`, `T2`, `T3`, `T4`. (T1 not used in this skill since interviews are out of scope.)
2. **Source identifier** — API endpoint or canonical URL or document title.
3. **Retrieved date** — `retrieved YYYY-MM-DD`.
4. **Geographic scope** — `scope: global` / `scope: US` / `scope: US,UK,CA,AU,NZ` etc.

Optional fifth: `freshness <Nd>` if relevant.

## Mandatory output blocks

Every research deliverable ends with the two blocks below.

### 1. Source Table

```markdown
| # | Claim (1-line) | Tier | Source | Region | Retrieved | Freshness (days) |
|---|---|---|---|---|---|---|
| 1 | Plant-sub publications ×3.4 (2022→2025) | T2 | OpenAlex /works?... | global | 2026-04-25 | 0 |
| 2 | USPTO related class filings ×2.1 | T2 | api.patentsview.org/patents/query | US | 2026-04-25 | 0 |
| 3 | GitHub repos topic:plant-care creation rate ×1.6 | T3 | api.github.com/search/repositories?q=topic:plant-care+created:2022..2025 | global | 2026-04-25 | 0 |
| 4 | "plant subscription" HN story count flat | T3 | hn.algolia.com/api/v1/search?query=plant+subscription&tags=story | global (English HN) | 2026-04-25 | 0 |
```

### 2. Triangulation Matrix

```markdown
|                           | Filings | Patents | Academic | Stats | OSS | Discourse | Wikipedia | Tavily |
| ------------------------- | ------- | ------- | -------- | ----- | --- | --------- | --------- | ------ |
| Plant-sub rising (global) |   ✗     |   ✓     |    ✓     |   ?   |  ▲  |    ✗      |     ?     |   ✓    |
```

Legend: `✓` supports, `✗` contradicts, `▲` weakly supports, `?` not checked / no signal.

A row with **fewer than 3 ✓ across mechanism-different columns** is **exploratory only**. State this in the conclusion.

### 3. Verdict line

End with one sentence:
- ✅ **Decision-grade**: ≥ 3 mechanism-different sources agree, ≥ 1 is T2, all within 30% spread.
- ⚠️ **Exploratory**: signals exist but mechanism diversity or freshness insufficient.
- ❌ **Contested**: sources disagree on direction; do not act on this.
- 🚫 **Unverified**: only Tavily / discovery-tier sources. Treat as hypothesis, not finding.

## Memory MCP persistence

Every claim that is decision-grade or exploratory gets persisted with the schema in [triangulation-rules.md](triangulation-rules.md).

When persisting, the entity name uses lowercase-hyphen-joined English keywords + retrieval date suffix:

```
claim-ai-code-review-rising-2026-04-25
finding-eu-fintech-funding-flat-2026-04-25
```

This makes future `mcp__memory__search_nodes` queries hit reliably.

## Don'ts

- "According to multiple sources" — name them.
- "Industry estimates suggest" — which industry, which estimate, what year.
- Markdown footnote-only citations without the source table.
- Quoting Statista / Gartner / IBISWorld figures without tracing to a T2 origin.
- Re-citing one source three times because it appears in three Tavily snippets.
