> Source: https://docs.firecrawl.dev/features/pii-redaction.md

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.firecrawl.dev/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.firecrawl.dev/llms.txt
> Use this file to discover all available pages before exploring further.

# PII Redaction

> Redact personally identifiable information from scrape and parse output

PII redaction replaces personally identifiable information in returned markdown before you send it downstream to agents, logs, vector stores, or analytics pipelines.

## How it works

Set `redactPII: true` on a scrape request. Firecrawl redacts the generated markdown and returns the redacted version in `markdown`. You do not need to pass `formats`; markdown is the default output.

```python Python theme={null}
from firecrawl import Firecrawl

firecrawl = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key="fc-YOUR_API_KEY",
)

doc = firecrawl.scrape(
    "https://example.com/contact",
    redact_pii=True,
)

print(doc.markdown)
```

```javascript JavaScript theme={null}
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR_API_KEY",
});

const doc = await firecrawl.scrape('https://example.com/contact', {
  redactPII: true,
});

console.log(doc.markdown);
```

```bash cURL theme={null}
# No API key needed to get started — add -H "Authorization: Bearer fc-YOUR_API_KEY" for higher rate limits:
curl -X POST https://api.firecrawl.dev/v2/scrape \
  -H 'Content-Type: application/json' \
  -d '{
    "url": "https://example.com/contact",
    "redactPII": true
  }'
```

```bash CLI theme={null}
# Return markdown with personally identifiable information redacted.
firecrawl https://example.com/contact --redact-pii
```

## Redaction options

For most requests, use `redactPII: true`. To tune redaction, pass an options object:

```json theme={null}
{
  "redactPII": {
    "mode": "accurate",
    "entities": ["EMAIL", "PHONE", "SECRET"],
    "replaceStyle": "tag"
  }
}
```

| Option | Values | Default | Description |
| - | - | - | - |
| `mode` | `accurate`, `aggressive`, `fast` | `accurate` | Redaction strategy. `accurate` uses the model-only path, `aggressive` increases recall with additional heuristics, and `fast` skips the model call. |
| `entities` | `PERSON`, `EMAIL`, `PHONE`, `LOCATION`, `FINANCIAL`, `SECRET` | All entities | Limit redaction to specific entity buckets. |
| `replaceStyle` | `tag`, `mask`, `remove` | `tag` | Replace spans with tags like `<EMAIL>`, mask them with `*`, or remove the characters entirely. |

> [!NOTE]
>
> The Firecrawl CLI and MCP server expose simple boolean redaction. Advanced options are available through the API and SDKs that expose the full `redactPII` options object.

## Response

When redaction succeeds, `markdown` contains the redacted content:

```json theme={null}
{
  "success": true,
  "data": {
    "markdown": "Contact us at <EMAIL> or <PHONE>.",
    "metadata": {
      "sourceURL": "https://example.com/contact"
    }
  }
}
```

For command-line viewing, pipe the markdown into your preferred renderer:

```bash cURL theme={null}
curl -X POST https://api.firecrawl.dev/v2/scrape \
  -H "Authorization: Bearer $FIRECRAWL_API_KEY" \
  -H "Content-Type: application/json" \
  --data '{
    "url": "https://dlptest.com/sample-data.pdf",
    "redactPII": true
  }' | jq -r ".data.markdown" | glow
```

## Error handling

PII redaction fails closed. If redaction fails, times out, or the page markdown exceeds the 250 KB redaction size limit, the scrape aborts with HTTP `500` and `code: "SCRAPE_REDACT_PII_FAILED"` instead of returning unredacted or empty content:

```json theme={null}
{
  "success": false,
  "code": "SCRAPE_REDACT_PII_FAILED",
  "error": "PII redaction failed, so the scrape was aborted instead of returning unredacted or empty content. Please retry."
}
```

Failed redactions are not billed for scrape or redaction credits. Retry with backoff on transient failures or timeouts; do not retry when the error reports that the page content is too large for PII redaction. During crawls, pages that fail because they exceed the size limit are not retried automatically.

## Billing

PII redaction costs 5 credits per page: 1 base scrape credit plus 4 additional credits for redaction.

For parsed PDFs, each additional PDF page still incurs the normal PDF parsing credit and also receives the additional redaction charge.

## Availability

PII redaction is supported anywhere Firecrawl accepts scrape options:

* **Scrape** - set `redactPII` on `/v2/scrape`.
* **Crawl, batch scrape, and search** - pass `redactPII` inside `scrapeOptions`.
* **Parse** - pass `redactPII` inside the multipart `options` JSON.
* **SDKs** - Python uses `redact_pii`; JavaScript and other SDKs use `redactPII` or their native option casing.
* **CLI** - pass `--redact-pii` to `firecrawl scrape`.
* **MCP server** - include `"redactPII": true` in `firecrawl_scrape` tool arguments for simple boolean redaction.

LinkedIn URLs that third-party data providers serve can't be redacted. A request that sets `redactPII` on one fails with `THIRD_PARTY_DATA_UNSUPPORTED_OPTION` (400). See [Provider-routed URLs](https://docs.firecrawl.dev/features/scrape.md#provider-routed-urls).

> Are you an AI agent that needs a Firecrawl API key? See [firecrawl.dev/agent-onboarding/SKILL.md](https://www.firecrawl.dev/agent-onboarding/SKILL.md) for automated onboarding instructions.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
