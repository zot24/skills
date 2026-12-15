> Source: https://docs.firecrawl.dev/integrations/praison.md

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

# Praison AI

> Scrape the web with Firecrawl as a Praison AI tool

> [!NOTE]
>
> **Official Praison docs:** [praison.ai/docs/tools/external/firecrawl](https://praison.ai/docs/tools/external/firecrawl)
>
> Give Praison agents live web scraping through Firecrawl

## Overview

Praison AI can call Firecrawl as a tool so agents scrape web pages and use the cleaned content during runs.

## Quick start

1. Install the agents package, the Praison tools package, and the Firecrawl SDK:

```bash theme={null}
pip install praisonaiagents praisonai-tools firecrawl-py
```

2. Set `FIRECRAWL_API_KEY` for Firecrawl cloud
3. Pass a Firecrawl tool to your agent:

```python theme={null}
from praisonaiagents import Agent
from praisonai_tools import FirecrawlTool

agent = Agent(
    name="WebScraper",
    instructions="You are a web scraping assistant. Use Firecrawl to extract content.",
    tools=[FirecrawlTool()],
)

print(agent.chat("Scrape the content from https://praison.ai/docs"))
```

## What you can do

| Capability | Use case |
| - | - |
| **Scrape** | Fetch cleaned page content into agent context (`FirecrawlTool.scrape`) |
| **Crawl** | Collect pages from a site (`FirecrawlTool.crawl(url, limit=10)`) |
| **Search** | Find pages for a query (`FirecrawlTool.search(query, limit=5)`) |

## Resources

* [Praison `FirecrawlTool` guide](https://praison.ai/docs/tools/external/firecrawl)
* [Firecrawl scrape docs](https://docs.firecrawl.dev/features/scrape.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
