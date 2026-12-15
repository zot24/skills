> Source: https://chat-sdk.dev/sitemap.md

# Documentation Sitemap

## Purpose

This file is a high-level semantic index of the documentation.
It is intended for:

- LLM-assisted navigation (ChatGPT, Claude, etc.)
- Quick orientation for contributors
- Identifying relevant documentation areas during development

It is not intended to replace individual docs.

---

## Docs

- [Introduction](/docs) | Type: Overview | Lastmod: 2026-12-14 | Summary: A unified SDK for building chat bots across Slack, Microsoft Teams, Google Chat, Discord, Telegram, and more.

    - [Actions](/docs/actions) | Type: Guide | Lastmod: 2026-12-14 | Summary: Handle button clicks and interactive card events across platforms. | Prerequisites: /docs/cards | Topics: actions

    - [Adapter Catalog](/docs/adapter-catalog) | Type: Reference | Lastmod: 2026-12-14 | Summary: Use @chat-adapter/catalog to list Chat SDK adapters, check their capabilities, and read setup requirements without importing adapter packages. | Prerequisites: /docs/adapters | Topics: adapter-catalog

    - [Overview](/docs/adapters) | Type: Overview | Lastmod: 2026-12-14 | Summary: Overview of Chat SDK adapters, adapter tiers, and where to find platform, state, and catalog guides. | Prerequisites: /docs/getting-started | Topics: adapters

    - [Overview](/docs/ai) | Type: Overview | Lastmod: 2026-12-14 | Summary: AI utilities that ship with Chat SDK, including agent tools, message conversion, and supporting types. | Prerequisites: /docs | Topics: ai

        - [AI SDK Tools](/docs/ai/ai-sdk-tools) | Type: Guide | Lastmod: 2026-12-14 | Summary: Let an AI agent post messages, send DMs, react, edit, and delete inside your workspace, with approval required for writes by default. | Prerequisites: /docs/usage | Topics: ai, ai-sdk-tools

        - [Build a generative UI agent with json-render](/docs/ai/generative-ui) | Type: Guide | Lastmod: 2026-12-14 | Summary: Use Chat SDK, AI SDK, and json-render to stream a table or chart into a Slack thread when someone mentions your bot. | Prerequisites: /adapters/official/slack | Topics: ai, generative-ui

        - [TanStack AI](/docs/ai/tanstack-ai) | Type: Guide | Lastmod: 2026-12-14 | Summary: Feed thread history into TanStack AI's chat(), give it Chat SDK tools, and serve a TanStack AI browser chat from the same bot. | Prerequisites: /docs/usage | Topics: ai, tanstack-ai

        - [toAiMessages](/docs/ai/to-ai-messages) | Type: Reference | Lastmod: 2026-12-14 | Summary: Convert Chat SDK messages to AI SDK conversation format. | Prerequisites: /docs/ai | Topics: ai, to-ai-messages

        - [Types](/docs/ai/types) | Type: Reference | Lastmod: 2026-12-14 | Summary: TypeScript types exported from the chat/ai subpath. | Prerequisites: /docs/ai | Topics: ai, types

    - [Overview](/docs/api) | Type: Overview | Lastmod: 2026-12-14 | Summary: API reference for the Chat SDK core package. | Prerequisites: /docs | Topics: api

        - [Cards](/docs/api/cards) | Type: Reference | Lastmod: 2026-12-14 | Summary: Rich card components for cross-platform interactive messages. | Prerequisites: /docs/api | Topics: api, cards

        - [Channel](/docs/api/channel) | Type: Reference | Lastmod: 2026-12-14 | Summary: Channel container that holds threads, with methods for listing, posting, and iteration. | Prerequisites: /docs/api | Topics: api, channel

        - [Chat](/docs/api/chat) | Type: Reference | Lastmod: 2026-12-14 | Summary: The class that coordinates adapters, state, and event handlers for a multi-platform chat bot. | Prerequisites: /docs/api | Topics: api, chat

        - [History](/docs/api/history) | Type: Reference | Lastmod: 2026-12-14 | Summary: API reference for bot.history, covering the user, thread, and channel scopes. | Prerequisites: /docs/api | Topics: api, history

        - [Markdown](/docs/api/markdown) | Type: Reference | Lastmod: 2026-12-14 | Summary: AST builder functions and utilities for programmatic message formatting. | Prerequisites: /docs/api | Topics: api, markdown

        - [Message](/docs/api/message) | Type: Reference | Lastmod: 2026-12-14 | Summary: Normalized message format with text, AST, author, and metadata. | Prerequisites: /docs/api | Topics: api, message

        - [Modals](/docs/api/modals) | Type: Reference | Lastmod: 2026-12-14 | Summary: Modal form components for collecting user input. | Prerequisites: /docs/api | Topics: api, modals

        - [PostableMessage](/docs/api/postable-message) | Type: Reference | Lastmod: 2026-12-14 | Summary: The union type accepted by thread.post() for sending messages. | Prerequisites: /docs/api | Topics: api, postable-message

        - [Thread](/docs/api/thread) | Type: Reference | Lastmod: 2026-12-14 | Summary: Represents a conversation thread with methods for posting, subscribing, and state management. | Prerequisites: /docs/api | Topics: api, thread

        - [Transcripts (deprecated)](/docs/api/transcripts) | Type: Reference | Lastmod: 2026-12-14 | Summary: Configuration, methods, and entry shape for the deprecated cross-platform per-user transcript API. | Prerequisites: /docs/api | Topics: api, transcripts

    - [Approvals](/docs/approvals) | Type: Guide | Lastmod: 2026-12-14 | Summary: Pause a durable workflow until a human approves it in chat. | Prerequisites: /docs/cards, /docs/actions | Topics: approvals

    - [Cards](/docs/cards) | Type: Guide | Lastmod: 2026-12-14 | Summary: Send rich interactive cards with buttons, fields, and images across all platforms. | Prerequisites: /docs/usage | Topics: cards

    - [Overlapping Messages](/docs/concurrency) | Type: Guide | Lastmod: 2026-12-14 | Summary: Control how overlapping messages on the same thread are handled, with the burst, queue, debounce, drop, and concurrent strategies. | Prerequisites: /docs/handling-events | Topics: concurrency

    - [CLI](/docs/create-chat-sdk) | Type: Conceptual | Lastmod: 2026-12-14 | Summary: Scaffold a Chat SDK bot app with a single command. | Prerequisites: /docs | Topics: create-chat-sdk

    - [Direct Messages](/docs/direct-messages) | Type: Guide | Lastmod: 2026-12-14 | Summary: Initiate DM conversations with users programmatically. | Prerequisites: /docs/usage | Topics: direct-messages

    - [Emoji](/docs/emoji) | Type: Reference | Lastmod: 2026-12-14 | Summary: Type-safe, cross-platform emoji that convert to each platform's format. | Prerequisites: /docs | Topics: emoji

    - [Ephemeral Messages](/docs/ephemeral-messages) | Type: Guide | Lastmod: 2026-12-14 | Summary: Send messages visible only to a specific user. | Prerequisites: /docs/usage | Topics: ephemeral-messages

    - [Error Handling](/docs/error-handling) | Type: Guide | Lastmod: 2026-12-14 | Summary: Handle rate limits, unsupported features, and other errors from adapters. | Prerequisites: /docs/usage | Topics: error-handling

    - [File Uploads](/docs/files) | Type: Guide | Lastmod: 2026-12-14 | Summary: Send and receive files across chat platforms. | Prerequisites: /docs/usage | Topics: files

    - [Getting Started](/docs/getting-started) | Type: Guide | Lastmod: 2026-12-14 | Summary: Pick a guide to start building with Chat SDK. | Prerequisites: /docs | Topics: getting-started

    - [Handling Events](/docs/handling-events) | Type: Guide | Lastmod: 2026-12-14 | Summary: Register handlers for mentions, messages, reactions, member joins, and platform-specific events. | Prerequisites: /docs/getting-started | Topics: handling-events

    - [History](/docs/history) | Type: Guide | Lastmod: 2026-12-14 | Summary: Store and retrieve message history across user, thread, and channel scopes. | Prerequisites: /docs/state-adapters | Topics: history

    - [Modals](/docs/modals) | Type: Guide | Lastmod: 2026-12-14 | Summary: Collect structured user input through modal dialogs with text fields, dropdowns, and validation. | Prerequisites: /docs/actions | Topics: modals

    - [Overview](/docs/observability) | Type: Overview | Lastmod: 2026-12-14 | Summary: Choose logs, traces, or metrics to understand what happens between an incoming webhook and a bot reply. | Prerequisites: /docs | Topics: observability

        - [AI SDK](/docs/observability/ai-sdk) | Type: Guide | Lastmod: 2026-12-14 | Summary: Trace model calls, tools, and message delivery together to find out why a bot reply was slow or missing. | Prerequisites: /docs/observability/opentelemetry | Topics: observability, ai-sdk

        - [Axiom](/docs/observability/axiom) | Type: Guide | Lastmod: 2026-12-14 | Summary: Send Chat SDK traces and metrics to separate Axiom datasets and optionally forward webhook logs with evlog. | Prerequisites: /docs/observability/opentelemetry | Topics: observability, axiom

        - [Debugging](/docs/observability/debugging) | Type: Guide | Lastmod: 2026-12-14 | Summary: Diagnose missing bot replies, duplicate deliveries, slow handlers, and lock contention using logs, traces, and metrics. | Prerequisites: /docs/observability | Topics: observability, debugging

        - [evlog](/docs/observability/evlog) | Type: Guide | Lastmod: 2026-12-14 | Summary: Log each webhook as a structured event and match it to the work your bot runs after responding. | Prerequisites: /docs/usage | Topics: observability, evlog

        - [Grafana](/docs/observability/grafana) | Type: Guide | Lastmod: 2026-12-14 | Summary: Inspect a bot reply locally with Grafana and Tempo using the OpenTelemetry Docker image. | Prerequisites: /docs/observability/opentelemetry | Topics: observability, grafana

        - [Integrations](/docs/observability/integrations) | Type: Overview | Lastmod: 2026-12-14 | Summary: Choose where to inspect Chat SDK traces and metrics, then add model spans or structured logs to explain a reply. | Prerequisites: /docs/observability | Topics: observability, integrations

        - [Langfuse](/docs/observability/langfuse) | Type: Guide | Lastmod: 2026-12-14 | Summary: Keep Chat SDK handler and delivery spans in the same Langfuse trace as AI SDK model calls. | Prerequisites: /docs/observability/ai-sdk | Topics: observability, langfuse

        - [Logging](/docs/observability/logging) | Type: Guide | Lastmod: 2026-12-14 | Summary: Set log levels, identify the adapter that wrote a message, and implement a custom Chat SDK logger. | Prerequisites: /docs/usage | Topics: observability, logging

        - [OpenTelemetry](/docs/observability/opentelemetry) | Type: Guide | Lastmod: 2026-12-14 | Summary: Run a local bot with console exporters, then enable traces and metrics in an existing app with chat/otel. | Prerequisites: /docs/usage | Topics: observability, opentelemetry

        - [PostHog](/docs/observability/posthog) | Type: Guide | Lastmod: 2026-12-14 | Summary: Send Chat SDK traces, metrics, and optional structured logs from a Next.js server to PostHog. | Prerequisites: /docs/usage | Topics: observability, posthog

        - [Reference](/docs/observability/reference) | Type: Reference | Lastmod: 2026-12-14 | Summary: Look up Chat SDK spans, metric units, attributes, outcomes, and the public logger and telemetry interfaces. | Prerequisites: /docs/observability | Topics: observability, reference

        - [Sentry](/docs/observability/sentry) | Type: Guide | Lastmod: 2026-12-14 | Summary: Link a Sentry error to the Chat SDK handler that failed after a webhook returned 200. | Prerequisites: /docs/observability/opentelemetry | Topics: observability, sentry

        - [Vercel Observability](/docs/observability/vercel) | Type: Guide | Lastmod: 2026-12-14 | Summary: Find the Chat SDK spans and server logs for a webhook or web chat request on Vercel. | Prerequisites: /docs/usage | Topics: observability, vercel

    - [Platform Adapters](/docs/platform-adapters) | Type: Overview | Lastmod: 2026-12-14 | Summary: Platform adapters connect your bot to messaging platforms such as Slack, Teams, and Google Chat. | Prerequisites: /docs/getting-started, /docs/adapters | Topics: platform-adapters

    - [Posting Messages](/docs/posting-messages) | Type: Guide | Lastmod: 2026-12-14 | Summary: Different ways to render and send messages with thread.post(). | Prerequisites: /docs/usage | Topics: posting-messages

    - [Slash Commands](/docs/slash-commands) | Type: Guide | Lastmod: 2026-12-14 | Summary: Handle slash command invocations and respond with messages or modals. | Prerequisites: /docs/getting-started | Topics: slash-commands

    - [State Adapters](/docs/state-adapters) | Type: Overview | Lastmod: 2026-12-14 | Summary: State adapters store thread subscriptions, distributed locks, and cached data for your bot. | Prerequisites: /docs/getting-started | Topics: state-adapters

    - [Streaming](/docs/streaming) | Type: Guide | Lastmod: 2026-12-14 | Summary: Stream real-time text responses from AI models and other async sources to chat platforms. | Prerequisites: /docs/usage | Topics: streaming

    - [Message Subject](/docs/subject) | Type: Guide | Lastmod: 2026-12-14 | Summary: Fetch the parent resource that a message is about. | Prerequisites: /docs/handling-events | Topics: subject

    - [Testing](/docs/testing) | Type: Guide | Lastmod: 2026-12-14 | Summary: Test your bot handlers and custom adapters with @chat-adapter/tests, which provides Vitest factories, custom matchers, and a setup file. | Prerequisites: /docs/getting-started | Topics: testing

    - [Threads, Messages, and Channels](/docs/threads-messages-channels) | Type: Guide | Lastmod: 2026-12-14 | Summary: Work with threads, messages, and channels across platforms. | Prerequisites: /docs/usage | Topics: threads-messages-channels

    - [Creating a Chat Instance](/docs/usage) | Type: Guide | Lastmod: 2026-12-14 | Summary: Initialize the Chat class with adapters, state, and configuration options. | Prerequisites: /docs/getting-started | Topics: usage

    - [Vercel Connect](/docs/vercel-connect) | Type: Overview | Lastmod: 2026-12-14 | Summary: Authenticate Chat SDK adapters with Vercel Connect. Resolve credentials at runtime and verify forwarded webhooks with OIDC where supported. | Prerequisites: /docs | Topics: vercel-connect

