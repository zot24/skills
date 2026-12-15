> Source: https://docs.firecrawl.dev/introduction.md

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

# Introduction

> Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else.

Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else. On the web, your agent can search, read any page and act on it. In [Alexandria](https://docs.firecrawl.dev/features/alexandria.md), it calls data providers for company filings, court records, research papers and more, and gets the answer from the source. It's one account and one key, and it works in the tools you already use.

Connect through the [MCP server](https://docs.firecrawl.dev/mcp-server.md), the [CLI](https://docs.firecrawl.dev/sdks/cli.md), the [SDKs](https://docs.firecrawl.dev/sdks/overview.md) or the [API](https://docs.firecrawl.dev/api-reference/v2-introduction.md), all with one key. In Alexandria, discover a data tool, check its inputs and price, then run it.

## Get started

Connect over Streamable HTTP. The keyless server URL (Search, Scrape, and Parse; no credential required) is `https://mcp.firecrawl.dev/v2/mcp`.

* Codex CLI: `codex mcp add firecrawl --url https://mcp.firecrawl.dev/v2/mcp`
* Claude Code: `claude mcp add --transport http firecrawl https://mcp.firecrawl.dev/v2/mcp`
* Cursor or any JSON-config client: `{"mcpServers": {"firecrawl": {"url": "https://mcp.firecrawl.dev/v2/mcp"}}}`
* OpenCode (`opencode.json`): `{"mcp": {"firecrawl": {"type": "remote", "url": "https://mcp.firecrawl.dev/v2/mcp", "enabled": true}}}`
* ChatGPT or Claude.ai: use the native Firecrawl connector — [ChatGPT](https://chatgpt.com/plugins?q=firecrawl) or [Claude](https://claude.ai/directory/connectors/firecrawl).

Both setup paths and API-key setup: [MCP Get Started](https://docs.firecrawl.dev/mcp-server.md), [For Agents](https://docs.firecrawl.dev/mcp-server/keyless.md), and [For Humans](https://docs.firecrawl.dev/mcp-server/oauth.md).

### Build directly with the API

Scrape your first page now. No account or API key is required for this request.

```bash cURL theme={null}
# No API key needed to get started — add -H "Authorization: Bearer $FIRECRAWL_API_KEY" for higher rate limits:
curl -s -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://firecrawl.dev",
    "formats": ["markdown", "html"]
  }'
```

Add an [API key](https://www.firecrawl.dev/app/api-keys) when you need higher limits. See the [Python SDK](https://docs.firecrawl.dev/sdks/python.md), [Node SDK](https://docs.firecrawl.dev/sdks/node.md), or [API reference](https://docs.firecrawl.dev/api-reference/endpoint/scrape.md) to build it into your application.

## Other ways to get started

### Install the Firecrawl CLI

One command installs the Firecrawl CLI, authenticates in your browser, and adds skills to every detected coding agent.

```bash theme={null}
npx -y firecrawl-cli@latest init --all --browser
```

> [!NOTE]
>
> Restart your coding agent after setup so it can discover the new skills. See
> [CLI](https://docs.firecrawl.dev/sdks/cli.md) for the full setup.

### Set up with an agent

Provide your agent with this Firecrawl setup prompt, or see [all MCP setup options](https://docs.firecrawl.dev/mcp-server.md).

> [!NOTE]
>
> **For AI agents:** Use [llms.txt](https://docs.firecrawl.dev/llms.txt) for an index of the documentation, or [llms-full.txt](https://docs.firecrawl.dev/llms-full.txt) for the full text.

### Build and test directly

> [card] [Get your API key](https://www.firecrawl.dev/app/api-keys)
>
> Create a free account for direct API access and higher limits

> [card] [Try it in the Playground](https://www.firecrawl.dev/playground)
>
> Test Firecrawl in the browser without writing code

***

## What can Firecrawl do?

The web and Alexandria, with one API key.

**The web.** Search, scrape and interact with any page.

> [card] [Search](#search)
>
> Search the web and get full page content from results.

> [card] [Scrape](#scrape)
>
> Any URL as Markdown, HTML or structured JSON.

> [card] [Interact](#interact)
>
> Keep working with a page. Click, fill forms, go deeper.

**Alexandria.** Data providers your agent can call, from company filings to court records.

> [card] [Alexandria](#alexandria)
>
> Discover a data tool, check its inputs and price, then run it.

### Why Firecrawl?

* **Clean output**: Markdown, structured JSON, screenshots and more.
* **Handles the hard parts**: JavaScript rendering, retries and dynamic content, and it respects robots.txt.
* **From the source**: When a data provider has the answer, Alexandria returns structured records with a link to where they came from.
* **Works where your agent works**: The [MCP server](https://docs.firecrawl.dev/mcp-server.md), [CLI](https://docs.firecrawl.dev/sdks/cli.md), [SDKs](https://docs.firecrawl.dev/sdks/overview.md) and [API](https://docs.firecrawl.dev/api-reference/v2-introduction.md) all use the same key.
* **Open source**: Read the code, run it locally or [self-host it](https://docs.firecrawl.dev/contributing/open-source-or-cloud.md).

Bounty: 5,000 credit reward
&#x20;for solid feedback on Alexandria

To qualify, complete a high-signal interview (thoughtful, concrete use cases, etc) with our Firecrawl Feedback Assistant. Only takes a few minutes, can be stopped at any time, and is both human/agent-friendly (just paste the link into your agentic harness!). Haven't used Alexandria yet? Your take still counts.

[Start the interview](https://www.firecrawl.dev/survey/uilpn?src=docs-alexandria)

Include your email to be eligible. Interviews are reviewed for quality at the end of each week.

***

## Search

Search the web and get full page content from results in one call. See the [Search feature docs](https://docs.firecrawl.dev/features/search.md) for all options.

```python Python theme={null}
from firecrawl import Firecrawl

firecrawl = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key="fc-YOUR-API-KEY",
)

results = firecrawl.search(
    query="firecrawl",
    limit=3,
)
print(results)
```

```js Node theme={null}
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR-API-KEY",
});

const results = await firecrawl.search('firecrawl', {
  limit: 3,
  scrapeOptions: { formats: ['markdown'] }
});
console.log(results);
```

```bash cURL theme={null}
# No API key needed to get started — add -H "Authorization: Bearer $FIRECRAWL_API_KEY" for higher rate limits:
curl -s -X POST "https://api.firecrawl.dev/v2/search" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "firecrawl",
    "limit": 3
  }'
```

```bash CLI theme={null}
# Search the web
firecrawl search "firecrawl web scraping" --limit 5 --pretty
```

> [accordion] Response
>
> SDKs will return the data object directly. cURL will return the complete payload.
>
> ```json JSON
> {
>   "success": true,
>   "data": {
>     "web": [
>       {
>         "url": "https://www.firecrawl.dev/",
>         "title": "Firecrawl - The context API for AI agents",
>         "description": "The web crawling, scraping, and search API for AI. Built for scale. Firecrawl delivers the entire internet to AI agents and builders.",
>         "position": 1
>       },
>       {
>         "url": "https://github.com/firecrawl/firecrawl",
>         "title": "firecrawl/firecrawl: Turn entire websites into LLM-ready ... - GitHub",
>         "description": "Firecrawl is an API service that takes a URL, crawls it, and converts it into clean markdown or structured data.",
>         "position": 2
>       },
>       ...
>     ],
>     "images": [
>       {
>         "title": "Quickstart | Firecrawl",
>         "imageUrl": "https://mintlify.s3.us-west-1.amazonaws.com/firecrawl/logo/logo.png",
>         "imageWidth": 5814,
>         "imageHeight": 1200,
>         "url": "https://docs.firecrawl.dev/",
>         "position": 1
>       },
>       ...
>     ],
>     "news": [
>       {
>         "title": "Y Combinator startup Firecrawl is ready to pay $1M to hire three AI agents as employees",
>         "url": "https://techcrunch.com/2025/05/17/y-combinator-startup-firecrawl-is-ready-to-pay-1m-to-hire-three-ai-agents-as-employees/",
>         "snippet": "It's now placed three new ads on YC's job board for “AI agents only” and has set aside a $1 million budget total to make it happen.",
>         "date": "3 months ago",
>         "position": 1
>       },
>       ...
>     ]
>   }
> }
> ```

## Scrape

Scrape any URL and get its content in markdown, HTML, or other formats. See the [Scrape feature docs](https://docs.firecrawl.dev/features/scrape.md) for all options.

```python Python theme={null}
from firecrawl import Firecrawl

firecrawl = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key="fc-YOUR-API-KEY",
)

# Scrape a website:
doc = firecrawl.scrape("https://firecrawl.dev", formats=["markdown", "html"])
print(doc)
```

```js Node theme={null}
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: "fc-YOUR-API-KEY",
});

// Scrape a website:
const doc = await firecrawl.scrape('https://firecrawl.dev', { formats: ['markdown', 'html'] });
console.log(doc);
```

```bash cURL theme={null}
# No API key needed to get started — add -H "Authorization: Bearer $FIRECRAWL_API_KEY" for higher rate limits:
curl -s -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://firecrawl.dev",
    "formats": ["markdown", "html"]
  }'
```

```bash CLI theme={null}
# Scrape a URL and get markdown
firecrawl https://firecrawl.dev

# With multiple formats (returns JSON)
firecrawl https://firecrawl.dev --format markdown,html,links --pretty
```

> [accordion] Response
>
> SDKs will return the data object directly. cURL will return the payload exactly as shown below.
>
> ```json
> {
>   "success": true,
>   "data" : {
>     "markdown": "Launch Week I is here! [See our Day 2 Release 🚀](https://www.firecrawl.dev/blog/launch-week-i-day-2-doubled-rate-limits)[💥 Get 2 months free...",
>     "html": "<!DOCTYPE html><html lang=\"en\" class=\"light\" style=\"color-scheme: light;\"><body class=\"__variable_36bd41 __variable_d7dc5d font-inter ...",
>     "metadata": {
>       "title": "Home - Firecrawl",
>       "description": "Firecrawl crawls and converts any website into clean markdown.",
>       "language": "en",
>       "keywords": "Firecrawl,Markdown,Data,Mendable,Langchain",
>       "robots": "follow, index",
>       "ogTitle": "Firecrawl",
>       "ogDescription": "The API to search, scrape, and interact with the web at scale.",
>       "ogUrl": "https://www.firecrawl.dev/",
>       "ogImage": "https://www.firecrawl.dev/og.png?123",
>       "ogLocaleAlternate": [],
>       "ogSiteName": "Firecrawl",
>       "sourceURL": "https://firecrawl.dev",
>       "statusCode": 200,
>       "contentType": "text/html"
>     }
>   }
> }
> ```

## Interact

Scrape a page, then keep working with it: click buttons, fill forms, extract dynamic content, or navigate deeper. Describe what you want in plain English or write code for full control. See the [Interact feature docs](https://docs.firecrawl.dev/features/interact.md) for all options.

```python Python theme={null}
from firecrawl import Firecrawl

app = Firecrawl(
  # No API key needed to get started — add one for higher rate limits:
  # api_key="fc-YOUR-API-KEY",
)

# 1. Scrape Amazon's homepage
result = app.scrape("https://www.amazon.com", formats=["markdown"])
scrape_id = result.metadata.scrape_id

# 2. Interact — search for a product and get its price
app.interact(scrape_id, prompt="Search for iPhone 16 Pro Max")
response = app.interact(scrape_id, prompt="Click on the first result and tell me the price")
print(response.output)

# 3. Stop the session
app.stop_interaction(scrape_id)
```

```js Node theme={null}
import { Firecrawl } from 'firecrawl';

const app = new Firecrawl({
  // No API key needed to get started — add one for higher rate limits:
  // apiKey: 'fc-YOUR-API-KEY',
});

// 1. Scrape Amazon's homepage
const result = await app.scrape('https://www.amazon.com', { formats: ['markdown'] });
const scrapeId = result.metadata?.scrapeId;

// 2. Interact — search for a product and get its price
await app.interact(scrapeId, { prompt: 'Search for iPhone 16 Pro Max' });
const response = await app.interact(scrapeId, { prompt: 'Click on the first result and tell me the price' });
console.log(response.output);

// 3. Stop the session
await app.stopInteraction(scrapeId);
```

```bash cURL theme={null}
# 1. Scrape Amazon's homepage
# No API key needed to get started — add -H "Authorization: Bearer $FIRECRAWL_API_KEY" for higher rate limits:
RESPONSE=$(curl -s -X POST "https://api.firecrawl.dev/v2/scrape" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.amazon.com", "formats": ["markdown"]}')

SCRAPE_ID=$(echo $RESPONSE | jq -r '.data.metadata.scrapeId')

# 2. Interact — search for a product and get its price
curl -s -X POST "https://api.firecrawl.dev/v2/scrape/$SCRAPE_ID/interact" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Search for iPhone 16 Pro Max"}'

curl -s -X POST "https://api.firecrawl.dev/v2/scrape/$SCRAPE_ID/interact" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Click on the first result and tell me the price"}'

# 3. Stop the session
curl -s -X DELETE "https://api.firecrawl.dev/v2/scrape/$SCRAPE_ID/interact"
```

```bash CLI theme={null}
# 1. Scrape Amazon's homepage (scrape ID is saved automatically)
firecrawl scrape https://www.amazon.com

# 2. Interact — search for a product and get its price
firecrawl interact "Search for iPhone 16 Pro Max"
firecrawl interact "Click on the first result and tell me the price"

# 3. Stop the session
firecrawl interact stop
```

> [accordion] Response
>
> ```json Response
> {
>   "success": true,
>   "cdpUrl": "wss://hangar.firecrawl.dev/cdp?token=...",
>   "liveViewUrl": "https://hangar.firecrawl.dev/live#...",
>   "interactiveLiveViewUrl": "https://hangar.firecrawl.dev/live#...",
>   "output": "The iPhone 16 Pro Max (256GB) is priced at $1,199.00.",
>   "exitCode": 0,
>   "killed": false
> }
> ```

## Alexandria

Discover a data tool, check its inputs and pricing, then run it. Same key as everything above. See the [Alexandria docs](https://docs.firecrawl.dev/features/alexandria.md) for finding tools, pricing and provider terms.

```python Python theme={null}
from firecrawl import Firecrawl

firecrawl = Firecrawl(api_key="fc-YOUR-API-KEY")

# Discover data tools alongside web results.
result = firecrawl.search(
    "podcast conversations about AI agents",
    sources=["web", "alexandria"],
    limit=2,
)

# Run a tool with the inputs from its contract.
episodes = firecrawl.scrape(
    alexandria={
        "provider": "particle",
        "capability": "podcasts/episodes/search",
        "options": {
            "semantic_search": "AI agents",
            "limit": 2,
        },
    },
)
print(episodes.alexandria[0].data)
```

```js Node theme={null}
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({ apiKey: "fc-YOUR-API-KEY" });

// Discover data tools alongside web results.
const result = await firecrawl.search(
  "podcast conversations about AI agents",
  {
    sources: ["web", "alexandria"],
    limit: 2,
  },
);

// Run a tool with the inputs from its contract.
const episodes = await firecrawl.scrape({
  alexandria: {
    provider: "particle",
    capability: "podcasts/episodes/search",
    options: {
      semantic_search: "AI agents",
      limit: 2,
    },
  },
});

console.log(episodes.alexandria[0].data);
```

```bash CLI theme={null}
# Find tools alongside web results.
firecrawl search "podcast conversations about AI agents" --sources web,alexandria --domain-tools --limit 2

# Inspect inputs and pricing.
firecrawl find-tools --options '{"providers":["particle"],"level":"tools","expand":["options","response"]}' --include-costs

# Run the tool.
firecrawl scrape particle/podcasts/episodes/search --options '{"keyword_search":"AI agents","limit":2}'
```

***

## More capabilities

> [card] [Agent](https://docs.firecrawl.dev/features/agent.md)
>
> Autonomous web data gathering powered by AI

> [card] [Interact](https://docs.firecrawl.dev/features/interact.md)
>
> Click, fill forms, extract dynamic content

> [card] [Webhooks](https://docs.firecrawl.dev/webhooks/overview.md)
>
> Async event delivery

> [card] [Browser Sandbox](https://docs.firecrawl.dev/features/browser.md)
>
> Managed browser sessions for interactive workflows

> [card] [Parse](https://docs.firecrawl.dev/features/parse.md)
>
> Turn local PDFs, DOCX, XLSX, HTML, and more into Markdown or structured JSON

> [card] [Map](https://docs.firecrawl.dev/features/map.md)
>
> Discover all URLs on a website

> [card] [Crawl](https://docs.firecrawl.dev/features/crawl.md)
>
> Recursively gather content from entire sites

***

## Resources

> [card] [API Reference](https://docs.firecrawl.dev/api-reference/v2-introduction.md)
>
> Complete API documentation with interactive examples

> [card] [SDKs](https://docs.firecrawl.dev/sdks/overview.md)
>
> Python, Node.js, CLI, and community SDKs

> [card] [Open Source](https://docs.firecrawl.dev/contributing/open-source-or-cloud.md)
>
> Self-host Firecrawl or contribute to the project

> [card] [Integrations](https://docs.firecrawl.dev/developer-guides/llm-sdks-and-frameworks/openai.md)
>
> LangChain, LlamaIndex, OpenAI, and more


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
