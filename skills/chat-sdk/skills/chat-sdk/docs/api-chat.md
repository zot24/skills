> Source: https://chat-sdk.dev/docs/api/chat.md

---
title: Chat
description: The class that coordinates adapters, state, and event handlers for a multi-platform chat bot.
docs_index: /llms.txt
lastUpdated: 2026-12-14
type: reference
related:
  - /docs/usage
  - /docs/handling-events
---

> For an index of all documentation, see [/llms.txt](/llms.txt).

The `Chat` class coordinates adapters, state, and event handlers. Create one instance and register handlers for different event types.

```typescript
import { Chat } from "chat";
```

## Constructor

```typescript
const bot = new Chat(config);
```

| Property                           | Type                                                                                        | Description                                                                                                                                                                                                                                       |
| ---------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `userName`                         | `string`                                                                                    | Default bot username across all adapters.                                                                                                                                                                                                         |
| `adapters`                         | `Record<string, Adapter>`                                                                   | Map of adapter name to adapter instance.                                                                                                                                                                                                          |
| `dedupeTtlMs`                      | `number`                                                                                    | TTL for message deduplication entries in milliseconds. The default outlives the last Slack event retry, which arrives about 5 minutes after the original delivery. Increase it if your platform redelivers later than that.                       |
| `state`                            | `StateAdapter`                                                                              | State adapter for subscriptions, locking, and caching.                                                                                                                                                                                            |
| `logger`                           | `Logger \| "debug" \| "info" \| "warn" \| "error" \| "silent"`                              | Logger instance or log level.                                                                                                                                                                                                                     |
| `telemetry`                        | `ChatTelemetry`                                                                             | Optional telemetry hooks. Omit to disable tracing and metrics.                                                                                                                                                                                    |
| `streamingUpdateIntervalMs`        | `number`                                                                                    | Throttle interval for fallback streaming (post + edit) in milliseconds.                                                                                                                                                                           |
| `fallbackStreamingPlaceholderText` | `string \| null`                                                                            | Placeholder text posted when fallback streaming (post + edit) starts. Set to \`null\` to wait for the first streamed text before posting.                                                                                                         |
| `concurrency`                      | `"drop" \| "queue" \| "debounce" \| "burst" \| "concurrent" \| ConcurrencyConfig`           | What happens when a message arrives on a thread while a handler is still running. See \[Concurrency]\(/docs/concurrency).                                                                                                                         |
| `lockScope`                        | `"thread" \| "channel" \| ((context: LockScopeContext) => LockScope \| Promise<LockScope>)` | Which messages share a lock: one per thread or one per channel. A function can choose per message. When unset, the adapter's default is used, which is \`"channel"\` for WhatsApp and Telegram. See \[Lock scope]\(/docs/concurrency#lock-scope). |
| `history`                          | `HistoryConfig \| undefined`                                                                | Configuration for the History API's user, thread, and channel scopes. \`history.user\` includes the identity resolver. See \`bot.history\` below.                                                                                                 |

Use [`logger`](/docs/observability/logging) for log output and [`telemetry`](/docs/observability/opentelemetry) for traces and metrics. See the [observability reference](/docs/observability/reference) for the provider interfaces and signal names.

These options are deprecated but still read, so existing bots keep working:

| Option           | Replacement                                                                                                                       |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `onLockConflict` | `concurrency`. It only applies under the `drop` strategy, where `'force'` releases the held lock instead of throwing `LockError`. |
| `identity`       | `history.user.identity`                                                                                                           |
| `transcripts`    | `history.user`                                                                                                                    |
| `threadHistory`  | `history.thread`                                                                                                                  |
| `messageHistory` | `history.thread`. It was renamed to `threadHistory` first, which takes precedence when both are set.                              |

## Event handlers

### onNewMention

Fires when the bot is @-mentioned in a thread it has not subscribed to. Most bots start new conversations from this handler.

```typescript
bot.onNewMention(async (thread, message) => {
  await thread.subscribe();
  await thread.post("Hello!");
});
```

| Property  | Type      | Description                              |
| --------- | --------- | ---------------------------------------- |
| `thread`  | `Thread`  | The thread where the mention occurred.   |
| `message` | `Message` | The message that contains the @-mention. |

### onDirectMessage

Fires for every direct message when registered. Direct message handlers run before `onSubscribedMessage`, `onNewMention`, and pattern handlers. If no direct message handler is registered, unsubscribed DMs fall through to `onNewMention` for backward compatibility.

```typescript
bot.onDirectMessage(async (thread, message, channel) => {
  await thread.post(`Got your DM in ${channel.id}: ${message.text}`);
});
```

| Property  | Type      | Description                               |
| --------- | --------- | ----------------------------------------- |
| `thread`  | `Thread`  | The DM thread where the message occurred. |
| `message` | `Message` | The direct message.                       |
| `channel` | `Channel` | The DM channel.                           |

### onSubscribedMessage

Fires for every new message in a subscribed non-DM thread. Once subscribed, messages (including @-mentions) route here instead of `onNewMention`. DM threads route to `onDirectMessage` first when a direct message handler is registered.

```typescript
bot.onSubscribedMessage(async (thread, message) => {
  if (message.isMention) {
    // User @-mentioned us in a thread we're already watching
  }
  await thread.post(`Got: ${message.text}`);
});
```

### onNewMessage

Fires for messages in unsubscribed threads that aren't DMs and don't mention the bot. Pass a regex to filter by message text, or pass only a handler to receive every such message, including attachment-only messages with empty text. All `onNewMessage` handlers run one after another in registration order.

```typescript
bot.onNewMessage(/^!help/i, async (thread, message) => {
  await thread.post("Available commands: !help, !status");
});
```

```typescript
bot.onNewMessage(async (thread, message) => {
  await thread.post(`Received: ${message.text || "an attachment"}`);
});
```

| Property  | Type                                                                            | Description                                                                                                                                                                   |
| --------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pattern` | `RegExp`                                                                        | Optional regular expression tested against the message text. Omit it to receive every message that reaches pattern routing.                                                   |
| `handler` | `(thread: Thread, message: Message, context?: MessageContext) => Promise<void>` | Handler called for each matching message. \`context\` is set by the \`queue\` and \`burst\` concurrency strategies. See \[MessageContext]\(/docs/concurrency#messagecontext). |

The handler-only form doesn't receive DMs or mentions, even when no `onDirectMessage` or `onNewMention` handler is registered. Passing arguments in the wrong order, a `pattern` that isn't a `RegExp`, or no handler throws a `ChatError` when the handler is registered.

### onReaction

Fires when a user adds or removes an emoji reaction.

```typescript
import { emoji } from "chat";

