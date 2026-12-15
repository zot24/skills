> Source: https://chat-sdk.dev/docs/api/postable-message.md

---
title: PostableMessage
description: The union type accepted by thread.post() for sending messages.
docs_index: /llms.txt
lastUpdated: 2026-12-14
type: reference
related:
  - /docs/posting-messages
  - /docs/streaming
  - /docs/cards
---

> For an index of all documentation, see [/llms.txt](/llms.txt).

`PostableMessage` is the union of all message formats accepted by `thread.post()` and `sent.edit()`.

```typescript
type PostableMessage =
  | AdapterPostableMessage
  | AsyncIterable<string | StreamChunk | StreamEvent>
  | PostableObject;
```

`PostableObject` covers `Plan` (mutable task lists) and `StreamingPlan` (streams with platform-specific options). Both are documented below.

## String

Raw text passed through as-is to the platform.

```typescript
await thread.post("Hello world");
```

## PostableRaw

Explicit raw text. Behaves the same as a plain string.

```typescript
await thread.post({ raw: "Hello world" });
```

| Property          | Type                   | Description                                                                                                                                                                                         |
| ----------------- | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `raw`             | `string`               | Text passed through as-is to the platform.                                                                                                                                                          |
| `attachments`     | `Attachment[]`         | Typed media attachments for adapters that support outgoing attachments.                                                                                                                             |
| `files`           | `FileUpload[]`         | Files to upload.                                                                                                                                                                                    |
| `aiGenerated`     | `boolean \| undefined` | Mark the message as AI-generated. Adapters with a native AI label (currently Teams) show it; others ignore it.                                                                                      |
| `feedbackButtons` | `boolean \| undefined` | Show native thumbs up/down feedback buttons. Adapters that support them per message (currently Teams) show them; others ignore it. Clicks dispatch through \`onAction\` as \`"message\_feedback"\`. |

## PostableMarkdown

Markdown converted to each platform's native format.

```typescript
await thread.post({ markdown: "**Bold** and _italic_" });
```

| Property          | Type                   | Description                                                                                                                                                                                         |
| ----------------- | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `markdown`        | `string`               | Markdown text, converted to platform format via mdast.                                                                                                                                              |
| `attachments`     | `Attachment[]`         | Typed media attachments for adapters that support outgoing attachments.                                                                                                                             |
| `files`           | `FileUpload[]`         | Files to upload.                                                                                                                                                                                    |
| `aiGenerated`     | `boolean \| undefined` | Mark the message as AI-generated. Adapters with a native AI label (currently Teams) show it; others ignore it.                                                                                      |
| `feedbackButtons` | `boolean \| undefined` | Show native thumbs up/down feedback buttons. Adapters that support them per message (currently Teams) show them; others ignore it. Clicks dispatch through \`onAction\` as \`"message\_feedback"\`. |

## PostableAst

mdast AST converted to each platform's native format. See [Markdown](/docs/api/markdown) for builder functions.

```typescript
import { root, paragraph, text, strong } from "chat";

await thread.post({
  ast: root([paragraph([strong([text("Hello")])])]),
});
```

| Property          | Type                   | Description                                                                                                                                                                                         |
| ----------------- | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ast`             | `Root`                 | mdast AST root node.                                                                                                                                                                                |
| `attachments`     | `Attachment[]`         | Typed media attachments for adapters that support outgoing attachments.                                                                                                                             |
| `files`           | `FileUpload[]`         | Files to upload.                                                                                                                                                                                    |
| `aiGenerated`     | `boolean \| undefined` | Mark the message as AI-generated. Adapters with a native AI label (currently Teams) show it; others ignore it.                                                                                      |
| `feedbackButtons` | `boolean \| undefined` | Show native thumbs up/down feedback buttons. Adapters that support them per message (currently Teams) show them; others ignore it. Clicks dispatch through \`onAction\` as \`"message\_feedback"\`. |

## PostableCard

Rich card with interactive elements. See [Cards](/docs/api/cards) for components.

```typescript
import { Card, Text } from "chat";

