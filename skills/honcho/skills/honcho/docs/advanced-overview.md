> Source: https://honcho.dev/docs/v3/documentation/features/advanced/overview.md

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

# Advanced Features

> Advanced configuration and monitoring options for Honcho

Advanced features give you fine-grained control over Honcho's behavior and implementation.

## Reasoning & Memory

* [Configuration](https://honcho.dev/docs/v3/documentation/features/advanced/reasoning-configuration.md) - Configure reasoning models and behavior
* [Summarizer](https://honcho.dev/docs/v3/documentation/features/advanced/summarizer.md) - Automatic session summarization
* [Peer Card](https://honcho.dev/docs/v3/documentation/features/advanced/peer-card.md) - Quick-reference profile of stable biographical facts about a peer
* [Directional Representations](https://honcho.dev/docs/v3/documentation/features/advanced/directional-representations.md) - How peers build separate representations of each other
* [Scopes](https://honcho.dev/docs/v3/documentation/features/advanced/scopes.md) - Named sets of sessions that act as visibility boundaries for recall
* [Dreaming](https://honcho.dev/docs/v3/documentation/features/advanced/dreaming.md) - Autonomous memory consolidation and self-improvement
* [Queue Status](https://honcho.dev/docs/v3/documentation/features/advanced/queue-status.md) - Monitor background processing and reasoning tasks

## Querying & Data

* [Search](https://honcho.dev/docs/v3/documentation/features/advanced/search.md) - Search across peers, sessions, and messages
* [Workspace Chat](https://honcho.dev/docs/v3/documentation/features/chat.md#workspace-chat) - Ask a question across every peer in a workspace
* [Filters](https://honcho.dev/docs/v3/documentation/features/advanced/using-filters.md) - Filter queries with advanced parameters
* [Streaming Responses](https://honcho.dev/docs/v3/documentation/features/advanced/streaming-response.md) - Stream dialectic responses in real-time
* [File Uploads](https://honcho.dev/docs/v3/documentation/features/advanced/file-uploads.md) - Ingest files into peer memory
* [Deleting Data](https://honcho.dev/docs/v3/documentation/features/advanced/deleting-data.md) - Delete sessions, workspaces, and conclusions


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
