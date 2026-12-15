> Source: https://docs.firecrawl.dev/developer-guides/usage-guides/choosing-the-data-extractor.md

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

# Choosing the Data Extractor

> Compare /agent, /extract, and /scrape (JSON mode) to pick the right tool for structured data extraction

> [!NOTE]
>
> `/extract` is deprecated and shutting down (removed for free plans on December 10, 2026; permanent removal on December 17, 2026, 15:00 UTC). For new work, use [`/agent`](https://docs.firecrawl.dev/features/agent) or [`/scrape` (JSON mode)](https://docs.firecrawl.dev/features/llm-extract). See [Migrating from /extract](https://docs.firecrawl.dev/migrating-from-extract).

Firecrawl offers two active approaches for extracting structured data from web pages (`/agent` and `/scrape` with JSON mode), plus the legacy `/extract` endpoint shown below for migration context. Each serves different use cases with varying levels of automation and control.

When the data has a source of record, such as company filings, court records or research papers, check [Alexandria](https://docs.firecrawl.dev/features/alexandria.md) first. Its data tools return typed records from the provider, with a link back to the source, so there is no page to extract from.

## Quick Comparison

| Feature | `/agent` | `/extract` (Deprecated) | `/scrape` (JSON mode) |
| - | - | - | - |
| **Status** | Active | Deprecated (use `/agent` or `/scrape` JSON mode) | Active |
| **URL Required** | No (optional) | Yes (wildcards supported) | Yes (single URL) |
| **Scope** | Web-wide discovery | Multiple pages/domains | Single page |
| **URL Discovery** | Autonomous web search | Crawls from given URLs | None |
| **Processing** | Asynchronous | Asynchronous | Synchronous |
| **Schema Required** | No (prompt or schema) | No (prompt or schema) | No (prompt or schema) |
| **Pricing** | Dynamic (5 free runs/day) | Token-based (1 credit = 15 tokens) | 5 credits/page (1 base + 4 for JSON mode) |
| **Best For** | Research, discovery, complex gathering | Multi-page extraction (when you know URLs) | Known single-page extraction |

## 1. `/agent` Endpoint

The `/agent` endpoint is Firecrawl's most advanced offering—the successor to `/extract`. It uses AI agents to autonomously search, navigate, and gather data from across the web.

### Key Characteristics

* **URLs Optional**: Just describe what you need via `prompt`; URLs are completely optional
* **Autonomous Navigation**: The agent searches and navigates deep into sites to find your data
* **Deep Web Search**: Autonomously discovers information across multiple domains and pages
* **Parallel Processing**: Processes multiple sources simultaneously for faster results
* **Model**: Every run executes on `spark-2` (the default). Spark 1 models are deprecated and route to `spark-2`

### Example

```python Python theme={null}
from firecrawl import Firecrawl
from pydantic import BaseModel, Field
from typing import List, Optional

app = Firecrawl(api_key="fc-YOUR_API_KEY")

class Founder(BaseModel):
    name: str = Field(description="Full name of the founder")
    role: Optional[str] = Field(None, description="Role or position")
    background: Optional[str] = Field(None, description="Professional background")

class FoundersSchema(BaseModel):
    founders: List[Founder] = Field(description="List of founders")

result = app.agent(
    prompt="Find the founders of Firecrawl",
    schema=FoundersSchema,
    model="spark-2",
    max_credits=100
)

print(result.data)
```

```js Node theme={null}
import { Firecrawl } from 'firecrawl';
import { z } from 'zod';

const firecrawl = new Firecrawl({ apiKey: "fc-YOUR_API_KEY" });

const result = await firecrawl.agent({
  prompt: "Find the founders of Firecrawl",
  schema: z.object({
    founders: z.array(z.object({
      name: z.string().describe("Full name of the founder"),
      role: z.string().describe("Role or position").optional(),
      background: z.string().describe("Professional background").optional()
    })).describe("List of founders")
  }),
  model: "spark-2",
  maxCredits: 100
});

console.log(result.data);
```

```bash cURL theme={null}
curl -X POST "https://api.firecrawl.dev/v2/agent" \
  -H "Authorization: Bearer $FIRECRAWL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Find the founders of Firecrawl",
    "model": "spark-2",
    "maxCredits": 100,
    "schema": {
      "type": "object",
      "properties": {
        "founders": {
          "type": "array",
          "description": "List of founders",
          "items": {
            "type": "object",
            "properties": {
              "name": { "type": "string", "description": "Full name" },
              "role": { "type": "string", "description": "Role or position" },
              "background": { "type": "string", "description": "Professional background" }
            },
            "required": ["name"]
          }
        }
      },
      "required": ["founders"]
    }
  }'
```

### Best Use Case: Autonomous Research & Discovery

**Scenario**: You need to find information about AI startups that raised Series A funding, including their founders and funding amounts.

**Why `/agent`**: You don't know which websites contain this information. The agent will autonomously search the web, navigate to relevant sources (Crunchbase, news sites, company pages), and compile the structured data for you.

For more details, see the [Agent documentation](https://docs.firecrawl.dev/features/agent.md).

***

## 2. `/extract` Endpoint (Deprecated)

> [!WARNING]
>
> **`/extract` is deprecated and shutting down (removed for free plans on December 10, 2026; permanent removal on December 17, 2026, 15:00 UTC).** Move single-page extracts to `/scrape` with JSON mode, per-page multi-URL extracts to [`/batch/scrape`](https://docs.firecrawl.dev/features/batch-scrape) with JSON mode, and wildcard, combined multi-page, or web-search extracts to [`/agent`](https://docs.firecrawl.dev/features/agent). See [Migrating from /extract](https://docs.firecrawl.dev/migrating-from-extract).

The `/extract` endpoint collects structured data from specified URLs or entire domains using LLM-powered extraction.

### Key Characteristics

* **URLs Typically Required**: Provide at least one URL (supports wildcards like `example.com/*`)
* **Domain Crawling**: Can crawl and parse all URLs discovered in a domain
* **Web Search Enhancement**: Optional `enableWebSearch` to follow links outside specified domains
* **Schema Optional**: Supports strict JSON schema OR natural language prompts
* **Async Processing**: Returns job ID for status checking

### The URL Limitation

The fundamental challenge with `/extract` is that you typically need to know URLs upfront:

1. **Discovery gap**: For tasks like "find YC W24 companies," you don't know which URLs contain the data. You'd need a separate search step before calling `/extract`.
2. **Awkward web search**: While `enableWebSearch` exists, it's constrained to start from URLs you provide—an awkward workflow for discovery tasks.
3. **Why `/agent` was created**: `/extract` is good at extracting from known locations, but less effective at discovering where data lives.

### Example

```python Python theme={null}
from firecrawl import Firecrawl

firecrawl = Firecrawl(api_key="fc-YOUR-API-KEY")

schema = {
    "type": "object",
    "properties": {"description": {"type": "string"}},
    "required": ["description"],
}

res = firecrawl.extract(
    urls=["https://docs.firecrawl.dev"],
    prompt="Extract the page description",
    schema=schema,
)

print(res.data["description"])
```

```js Node theme={null}
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({ apiKey: "fc-YOUR-API-KEY" });

const schema = {
  type: 'object',
  properties: {
    title: { type: 'string' }
  },
  required: ['title']
};

const res = await firecrawl.extract({
  urls: ['https://docs.firecrawl.dev'],
  prompt: 'Extract the page title',
  schema,
  scrapeOptions: { formats: [{ type: 'json', prompt: 'Extract', schema }] }
});

console.log(res.status || res.success, res.data);
```

```bash cURL theme={null}
curl -s -X POST "https://api.firecrawl.dev/v2/extract" \
  -H "Authorization: Bearer $FIRECRAWL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "urls": ["https://docs.firecrawl.dev"],
    "prompt": "Extract the page title",
    "schema": {
      "type": "object",
      "properties": {"title": {"type": "string"}},
      "required": ["title"]
    },
    "scrapeOptions": {
      "formats": [{"type": "json", "prompt": "Extract", "schema": {"type": "object"}}]
    }
  }'
```

### Best Use Case: Targeted Multi-Page Extraction

**Scenario**: You have your competitor's documentation URL and want to extract all their API endpoints from `docs.competitor.com/*`.

**Why `/extract` worked here**: You knew the exact domain. But even then, `/agent` with URLs provided would typically give better results today.

For more details, see the [Extract documentation](https://docs.firecrawl.dev/features/extract).

***

## 3. `/scrape` Endpoint with JSON Mode

The `/scrape` endpoint with JSON mode is the most controlled approach—it extracts structured data from a single known URL using an LLM to parse the page content into your specified schema.

### Key Characteristics

* **Single URL Only**: Designed for extracting data from one specific page at a time
* **Exact URL Required**: You must know the precise URL containing the data
* **Schema Optional**: Can use JSON schema OR just a prompt (LLM chooses structure)
* **Synchronous**: Returns data immediately (no job polling needed)
* **Additional Formats**: Can combine JSON extraction with markdown, HTML, screenshots in one request

### Example

```python Python theme={null}
from firecrawl import Firecrawl
from pydantic import BaseModel

app = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key="fc-YOUR-API-KEY",
)

class CompanyInfo(BaseModel):
    company_mission: str
    supports_sso: bool
    is_open_source: bool
    is_in_yc: bool

result = app.scrape(
    'https://firecrawl.dev',
    formats=[{
      "type": "json",
      "schema": CompanyInfo.model_json_schema()
    }],
    only_main_content=False,
    timeout=120000
)

print(result)
```

```js Node theme={null}
import { Firecrawl } from "firecrawl";
import { z } from "zod";

const app = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR_API_KEY",
});

// Define schema to extract contents into
const schema = z.object({
  company_mission: z.string(),
  supports_sso: z.boolean(),
  is_open_source: z.boolean(),
  is_in_yc: z.boolean()
});

const result = await app.scrape("https://firecrawl.dev", {
  formats: [{
    type: "json",
    schema: schema
  }],
});

console.log(result);
```

```bash cURL theme={null}
# No API key needed to get started — add -H "Authorization: Bearer YOUR_API_KEY" for higher rate limits:
curl -X POST https://api.firecrawl.dev/v2/scrape \
    -H 'Content-Type: application/json' \
    -d '{
      "url": "https://firecrawl.dev",
      "formats": [ {
        "type": "json",
        "schema": {
          "type": "object",
          "properties": {
            "company_mission": {
                      "type": "string"
            },
            "supports_sso": {
                      "type": "boolean"
            },
            "is_open_source": {
                      "type": "boolean"
            },
            "is_in_yc": {
                      "type": "boolean"
            }
          },
          "required": [
            "company_mission",
            "supports_sso",
            "is_open_source",
            "is_in_yc"
          ]
        }
      } ]
    }'
```

### Best Use Case: Single-Page Precision Extraction

**Scenario**: You're building a price monitoring tool and need to extract the price, stock status, and product details from a specific product page you already have the URL for.

**Why `/scrape` with JSON mode**: You know exactly which page contains the data, need precise single-page extraction, and want synchronous results without job management overhead.

For more details, see the [JSON mode documentation](https://docs.firecrawl.dev/features/llm-extract.md).

***

## Decision Guide

**Do you know the exact URL(s) containing your data?**

* **NO** → Use `/agent` (autonomous web discovery)
* **YES**
  * **Single page?** → Use `/scrape` with JSON mode
  * **Multiple pages?** → Use `/agent` with URLs (or batch `/scrape`)

### Recommendations by Scenario

| Scenario | Recommended Endpoint |
| - | - |
| "Find all AI startups and their funding" | `/agent` |
| "Extract data from this specific product page" | `/scrape` (JSON mode) |
| "Get all blog posts from competitor.com" | `/agent` with URL |
| "Monitor prices across multiple known URLs" | `/scrape` with batch processing |
| "Research companies in a specific industry" | `/agent` |
| "Extract contact info from 50 known company pages" | `/scrape` with batch processing |
| "Get a company's filings or a court record" | An [Alexandria](https://docs.firecrawl.dev/features/alexandria.md) data tool |

***

## Pricing

| Endpoint | Cost | Notes |
| - | - | - |
| `/scrape` (JSON mode) | 5 credits/page (1 base + 4 for JSON mode) | Fixed, predictable |
| `/extract` *(deprecated)* | Token-based (1 credit = 15 tokens) | Variable based on content |
| `/agent` | Dynamic | 5 free runs/day; varies by complexity |

### Example: "Find the founders of Firecrawl"

| Endpoint | How It Works | Credits Used |
| - | - | - |
| `/scrape` | You find the URL manually, then scrape 1 page | \~1 credit |
| `/extract` *(deprecated)* | You provide URL(s), it extracts structured data | Variable (token-based) |
| `/agent` | Just send the prompt—agent finds and extracts | \~100–500 credits |

**Tradeoff**: `/scrape` is cheapest but requires you to know the URL. `/agent` costs more but handles discovery automatically.

For detailed pricing, see [Firecrawl Pricing](https://firecrawl.dev/pricing).

***

## Migration: `/extract` → `/agent`

If you're currently using `/extract` on a single page, switch to `/scrape` with JSON mode. A wildcard, multi-page or web-search extract moves to `/agent`, as below. [Migrating from /extract](https://docs.firecrawl.dev/migrating-from-extract) covers every case, the parameter mapping and the SDK methods.

**Before (extract):**

```python theme={null}
result = app.extract(
    urls=["https://example.com/*"],
    prompt="Extract product information",
    schema=schema
)
```

**After (agent):**

```python theme={null}
result = app.agent(
    urls=["https://example.com"],  # Optional - can omit entirely
    prompt="Extract product information from example.com",
    schema=schema,
    model="spark-2"  # the default; Spark 1 models are deprecated and route to "spark-2"
)
```

The key advantage: with `/agent`, you can drop the URLs entirely and just describe what you need.

***

## Key Takeaways

1. **Know the exact URL?** Use `/scrape` with JSON mode—it's the cheapest (5 credits/page), fastest (synchronous), and most predictable option.

2. **Need autonomous research?** Use `/agent`—it handles discovery automatically with 5 free runs/day, then dynamic pricing based on complexity.

3. **Move off `/extract`**: it is deprecated. See [Migrating from /extract](https://docs.firecrawl.dev/migrating-from-extract).

4. **Cost vs. convenience tradeoff**: `/scrape` is most cost-effective when you know your URLs; `/agent` costs more but eliminates manual URL discovery.

5. **Data with a source of record?** Look for an [Alexandria](https://docs.firecrawl.dev/features/alexandria.md) data tool before extracting from pages. Discovery is free, and each tool lists its price.

***

## Further Reading

* [Agent documentation](https://docs.firecrawl.dev/features/agent.md)
* [Alexandria data providers](https://docs.firecrawl.dev/features/alexandria.md)
* [Agent models](https://docs.firecrawl.dev/features/models)
* [JSON mode documentation](https://docs.firecrawl.dev/features/llm-extract.md)
* [Migrating from /extract](https://docs.firecrawl.dev/migrating-from-extract)
* [Extract documentation (deprecated)](https://docs.firecrawl.dev/features/extract)
* [Batch scraping](https://docs.firecrawl.dev/features/batch-scrape.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
