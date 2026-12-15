> Source: https://docs.firecrawl.dev/use-cases/seo-platforms.md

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

# SEO Platforms

> Audit websites for search engines and AI assistants with the Crawl and Scrape endpoints, and add rankings, keyword, backlink and traffic data from Firecrawl Alexandria.

Audit entire websites for SEO and AI readability at scale. Firecrawl extracts meta tags, header structures, internal links, and content across thousands of pages, so you can spot optimization gaps that sampling-based tools miss. Add search data from [Firecrawl Alexandria](https://docs.firecrawl.dev/features/alexandria.md), such as rankings, keyword volume, backlinks and traffic, to see how each site performs.

## Start with a Template

> [card] [FireGEO](https://github.com/firecrawl/firegeo)
>
> GEO-powered SEO monitoring and multi-region rank tracking

> [!NOTE]
>
> **Get started with the FireGEO template.** Optimize for both search engines and AI assistants.

## How It Works

Crawl a site with Firecrawl to get structured markdown and metadata for every page. Use that output to analyze content quality, check technical SEO elements, and evaluate how well each page communicates with AI assistants.

## Why SEO Platforms Choose Firecrawl

### Optimize for AI discovery, not just Google

Tune your clients' content for AI assistant responses alongside traditional search rankings. Firecrawl extracts the structural and semantic signals AI crawlers rely on, so you can audit pages for both Google and the new wave of AI-powered discovery.

### Complete site intelligence at scale

Audit entire websites instead of sampling a handful of pages. Extract meta tags, header structures, internal links, and content across thousands of pages in a single crawl, and surface optimization gaps your competitors miss.

## What You Can Build

* **AI Readability Audit**: Optimize for AI comprehension
* **Content Analysis**: Structure and semantic optimization
* **Technical SEO**: Site performance and crawlability
* **Search Tracking**: Monitor search engine positions

## Add search data with Firecrawl Alexandria

A crawl shows what is on a site. SEO data providers in Firecrawl Alexandria show how it performs in search: the keywords a domain ranks for, keyword volume and difficulty, backlinks, the domains it competes with, and traffic from AI assistants. Each call returns structured data on the same API key, with no separate SEO tool accounts. Finding tools is free; each tool bills the credits listed on it.

Using the [MCP server](https://docs.firecrawl.dev/mcp-server.md) or the [CLI](https://docs.firecrawl.dev/sdks/cli.md)? Ask your agent:

```text theme={null}
Use Firecrawl Alexandria to find the domains that compete with firecrawl.dev in Google search, and list the keywords they rank for that firecrawl.dev doesn't.
```

Or find a domain's search competitors with the API:

```python Python theme={null}
result = firecrawl.scrape(
    alexandria={
        "provider": "serpstat",
        "capability": "domains/competitors",
        "options": {
            "domain": "firecrawl.dev",
            "se": "g_us",
            "size": 10,
        },
    },
)

print(result.alexandria[0].data)
```

```javascript JavaScript theme={null}
const result = await firecrawl.scrape({
  alexandria: {
    provider: "serpstat",
    capability: "domains/competitors",
    options: {
      domain: "firecrawl.dev",
      se: "g_us",
      size: 10,
    },
  },
});

console.log(result.alexandria[0].data);
```

```bash cURL theme={null}
curl https://api.firecrawl.dev/v2/scrape \
  -H "Authorization: Bearer $FIRECRAWL_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "alexandria": {
    "provider": "serpstat",
    "capability": "domains/competitors",
    "options": {
      "domain": "firecrawl.dev",
      "se": "g_us",
      "size": 10
    }
  }
}'
```

Each competitor comes back with its domain, the keywords it shares with yours, the keywords you're missing, its visibility and an estimate of its search traffic. Other providers return a domain's ranked keywords with positions, keyword volume and difficulty, backlink profiles, and how much traffic a site gets from AI assistants. Search with `sources: ["alexandria"]` or use [Find Tools](https://docs.firecrawl.dev/features/alexandria.md#find-tools) to find them, and check each tool's inputs and price before you run it.

## FAQs

> [accordion] How can I optimize my site for AI assistants?
>
> Firecrawl helps you structure content for optimal AI comprehension, extract semantic signals, and ensure your site follows best practices for AI discovery. This includes generating experimental formats like llms.txt (an emerging convention for AI crawler guidance).

> [accordion] How does Firecrawl support SEO audits?
>
> Firecrawl extracts complete site structures, meta tags, headers, internal links, and content to perform comprehensive SEO audits. Identify optimization opportunities and track improvements over time.

> [accordion] Can Firecrawl help with competitor SEO analysis?
>
> Yes. Analyze competitor site structures, keyword usage, content strategies, and technical SEO implementations. Add the keywords competitors rank for, their backlinks and their traffic from Firecrawl Alexandria SEO data providers. Understand what's working in your industry to inform your strategy.

> [accordion] How can I use Firecrawl for content gap analysis?
>
> Crawl competitor sites to identify topics they cover that you don't. Extract their content categories, blog topics, and page structures to find opportunities for new content. To find the keywords competitors rank for and you don't, use a Firecrawl Alexandria domain competitor or ranked-keywords tool.

> [accordion] Do I need accounts with SEO data providers?
>
> No. Every Firecrawl Alexandria call runs on your Firecrawl API key and credits, and [Find Tools](https://docs.firecrawl.dev/features/alexandria.md#find-tools) shows each tool's price before you run it.

> [accordion] Does Firecrawl help with technical SEO monitoring?
>
> Yes. Identify broken links, track redirect chains, extract canonical tags, and monitor meta tag implementation. Regular crawls help identify technical SEO issues across your site.

## Related Use Cases

* [AI Platforms](https://docs.firecrawl.dev/use-cases/ai-platforms.md) - Build AI-powered SEO tools
* [Competitive Intelligence](https://docs.firecrawl.dev/use-cases/competitive-intelligence.md) - Track competitor SEO
* [Content Generation](https://docs.firecrawl.dev/use-cases/content-generation.md) - Create SEO content


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
