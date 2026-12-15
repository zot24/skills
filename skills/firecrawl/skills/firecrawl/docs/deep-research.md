> Source: https://docs.firecrawl.dev/use-cases/deep-research.md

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

# Deep Research

> Build research agents on papers, clinical trials and official records from Firecrawl Alexandria, and on the open web with the Search and Scrape endpoints.

Build research agents that answer from sources of record with [Firecrawl Alexandria](https://docs.firecrawl.dev/features/alexandria.md): research papers, clinical trials, laws and other official records, with identifiers and links back to the source. When the answer is on the open web, search, scrape full-page content and synthesize findings with an LLM using the [Search](https://docs.firecrawl.dev/features/search.md) and [Scrape](https://docs.firecrawl.dev/features/scrape.md) endpoints.

## Research sources of record with Firecrawl Alexandria

Firecrawl Alexandria gives your agent sources of record: Firecrawl's Research Index and Government Index, and providers such as PubMed, Semantic Scholar, arXiv and clinical trial registries. Your agent gets structured records with identifiers and links back to the source. Finding tools is free; each tool bills the credits listed on it.

Using the [MCP server](https://docs.firecrawl.dev/mcp-server.md) or the [CLI](https://docs.firecrawl.dev/sdks/cli.md)? Ask your agent:

```text theme={null}
Use Firecrawl Alexandria to find peer-reviewed studies on whether intermittent fasting improves insulin sensitivity, then summarize what they found with links to each paper.
```

Or gather evidence for a research question with the API. This tool searches several scholarly sources at once and merges the results:

```python Python theme={null}
result = firecrawl.scrape(
    alexandria={
        "provider": "firecrawl",
        "capability": "research/consensus",
        "options": {
            "query": "Does intermittent fasting improve insulin sensitivity?",
            "limit": 5,
            "peer_reviewed_only": True,
        },
    },
)

print(result.alexandria[0].data)
```

```javascript JavaScript theme={null}
const result = await firecrawl.scrape({
  alexandria: {
    provider: "firecrawl",
    capability: "research/consensus",
    options: {
      query: "Does intermittent fasting improve insulin sensitivity?",
      limit: 5,
      peer_reviewed_only: true,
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
    "provider": "firecrawl",
    "capability": "research/consensus",
    "options": {
      "query": "Does intermittent fasting improve insulin sensitivity?",
      "limit": 5,
      "peer_reviewed_only": true
    }
  }
}'
```

Each paper comes back with its title, authors, year, venue, identifiers such as DOI and PMID, study type, citation count, whether it is peer reviewed or retracted, an open-access link when there is one, and the sources that returned it. Feed these records into your agent's analyze step, alongside any web results.

To find more sources, search with `sources: ["web", "alexandria"]`: you get web results and matching Alexandria tools in one call. See [Firecrawl Alexandria](https://docs.firecrawl.dev/features/alexandria.md) and the [Research Index](https://docs.firecrawl.dev/features/research.md).

## Research the web with Search and Scrape

Build automated research agents that search the web, scrape full-page content, and synthesize findings with an LLM. Firecrawl handles source discovery and content extraction so you can focus on analysis, not parsing HTML.

> [!NOTE]
>
> This is the current recommended workflow for deep research on the web, built from Firecrawl Search and Scrape. For autonomous multi-step research, use [Agent](https://docs.firecrawl.dev/features/agent.md). The legacy `/v1/deep-research` endpoint is deprecated and shutting down (removed for free plans on December 10, 2026; permanent removal on December 17, 2026, 15:00 UTC, returning `410 Gone`); see the [Deep Research migration guide](https://docs.firecrawl.dev/migrating-from-deep-research).

### Start with a Template

> [card] [Fireplexity](https://github.com/firecrawl/fireplexity)
>
> Blazing-fast AI search with real-time citations

> [card] [Firesearch](https://github.com/firecrawl/firesearch)
>
> Deep research agent with LangGraph and answer validation

> [card] [Open Researcher](https://github.com/firecrawl/open-researcher)
>
> Visual AI research assistant for comprehensive analysis

> [!NOTE]
>
> **Choose from multiple research templates.** Clone, configure your API key, and start researching.

### How It Works

Build powerful research tools that transform scattered web data into comprehensive insights. The core pattern is a **search → scrape → analyze → repeat** loop: use Firecrawl's search API to discover relevant sources, scrape each source for full content, then feed the results into an LLM to synthesize findings and identify follow-up queries.

**1. Search for sources**

Use the `/search` endpoint to find relevant pages for your research topic.

```python Python theme={null}
from firecrawl import Firecrawl

firecrawl = Firecrawl(api_key="fc-YOUR-API-KEY")

results = firecrawl.search(
    "recent advances in quantum computing",
    limit=5,
    scrape_options={"formats": ["markdown", "links"]}
)
```

```js Node.js theme={null}
import { Firecrawl } from 'firecrawl';

const firecrawl = new Firecrawl({ apiKey: "fc-YOUR-API-KEY" });

const results = await firecrawl.search(
  'recent advances in quantum computing',
  { limit: 5, scrapeOptions: { formats: ['markdown', 'links'] } }
);
```

**2. Process scraped results**

Because Step 1 passed `scrape_options` / `scrapeOptions`, each entry in `results.web` already includes scraped markdown and metadata for your LLM to analyze (or scrape additional discovered links as needed).

```python Python theme={null}
for doc in results.web or []:
    source_url = doc.metadata.source_url if doc.metadata else None
    # Feed doc.markdown and source_url into your LLM for analysis
```

```js Node.js theme={null}
for (const doc of results.web ?? []) {
  const sourceUrl = 'url' in doc ? doc.url : doc.metadata?.sourceURL;
  // Feed doc.markdown and sourceUrl into your LLM for analysis
}
```

**3. Analyze and iterate**

Use an LLM to synthesize findings, identify gaps, and generate follow-up queries. Repeat the loop until your research question is fully answered.

### Why Researchers Choose Firecrawl

#### Accelerate Research from Weeks to Hours

Build automated research systems that discover, read, and synthesize information from across the web. Create tools that deliver comprehensive reports with full citations, eliminating manual searching through hundreds of sources.

#### Ensure Research Completeness

Reduce the risk of missing critical information. Build systems that follow citation chains, discover related sources, and surface insights that traditional search methods miss.

### Research Tool Capabilities

* **Iterative Exploration**: Build tools that automatically discover related topics and sources
* **Multi-Source Synthesis**: Combine information from hundreds of websites
* **Citation Preservation**: Maintain full source attribution in your research outputs
* **Intelligent Summarization**: Extract key findings and insights for analysis
* **Trend Detection**: Identify patterns across multiple sources

## FAQs

> [accordion] How can I build research tools with Firecrawl?
>
> Use Firecrawl's crawl and search APIs to build iterative research systems. Start with search results, extract content from relevant pages, follow citation links, and aggregate findings. Combine with LLMs to synthesize comprehensive research reports.

> [accordion] Can Firecrawl handle academic and scientific websites?
>
> Yes. Firecrawl can extract data from open-access research papers, academic websites, and publicly available scientific publications. It preserves formatting, citations, and technical content critical for research work. To search papers directly, use the [Research Index](https://docs.firecrawl.dev/features/research.md) or Firecrawl Alexandria providers such as PubMed and Semantic Scholar.

> [accordion] How do I ensure research data accuracy?
>
> Firecrawl maintains source attribution and extracts content exactly as presented on websites. All data includes source URLs and available page metadata, ensuring full traceability for research purposes. Firecrawl Alexandria paper results also carry identifiers such as DOI and PMID, and flag papers that are retracted or not peer reviewed.

> [accordion] Which sources of record can my research agent use?
>
> Through Firecrawl Alexandria, your agent can search Firecrawl's Research Index and Government Index, PubMed, Semantic Scholar, arXiv and clinical trial registries, among others. Search with `sources: ["alexandria"]` or use [Find Tools](https://docs.firecrawl.dev/features/alexandria.md#find-tools) to see what covers your topic, and check each tool's price before you run it.

> [accordion] Can I use Firecrawl for longitudinal studies?
>
> Yes. Set up scheduled crawls to track how information changes over time. This is perfect for monitoring trends, policy changes, or any research requiring temporal data analysis.

> [accordion] How does Firecrawl handle large-scale research projects?
>
> Our crawling infrastructure scales to handle thousands of sources simultaneously. Whether you're analyzing entire industries or tracking global trends, Firecrawl provides the data pipeline you need.

## Related Use Cases

* [AI Platforms](https://docs.firecrawl.dev/use-cases/ai-platforms.md) - Build AI research assistants
* [Content Generation](https://docs.firecrawl.dev/use-cases/content-generation.md) - Research-based content
* [Competitive Intelligence](https://docs.firecrawl.dev/use-cases/competitive-intelligence.md) - Market research


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
