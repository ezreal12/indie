# Shell Standard (jq-first response handling)

All workflows in `trustworthy-research` produce JSON-shaped responses (REST APIs, SDMX-JSON, GraphQL). Process them with `jq` whenever possible. Inline `python3 -c` is **banned** because Python f-strings forbid backslash escapes and shell-vs-Python double quoting compounds the problem; the same task in `jq` is shorter, safer, and JSON-native.

## Mandatory rules

1. **`jq` first** — every API call in every workflow file pipes to `jq` for extraction / aggregation / shaping.
2. **No inline `python3 -c`** — banned. The Python f-string rule (`f"\n"` is a `SyntaxError`) plus shell quoting nesting causes recurring breakage.
3. **Heredoc Python only when `jq` cannot express the logic** — multi-step transforms, regex over text, simple plotting. Use `python3 <<'PY' ... PY` form so the body is quoted-literal and free of escape issues.
4. **`set -euo pipefail`** for any multi-command bash block that is not a one-liner.
5. **Always `curl -sS`** — `-s` silences progress, `-S` still surfaces transport errors. Do not use bare `-s` (it hides connection failures).

## Cookbook (cover ~95% of needs)

### 1) Single value extraction
```bash
curl -sS '<URL>' | jq '.hits.total.value'
```

### 2) Tabular flatten (TSV — pipe-friendly)
```bash
curl -sS '<URL>' \
  | jq -r '.hits.hits[] | [._source.file_date, ._source.display_names[0], ._source.form] | @tsv'
```

### 3) Group-by year (group_by + map)
```bash
curl -sS '<URL>' \
  | jq '[.results[].publication_year]
        | group_by(.)
        | map({year: .[0], count: length})'
```

### 4) Top-N sort
```bash
curl -sS '<URL>' \
  | jq '[.hits | sort_by(.points) | reverse | .[0:8] | .[] | {points, date: .created_at[0:10], title}]'
```

### 5) Conditional / guard against missing keys
```bash
curl -sS '<URL>' \
  | jq 'if .error then {error: .error} else {ok: .total_count, items: (.items // [])} end'
```

### 6) URL-encoded query string with curl
```bash
curl -sS --get \
  --data-urlencode 'query="raspberry pi" llama' \
  --data-urlencode 'tags=story' \
  --data-urlencode 'numericFilters=points>10,created_at_i>1672531200' \
  'https://hn.algolia.com/api/v1/search' \
  | jq '.nbHits'
```
`--data-urlencode` correctly handles spaces, double quotes (`%22`), and special chars without manual escaping.

### 7) When `jq` is not enough — heredoc Python (multiline, escape-safe)
```bash
python3 <<'PY'
import json, urllib.request, urllib.parse, datetime, collections
url = "https://api.openalex.org/works?" + urllib.parse.urlencode({
    "search": "raspberry pi LLM edge inference",
    "filter": "publication_year:2020-2026",
    "group_by": "publication_year",
    "mailto": "axc@frameout.co.kr",
})
data = json.loads(urllib.request.urlopen(url, timeout=30).read())
buckets = {g["key"]: g["count"] for g in data["group_by"]}
for y in sorted(buckets):
    print(f"{y}\t{buckets[y]}")
PY
```
The single-quoted heredoc tag (`<<'PY'`) prevents shell interpolation, so the Python body is exactly what you wrote — no `\"` gymnastics.

## Banned patterns (replace on contact)

| ❌ Banned | ✅ Replacement |
|---|---|
| `python3 -c "import json,sys;d=json.load(sys.stdin);print(d['x'])"` | `jq '.x'` |
| `python3 -c '... f"{a[\"k\"]}" ...'` | `jq -r '.k'` or heredoc Python |
| `... | grep '"value"'` for JSON | `jq '.path.to.value'` |
| `awk 'BEGIN{...}' <<<JSON` | `jq` |
| `curl -s` (silence-everything) | `curl -sS` (silence progress, keep errors) |

## Sanity-check expectations

For any API endpoint a workflow uses, run a known-broad query once per session to verify the endpoint is alive before trusting a 0-result narrow query. See [api-quirks.md](api-quirks.md) for per-API sanity-check examples.

## Cross-reference
- [api-quirks.md](api-quirks.md) — endpoint-specific gotchas (User-Agent, total.relation, tags grammar, etc.)
- [citation-standard.md](citation-standard.md) — output formatting after the data is shaped
