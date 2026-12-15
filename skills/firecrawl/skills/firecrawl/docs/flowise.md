> Source: https://docs.firecrawl.dev/integrations/flowise.md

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

# Flowise

> Learn how to use Firecrawl on Flowise

## Sync web data in Flowise workflows

Firecrawl can be used inside of [Flowise the Chatflow builder](https://flowiseai.com/). This page introduces how to configure and use a Firecrawl block inside of Flowise.

![Firecrawl Flowise block](https://mintcdn.com/firecrawl/vlKm1oZYK3oSRVTM/images/fc_flowise_block.png?fit=max\&auto=format\&n=vlKm1oZYK3oSRVTM\&q=85\&s=013fc8d66dc32ea47946a391b7a5d7c6)

### Crawling with Firecrawl blocks

1. Log in to your Firecrawl account and get your API Key, and then add it to the block as a **FireCrawl API** credential.
2. (Optional) Connect Text Splitter.
3. Set **Type** to **Crawl** to pick up the pages below the target URL.
4. Input target URL to be crawled. Use **Limit**, **Include Paths**, and **Exclude Paths** to keep the crawl small.
5. Use the resulting documents in your workflows.

### Scraping with Firecrawl blocks

1. Log in to your Firecrawl account and get your API Key, and then add it to the block as a **FireCrawl API** credential.
2. (Optional) Connect Text Splitter.
3. Set **Type** to **Scrape** to pick up a single page.
4. Input target URL to be scraped.
5. Use the resulting documents in your workflows.

### Searching and extracting with Firecrawl blocks

Set **Type** to **Search** to turn web search results for a **Query** into documents, or to **Extract** to return structured data from a URL using a **Schema** and **Prompt**.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
