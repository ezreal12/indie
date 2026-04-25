---
name: source-tier-discipline
description: Use whenever making any factual claim about external state of the world (market size, trend direction, competitor existence, technology adoption, statistics) — this skill enforces tier-tagged citations and forbids unsourced claims. Triggers on phrases like "the market is", "users want", "competitors are", "X is trending", "X is true", "according to research", "근거", "출처", "사실" attached to non-trivial factual claims about the outside world. Pairs with the trustworthy-research skill for the actual data fetching.
---

# Source-Tier Discipline

A small, always-relevant rule-set that prevents unsourced factual claims from leaking into deliverables. Loads alongside `trustworthy-research` but is also useful on its own when only the citation discipline is needed (e.g., when reviewing someone else's draft, when summarizing existing notes).

## The rule

**Every factual claim about the outside world carries a tier tag.** No exceptions.

| Tier | What it is | Examples |
|---|---|---|
| T1 | First-party (interviews, own measurements, Fake Door results) | "5 of 8 buyers said they'd pay [T1: interview cohort 2026-04]" |
| T2 | Official quantitative — government, public filings, patents, academic | "[T2: SEC EDGAR Apple 10-K FY24]", "[T2: OpenAlex publication count]" |
| T3 | Real-time behavioral signals from free sources | "[T3: GitHub topic search, retrieved 2026-04-25]" |
| T4 | Discovery / 2nd-party aggregation (Tavily, news, analyst reports) | "[T4: Tavily search 2026-04-25 — discovery only]" |

A factual claim with **no tag** is invalid output and must be either tagged or removed.

## What counts as a "factual claim about the outside world"

| Type | Example | Requires tag? |
|---|---|---|
| Market / industry quantitative | "The market is $X" | Yes |
| Trend direction | "X is rising" | Yes |
| Competitor existence | "Y is the leader in Z" | Yes |
| Adoption / penetration | "60% of teams use X" | Yes |
| User behavior / preference | "Users prefer A over B" | Yes |
| Tooling capability (current model) | "Tool X supports Y" | Yes (link to docs / source) |
| Internal-system fact | "Our `auth` module uses JWT" | No (read the code) |
| Reasoning step / opinion | "If we did X, we'd probably see Y" | No (label as `inference:` or `opinion:`) |

When in doubt, tag.

## Inference vs claim

Distinguish:

```
✓ inference: If the GitHub topic count is doubling and patent filings are tripling, the category is likely heating.
✓ claim:     The category is heating up [T2/T3: OpenAlex ×3.4, USPTO ×2.1, GitHub topic ×4.7, retrieved 2026-04-25].
```

Inferences chain claims. Inferences are not themselves claims and don't carry tags, but every claim they rest on must.

## Forbidden phrasings

Replace these on contact:

| Forbidden | Why | Replace with |
|---|---|---|
| "Industry sources say…" | Vague; unverifiable | Name the source. |
| "Many users…" | Quantify or remove | "[T1: <n> of <N> interviewed]" or remove. |
| "Recent research shows…" | What research? | "[T2: <citation>]" |
| "It's well known that…" | Appeal-to-consensus | Cite or drop. |
| "Studies suggest…" | Which studies? | List them with tags. |
| "X is the de facto standard" | Often false / dated | Quantify with adoption metric + tag. |
| "AI told me…" | Training-data memory is not a source | Re-fetch from a real source. |

## Operating rules

1. **Reading source in conversation** — when the user pastes an article / claim, do not internalize it as fact. Treat it as T4 input that needs verification.
2. **Memory MCP recall** — entities recalled from memory have stored tiers. Use them; if missing, re-fetch.
3. **Reviewing your own draft** — before sending any deliverable, scan for sentences asserting outside-world facts without tags. Add tags or strike the sentence.
4. **When you can't tag** — when no source you can call supports the claim, **remove the claim** rather than asserting it. Or label it explicitly: "Hypothesis (no source verified):"

## Memory MCP discipline

Every persisted finding includes:

```json
{
  "tier": "T2",
  "geographic_scope": "global",
  "retrieved_at": "2026-04-25",
  "freshness_days": 0,
  "source_url": "<canonical>"
}
```

Recalling a finding with `freshness_days > 90` or missing tier metadata: re-fetch before reuse.

## Hand-off to trustworthy-research

When tagging requires actually fetching a source — i.e., the claim isn't in conversation context or memory — invoke the `trustworthy-research` skill. This skill (source-tier-discipline) is enforcement; `trustworthy-research` is the toolkit.