// Filter to specific emoji
bot.onReaction([emoji.thumbs_up, emoji.heart], async (event) => {
  if (event.added) {
    await event.thread.post(`Thanks for the ${event.emoji}!`);
  }
});

// Handle all reactions
bot.onReaction(async (event) => { /* ... */ });
```

| Property          | Type                   | Description                                          |
| ----------------- | ---------------------- | ---------------------------------------------------- |
| `event.emoji`     | `EmojiValue`           | Normalized emoji value. Supports \`===\` comparison. |
| `event.rawEmoji`  | `string`               | Platform-specific emoji string.                      |
| `event.added`     | `boolean`              | \`true\` if added, \`false\` if removed.             |
| `event.user`      | `Author`               | The user who reacted.                                |
| `event.thread`    | `Thread`               | The thread where the reaction occurred.              |
| `event.message`   | `Message \| undefined` | The message that was reacted to, when available.     |
| `event.messageId` | `string`               | The message ID that was reacted to.                  |

### onAction

Fires when a user clicks a button or selects an option in a card.

```typescript
// Single action
bot.onAction("approve", async (event) => {
  if (event.thread) {
    await event.thread.post("Approved!");
  }
});

// Multiple actions
bot.onAction(["approve", "reject"], async (event) => { /* ... */ });