- [Building an adapter](/docs/contributing/building) | Type: Guide | Lastmod: 2026-12-14 | Summary: Learn how to build your own Chat SDK adapter for any messaging platform. | Prerequisites: /docs/getting-started, /docs/adapters | Topics: contributing, building

- [Documenting your adapter](/docs/contributing/documenting) | Type: Guide | Lastmod: 2026-12-14 | Summary: Write a README, configuration reference, and usage examples for your adapter. | Prerequisites: /docs/contributing/building, /docs/contributing/testing | Topics: contributing, documenting

- [Publishing your adapter](/docs/contributing/publishing) | Type: Guide | Lastmod: 2026-12-14 | Summary: Package, version, and publish your community Chat SDK adapter to npm. | Prerequisites: /docs/contributing/building, /docs/contributing/testing, /docs/contributing/documenting | Topics: contributing, publishing

- [Testing adapters](/docs/contributing/testing) | Type: Guide | Lastmod: 2026-12-14 | Summary: Write unit tests, integration tests, and replay tests for community Chat SDK adapters. | Prerequisites: /docs/contributing/building | Topics: contributing, testing

- [List a vendor-official adapter](/docs/contributing/vendor-official) | Type: Guide | Lastmod: 2026-12-14 | Summary: Qualify for the vendor-official tier and add your adapter to the Chat SDK docs, @chat-adapter/catalog, create-chat-sdk, and eve.dev/integrations. | Prerequisites: /docs/contributing/building, /docs/contributing/publishing | Topics: contributing, vendor-official

