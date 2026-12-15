> Source: https://docs.firecrawl.dev/developer-guides/mcp-setup-guides/claude-ai.md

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

# Use Firecrawl MCP in Claude

> Add Firecrawl to Claude.ai with the native connector

Add Firecrawl to Claude.ai with the native Firecrawl connector. You do not need to add a custom connector or paste a server URL.

> [!NOTE]
>
> Looking for Claude Code setup? See the [Claude Code guide](https://docs.firecrawl.dev/quickstarts/claude-code.md) instead.

## Add to Claude

> [card] [Add to Claude](https://claude.ai/directory/connectors/firecrawl)
>
> Open the Firecrawl connector in Claude.ai and connect it.

1. Open the [Firecrawl connector in Claude.ai](https://claude.ai/directory/connectors/firecrawl).
2. Connect Firecrawl. When Claude opens Firecrawl in your browser, sign in, choose a team, and approve access.
3. In a conversation, open the **+** menu, go to **Connectors**, and enable Firecrawl.

On Team or Enterprise plans, an organization Owner may need to allow the connector before members can connect.

Requests through this connector use the credits and plan of the team you selected during sign-in. Review or revoke the connection anytime from [MCP settings](https://www.firecrawl.dev/app/settings?tab=mcp).

## Try

With Firecrawl enabled, try:

```text theme={null}
Search the web for the latest Firecrawl release notes and summarize the sources.
```

```text theme={null}
Scrape firecrawl.dev and tell me what it does
```

Your connector can also call [Firecrawl Alexandria](https://docs.firecrawl.dev/features/alexandria.md) data providers, such as SEC filings and company data:

```text theme={null}
Find an Alexandria tool for SEC filings, then summarize the risk factors in Apple's latest 10-K, with a link to the filing.
```

## More

See [For Humans](https://docs.firecrawl.dev/mcp-server/oauth.md) for sign-in setup in other clients, or [For Agents](https://docs.firecrawl.dev/mcp-server/keyless.md) to start keyless.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