// All actions
bot.onAction(async (event) => { /* ... */ });
```

| Property          | Type                                                                               | Description                                                                                   |
| ----------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `event.actionId`  | `string`                                                                           | Action ID from the button or select.                                                          |
| `event.value`     | `string \| undefined`                                                              | Optional payload value from the button.                                                       |
| `event.values`    | `Record<string, string> \| undefined`                                              | The card's own input values, keyed by input ID. Absent where the platform has no card inputs. |
| `event.user`      | `Author`                                                                           | User who triggered the action.                                                                |
| `event.thread`    | `Thread \| null`                                                                   | The thread containing the card, or null for view-based actions.                               |
| `event.triggerId` | `string \| undefined`                                                              | Trigger ID for opening modals. Platform-specific and may expire quickly.                      |
| `event.openModal` | `(modal: ModalElement \| ChatElement) => Promise<{ viewId: string } \| undefined>` | Open a modal form in response to this action.                                                 |

### onModalSubmit

Fires when a user submits a modal form.

```typescript
bot.onModalSubmit("feedback", async (event) => {
  const comment = event.values.comment;
  if (event.relatedThread) {
    await event.relatedThread.post(`Feedback: ${comment}`);
  }
});
```

| Property                | Type                       | Description                                                                                      |
| ----------------------- | -------------------------- | ------------------------------------------------------------------------------------------------ |
| `event.callbackId`      | `string`                   | The callback ID specified when the modal was created.                                            |
| `event.values`          | `Record<string, string>`   | Form field values keyed by input ID.                                                             |
| `event.user`            | `Author`                   | User who submitted the modal.                                                                    |
| `event.relatedThread`   | `Thread \| undefined`      | The thread the modal was opened from, when available.                                            |
| `event.relatedMessage`  | `SentMessage \| undefined` | The message containing the action that opened the modal.                                         |
| `event.relatedChannel`  | `Channel \| undefined`     | The channel the modal was opened from. Available when the modal was opened from a slash command. |
| `event.privateMetadata` | `string \| undefined`      | Arbitrary string passed through the modal lifecycle.                                             |

Returns `ModalResponse | undefined` to control the modal after submission:

| Response                                               | Effect                                                       |
| ------------------------------------------------------ | ------------------------------------------------------------ |
| `{ action: "close" }`                                  | Closes the current view and goes back one level in the stack |
| `{ action: "clear" }`                                  | Closes all views and dismisses the modal                     |
| `{ action: "errors", errors: { fieldId: "message" } }` | Shows validation errors                                      |
| `{ action: "update", modal: ModalElement }`            | Replaces the modal content                                   |
| `{ action: "push", modal: ModalElement }`              | Pushes a new modal view onto the stack                       |

### onOptionsLoad

Fires when a dynamic select requests options as the user types. Supported on Slack (`ExternalSelect` via `block_suggestion`) and Microsoft Teams (`ExternalSelect` in modals and raw Adaptive Card `Data.Query` choice sets via `application/search`). The handler is keyed on the select's `id` (or Teams `dataset`). Both adapters give the handler about 2.5 seconds and return an empty result on timeout. On Slack, that budget keeps the response within Slack's 3-second limit.

```typescript
bot.onOptionsLoad("assignee", async (event) => {
  const people = await peopleService.search(event.query);
  return people.map((p) => ({ label: p.fullName, value: p.id }));
});
```

Return an array of `OptionsLoadGroup` (`{ label, options }[]`) instead of a flat array to render grouped headers, such as "Recent" and "All". Slack allows at most 100 groups and 100 options per group. Microsoft Teams flattens grouped options in order, lists a repeated `value` once, and returns at most 100 options.

| Property         | Type      | Description                                                                                                                        |
| ---------------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `event.actionId` | `string`  | The \`id\` of the select (or Teams \`Data.Query\` \`dataset\`) requesting options. Matches the id passed to \`bot.onOptionsLoad\`. |
| `event.query`    | `string`  | The text the user has typed so far.                                                                                                |
| `event.user`     | `Author`  | The user requesting options.                                                                                                       |
| `event.adapter`  | `Adapter` | The adapter that received this event.                                                                                              |
| `event.raw`      | `unknown` | Raw platform-specific payload.                                                                                                     |

### onSlashCommand

Fires when a user invokes a `/command` in the message composer. Supported on Slack and Discord.

```typescript
// Specific command
bot.onSlashCommand("/status", async (event) => {
  await event.channel.post("All systems operational!");
});

// Multiple commands
bot.onSlashCommand(["/help", "/info"], async (event) => {
  await event.channel.post(`You invoked ${event.command}`);
});

