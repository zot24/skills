> Source: https://honcho.dev/docs/v3/contributing/experimental/auto-workspaces.md

> ## Documentation Index
> Fetch the complete documentation index at: https://honcho.dev/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Auto Workspaces

> Send records as other systems have them, and let Honcho organize the workspace

> [!WARNING]
>
> Auto workspaces are [experimental](https://honcho.dev/docs/v3/contributing/experimental/overview.md) and available only on self-hosted Honcho for now: they aren't turned on in managed Honcho yet. The API, SDK methods and CLI commands may change or stop working without notice, and they aren't ready for production use. They need a Honcho server newer than 3.6.2. No release includes them yet, so [run Honcho yourself](https://honcho.dev/docs/v3/contributing/self-hosting.md) from `main`.

An auto workspace organizes itself. You send records the way another system has them, such as a chat message, an issue comment or a meeting note, with who wrote it, where it lives and its ID in the source. Honcho picks the sessions and peers, and builds memory from the records, right away or after you've reviewed the import.

A workspace is auto only if it was created that way. Regular workspaces work as before.

## What works today

* **Create** an auto workspace with the SDKs (`auto=True`) or the API.
* **Import** records through the ingest API, the SDKs or `honcho ingest import`. `honcho ingest import FILE --check` validates a file without sending it.
* **Run a connector** from the CLI: `honcho ingest from discord` reads a Discord server, and `honcho ingest from github` reads GitHub repositories.
* **Review before memory is built.** Records imported with `derive="later"` wait until you derive them. The CLI imports this way by default; the API and SDKs derive right away unless you ask for `later`. In the meantime, list the people and sessions an import created, exclude bots and noise, and link accounts that belong to one person.
* **Derive** when the workspace looks right.

## Guides

> [card] [Ingesting Source Records](https://honcho.dev/docs/v3/contributing/experimental/ingest.md)
>
> Create an auto workspace, send records, review them and derive.

> [card] [Writing an Exporter](https://honcho.dev/docs/v3/contributing/experimental/ingest-exporters.md)
>
> Turn another system's history into ingest records, and run it from the CLI.

The API reference lists the [ingest endpoints](https://honcho.dev/docs/v3/api-reference/endpoint/ingest/ingest-records.md).


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