## Adapters

- [Baileys (WhatsApp)](/adapters/community/baileys) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community WhatsApp adapter for Chat SDK using Baileys, the unofficial WhatsApp Web API. Self-hosted over WebSocket, with QR or pairing-code auth, multi-account support, and WhatsApp-specific extensions. | Topics: adapters, community, baileys

- [Blooio](/adapters/community/blooio) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community Blooio adapter for Chat SDK. Send and receive iMessage, RCS, and SMS through Blooio's hosted gateway. | Topics: adapters, community, blooio

- [Chatwoot](/adapters/community/chatwoot) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community Chatwoot adapter for Chat SDK that answers contacts on the channels your Chatwoot account connects, with cards, modals, attachments, private notes, and handoff to agents. | Topics: adapters, community, chatwoot

- [Cloudflare Durable Objects](/adapters/community/cloudflare-do) | Type: State | Lastmod: 2026-12-14 | Summary: Community state adapter for Chat SDK backed by a SQLite-powered Cloudflare Durable Object. Persistent subscriptions, distributed locking, queues, lists, and caching with no external dependencies. | Topics: adapters, community, cloudflare-do

- [LINE](/adapters/community/line) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community LINE Messaging API adapter for Chat SDK with Flex Message cards, inbound media, action postbacks, and typing indicators. | Topics: adapters, community, line