// Catch-all
bot.onSlashCommand(async (event) => {
  console.log(`${event.command} ${event.text}`);
});
```

| Property          | Type                                                                               | Description                                                |
| ----------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| `event.command`   | `string`                                                                           | The command name, such as "/status".                       |
| `event.text`      | `string`                                                                           | Arguments after the command.                               |
| `event.user`      | `Author`                                                                           | The user who invoked the command.                          |
| `event.channel`   | `Channel`                                                                          | The channel where the command was invoked.                 |
| `event.triggerId` | `string \| undefined`                                                              | Trigger ID for opening modals. Expires after a short time. |
| `event.openModal` | `(modal: ModalElement \| ChatElement) => Promise<{ viewId: string } \| undefined>` | Open a modal form in response to this command.             |
| `event.adapter`   | `Adapter`                                                                          | The platform adapter.                                      |
| `event.raw`       | `unknown`                                                                          | Platform-specific raw payload.                             |

### onModalClose

Fires when a user closes a modal. Requires `notifyOnClose: true` on the modal.

```typescript
bot.onModalClose("feedback", async (event) => { /* ... */ });
```

### onAssistantThreadStarted

Fires when a user opens a new assistant thread through the Slack Assistants API. Use it to set suggested prompts, show a status indicator, or send an initial greeting.

```typescript
bot.onAssistantThreadStarted(async (event) => {
  const slack = bot.getAdapter("slack") as SlackAdapter;
  await slack.setSuggestedPrompts(event.channelId, event.threadTs, [
    { title: "Get started", message: "What can you help me with?" },
  ]);
});
```

| Property          | Type                     | Description                                                              |
| ----------------- | ------------------------ | ------------------------------------------------------------------------ |
| `event.threadId`  | `string`                 | Encoded thread ID.                                                       |
| `event.userId`    | `string`                 | The user who opened the thread.                                          |
| `event.channelId` | `string`                 | The DM channel ID.                                                       |
| `event.threadTs`  | `string`                 | Thread timestamp.                                                        |
| `event.context`   | `AssistantThreadContext` | Where the thread was opened: channel, team, enterprise, and entry point. |
| `event.adapter`   | `Adapter`                | The platform adapter.                                                    |

### onAssistantContextChanged

Fires when a user navigates to a different channel while the Slack Assistants API panel is open. Use it to update suggested prompts or context for the new channel.

```typescript
bot.onAssistantContextChanged(async (event) => {
  const slack = bot.getAdapter("slack") as SlackAdapter;
  await slack.setAssistantStatus(event.channelId, event.threadTs, "Updating context...");
});
```

The event shape is identical to `onAssistantThreadStarted`.

### onAgentSessionStopped

Fires after a user clicks Slack's native agent-session stop button. Chat SDK
aborts the active turn and moves the session out of `processing` before this
handler runs.

```typescript
bot.onAgentSessionStopped(async (event) => {
  await releaseExternalResources(event.threadId);
});
```

The event contains `threadId`, `channelId`, `threadTs`,
`streamingMessageTs`, `userId`, and `adapter`. `streamingMessageTs` lists the
streaming messages Slack stopped and can be empty when no stream was active.

### onAgentSessionTitleChanged

Fires when a user renames a Slack agent session.

```typescript
bot.onAgentSessionTitleChanged(async (event) => {
  await syncTitle(event.threadId, event.title);
});
```

The event contains `title`, `previousTitle`, `threadId`, `channelId`,
`threadTs`, `userId`, and `adapter`. `previousTitle` is omitted when the
session did not have a title before the change.

### onAppHomeOpened

Fires when a user opens the bot's Home tab in Slack. Use it to publish a dynamic Home tab view.

```typescript
bot.onAppHomeOpened(async (event) => {
  const slack = bot.getAdapter("slack") as SlackAdapter;
  await slack.publishHomeView(event.userId, {
    type: "home",
    blocks: [{ type: "section", text: { type: "mrkdwn", text: "Welcome!" } }],
  });
});
```

| Property          | Type      | Description                                  |
| ----------------- | --------- | -------------------------------------------- |
| `event.userId`    | `string`  | The user who opened the Home tab.            |
| `event.channelId` | `string`  | The channel ID associated with the Home tab. |
| `event.adapter`   | `Adapter` | The platform adapter.                        |

### onInstalled

Fires when the bot is installed, including when an app upgrade adds the bot to the manifest. Routine upgrades do not emit this event. Only the Teams adapter emits it, for personal, group chat, and team installs.

```typescript
bot.onInstalled(async (event) => {
  if (!event.channelId) return;
  await bot.channel(event.channelId).post("Thanks for installing!");
});
```

| Property               | Type                     | Description                                                                             |
| ---------------------- | ------------------------ | --------------------------------------------------------------------------------------- |
| `event.action`         | `"add" \| "add-upgrade"` | Install action: "add" or "add-upgrade".                                                 |
| `event.channelId`      | `string \| undefined`    | Normalized destination for the installation, safe to persist for later proactive posts. |
| `event.conversationId` | `string`                 | Platform conversation ID of the installation location.                                  |
| `event.id`             | `string`                 | Platform activity ID, useful for idempotency.                                           |
| `event.userId`         | `string \| undefined`    | The user who installed the bot.                                                         |
| `event.tenantId`       | `string \| undefined`    | Tenant the installation belongs to.                                                     |
| `event.adapter`        | `Adapter`                | The platform adapter.                                                                   |

### onUninstalled

Fires when the bot is removed, including when an app upgrade removes it from the manifest. Same event shape as `onInstalled`, with `action` set to `"remove"` or `"remove-upgrade"`. Clean up durable records for both actions, and do not post to the conversation after removal.

```typescript
bot.onUninstalled(async (event) => {
  if (event.adapter.name === "teams") {
    await removeTeamsInstallation(event);
  } else if (event.adapter.name === "slack") {
    await removeSlackInstallation(event.conversationId);
  }
});
```

`removeTeamsInstallation` and `removeSlackInstallation` are application-owned.
For Teams team installs, associate records with `event.raw.channelData.team.id`
as well as `conversationId`, which can differ between installation and removal.
See the [Teams persistence example](/adapters/official/teams#installation-lifecycle).

The Slack adapter emits `onUninstalled`, with `action` set to `"remove"`, when a
workspace or org uninstalls the app. `conversationId` is the Slack installation
key: the `team_id`, or the `enterprise_id` for org-wide installs. `tenantId` is
the Enterprise Grid `enterprise_id` when the event carries one. See
[Slack uninstalls](/adapters/official/slack#uninstalls).

## Utility methods

### abortTurn

Abort the active handler turn for a thread. Chat SDK signals work in this
process immediately and publishes the cancellation through the configured
state adapter for another serverless instance to observe.

```typescript
await bot.abortTurn(thread.id);
```

Platform adapters normally invoke this for native cancellation events. Model
and tool calls must receive `thread.signal` to stop their own upstream work.

### webhooks

Typed webhook handlers keyed by adapter name. Call them from your HTTP route handler.

```typescript
bot.webhooks.slack(request, { waitUntil });
bot.webhooks.teams(request, { waitUntil });
```

### getAdapter

Get a typed adapter instance by name.

```typescript
const slack = bot.getAdapter("slack");
```

#### Direct client access

Each adapter exposes its platform's typed native API client through a getter named after the SDK: `.webClient` on Slack, `.linearClient` on Linear, and `.octokit` on GitHub.

```typescript
// Slack - full WebClient from @slack/web-api
const slack = bot.getAdapter("slack").webClient;
await slack.pins.add({ channel: "C123ABC", timestamp: "1234567890.123456" });

