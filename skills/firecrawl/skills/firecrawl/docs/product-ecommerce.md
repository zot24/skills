> Source: https://docs.firecrawl.dev/use-cases/product-ecommerce.md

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

# Product & E-commerce

> Compare product prices across retailers with Firecrawl Alexandria, and extract catalog, pricing and inventory data from any store with the Scrape and Crawl endpoints.

Compare a product's price across retailers with [Firecrawl Alexandria](https://docs.firecrawl.dev/features/alexandria.md), on the same API key you use for search and scrape. To pull catalogs, variants and stock levels from specific stores, extract them with the [Scrape](https://docs.firecrawl.dev/features/scrape.md) and [Crawl](https://docs.firecrawl.dev/features/crawl.md) endpoints.

## Compare prices across retailers with Firecrawl Alexandria

Search for a product and get its current price at each retailer that sells it, in one call. No scraping and no per-store setup. Finding tools is free; each tool bills the credits listed on it.

Using the [MCP server](https://docs.firecrawl.dev/mcp-server.md) or the [CLI](https://docs.firecrawl.dev/sdks/cli.md)? Ask your agent:

```text theme={null}
Use Firecrawl Alexandria to compare prices for noise cancelling headphones under $300 across retailers, and list the ones on sale.
```

### Search products across stores

```python Python theme={null}
result = firecrawl.scrape(
    alexandria={
        "provider": "firecrawl-shopping",
        "capability": "products/search",
        "options": {
            "query": "noise cancelling headphones",
            "country": "us",
            "max_price": 300,
        },
    },
)

print(result.alexandria[0].data)
```

```javascript JavaScript theme={null}
const result = await firecrawl.scrape({
  alexandria: {
    provider: "firecrawl-shopping",
    capability: "products/search",
    options: {
      query: "noise cancelling headphones",
      country: "us",
      max_price: 300,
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
    "provider": "firecrawl-shopping",
    "capability": "products/search",
    "options": {
      "query": "noise cancelling headphones",
      "country": "us",
      "max_price": 300
    }
  }
}'
```

Each result has the product title, the retailer, the current price, the previous price when the item is discounted, the rating and review count, and delivery details. Filter with `min_price`, `max_price`, `on_sale` and `free_shipping`, and sort the results with `sort`.

Run the same search on a schedule to track how prices move. Other retail providers in Firecrawl Alexandria cover specific stores and deal listings; search with `sources: ["alexandria"]` or use [Find Tools](https://docs.firecrawl.dev/features/alexandria.md#find-tools) to find them.

## Extract product data from any store with Scrape and Crawl

Turn any e-commerce website into structured product data. Firecrawl extracts pricing, inventory, and catalog information so you can monitor competitors, track stock levels, and migrate products between platforms.

### Start with a Template

> [card] [Firecrawl Migrator](https://github.com/firecrawl/firecrawl-migrator)
>
> Migrate product catalogs and e-commerce data between platforms

### What You Can Extract

* **Product Data**: Title, SKU, specs, descriptions, categories
* **Pricing**: Current price, discounts, shipping, tax
* **Inventory**: Stock levels, availability, lead times
* **Reviews**: Ratings, customer feedback, Q\&A sections

### Use Cases in Action

> [card]
>
> **Price Monitoring**
>
> Track competitor pricing across multiple e-commerce sites, receive alerts on price changes, and optimize your pricing strategy based on real-time market data.

> [card]
>
> **Catalog Migration**
>
> Seamlessly migrate thousands of products between e-commerce platforms, preserving all product data, variants, images, and metadata.

## FAQs

> [accordion] How can I track competitor pricing changes?
>
> To compare a product across retailers, run a Firecrawl Alexandria price search on a schedule and store each result. To watch prices on specific competitor sites, build a monitoring system using Firecrawl's API to extract prices at regular intervals. Compare extracted data over time to identify pricing trends, promotions, and competitive positioning.

> [accordion] When should I use Firecrawl Alexandria instead of scraping a store?
>
> Use Firecrawl Alexandria when you want one product's price across many retailers in a single call. Scrape or crawl when you need data from a specific store, such as its full catalog, product variants, stock levels or reviews.

> [accordion] How much does a price search cost?
>
> Finding tools is free. Each tool bills the credits listed on it, and [Find Tools](https://docs.firecrawl.dev/features/alexandria.md#find-tools) shows the price before you run it. Every call runs on your Firecrawl API key; you don't need a separate account with a shopping data provider.

> [accordion] Can I extract product variants (size, color, etc.)?
>
> Yes, Firecrawl can extract all product variants including size, color, and other options. Structure the data with custom schemas to capture all variant information.

> [accordion] How do I handle dynamic pricing or user-specific prices?
>
> For dynamic pricing, you can use Firecrawl's JavaScript rendering to capture prices after they load. For user-specific pricing, configure authentication headers in your requests.

> [accordion] Can I extract data from different e-commerce platforms?
>
> Yes. Firecrawl can extract data from any publicly accessible e-commerce website. Users successfully extract from Shopify, WooCommerce, Magento, BigCommerce, and custom-built stores.

> [accordion] Can Firecrawl handle pagination and infinite scroll?
>
> Yes. Firecrawl can navigate through paginated product listings and handle infinite scroll mechanisms to extract complete product catalogs, ensuring no products are missed during extraction.

## Related Use Cases

* [Lead Enrichment](https://docs.firecrawl.dev/use-cases/lead-enrichment.md) - Enrich B2B e-commerce leads
* [Competitive Intelligence](https://docs.firecrawl.dev/use-cases/competitive-intelligence.md) - Track competitor strategies
* [Data Migration](https://docs.firecrawl.dev/use-cases/data-migration.md) - Migrate between platforms


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
