> Source: https://docs.firecrawl.dev/use-cases/investment-finance.md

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

# Investment & Finance

> Read SEC filings and company data with Firecrawl Alexandria, and track financial signals across the web with the Search and Scrape endpoints.

Read public company filings and company data from providers in [Firecrawl Alexandria](https://docs.firecrawl.dev/features/alexandria.md), from the source and with a link back to it, on the same API key you use for search and scrape. For signals that only live on the web, such as news, job postings and website changes, extract them with the [Search](https://docs.firecrawl.dev/features/search.md) and [Scrape](https://docs.firecrawl.dev/features/scrape.md) endpoints.

## Read filings and company data with Firecrawl Alexandria

Pull sections of a company's annual or quarterly report straight from SEC EDGAR, such as Risk Factors or Management's Discussion and Analysis. No scraping and no PDF parsing. Finding tools is free; each tool bills the credits listed on it.

Using the [MCP server](https://docs.firecrawl.dev/mcp-server.md) or the [CLI](https://docs.firecrawl.dev/sdks/cli.md)? Ask your agent:

```text theme={null}
Use Firecrawl Alexandria to get the Risk Factors section of Apple's latest 10-K from SEC filings and summarize the main risks, with a link to the filing.
```

### Get sections of a 10-K or 10-Q

```python Python theme={null}
result = firecrawl.scrape(
    alexandria={
        "provider": "sec-gov",
        "capability": "filings/sections",
        "options": {
            "ticker": "AAPL",
            "items": ["1A", "7"],
        },
    },
)

print(result.alexandria[0].data)
```

```javascript JavaScript theme={null}
const result = await firecrawl.scrape({
  alexandria: {
    provider: "sec-gov",
    capability: "filings/sections",
    options: {
      ticker: "AAPL",
      items: ["1A", "7"],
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
    "provider": "sec-gov",
    "capability": "filings/sections",
    "options": {
      "ticker": "AAPL",
      "items": ["1A", "7"]
    }
  }
}'
```

The response names the company and the filing, links to the source document, and returns each requested item as plain text. It defaults to the latest 10-K; pass `form: "10-Q"` for the latest quarterly report.

Alexandria also has providers for other filings, financial statements, economic data and company metrics such as headcount and funding. Search with `sources: ["alexandria"]` or use [Find Tools](https://docs.firecrawl.dev/features/alexandria.md#find-tools) to find them, and check each tool's inputs and price before you run it.

## Track web signals with Search and Scrape

Turn public web data into structured financial signals. Firecrawl scrapes company websites, news sites, job boards, and regulatory filings, then returns clean JSON you can feed directly into due diligence workflows, earnings prep, or ongoing portfolio surveillance.

### Start with a Template

> [card] [Firecrawl Observer](https://github.com/firecrawl/firecrawl-observer)
>
> Monitor portfolio companies for material changes and trigger events

### What You Can Track

* **Company Metrics**: growth indicators, team changes, product launches, funding rounds
* **Market Signals**: industry trends, competitor moves, sentiment shifts, regulatory changes
* **Risk Indicators**: leadership changes, legal issues, regulatory mentions, customer complaints
* **Financial Data**: pricing updates, revenue signals, partnership announcements
* **Alternative Data**: job postings, web traffic, social signals, news mentions

## Customer Stories

> [card]
>
> **Athena Intelligence**
>
> Discover how Athena Intelligence leverages Firecrawl to fuel its AI-native analytics platform for enterprise analysts.
>
> [Open](https://www.firecrawl.dev/blog/how-athena-intelligence-empowers-analysts-with-firecrawl)

> [card]
>
> **Cargo**
>
> See how Cargo uses Firecrawl to analyze market data and power revenue intelligence workflows.
>
> [Open](https://www.firecrawl.dev/blog/how-cargo-empowers-gtm-teams-with-firecrawl)

## FAQs

> [accordion] Can I track private companies?
>
> Yes. Firecrawl Alexandria company data providers return metrics such as headcount and funding for private companies. You can also monitor publicly available information from company websites, news mentions, job postings, and social media presence.

> [accordion] How real-time is the data?
>
> Firecrawl extracts data on every call, so you always get the live page. Firecrawl Alexandria filing results include the filing date and a link to the source document, so you can see how recent each record is. Schedule your own monitoring at intervals that match your strategy, from minute-by-minute for critical events to daily for routine tracking.

> [accordion] What alternative data sources can I monitor?
>
> Any public web source, including company websites, news sites, job boards, review sites, forums, social media, government filings, and open-access industry data.

> [accordion] How can I track ESG and sustainability signals?
>
> Extract data from ESG reports, sustainability pages, news coverage of environmental initiatives, and regulatory filings. Re-run extractions on a schedule to flag shifts in sustainability commitments or ESG-related developments.

> [accordion] Can Firecrawl help with earnings call preparation?
>
> Yes. Pull the latest 10-Q or 10-K sections, such as Management's Discussion and Analysis, from Firecrawl Alexandria. Then extract recent company updates, product launches, executive changes, and industry trends ahead of the call, and combine them with competitor data to anticipate questions and identify key discussion points.

> [accordion] Which SEC filings can I read with Firecrawl Alexandria?
>
> Read the item sections of a company's 10-K or 10-Q as plain text, such as Business, Risk Factors and MD\&A. You can also list a company's EDGAR filings by form type, including 8-K, S-1, 13F-HR and Form 4, each with links to the documents. Look up a company by ticker, name or CIK.

> [accordion] How much do filing lookups cost?
>
> Finding tools is free. Each tool bills the credits listed on it, and [Find Tools](https://docs.firecrawl.dev/features/alexandria.md#find-tools) shows the price before you run it. You don't need an SEC or data provider account; every call runs on your Firecrawl API key.

## Related Use Cases

* [Competitive Intelligence](https://docs.firecrawl.dev/use-cases/competitive-intelligence.md) - Track market competitors
* [Deep Research](https://docs.firecrawl.dev/use-cases/deep-research.md) - Comprehensive market analysis
* [Lead Enrichment](https://docs.firecrawl.dev/use-cases/lead-enrichment.md) - B2B investment opportunities


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