await thread.post(Card({ title: "Hello", children: [Text("World")] }));
```

You can also pass a card with explicit fallback text:

```typescript
await thread.post({
  card: Card({ title: "Hello", children: [Text("World")] }),
  fallbackText: "Hello — World",
});
```

| Property          | Type                   | Description                                                                                                                                                                                         |
| ----------------- | ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `card`            | `CardElement`          | Rich card element.                                                                                                                                                                                  |
| `fallbackText`    | `string \| undefined`  | Plain text fallback for clients that cannot render cards.                                                                                                                                           |
| `files`           | `FileUpload[]`         | Files to upload.                                                                                                                                                                                    |
| `aiGenerated`     | `boolean \| undefined` | Mark the message as AI-generated. Adapters with a native AI label (currently Teams) show it; others ignore it.                                                                                      |
| `feedbackButtons` | `boolean \| undefined` | Show native thumbs up/down feedback buttons. Adapters that support them per message (currently Teams) show them; others ignore it. Clicks dispatch through \`onAction\` as \`"message\_feedback"\`. |

## Plan

A `Plan` is a step-by-step task list that mutates after posting. Each `addTask` / `updateTask` / `complete` call re-renders the same message in place. See [Plan API](/docs/streaming#plan-api) for full usage.

```typescript
import { Plan } from "chat";

const plan = new Plan({ initialMessage: "Researching options..." });
await thread.post(plan);
await plan.addTask({ title: "Look up records" });
await plan.complete({ completeMessage: "Done!" });
```

Adapters that don't support `PostableObject` editing render the plan as fallback text and ignore subsequent mutations.

## StreamingPlan

Wraps an async iterable with platform-specific streaming options. Use this when you need to pass options like task grouping or stop blocks through `thread.post()`. See [Streaming with options](/docs/streaming#streaming-with-options).

```typescript
import { StreamingPlan } from "chat";

const planned = new StreamingPlan(stream, {
  groupTasks: "plan",
  endWith: [feedbackBlock],
  updateIntervalMs: 750,
});

await thread.post(planned);
```

| Property           | Type                                | Description                                                                                                                                                                                                                                          |
| ------------------ | ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `groupTasks`       | `"plan" \| "timeline" \| undefined` | Slack: render task\_update chunks as \`"plan"\` (single grouped block) or \`"timeline"\` (inline cards, default).                                                                                                                                    |
| `endWith`          | `unknown[] \| undefined`            | Slack: Block Kit elements appended when the stream stops (e.g. retry / feedback buttons).                                                                                                                                                            |
| `updateIntervalMs` | `number \| undefined`               | Post+edit adapters: minimum interval between update cycles in ms.                                                                                                                                                                                    |
| `aiGenerated`      | `boolean \| undefined`              | Mark the streamed message as AI-generated. Adapters with a native AI label (currently Teams) show it; others ignore it.                                                                                                                              |
| `feedbackButtons`  | `boolean \| undefined`              | Show native thumbs up/down feedback buttons on the streamed message once the stream finishes. Adapters that support them per message (currently Teams) show them; others ignore it. Clicks dispatch through \`onAction\` as \`"message\_feedback"\`. |

## AsyncIterable (streaming)

An async iterable of strings, `StreamChunk` objects, or stream events. The SDK streams the message in real time using platform-native APIs where available.

You can yield structured `StreamChunk` objects for rich content like task progress cards on platforms that support it (Slack). See [Streaming](/docs/streaming#structured-streaming-chunks) for details.

Both AI SDK stream types and TanStack AI streams are supported:

**AI SDK**

```typescript
// fullStream (recommended): preserves step boundaries in multi-step agents
const result = await agent.stream({ prompt: message.text });
await thread.post(result.fullStream);

// For plain string chunks, use this instead:
// await thread.post(result.textStream);
```

**TanStack AI**

```typescript
await thread.post(chat({ adapter, messages }));
```

When using `fullStream`, the SDK auto-detects `text-delta` and `finish-step` events, extracting text and inserting paragraph breaks between agent steps. AG-UI `TEXT_MESSAGE_CONTENT` and `TEXT_MESSAGE_END` events from TanStack AI are handled the same way: deltas become text and each message end becomes a paragraph break between tool-loop turns.

## FileUpload

Used in the `files` field of any structured message format.

| Property   | Type                            | Description                                         |
| ---------- | ------------------------------- | --------------------------------------------------- |
| `data`     | `Buffer \| Blob \| ArrayBuffer` | Binary file data.                                   |
| `filename` | `string`                        | Filename.                                           |
| `mimeType` | `string \| undefined`           | MIME type (inferred from filename if not provided). |

---

For a semantic overview of all documentation, see [/sitemap.md](/sitemap.md)

For an index of all available documentation, see [/llms.txt](/llms.txt)

For agent-facing discovery, including API and MCP surfaces, see [/agents.md](/agents.md)
