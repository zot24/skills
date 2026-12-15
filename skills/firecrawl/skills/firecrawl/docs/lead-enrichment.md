> Source: https://docs.firecrawl.dev/use-cases/lead-enrichment.md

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

# Lead Enrichment

> Find and enrich companies with Firecrawl Alexandria, and extract leads from any website with the Search and Scrape endpoints.

Build account lists and enrich the companies in your pipeline with data providers in [Firecrawl Alexandria](https://docs.firecrawl.dev/features/alexandria.md), on the same API key you use for search and scrape. When the leads you need are on a directory or company website, extract them with the [Scrape](https://docs.firecrawl.dev/features/scrape.md) and [Search](https://docs.firecrawl.dev/features/search.md) endpoints.

## Find and enrich companies with Firecrawl Alexandria

Search for companies that match your ideal customer profile, then enrich each account from its domain. No scraping and no separate provider accounts. Finding tools is free; each tool bills the credits listed on it.

Using the [MCP server](https://docs.firecrawl.dev/mcp-server.md) or the [CLI](https://docs.firecrawl.dev/sdks/cli.md)? Ask your agent:

```text theme={null}
Use Firecrawl Alexandria to find software companies with 51 to 200 employees that work on payments, then enrich the first result from its domain.
```

### Find companies

Filter by industry, headcount, location and keywords:

```python Python theme={null}
result = firecrawl.scrape(
    alexandria={
        "provider": "blitzapi",
        "capability": "companies/search",
        "options": {
            "company": {
                "industry": {"include": ["Software Development"]},
                "keywords": {"include": ["payments"]},
                "employee_range": ["51-200"],
            },
            "max_results": 2,
        },
    },
)

print(result.alexandria[0].data)
```

```javascript JavaScript theme={null}
const result = await firecrawl.scrape({
  alexandria: {
    provider: "blitzapi",
    capability: "companies/search",
    options: {
      company: {
        industry: { include: ["Software Development"] },
        keywords: { include: ["payments"] },
        employee_range: ["51-200"],
      },
      max_results: 2,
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
    "provider": "blitzapi",
    "capability": "companies/search",
    "options": {
      "company": {
        "industry": { "include": ["Software Development"] },
        "keywords": { "include": ["payments"] },
        "employee_range": ["51-200"]
      },
      "max_results": 2
    }
  }
}'
```

Each result has the company's name, domain, industry, size, revenue range, founding year and headquarters.

### Enrich an account

Pass a domain to get the company behind it:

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

The record includes industry, headcount, funding raised, founding year, location and technologies used.

Other company data providers cover the same jobs with different coverage and prices. Search with `sources: ["alexandria"]` or use [Find Tools](https://docs.firecrawl.dev/features/alexandria.md#find-tools) to compare them, and check each tool's inputs and price before you run it.

## Extract leads from websites with Scrape and Search

Scrape business directories for leads, enrich your CRM with live company data, and automate account research. Firecrawl handles the extraction so you can focus on closing deals.

### Start with a Template

> [card] [Fire Enrich](https://github.com/firecrawl/fire-enrich)
>
> AI-powered lead enrichment and data extraction from websites

### How It Works

1. **Point Firecrawl at a source.** Pass a directory URL, company website, or list of domains to the API.
2. **Extract structured data.** Firecrawl scrapes each page and returns fields like company name, contact details, team members, and recent news.
3. **Send the data to your CRM.** Push enriched records into Salesforce, HubSpot, or any other tool through the API or a Zapier integration.

### Why Sales Teams Choose Firecrawl

#### Extract leads from any directory

Point Firecrawl at a business directory, trade association, or conference attendee list. You get back structured records with company details and contact information, ready to import into your CRM.

#### Keep CRM data fresh automatically

Firecrawl pulls information directly from live company websites instead of a static database. Your team always sees the latest company news, team changes, and growth signals.

#### Qualify leads before they reach your CRM

Pair Firecrawl with a decision model like [Jev](https://docs.firecrawl.dev/developer-guides/llm-sdks-and-frameworks/jev.md#qualify-leads) to check whether each company fits your market, sending clear matches to your CRM and uncertain ones to a person for review.

### Lead Sources

Pull leads from two kinds of sources, depending on what you already have to work with.

#### Business Directories

Use a directory URL when you need a list of companies in a market or industry.

* Industry-specific directories
* Chamber of commerce listings
* Trade association members
* Conference attendee lists

#### Company Websites

Use a company URL when you already know the account and want deeper context for outreach.

* About pages and team sections
* Press releases and news
* Job postings for growth signals
* Customer case studies

## Customer Stories

> [card]
>
> **Zapier**
>
> Discover how Zapier uses Firecrawl to empower customers with custom knowledge in their chatbots.
>
> [Open](https://www.firecrawl.dev/blog/how-zapier-uses-firecrawl-to-power-chatbots)

> [card]
>
> **Cargo**
>
> See how Cargo uses Firecrawl to instantly analyze webpage content and power Go-To-Market workflows.
>
> [Open](https://www.firecrawl.dev/blog/how-cargo-empowers-gtm-teams-with-firecrawl)

## FAQs

> [accordion] How does Firecrawl enhance lead enrichment processes?
>
> Firecrawl Alexandria returns company records from data providers, such as industry, headcount, funding and technologies used, from a domain or a set of filters. For everything else, Firecrawl automatically extracts company information, contact details, product offerings, and recent news from prospect websites. This enriches your CRM with accurate, up-to-date information for better sales outreach.

> [accordion] When should I use Firecrawl Alexandria instead of scraping?
>
> Use Firecrawl Alexandria when a data provider already holds the record you need, such as a company's industry, size or funding. You get structured fields without writing a schema or crawling a site. Scrape and Search when the information only lives on a website, such as a directory listing, a team page or recent news.

> [accordion] Do I need accounts with the data providers?
>
> No. Every Firecrawl Alexandria call runs on your Firecrawl API key and credits. Some providers need an org admin to accept their terms first; the response includes a link to do that.

> [accordion] How much does company enrichment cost?
>
> Finding tools is free. Each tool bills the credits listed on it, and some bill per returned record, so an empty result costs nothing. Use [Find Tools](https://docs.firecrawl.dev/features/alexandria.md#find-tools) to compare prices before you run a tool.

> [accordion] Can Firecrawl find contact information from websites?
>
> Yes! Firecrawl extracts publicly available contact information including emails and phone numbers from company websites, team pages, and contact sections.

> [accordion] How accurate is the lead data from Firecrawl?
>
> Scrape and Search read live websites, so you get the page as it is when you call it. Firecrawl Alexandria returns each provider's own record, and providers differ in coverage, so compare a few on your target accounts before you pick one.

> [accordion] Can I integrate Firecrawl with my CRM?
>
> Yes. Use our API or Zapier integration to automatically enrich leads in Salesforce, HubSpot, Pipedrive, and other CRMs. Keep your lead data fresh without manual research.

> [accordion] How does Firecrawl help with account-based marketing?
>
> Extract detailed company information, recent updates, and trigger events from target account websites. This intelligence helps personalize outreach and identify the perfect timing for engagement.

## Related Use Cases

* [AI Platforms](https://docs.firecrawl.dev/use-cases/ai-platforms.md) - Build AI sales assistants
* [Competitive Intelligence](https://docs.firecrawl.dev/use-cases/competitive-intelligence.md) - Track competitors
* [Investment & Finance](https://docs.firecrawl.dev/use-cases/investment-finance.md) - Investment opportunities


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