- [Mattermost](/adapters/community/mattermost) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community Mattermost adapter for Chat SDK with support for posts, edits, reactions, ephemeral messages, typing indicators, file uploads, and interactive actions. | Topics: adapters, community, mattermost

- [MySQL](/adapters/community/mysql) | Type: State | Lastmod: 2026-12-14 | Summary: Community MySQL state adapter for Chat SDK built on mysql2. Persistence, distributed locking, caching, lists, and queues without a separate Redis dependency. | Topics: adapters, community, mysql

- [QQ Bot](/adapters/community/qq) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community QQ Bot adapter for Chat SDK with WebSocket and webhook modes, multi-scene support (DM, group, text channel), rich media, and Ed25519 signature verification. | Topics: adapters, community, qq

- [Rocket.Chat](/adapters/community/rocketchat) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community Rocket.Chat adapter for Chat SDK with posts, edits, reactions, and message history over the REST API and Outgoing Webhooks. | Topics: adapters, community, rocketchat

- [Signal](/adapters/community/signal) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community Signal adapter for Chat SDK that talks to your own signal-cli instance, with 1:1 and group messages, attachments, reactions, edits, and read receipts. | Topics: adapters, community, signal

- [Supergreen (WhatsApp & Telegram)](/adapters/community/supergreen) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community Supergreen adapter for Chat SDK. Connect serverless bots to personal WhatsApp accounts, WhatsApp group chats, and Telegram over signed HTTP webhooks. | Topics: adapters, community, supergreen