// Linear - full LinearClient from @linear/sdk
const linear = bot.getAdapter("linear").linearClient;
const issue = await linear.issue("ENG-123");
const project = await issue.project;

// GitHub - full Octokit from @octokit/rest
const github = bot.getAdapter("github").octokit;
const { data: pulls } = await github.rest.pulls.list({
  owner: "vercel",
  repo: "chat",
  state: "open",
});
```

The client uses the credentials from your adapter config. For multi-tenant or multi-workspace adapters (Slack, Linear, GitHub), it returns the client bound to the credentials for the current webhook request context.

> The previous `.client` getter still works on all three adapters as a deprecated alias for `.webClient`, `.linearClient`, and `.octokit`.

> Multi-tenant adapters (GitHub App without a fixed installation ID, Linear with per-org OAuth, Slack in multi-workspace mode) require a webhook handler context to resolve credentials when the native client getter is accessed. Calling it outside a handler throws.
>
> For Slack, you can also bind a token explicitly outside a webhook with `adapter.withBotToken(token, () => adapter.webClient.…)`, for example in cron jobs or workflows. The same pattern is required when `botToken` is configured as an async resolver function, since `.webClient` resolves the token synchronously.
>
> Single-tenant adapters (PAT, API key, static `botToken` string, or a synchronous `botToken` resolver) work anywhere.

| Adapter | Getter          | Type                              |
| ------- | --------------- | --------------------------------- |
| Slack   | `.webClient`    | `WebClient` from `@slack/web-api` |
| Linear  | `.linearClient` | `LinearClient` from `@linear/sdk` |
| GitHub  | `.octokit`      | `Octokit` from `@octokit/rest`    |

### openDM

Open a direct message thread with a user.

```typescript
const dm = await bot.openDM("U123456");
await dm.post("Hello via DM!");

