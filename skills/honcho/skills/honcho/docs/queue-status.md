> Source: https://honcho.dev/docs/v3/documentation/features/advanced/queue-status.md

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

# Queue Status

> Learn how to check the status of Honcho's reasoning

Whenever messages are stored in Honcho, background processes kick off to [reason](https://honcho.dev/docs/v3/documentation/core-concepts/reasoning.md) about the conversation and generate insights.

Reasoning is an asynchronous process and will not immediately
generate insights for the latest message you've sent. This is
by design: Honcho reasons in the background rather than on the
write path. Honcho provides several utilities to check the status
of the queue.

```python Python theme={null}
from honcho import Honcho
honcho = Honcho()

status = honcho.queue_status()
```

```typescript typescript theme={null}
import { Honcho } from '@honcho-ai/sdk';

const honcho = new Honcho({});

const status = await honcho.queueStatus();
```

Output types

```python Python theme={null}
class QueueStatus(BaseModel):
    completed_work_units: int
    """Completed work units"""

    failed_work_units: int
    """Work units that ended in an error and won't be retried"""

    in_progress_work_units: int
    """Work units currently being processed"""

    pending_work_units: int
    """Work units waiting to be processed"""

    total_work_units: int
    """Total work units"""

    sessions: Optional[Dict[str, Sessions]] = None
    """Per-session status when not filtered by session"""
```

```typescript TypeScript theme={null}
Promise<{
    totalWorkUnits: number
    completedWorkUnits: number
    failedWorkUnits: number
    inProgressWorkUnits: number
    pendingWorkUnits: number
    sessions?: Record<string, QueueStatus.Sessions>
  }>

```

Whenever a message is sent it will generate several tasks. These could
be tasks such as generating insights, cleaning up a representation, summarizing
a conversation etc. These tasks are defined based on who is sending the
message, what session the message is in, and potentially who is observing the
message. We call the combination of these parameters a `work_unit`

This has a few different implications.

* tasks within the same work\_unit are processed sequentially, but multiple
  work\_units will be processed in parallel
* If local representations are turned in a Session then a message will
  generate an additional work unit for every peer that has `observe_others=True`

### Tracked task types

The queue status endpoint reports on the following task types:

| Task Type | Description |
| - | - |
| **representation** | Memory formation — the deriver processes messages and extracts observations about peers |
| **summary** | Session summarization — creates short and long summaries at configurable message intervals |
| **dream** | Memory consolidation — explores and consolidates observations to improve memory quality |

Internal infrastructure tasks (such as webhook delivery, resource deletion, and
vector reconciliation) are **not** included in queue status counts.

> [!NOTE]
>
> **Completed counts are not lifetime totals.** Honcho periodically cleans up
> processed queue items to keep the queue table lean. As a result,
> `completed_work_units` reflects items completed since the last cleanup cycle,
> not the total number of items ever processed. `failed_work_units` counts items
> that ended in an error and won't be retried; they are kept for
> `DERIVER_QUEUE_ERROR_RETENTION_SECONDS` (30 days by default), so a failure stays
> visible longer than a completion. A failed item is never counted as completed.
>
> To tell whether processing has finished, check that `pending_work_units` and
> `in_progress_work_units` are both 0. Don't wait for `completed_work_units` to
> reach `total_work_units`: when a unit fails, it never will.

The `queue_status` method can take additional
parameters to filter the status by a matching observer, sender, or session:

```python Python theme={null}
def queue_status(
        self,
        observer_id: str | None = None,
        sender_id: str | None = None,
        session_id: str | None = None,
    ) -> QueueStatus:
```

```typescript TypeScript theme={null}

export const QueueStatusOptionsSchema = z.object({
  observerId: z.string().optional(),
  senderId: z.string().optional(),
  sessionId: z.string().optional(),
  timeoutMs: z
    .number()
    .positive('Timeout must be a positive number')
    .optional(),
})

```

Additionally, there are queue status methods available on the session objects in each of the SDKs.

> [!WARNING]
>
> **Do not wait for the queue to be empty.** The queue is a continuous processing system—new messages may arrive at any time, and "completion" is not a meaningful state. Design your application to work without assuming the queue will ever be fully drained. Use `queueStatus()` for observability and debugging, not for synchronization. To wait for the work of one write of your own, use its [write receipt](https://honcho.dev/docs/v3/documentation/features/advanced/write-receipts.md).

Below are the function signatures for the session level queue status method:

```python python theme={null}
@validate_call
    def queue_status(
        self,
        observer_id: str | None = None,
        sender_id: str | None = None,
    ) -> QueueStatus:
```

```typescript TypeScript theme={null}
async queueStatus(
    options?: Omit<QueueStatusOptions, 'sessionId'>
  ): Promise<{
    totalWorkUnits: number
    completedWorkUnits: number
    failedWorkUnits: number
    inProgressWorkUnits: number
    pendingWorkUnits: number
    sessions?: Record<string, QueueStatus.Sessions>
  }>
```


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
