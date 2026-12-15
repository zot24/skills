> Source: https://docs.firecrawl.dev/partner-credits.md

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

# Partner Credits

> How promotional credits from a Firecrawl partner platform work

## Overview

Some platforms that integrate Firecrawl include promotional credits for their users. Not every partner integration does: accounts created through a platform carry no free credits unless Firecrawl has verified that platform or has a signed agreement with it. See [Credits for provisioned accounts](https://docs.firecrawl.dev/firecrawl-for-platforms.md#credits-for-provisioned-accounts).

## Terms

Each partner offer sets its own amount and expiry. The partner's integration page in these docs, or the partner itself, has the terms for that offer.

Promotional credits work like any other Firecrawl credits and can be used with every endpoint. See [Billing](https://docs.firecrawl.dev/billing.md#credits) for how credits are consumed per endpoint.

Unless the offer says otherwise, an account with promotional credits stays on the Free plan, with its [rate limits](https://docs.firecrawl.dev/rate-limits.md) and concurrency. The offer does not include a paid plan.

## Need More?

You can upgrade your Firecrawl account at any time, separately from the partner offer:

* Visit the [Firecrawl pricing page](https://www.firecrawl.dev/pricing) to compare plans
* Upgrade directly from your [dashboard](https://www.firecrawl.dev/app)
* See [Billing](https://docs.firecrawl.dev/billing.md#plans) for details on available plans and [Pay-as-you-go](https://docs.firecrawl.dev/billing.md#pay-as-you-go)

Promotional credits stay available alongside your plan's monthly credits until they expire.

## FAQs

> [accordion] Can I receive partner credits more than once?
>
> No. An offer is applied once, when the partner first sets up your Firecrawl team. Connecting the same partner again does not re-apply it.

> [accordion] I'm a platform maintainer - how do I become a partner?
>
> If you'd like to offer Firecrawl to your users, set up Firecrawl for Platforms yourself in the [Firecrawl dashboard](https://www.firecrawl.dev/app/partner-api). The [Firecrawl for Platforms page](https://www.firecrawl.dev/firecrawl-for-platforms) explains the two integration types and the [reference](https://docs.firecrawl.dev/firecrawl-for-platforms.md) covers the endpoints. Promotional credits for your users are a separate offer: email [partnerships@firecrawl.dev](mailto:partnerships@firecrawl.dev) to discuss one.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