// Or with an Author object
const dm = await bot.openDM(message.author);
```

### getUser

Look up user information by user ID. Returns a `UserInfo` object with name, email, avatar, and bot status, or `null` if the user was not found.

`bot.getUser` picks the adapter from the format of the user ID, so it only works for platforms whose IDs it can recognize: Slack (`U...` or `W...`), Microsoft Teams (`29:...`), Google Chat (`users/...`), Linear (UUID), and Discord, Telegram, and GitHub (numeric). For other adapters that implement `getUser`, such as X, Twilio, and Twitch, call the adapter directly with `bot.getAdapter("x").getUser(userId)`.

```typescript
const user = await bot.getUser("U123456");
console.log(user?.email);    // "alice@company.com"
console.log(user?.fullName); // "Alice Smith"
```

```typescript
// Or with an Author object from a message handler. The adapter is still
// inferred from author.userId.
const user = await bot.getUser(message.author);
```

| Property    | Type                  | Description                                             |
| ----------- | --------------------- | ------------------------------------------------------- |
| `userId`    | `string`              | Platform-specific user ID.                              |
| `userName`  | `string`              | Username or handle.                                     |
| `fullName`  | `string`              | Display name or full name.                              |
| `isBot`     | `boolean`             | Whether the user is a bot.                              |
| `email`     | `string \| undefined` | Email address. Requires extra scopes on some platforms. |
| `avatarUrl` | `string \| undefined` | Profile image URL.                                      |

| Platform        | Constraints                                                                                                                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Slack           | Requires the `users:read` and `users:read.email` scopes. The email scope must be granted at OAuth install time.                                                                                   |
| Discord         | Bot tokens never see email. The `email` OAuth scope only applies to user-context auth.                                                                                                            |
| Telegram        | Bots can only look up users who have previously messaged them.                                                                                                                                    |
| Microsoft Teams | Only works for users who previously interacted with the bot, because profiles are cached from webhook activity. `avatarUrl` is not returned because the Graph API requires a separate photo call. |
| Google Chat     | Same caching constraint as Teams: only users seen in prior webhooks.                                                                                                                              |
| GitHub          | `email` is only returned if the user made it public or you authenticated with the `user:email` scope.                                                                                             |
| Linear          | Returns the full profile, including email and avatar, for any active workspace member.                                                                                                            |
| X               | Returns the name, username, and avatar. `email` is not returned. Call through the adapter, because X's numeric IDs aren't inferred.                                                               |
| Twitch          | Returns the display name, login, and avatar from Get Users. `email` is not returned. Call through the adapter, because Twitch's numeric IDs aren't inferred.                                      |
| Twilio          | Doesn't call Twilio. Returns a profile built from the phone number, with the number as `userId`, `userName`, and `fullName`.                                                                      |

Fields that aren't available return `undefined`.

Numeric user IDs from Discord, Telegram, and GitHub are ambiguous when more than one of those adapters is registered. In that case `bot.getUser` throws a `ChatError` with code `AMBIGUOUS_USER_ID`, even when you pass an `Author`, because the adapter is inferred from the ID alone. Call the adapter directly instead, for example `thread.adapter.getUser?.(message.author.userId)` inside a handler or `bot.getAdapter("telegram").getUser(userId)` elsewhere.

`bot.getUser` throws a `ChatError` in three cases. Handle them if your bot runs on multiple platforms.

| Code                     | When                                                                                              |
| ------------------------ | ------------------------------------------------------------------------------------------------- |
| `NOT_SUPPORTED`          | The inferred adapter doesn't implement `getUser`                                                  |
| `AMBIGUOUS_USER_ID`      | A numeric user ID could belong to more than one registered adapter (Discord, Telegram, or GitHub) |
| `UNKNOWN_USER_ID_FORMAT` | The `userId` string doesn't match any registered platform's ID format                             |

```typescript
import { ChatError } from "chat";

