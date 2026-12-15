> Source: https://docs.firecrawl.dev/quickstarts/antigravity.md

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

# MCP Web Search & Scrape in Antigravity

> Install the Firecrawl plugin from the Antigravity Marketplace to add web search, scraping, and Firecrawl Alexandria to Google Antigravity.

Connect Firecrawl to [Google Antigravity](https://antigravity.google/) through the hosted MCP server, then sign in with your Firecrawl account.

Firecrawl is a partner plugin in the [Antigravity Marketplace](https://antigravity.google/docs/marketplace). The plugin works in the Antigravity app, IDE, and CLI.

[Open in Antigravity
](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/firecrawl)

## Install Firecrawl

**1. Open the Firecrawl plugin**

Click **Open in Antigravity** above to open Firecrawl's plugin page in the Antigravity app. You can also go to **Customizations > Marketplace** and select **Firecrawl**.

**2. Add the plugin**

Click **Add**. Plugins you add in the app also appear in the Antigravity CLI.

**3. Sign in to Firecrawl**

When the Firecrawl server first connects, Antigravity opens your browser. Sign in to Firecrawl, choose a team, and approve access.

**4. Start a task**

Confirm Firecrawl appears under **Customizations > Installed**, then ask the agent to use Firecrawl with the prompts below.

To install from your shell, sign in to `agy` and run:

```bash theme={null}
agy plugin install firecrawl@antigravity-plugins-partners
```

The plugin connects to Firecrawl's hosted MCP server with browser sign-in and includes two skills: `firecrawl`, which picks the right Firecrawl tool for each request, and `firecrawl-deep-research`, for cited multi-source research. You do not need to configure an MCP server, copy an API key, or install skills separately.

> [accordion] Install from GitHub instead
>
> Install the plugin straight from its [GitHub repository](https://github.com/firecrawl/firecrawl-antigravity-plugin):
>
> ```bash
> agy plugin install https://github.com/firecrawl/firecrawl-antigravity-plugin
> ```
>
> Sign in to Firecrawl when Antigravity asks on the first Firecrawl call.

> [accordion] Prefer to add the MCP server manually?
>
> Skip this if you installed the plugin, so only one Firecrawl server is active.
>
> 1. In Antigravity, click **…** at the top of the agent side panel and select **MCP Servers**.
> 2. Click **Manage MCP Servers**, then **View raw config** to open `mcp_config.json` (global at `~/.gemini/config/mcp_config.json`, or `.agents/mcp_config.json` in your workspace).
> 3. Add the Firecrawl server and save:
>
> ```json
> {
>   "mcpServers": {
>     "firecrawl": {
>       "serverUrl": "https://mcp.firecrawl.dev/v2/mcp-oauth"
>     }
>   }
> }
> ```
>
> 4. Open Agent settings (`Cmd/Ctrl + ,`), go to **Customizations**, and click **Authenticate** next to `firecrawl`.
> 5. Sign in to Firecrawl in your browser and approve a team. If Antigravity asks for an authorization code, paste it back and click **Submit**.
>
> Antigravity reads the remote server address from `serverUrl`, and `url` also works. The `httpUrl` and `sseUrl` fields aren't supported. Antigravity CLI reads the same file; type `/mcp` in the CLI to check the server's status.

> [accordion] Prefer an API key?
>
> For unattended use, [create a Firecrawl API key](https://www.firecrawl.dev/app/api-keys) and send it as a header instead of signing in. See [Add an API key](https://docs.firecrawl.dev/mcp-server/keyless.md#add-an-api-key) for details.
>
> ```json
> {
>   "mcpServers": {
>     "firecrawl": {
>       "serverUrl": "https://mcp.firecrawl.dev/v2/mcp",
>       "headers": {
>         "Authorization": "Bearer fc-YOUR-API-KEY"
>       }
>     }
>   }
> }
> ```

See the [OAuth connection guide](https://docs.firecrawl.dev/mcp-server/oauth.md) for more details.

## Try it in Antigravity

```text theme={null}
Use Firecrawl to search for the latest Vercel AI SDK release notes, scrape the two most relevant results, and summarize what changed with a link to each source.
```

Signed-in sessions can also call [Firecrawl Alexandria](https://alexandria.firecrawl.dev/) data providers:

```text theme={null}
Use Firecrawl Alexandria to find a data provider for vehicle recalls, check its inputs and pricing, then list the recalls for a 2020 Honda Civic.
```

Keyless sessions (`https://mcp.firecrawl.dev/v2/mcp` without an API key) expose only Search, Scrape, and Parse and don't include Firecrawl Alexandria.

## What you can do

> [card] [Search](https://docs.firecrawl.dev/features/search.md)
>
> Find current information and read the content of relevant results.

> [card] [Scrape](https://docs.firecrawl.dev/features/scrape.md)
>
> Turn URLs into clean markdown or structured data.

> [card] [Interact](https://docs.firecrawl.dev/features/interact.md)
>
> Navigate, click, and fill forms to reach the data you need.

> [card] [Alexandria](https://docs.firecrawl.dev/features/alexandria.md)
>
> Data providers your agent can call. Discover a tool, check inputs and pricing, then run it through Firecrawl.

## If Firecrawl does not appear

* **The plugin is missing from Installed:** add it again from **Customizations > Marketplace**, or run `agy plugin list` to check the CLI.
* **Sign-in is required or expires:** click **Authenticate** next to `firecrawl` in **Customizations** again.
* **The server shows as failed:** for a manual entry, confirm it uses `serverUrl` or `url` with exactly `https://mcp.firecrawl.dev/v2/mcp-oauth`, then reload the server from **Manage MCP Servers** or the CLI's `/mcp` manager.
* **Another Firecrawl connection already exists:** remove the manual `firecrawl` entry from `mcp_config.json` when you use the plugin, so only one Firecrawl server is active.


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