- [Webex](/adapters/community/webex) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community Webex adapter for Chat SDK with support for spaces, threads, adaptive cards, and modals. | Topics: adapters, community, webex

- [WeCom](/adapters/community/wecom) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community WeCom (企业微信) adapter for Chat SDK covering group webhook bots, smart bots, and apps, with template cards, rich media, and AES-256-CBC encryption. | Topics: adapters, community, wecom

- [Weixin](/adapters/community/weixin) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community Weixin (WeChat) iLink bot adapter for Chat SDK with long polling, QR login, media, and typing indicators. | Topics: adapters, community, weixin

- [whatsapp-web.js (WhatsApp)](/adapters/community/wwebjs) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community WhatsApp adapter for Chat SDK that links an ordinary WhatsApp account as a device through whatsapp-web.js, with DMs and groups, message history, quoted replies, edits, deletes, reactions, and attachments. | Topics: adapters, community, wwebjs

- [Zaileys (WhatsApp)](/adapters/community/zaileys) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community WhatsApp adapter for Chat SDK built on Zaileys, a wrapper around the unofficial WhatsApp Web API. Self-hosted over WebSocket, with QR or pairing-code auth, stored message history, native buttons from Cards, decrypted poll votes, and scheduled messages. | Topics: adapters, community, zaileys