try {
  const user = await bot.getUser(userId);
  if (!user) {
    // User not found on this platform
  }
} catch (error) {
  if (error instanceof ChatError) {
    if (error.code === "NOT_SUPPORTED") {
      // This adapter doesn't support user lookups
    } else if (error.code === "AMBIGUOUS_USER_ID") {
      // Pass message.author or call adapter.getUser(userId) directly
    } else if (error.code === "UNKNOWN_USER_ID_FORMAT") {
      // userId doesn't match any known platform format
    }
  }
}
```

### thread

Get a `Thread` handle by its thread ID. Use it to post to threads outside a webhook, such as from a cron job or an external trigger.

```typescript
const thread = bot.thread("slack:C123ABC:1234567890.123456");
await thread.post("Hello from a cron job!");
```

### channel

Get a `Channel` by its channel ID.

```typescript
const channel = bot.channel("slack:C123ABC");

for await (const msg of channel.messages) {
  console.log(msg.text);
}
```

### initialize / shutdown

Manage the lifecycle manually. Initialization happens automatically on the first webhook. Call `initialize()` yourself when the bot does work outside a webhook.

```typescript
await bot.initialize();
// ... do work ...
await bot.shutdown();
```

During shutdown, the SDK calls the optional `disconnect()` method on each adapter before disconnecting the state adapter. Adapters use it to clean up platform connections, close WebSockets, or tear down subscriptions. If one adapter's `disconnect()` fails, the remaining adapters and the state adapter still disconnect.

### reviver

Get a `JSON.parse` reviver that deserializes `Thread` and `Message` objects from workflow payloads.

```typescript
const data = JSON.parse(payload, bot.reviver());
await data.thread.post("Hello from workflow!");
```

Threads and channels restored by `bot.reviver()` stay bound to that bot's adapters and state, and restored threads use that bot's streaming defaults, even if another Chat instance is registered later. When using multiple bots, parse each payload with the receiving bot's reviver. This does not isolate state keys if the bots share the same state store.

The binding is not serialized. If a restored object crosses a Workflow step boundary, automatic deserialization uses the registered singleton again. For multiple bots, pass the serialized data and explicitly restore it with the receiving bot's reviver inside the step.

There is also a workflow-safe serialization entrypoint that works without importing the `Chat` runtime. Use it in Vercel Workflow files so serializer registration does not load Node-only runtime dependencies:

```typescript
import { Message, reviver, ThreadImpl } from "chat/serialization";

const data = JSON.parse(payload, reviver) as {
  thread: ThreadImpl;
  message: Message;
};
```

`Message`, `ThreadImpl`, and `ChannelImpl` retain their automatic Workflow serialization when imported from either `chat` or `chat/serialization`. The dedicated entrypoint guarantees their serializer module graph does not load the Node-only `Chat` conversation context.

The standalone reviver resolves adapters lazily, looking them up from the Chat singleton on first access. Call `chat.registerSingleton()` before using thread methods like `post()` (typically inside a `"use step"` function). Once a restored thread or channel resolves its runtime, it retains that Chat instance for its adapter, state, and streaming defaults, even if the singleton changes. Registering the correct bot before first use remains the caller's responsibility; use `bot.reviver()` when the owner must be explicit.

### history

Namespaced access to the History API: cross-platform user history, per-thread reads and cache, and per-channel reads.

```typescript
// User scope: cross-platform, keyed by identity resolver result
await bot.history.user.append(thread, message);
const entries = await bot.history.user.list({ userKey, limit: 20 });
await bot.history.user.delete({ userKey });

// Thread scope: adapter.fetchMessages with cache fallback
const { messages } = await bot.history.thread.list(thread.id, { limit: 20 });

// Channel scope: platform APIs
const { messages: channelMessages } = await bot.history.channel.listMessages(
  channel.id,
  { limit: 10 }
);
const { threads } = await bot.history.channel.listThreads(channel.id, {
  limit: 20,
});
```

See [History API reference](/docs/api/history) for full details and the [History guide](/docs/history) for setup and patterns.

> `bot.transcripts` is a deprecated alias for `bot.history.user`. Accessing either when user history is not configured throws.

---

For a semantic overview of all documentation, see [/sitemap.md](/sitemap.md)

For an index of all available documentation, see [/llms.txt](/llms.txt)

For agent-facing discovery, including API and MCP surfaces, see [/agents.md](/agents.md)
