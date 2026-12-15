> Source: https://docs.firecrawl.dev/use-cases/competitive-intelligence.md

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

# Competitive Intelligence

> Monitor competitor websites with the Scrape and Crawl endpoints, and add company data such as headcount, funding and technologies from Firecrawl Alexandria.

Business intelligence teams use Firecrawl to monitor competitors and get alerts on strategic changes. Scrape and crawl competitor websites to see what changed, and add company data from [Firecrawl Alexandria](https://docs.firecrawl.dev/features/alexandria.md) to see how each competitor is growing.

## Start with a Template

> [card] [Firecrawl Observer](https://github.com/firecrawl/firecrawl-observer)
>
> Real-time website monitoring with intelligent alerts

> [card] [Fireplexity](https://github.com/firecrawl/fireplexity)
>
> Research and analyze competitor strategies with AI

> [!NOTE]
>
> **Choose from monitoring and research templates.** Track competitors and analyze their strategies.

## How It Works

Set up a pipeline that scrapes competitor sites on a schedule, extracts the data you care about, and alerts your team when something changes.

**1. Scrape competitor pages**

Crawl or scrape competitor websites with Firecrawl to get clean, structured content from product pages, pricing tables, and blog posts.

**2. Extract key data points**

Pull out specific fields like pricing tiers, feature lists, job openings, or partnership announcements using structured extraction.

**3. Compare over time**

Store each extraction and diff it against previous snapshots to pinpoint what changed and when.

**4. Alert on meaningful changes**

Trigger notifications when you detect important updates such as a new product launch, a pricing shift, or a change in positioning.

## What You Can Track

* **Products**: New launches, features, specs, pricing, documentation
* **Marketing**: Messaging changes, campaigns, case studies, testimonials
* **Business**: Job postings, partnerships, funding, press releases
* **Strategy**: Positioning, target markets, pricing approaches, go-to-market
* **Technical**: API changes, integrations, technology stack updates

## Add company data with Firecrawl Alexandria

Website changes show what a competitor says. Company data from Firecrawl Alexandria providers adds how the company is growing: headcount, funding, the technologies it uses, and its open roles. No scraping; each call returns a structured record. Finding tools is free; each tool bills the credits listed on it.

Using the [MCP server](https://docs.firecrawl.dev/mcp-server.md) or the [CLI](https://docs.firecrawl.dev/sdks/cli.md)? Ask your agent:

```text theme={null}
Use Firecrawl Alexandria to compare headcount, funding raised and technologies for stripe.com and adyen.com.
```

Or enrich a competitor from its domain with the API:

```python Python theme={null}
result = firecrawl.scrape(
    alexandria={
        "provider": "hunter",
        "capability": "companies/enrich",
        "options": {"domain": "stripe.com"},
    },
)

print(result.alexandria[0].data)
```

```javascript JavaScript theme={null}
const result = await firecrawl.scrape({
  alexandria: {
    provider: "hunter",
    capability: "companies/enrich",
    options: { domain: "stripe.com" },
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
    "provider": "hunter",
    "capability": "companies/enrich",
    "options": { "domain": "stripe.com" }
  }
}'
```

The record includes industry, headcount, funding raised, founding year, location and technologies used. Store it alongside your website snapshots and compare over time. Other providers list a company's open roles, its web traffic and the domains it competes with in search; search with `sources: ["alexandria"]` or use [Find Tools](https://docs.firecrawl.dev/features/alexandria.md#find-tools) to find them.

## FAQs

> [accordion] How quickly can I detect changes?
>
> Firecrawl extracts current page content whenever called. Build your own monitoring system to check competitors at intervals that match your needs - from hourly for critical updates to daily for routine tracking.

> [accordion] Can I monitor competitors in different regions?
>
> Yes, Firecrawl can access region-specific content. You can monitor different versions of competitor sites across multiple countries and languages.

> [accordion] How do I avoid false positive alerts?
>
> When building your monitoring system, implement filters to ignore minor changes like timestamps or dynamic content. Compare extracted data over time and use your own logic to determine what constitutes a meaningful change.

> [accordion] Can I track a competitor's hiring, funding or tech stack without scraping?
>
> Yes. Firecrawl Alexandria company data providers return headcount, funding and the technologies a company uses from its domain, and job providers list its open roles. Run them on a schedule next to your website monitoring.

> [accordion] Can I track competitor social media and PR activity?
>
> Yes. Extract data from competitor press releases, blog posts, and public social media pages. Build systems to analyze announcement patterns, messaging changes, and campaign launches over time.

> [accordion] How do I organize intelligence across multiple competitors?
>
> Extract data from multiple competitor sites using Firecrawl's APIs. Build your own system to organize and compare this data - many users create databases with competitor profiles and custom dashboards for analysis.

## Related Use Cases

* [Product & E-commerce](https://docs.firecrawl.dev/use-cases/product-ecommerce.md) - Track competitor products
* [Investment & Finance](https://docs.firecrawl.dev/use-cases/investment-finance.md) - Market intelligence
* [SEO Platforms](https://docs.firecrawl.dev/use-cases/seo-platforms.md) - search competitor tracking


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
