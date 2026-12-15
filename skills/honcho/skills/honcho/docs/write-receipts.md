> Source: https://honcho.dev/docs/v3/documentation/features/advanced/write-receipts.md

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

# Write Receipts

> Wait for the background work of your own write, instead of sleeping or polling the queue

When you add messages, Honcho stores them right away and reasons about them in the background. A write's **receipt** tells you when that background work has ended for this write, and how. Waiting is optional: writes stay fire-and-forget, and a client that never looks at its receipt behaves as before.

Every message a write returns carries the same `receipt_id`. Pass it to the session to read the receipt, or to wait for it.

```python Python theme={null}
from honcho import Honcho

honcho = Honcho()
session = honcho.session("support-chat")
alice = honcho.peer("alice")

messages = session.add_messages([alice.message("I moved to Lisbon last month")])
receipt = session.wait_for_receipt(messages[0].receipt_id, timeout=60)

if receipt.status == "applied":
    print(alice.chat("Where does Alice live?"))
```

```typescript TypeScript theme={null}
import { Honcho } from '@honcho-ai/sdk'

const honcho = new Honcho({})
const session = await honcho.session('support-chat')
const alice = await honcho.peer('alice')

const messages = await session.addMessages([alice.message('I moved to Lisbon last month')])
const receipt = await session.waitForReceipt(messages[0].receiptId!, { timeout: 60 })

if (receipt.status === 'applied') {
  console.log(await alice.chat('Where does Alice live?'))
}
```

```bash CLI theme={null}
honcho session receipt <receipt_id> support-chat --wait 60 --json
```

## Status

A receipt has one entry for each thing the write's work covers: each representation it updates (an observer of an observed peer), and each session summary tier it falls on. Its overall `status` is:

| Status | Meaning |
| - | - |
| `pending` | Some of the work hasn't ended yet. A failure that will be retried keeps it pending. |
| `applied` | All of it ended and its results are stored. A write that queued no work reads `applied` at once. |
| `failed` | At least one entry ended without a result. Each failed entry has an `error` naming the failure's type; the details stay in Honcho's logs. |
| `erased` | The session was deleted. The entries won't change again, and carry only their kind and status: no peer names or error text. |

> [!NOTE]
>
> `applied` means stored, not necessarily searchable yet: embeddings for new conclusions sync a few seconds later. A `chat` or `get_context` right after usually sees the result; a semantic search may take a moment longer.

`wait_for_receipt` (`waitForReceipt`) polls every half second, backing off to five seconds, until the status is no longer `pending`. If the timeout passes first it returns the receipt as last read, still `pending`, rather than raising.

## Reading a receipt

`GET /v3/workspaces/{workspace_id}/sessions/{session_id}/receipts/{receipt_id}`, or `session.get_receipt(receipt_id)` (`getReceipt`).

* Any key that can read the session's messages can read its receipts.
* A receipt is found only through its own session. A session created later under the same name doesn't inherit the receipts of the one before it.
* Receipts are kept for some days after their write (`DERIVER_RECEIPT_RETENTION_SECONDS`, 6 days by default), then read as 404.
* Messages imported through ingest don't return a receipt yet.

For the state of all of a workspace's background work rather than one write's, see [Queue Status](https://honcho.dev/docs/v3/documentation/features/advanced/queue-status.md).


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