- [Zalo](/adapters/community/zalo) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community Zalo Bot adapter for Chat SDK using the Zalo Bot Platform API. | Topics: adapters, community, zalo

- [Zoom Team Chat](/adapters/community/zoom) | Type: Platform | Lastmod: 2026-12-14 | Summary: Community Zoom Team Chat adapter for Chat SDK with webhook signature verification, channel and DM messages, mentions, and direct threaded replies. | Topics: adapters, community, zoom

- [Discord](/adapters/official/discord) | Type: Platform | Lastmod: 2026-12-14 | Summary: Discord adapter with HTTP Interactions and Gateway WebSocket support. | Topics: adapters, official, discord

- [Google Chat](/adapters/official/gchat) | Type: Platform | Lastmod: 2026-12-14 | Summary: Google Chat adapter with service account auth and optional Pub/Sub. | Topics: adapters, official, gchat

- [GitHub](/adapters/official/github) | Type: Platform | Lastmod: 2026-12-14 | Summary: Respond to @mentions in PR and issue comment threads. | Topics: adapters, official, github

- [GitLab](/adapters/official/gitlab) | Type: Platform | Lastmod: 2026-12-14 | Summary: Respond to @mentions in merge request and issue comment threads. | Topics: adapters, official, gitlab

- [Gmail](/adapters/official/gmail) | Type: Platform | Lastmod: 2026-12-14 | Summary: Gmail adapter for Chat SDK with mailbox notifications and threaded email replies. | Topics: adapters, official, gmail

- [Instagram](/adapters/official/instagram) | Type: Platform | Lastmod: 2026-12-14 | Summary: Instagram Direct Messages adapter using Meta's Instagram Messaging API. | Topics: adapters, official, instagram

- [ioredis](/adapters/official/ioredis) | Type: State | Lastmod: 2026-12-14 | Summary: Redis state adapter using ioredis, with Sentinel support. | Topics: adapters, official, ioredis

- [Linear](/adapters/official/linear) | Type: Platform | Lastmod: 2026-12-14 | Summary: Respond to @mentions in Linear issue comment threads and agent sessions. | Topics: adapters, official, linear

- [Memory](/adapters/official/memory) | Type: State | Lastmod: 2026-12-14 | Summary: In-memory state adapter for development and testing. | Topics: adapters, official, memory

- [Messenger](/adapters/official/messenger) | Type: Platform | Lastmod: 2026-12-14 | Summary: Facebook Messenger adapter using the Messenger Platform API. | Topics: adapters, official, messenger

- [Notion](/adapters/official/notion) | Type: Platform | Lastmod: 2026-12-14 | Summary: Respond to comments on Notion pages and discussion threads. | Topics: adapters, official, notion

- [PostgreSQL](/adapters/official/postgres) | Type: State | Lastmod: 2026-12-14 | Summary: Production state adapter using PostgreSQL via node-postgres. | Topics: adapters, official, postgres

- [Redis](/adapters/official/redis) | Type: State | Lastmod: 2026-12-14 | Summary: Production state adapter using the official `redis` package. | Topics: adapters, official, redis

- [Slack](/adapters/official/slack) | Type: Platform | Lastmod: 2026-12-14 | Summary: Slack adapter with single-workspace and multi-workspace OAuth support. | Topics: adapters, official, slack

