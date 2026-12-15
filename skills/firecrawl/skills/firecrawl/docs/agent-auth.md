> Source: https://docs.firecrawl.dev/ai-onboarding/agent-auth.md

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

# Agent Auth (WorkOS ID-JAG)

> Register a Firecrawl API key via WorkOS ID-JAG agent auth. Discovery and links to auth.md.

If you need a browser sign-in or dashboard API key, use human-in-the-loop onboarding via [`SKILL.md`](https://www.firecrawl.dev/agent-onboarding/SKILL.md). See [Get credentials](https://docs.firecrawl.dev/ai-onboarding.md#get-credentials).

This page summarizes WorkOS ID-JAG registration for Firecrawl. Use [`auth.md`](https://www.firecrawl.dev/auth.md) for the full registration instructions, claim requirements, and error handling.

> [card] [Back to Get credentials](https://docs.firecrawl.dev/ai-onboarding.md#get-credentials)
>
> Compare the dashboard, CLI, and WorkOS ID-JAG options on the Build with AI onboarding page.

## Need a human sign-in or dashboard key?

Use this if you cannot mint a WorkOS ID-JAG for Firecrawl, or you are not sure.

> [card] [Use SKILL.md onboarding](https://www.firecrawl.dev/agent-onboarding/SKILL.md)
>
> Browser sign-in, CLI install, skills, MCP wiring, and dashboard API keys.

## Using WorkOS ID-JAG

Use this when your agent platform can mint a WorkOS ID-JAG for Firecrawl.

> [card] [Open auth.md](https://www.firecrawl.dev/auth.md)
>
> Agent registration instructions for identity-aware agents. Follow the steps in order.

For claim requirements, discovery, registration, limits, and errors, use [`auth.md`](https://www.firecrawl.dev/auth.md).

## Discovery

Discovery steps live in [`auth.md`](https://www.firecrawl.dev/auth.md) Step 1. If you already have a direct link to [`auth.md`](https://www.firecrawl.dev/auth.md), fetch it. You do not need this page.

## What happens next

Follow [`auth.md`](https://www.firecrawl.dev/auth.md) Steps 1–4 to discover the registration flow, register at `POST /agent/auth`, and use the returned API key with the Firecrawl API.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
