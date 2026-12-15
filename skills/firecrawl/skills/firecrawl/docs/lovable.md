> Source: https://docs.firecrawl.dev/integrations/lovable.md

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

# Lovable

> Connect Firecrawl to Lovable apps for live web scraping and crawling

> [!NOTE]
>
> **Official Lovable docs:** [docs.lovable.dev/integrations/firecrawl](https://docs.lovable.dev/integrations/firecrawl)
>
> Give your Lovable apps clean web context from Firecrawl: search, scrape (including JSON extraction), crawl, map, and monitor sites while you build and in published apps.

## Overview

Lovable apps can use Firecrawl to scrape and crawl websites into clean Markdown or structured data in chat while you build and in published apps. Firecrawl is available as an app and chat connector.

## Quick start

1. Open **Connectors** in Lovable and select **Firecrawl**
2. Add a connection with **Managed by Lovable** (no Firecrawl account needed), or **Use your own credentials** with your own Firecrawl API key
3. Link the connection to your project, then ask Lovable to scrape or crawl with Firecrawl

## What you can build

| Capability | Use case |
| - | - |
| **Search** | Search the web and get the content of the pages it finds |
| **Map** | List every URL on a site before you crawl it |
| **Scrape** | Turn URLs into clean markdown or structured JSON |
| **Crawl** | Gather pages across a site, including subpages |
| **Structured data** | Pull fields like product details, tables, and metadata with Scrape's JSON format |

## Resources

* [Lovable Firecrawl integration](https://docs.lovable.dev/integrations/firecrawl)
* [Firecrawl scrape docs](https://docs.firecrawl.dev/features/scrape.md)
* [Firecrawl crawl docs](https://docs.firecrawl.dev/features/crawl.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