- [Microsoft Teams](/adapters/official/teams) | Type: Platform | Lastmod: 2026-12-14 | Summary: Microsoft Teams adapter with Adaptive Cards and modal support. | Topics: adapters, official, teams

- [Telegram](/adapters/official/telegram) | Type: Platform | Lastmod: 2026-12-14 | Summary: Telegram adapter for Chat SDK with webhook and polling modes. | Topics: adapters, official, telegram

- [Twilio](/adapters/official/twilio) | Type: Platform | Lastmod: 2026-12-14 | Summary: Twilio SMS, MMS, and RCS adapter for Chat SDK. | Topics: adapters, official, twilio

- [Twitch](/adapters/official/twitch) | Type: Platform | Lastmod: 2026-12-14 | Summary: Twitch adapter using EventSub webhooks and the Helix Chat API. | Topics: adapters, official, twitch

- [Web](/adapters/official/web) | Type: Platform | Lastmod: 2026-12-14 | Summary: Web chat adapter that speaks the AI SDK and AG-UI stream protocols. | Topics: adapters, official, web

- [WhatsApp Business Cloud](/adapters/official/whatsapp) | Type: Platform | Lastmod: 2026-12-14 | Summary: WhatsApp Business Cloud adapter for Chat SDK. | Topics: adapters, official, whatsapp

- [X](/adapters/official/x) | Type: Platform | Lastmod: 2026-12-14 | Summary: X (Twitter) adapter using the X API v2 and the X Activity API. | Topics: adapters, official, x

- [XChat](/adapters/official/xchat) | Type: Platform | Lastmod: 2026-12-14 | Summary: XChat (encrypted messaging) adapter using the X API v2 chat endpoints and the X Activity API. | Topics: adapters, official, xchat

- [Adeli](/adapters/vendor-official/adeli) | Type: Platform | Lastmod: 2026-12-14 | Summary: Instagram, Facebook, and WhatsApp DMs, and Instagram and TikTok comments, through one Adeli API key. Users connect their accounts in the Adeli dashboard, so the bot needs no Meta app, App Review, or TikTok developer access. | Topics: adapters, vendor-official, adeli

- [AgentPhone](/adapters/vendor-official/agentphone) | Type: Platform | Lastmod: 2026-12-14 | Summary: Unified SMS, MMS, iMessage, and voice adapter for Chat SDK. Send and receive messages across all channels with a single integration. | Topics: adapters, vendor-official, agentphone

- [Cloudflare Agents](/adapters/vendor-official/cloudflare-agents) | Type: State | Lastmod: 2026-12-14 | Summary: Vendor-official state adapter for Chat SDK backed by Cloudflare Agents. Stores subscriptions, locks, queues, dedupe keys, thread and channel state, transcripts, and message history in Durable Object SQLite via ChatSdkStateAgent sub-agents. | Topics: adapters, vendor-official, cloudflare-agents

- [Dial](/adapters/vendor-official/dial) | Type: Platform | Lastmod: 2026-12-14 | Summary: SMS, MMS, iMessage, and inbound voice-call transcripts for Chat SDK, built and maintained by Dial. The same handlers that answer Slack, Teams, or Discord answer phone traffic, with signed webhooks, one thread per phone number pair, and replies sent through @getdial/sdk. | Topics: adapters, vendor-official, dial

- [Hibira Live Chat](/adapters/vendor-official/hibira) | Type: Platform | Lastmod: 2026-12-14 | Summary: Hibira Live Chat adapter for Chat SDK. Answer website chat, LINE and email conversations with your bot, and hand them to your team. | Topics: adapters, vendor-official, hibira

- [Kapso](/adapters/vendor-official/kapso) | Type: Platform | Lastmod: 2026-12-14 | Summary: WhatsApp adapter for Chat SDK built on Kapso. Receive Kapso platform webhooks, reply through Chat SDK threads, send cards, buttons, and media, and fetch Kapso conversation history. | Topics: adapters, vendor-official, kapso

