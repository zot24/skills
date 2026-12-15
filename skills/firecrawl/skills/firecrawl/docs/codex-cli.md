> Source: https://docs.firecrawl.dev/quickstarts/codex-cli.md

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

# MCP Web Search & Scrape in Codex CLI

> Add Firecrawl web scraping and search to OpenAI Codex CLI

Connect [OpenAI Codex CLI](https://github.com/openai/codex) to Firecrawl through the hosted OAuth MCP server, so Codex can search, scrape, and interact with the web.

> [!TIP]
>
> Using the Codex app? [Install the Firecrawl plugin](https://docs.firecrawl.dev/integrations/chatgpt-codex.md) directly from the plugin directory. The steps below are for manual CLI setup.

## Quick setup

### 1. Add Firecrawl

```bash theme={null}
codex mcp add firecrawl --url https://mcp.firecrawl.dev/v2/mcp-oauth
```

The URL is a client configuration value, not a page to open directly in a browser. Codex detects that the server uses OAuth and opens the Firecrawl sign-in flow, where you choose a team and approve the connection. If the sign-in doesn't start or you close it, run:

```bash theme={null}
codex mcp login firecrawl
```

### 2. Start Codex and verify

```bash theme={null}
codex
```

Enter `/mcp` and confirm that `firecrawl` is connected. If you changed an existing Firecrawl connection, start a new Codex session before retrying.

Try:

```text theme={null}
Search the web for the latest Next.js App Router release notes and summarize the sources.
```

```text theme={null}
Scrape https://docs.firecrawl.dev and list the top-level sections.
```

## Other connection modes

* [Try keyless MCP](https://docs.firecrawl.dev/mcp-server/keyless.md#try-keyless) for Search, Scrape, and Parse without an account or key.
* [Configure an API key](https://docs.firecrawl.dev/mcp-server/keyless.md#add-an-api-key) with `bearer_token_env_var` for unattended use. Keep the secret outside agent chat and source control.
* [Run MCP locally](https://docs.firecrawl.dev/mcp-server/local) only when you need a local process or a self-hosted Firecrawl API. The local package requires Node.js 22 or newer.

## Optional: literature research

For paper and literature work, the research-index skill routes those queries to the `firecrawl_research_*` tools and the [Research Index](https://docs.firecrawl.dev/features/research.md) instead of general web search:

```bash theme={null}
npx skills add firecrawl/skills@firecrawl-research-index
```

## Troubleshooting

* **Codex does not see the tools:** run `codex mcp list`, confirm that only one `firecrawl` entry exists, and restart Codex.
* **OAuth returns `401`:** run `codex mcp login firecrawl` and complete sign-in. A bare request to the OAuth server is expected to return `401` before authentication.
* **An API-key connection returns `401`:** replace the key in the environment that starts Codex, then start a new session.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
