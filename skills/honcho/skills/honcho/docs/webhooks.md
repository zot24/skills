> Source: https://honcho.dev/docs/v3/documentation/features/advanced/webhooks.md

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

# Webhooks

> Receive push notifications when Honcho finishes background work

Honcho's reasoning runs in the background, so a message you just created is not
immediately reflected in the peer's representation. Instead of polling
[queue status](https://honcho.dev/docs/v3/documentation/features/advanced/queue-status.md), you can
register a webhook endpoint and have Honcho notify you when the work it queued
for a session has drained.

Webhooks are registered per workspace. By default an endpoint receives every
event for its workspace; it can instead
[subscribe to specific event types](#choosing-event-types).

> [!NOTE]
>
> **On Honcho Cloud, register endpoints from the dashboard.** The webhook API
> below is available on self-hosted instances; on `api.honcho.dev` it returns
> `405 Method Not Allowed`. Use the
> [Webhooks page](https://app.honcho.dev/webhooks) instead. Everything else on
> this page — payload shapes, delivery semantics — applies to both.

## Registering an Endpoint

```bash Register theme={null}
curl -X POST "$HONCHO_URL/v3/workspaces/my-app/webhooks" \
  -H "Authorization: Bearer $HONCHO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/honcho/webhook"}'
```

```bash List theme={null}
curl -X GET "$HONCHO_URL/v3/workspaces/my-app/webhooks" \
  -H "Authorization: Bearer $HONCHO_API_KEY"
```

```bash Test theme={null}
curl -X GET "$HONCHO_URL/v3/workspaces/my-app/webhooks/test" \
  -H "Authorization: Bearer $HONCHO_API_KEY"
```

```bash Delete theme={null}
curl -X DELETE "$HONCHO_URL/v3/workspaces/my-app/webhooks/$ENDPOINT_ID" \
  -H "Authorization: Bearer $HONCHO_API_KEY"
```

Registration is get-or-create: a URL already registered on the workspace
returns `200` with the existing endpoint, a new one returns `201`. The test
route emits a `test.event` to every endpoint on the workspace, which is the
quickest way to confirm your receiver and signature check work end to end.

### Choosing Event Types

Pass `event_types` to receive only some events:

```bash theme={null}
curl -X POST "$HONCHO_URL/v3/workspaces/my-app/webhooks" \
  -H "Authorization: Bearer $HONCHO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/honcho/webhook", "event_types": ["queue.empty"]}'
```

* Leave `event_types` out, or send `null`, to receive every event type. An
  endpoint's `event_types` is `null` in responses when it receives everything.
* To change an existing endpoint, register the same URL again. Sending
  `event_types` replaces its list, `null` resets it to every type, and leaving
  the field out keeps the list it has.
* The list can't be empty, and each entry must be an event type from
  [Events](#events) other than `test.event`, spelled exactly as listed there:
  names are case-sensitive. Anything else returns `422`.
* The list is checked when an event is delivered, so a change also applies to
  events that are already queued but not yet sent.
* `test.event` always reaches every endpoint, whatever its list, so the test
  route can check any endpoint.

Webhook routes accept an admin key or a workspace-scoped key for that
workspace. Peer- and session-scoped keys cannot manage webhooks.

> [!NOTE]
>
> Webhook management is also available in the dashboard on the
> [Webhooks](https://app.honcho.dev/webhooks) page.

### URL Requirements

A webhook URL must be absolute and use `http` or `https`. URLs whose host is an
IP literal in a private, loopback, link-local, reserved, multicast, or
unspecified range are rejected with `422`.

> [!WARNING]
>
> This check inspects IP literals only — hostnames are accepted without
> resolution. If you self-host, treat network-level egress controls, not this
> validation, as your defense against internal-address delivery.

Each workspace can register up to `WEBHOOK_MAX_WORKSPACE_LIMIT` endpoints
(default 10). Exceeding the limit returns `409`.

## Events

| Event | When it fires | `data` fields |
| - | - | - |
| `queue.empty` | A unit of queued background work finished draining | `workspace_id`, `queue_type` (`representation` or `summary`), `session_id`, `observer`, `observed` |
| `test.event` | You called `GET /webhooks/test` | `workspace_id` |

> [!WARNING]
>
> `queue.empty` is scoped to a single unit of work — one task type for one
> session and observer/observed pair — not to the workspace as a whole. Other
> work may still be queued elsewhere in the workspace when it fires. A session
> whose messages produce both representation and summary work emits one event per
> task type.

## Payload

Every delivery is a `POST` with a `Content-Type: application/json` body in this
envelope:

```json theme={null}
{
  "type": "queue.empty",
  "data": {
    "workspace_id": "my-app",
    "queue_type": "representation",
    "session_id": "support-chat-1",
    "observer": "assistant",
    "observed": "user-123"
  },
  "timestamp": "2026-08-10T18:24:05.123456Z"
}
```

On a multi-tenant deployment, the envelope also carries a top-level
`tenant_id` identifying which tenant the event belongs to.

**`data` is event-specific — its keys differ by event type.** A `test.event`
carries only `workspace_id`:

```json theme={null}
{
  "type": "test.event",
  "data": { "workspace_id": "my-app" },
  "timestamp": "2026-08-10T18:24:05.123456Z"
}
```

Within one event type, an optional field with no value is sent as an explicit
`null` — on `queue.empty`, that's `session_id`, `observer`, and `observed` for
work that isn't tied to a session or an observer pair. Across event types the key
is simply absent.

Parse defensively: branch on `type` as the discriminator, treat every `data` key
as optional rather than required, and tolerate new event types and new fields.
A parser that requires the `queue.empty` keys on every event will break on a
`test.event`.

## Verifying Signatures

Each delivery carries an `X-Honcho-Signature` header: the hex-encoded
HMAC-SHA256 of the **raw request body**, keyed with your deployment's
`WEBHOOK_SECRET`. Always compare with a constant-time function, and always sign
the bytes you received — Honcho serializes the body compactly with sorted keys,
so re-serializing your parsed JSON will not reliably reproduce it.

```python Python theme={null}
import hashlib
import hmac
import json
import os

def verify(raw_body: bytes, signature: str) -> bool:
    expected = hmac.new(
        os.environ["WEBHOOK_SECRET"].encode(),
        raw_body,
        hashlib.sha256,
    ).hexdigest()
    return hmac.compare_digest(expected, signature)

# FastAPI — read the raw body, not a parsed model
@app.post("/honcho/webhook")
async def handle(request: Request):
    raw = await request.body()
    if not verify(raw, request.headers.get("X-Honcho-Signature", "")):
        raise HTTPException(status_code=401)
    event = json.loads(raw)
    ...
```

```typescript TypeScript theme={null}
import crypto from 'node:crypto';

function verify(rawBody: Buffer, signature: string): boolean {
  const expected = crypto
    .createHmac('sha256', process.env.WEBHOOK_SECRET!)
    .update(rawBody)
    .digest('hex');
  const a = Buffer.from(expected);
  const b = Buffer.from(signature);
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}

// Express — note express.raw(), not express.json()
app.post('/honcho/webhook', express.raw({ type: 'application/json' }), (req, res) => {
  if (!verify(req.body, req.header('X-Honcho-Signature') ?? '')) {
    return res.sendStatus(401);
  }
  const event = JSON.parse(req.body.toString());
  res.sendStatus(200);
});
```

## Delivery Semantics

Delivery is best-effort and fire-and-forget:

* Events fan out to all of the workspace's endpoints concurrently.
* Each request has a 30-second timeout.
* **There are no retries.** A non-2xx response, a timeout, or a connection
  error is logged on the server and the event is dropped.

Design your receiver accordingly: treat the event as a hint to re-read state
from the API rather than as the state itself, and fall back to
[queue status](https://honcho.dev/docs/v3/documentation/features/advanced/queue-status.md) polling if you
need a guarantee.

## Self-Hosting Requirements

> [!WARNING]
>
> `WEBHOOK_SECRET` must be set, or nothing is delivered. Honcho signs every
> payload before sending it; with no secret configured, signing fails and the
> event is dropped after being logged. Registration still succeeds, so a missing
> secret looks like silence rather than an error.

Webhook delivery is queued work handled by the deriver process, so a deriver
worker must be running for events to be sent. See
[Configuration](https://honcho.dev/docs/v3/contributing/configuration.md#webhooks) for
`WEBHOOK_SECRET` and `WEBHOOK_MAX_WORKSPACE_LIMIT`.

> [card] [Queue Status](https://honcho.dev/docs/v3/documentation/features/advanced/queue-status.md)
>
> Poll background processing state instead of waiting for a push

> [card] [Webhook API Reference](https://honcho.dev/docs/v3/api-reference/endpoint/webhooks/get-or-create-webhook-endpoint.md)
>
> Full request and response schemas for the webhook endpoints


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
