> Source: https://honcho.dev/docs/v3/contributing/experimental/auto-workspaces.md

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://honcho.dev/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://honcho.dev/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Auto Workspaces

> Send records as other systems have them, and let Honcho organize the workspace

> [!WARNING]
>
> Auto workspaces are [experimental](https://honcho.dev/docs/v3/contributing/experimental/overview.md) and available only on self-hosted Honcho for now: they aren't turned on in managed Honcho yet. The API, SDK methods and CLI commands may change or stop working without notice, and they aren't ready for production use. They need Honcho 3.7.0 or newer, [run yourself](https://honcho.dev/docs/v3/contributing/self-hosting.md) with `EXPERIMENTAL_AUTO_WORKSPACES_ENABLED=true`: they're off unless the server turns them on.

An auto workspace organizes itself. You send records the way another system has them, such as a chat message, an issue comment or a meeting note, with who wrote it, where it lives and its ID in the source. Honcho picks the sessions and peers, and builds memory from the records, right away or after you've reviewed the import.

A workspace is auto only if it was created that way. Regular workspaces work as before.

## What works today

* **Create** an auto workspace with the SDKs (`auto=True`) or the API.
* **Import** records through the ingest API, the SDKs or `honcho ingest import`. `honcho ingest import FILE --check` validates a file without sending it.
* **Run a connector** from the CLI: `honcho ingest from discord` reads a Discord server, `honcho ingest from slack` a Slack workspace's channels, and `honcho ingest from github` GitHub repositories.
* **Review before memory is built.** Records imported with `derive="later"` wait until you derive them. The CLI imports this way by default; the API and SDKs derive right away unless you ask for `later`. In the meantime, list the people and sessions an import created, exclude bots and noise, and link accounts that belong to one person. Honcho suggests which accounts are one person, with the evidence, and you accept or dismiss each suggestion. Rules settle the clear cases, and a model judges the ones they can't. It also suggests accounts that look like bots their source didn't flag, and sessions whose records come mostly from bots; each of those waits for you to accept it.
* **Derive** when the workspace looks right.

## Guides

> [card] [Ingesting Source Records](https://honcho.dev/docs/v3/contributing/experimental/ingest.md)
>
> Create an auto workspace, send records, review them and derive.

> [card] [One Workspace from Several Sources](https://honcho.dev/docs/v3/contributing/experimental/ingest-sources.md)
>
> Import a team's Discord and GitHub into one workspace, with one person per teammate.

> [card] [Writing an Exporter](https://honcho.dev/docs/v3/contributing/experimental/ingest-exporters.md)
>
> Turn another system's history into ingest records, and run it from the CLI.

The API reference lists the [ingest endpoints](https://honcho.dev/docs/v3/api-reference/endpoint/ingest/ingest-records.md).


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