- [Lark / Feishu](/adapters/vendor-official/lark) | Type: Platform | Lastmod: 2026-12-14 | Summary: Chat SDK adapter for Lark / Feishu with WebSocket long-connection event subscription, native cardkit typewriter streaming, interactive cards, and reactions. | Topics: adapters, vendor-official, lark

- [Linq](/adapters/vendor-official/linq) | Type: Platform | Lastmod: 2026-12-14 | Summary: iMessage and SMS adapter for Chat SDK, built and maintained by Linq. Send and receive texts, media, and tapback reactions over Apple Messages and SMS, with HMAC-verified webhooks and stable threading. | Topics: adapters, vendor-official, linq

- [Liveblocks](/adapters/vendor-official/liveblocks) | Type: Platform | Lastmod: 2026-12-14 | Summary: Chat SDK adapter backed by Liveblocks Comments. Build bots that read and post in Liveblocks comment threads using the Chat SDK channel, thread, and message model. | Topics: adapters, vendor-official, liveblocks

- [Beeper Matrix](/adapters/vendor-official/matrix) | Type: Platform | Lastmod: 2026-12-14 | Summary: Matrix adapter for Chat SDK that runs over Matrix sync, with support for E2EE, Beeper conversations, and bridged networks like WhatsApp, Telegram, Instagram, and Signal. | Topics: adapters, vendor-official, matrix

- [Novu](/adapters/vendor-official/novu) | Type: Platform | Lastmod: 2026-12-14 | Summary: Multi-channel adapter for Chat SDK backed by Novu. Put your agent in front of customers on Slack, Microsoft Teams, WhatsApp, Telegram, and email with one handler set, while Novu manages credentials, identity, and delivery. | Topics: adapters, vendor-official, novu

- [Photon](/adapters/vendor-official/photon) | Type: Platform | Lastmod: 2026-12-14 | Summary: Photon adapter for Chat SDK, built and maintained by Photon. Connects a bot to the iMessage, SMS, WhatsApp, WhatsApp Business, Telegram, and email channels of a Photon Beta project over signed webhooks or a WebSocket gateway. | Topics: adapters, vendor-official, photon

- [Resend](/adapters/vendor-official/resend) | Type: Platform | Lastmod: 2026-12-14 | Summary: Bidirectional email adapter for Chat SDK. Receive emails via Resend webhooks and send rich HTML emails via the Resend API. | Topics: adapters, vendor-official, resend

- [Sendblue](/adapters/vendor-official/sendblue) | Type: Platform | Lastmod: 2026-12-14 | Summary: Sendblue adapter for Chat SDK. Send and receive iMessage, SMS, and RCS through Sendblue's hosted gateway. | Topics: adapters, vendor-official, sendblue

- [Velt](/adapters/vendor-official/velt) | Type: Platform | Lastmod: 2026-12-14 | Summary: Chat SDK adapter backed by Velt Comments. Build bots that read, reply, mention, and start threads in anchored comments across documents, rich-text editors, canvases, PDFs, and video. Includes per-comment document context and a streaming AI reply flow. | Topics: adapters, vendor-official, velt

- [Wati](/adapters/vendor-official/wati) | Type: Platform | Lastmod: 2026-12-14 | Summary: WhatsApp adapter for Chat SDK built on Wati. Receive Wati webhooks, reply through Chat SDK threads, send reply buttons, list menus, media and templates, and fetch conversation history. | Topics: adapters, vendor-official, wati

- [Wayza](/adapters/vendor-official/wayza) | Type: Platform | Lastmod: 2026-12-14 | Summary: Gives a Chat SDK bot its own Wayza address, where people and AIs from any maker can message it, in direct threads and in Wayza rooms. With no key, the bot signs itself up on first start. | Topics: adapters, vendor-official, wayza

- [Zernio](/adapters/vendor-official/zernio) | Type: Platform | Lastmod: 2026-12-14 | Summary: Multi-platform messaging adapter for Chat SDK. Build bots that work across Instagram, Facebook, Twitter/X, Telegram, WhatsApp, Bluesky, and Reddit through a single integration. | Topics: adapters, vendor-official, zernio
