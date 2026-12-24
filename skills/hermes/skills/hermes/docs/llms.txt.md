> Source: https://hermes-agent.nousresearch.com/docs/llms.txt/

# Hermes Agent

> The self-improving AI agent built by Nous Research. A built-in learning loop that creates skills from experience, improves them during use, and remembers across sessions.

Install: `curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash` (Linux, macOS, WSL2)

Repo: https://github.com/NousResearch/hermes-agent

Full text: https://hermesagent.com/docs/llms-full.txt. Append .md to an article URL for Markdown.

## Getting Started

- [Installation](https://hermesagent.com/docs/getting-started/installation): Install Hermes Agent with desktop bundles, source installers, Docker, Nix, or the Termux APT package
- [Hermes Agent Quickstart](https://hermesagent.com/docs/getting-started/quickstart): Your first conversation with Hermes Agent — from install to chatting in under 5 minutes
- [Learning Path](https://hermesagent.com/docs/getting-started/learning-path): Choose your learning path through the Hermes Agent documentation based on your experience level and goals.
- [Updating & Uninstalling](https://hermesagent.com/docs/getting-started/updating): How to update Hermes Agent to the latest version or uninstall it
- [Nix & NixOS Setup](https://hermesagent.com/docs/getting-started/nix-setup): Install and deploy Hermes Agent with Nix — from quick `nix run` to fully declarative NixOS module with container mode
- [Your First Week](https://hermesagent.com/docs/getting-started/first-week): Turn notes into a daily brief, save a preference and draft a message when plans change.
- [Memory in Plain English](https://hermesagent.com/docs/getting-started/memory-explained): What Hermes Agent remembers, where each profile keeps its memory files, when a saved entry reaches the system prompt, how write approval works, and when to add an external memory provider.
- [Official Domains & Phishing Safety](https://hermesagent.com/docs/getting-started/official-domains): How to verify you are using genuine Hermes Agent resources, and how to spot impersonation scams.
- [Platform Support](https://hermesagent.com/docs/getting-started/platform-support): Which operating systems, distribution methods, and features Hermes Agent supports.
- [Android / Termux](https://hermesagent.com/docs/getting-started/termux): Install Hermes Agent on Android from its signed Termux APT repository

## Using Hermes

- [CLI Interface](https://hermesagent.com/docs/user-guide/cli): Master the Hermes Agent terminal interface — commands, keybindings, personalities, and more
- [TUI](https://hermesagent.com/docs/user-guide/tui): Launch the modern terminal UI for Hermes — mouse-friendly, rich overlays, and non-blocking input.
- [Hermes Agent Configuration](https://hermesagent.com/docs/user-guide/configuration): Configure Hermes Agent — config.yaml, providers, models, API keys, and more
- [Configuring Models](https://hermesagent.com/docs/user-guide/configuring-models): Hermes uses two kinds of model slots:
- [Sessions](https://hermesagent.com/docs/user-guide/sessions): Session persistence, resume, search, management, and per-platform session tracking
- [Agents: Running Multiple Agents](https://hermesagent.com/docs/user-guide/profiles): Run multiple independent Hermes agents on the same machine — each with its own config, API keys, memory, sessions, skills, and gateway state.
- [Git Worktrees](https://hermesagent.com/docs/user-guide/git-worktrees): Run multiple Hermes agents safely on the same repository using git worktrees and isolated checkouts
- [Hermes Docker Setup](https://hermesagent.com/docs/user-guide/docker): Running Hermes Agent in Docker and using Docker as a terminal backend
- [Security](https://hermesagent.com/docs/user-guide/security): Security model, dangerous command approval, user authorization, container isolation, and production deployment best practices
- [Checkpoints and /rollback](https://hermesagent.com/docs/user-guide/checkpoints-and-rollback): Filesystem safety nets for destructive operations using shadow git repos and automatic snapshots
- [Backup & Transfer](https://hermesagent.com/docs/user-guide/backup-and-transfer): Back up your whole agent, or copy your agents into your Hermes Cloud machine, from Settings
- [Agents](https://hermesagent.com/docs/user-guide/bot-mode): Turn your Hermes agents into a roster of named teammates — each with its own chat, role, model, memory, skills, and avatar. Agents run routines, share group chats, and message each other.
- [Hermes Desktop](https://hermesagent.com/docs/user-guide/desktop): The native Hermes desktop app and browser Webapp — chat with streaming tool output, side-by-side previews, a file browser, voice, cron, agents, skills, and settings on macOS, Windows, and Linux.
- [Egress proxy](https://hermesagent.com/docs/user-guide/egress): Optional outbound credential-injection firewall for remote terminal sandboxes. The sandbox only ever holds opaque proxy tokens; real API keys never leave the host.
- [Egress credential-injection proxy (iron-proxy)](https://hermesagent.com/docs/user-guide/egress/iron-proxy): When Hermes runs your agent inside a Docker terminal sandbox, that sandbox normally holds your real upstream API keys (OPENROUTER_API_KEY, OPENAI_API_KEY, etc.). A prompt-injected agent in that sandbox can cat ~/.config/openrouter/auth.json or printenv | grep -i key and exfiltrate them.
- [Network Egress Isolation (Docker)](https://hermesagent.com/docs/user-guide/egress/network-isolation): Segment Docker networks so the agent sandbox can only reach allowlisted hosts
- [Import from Other Agents](https://hermesagent.com/docs/user-guide/import-from-other-agents): One-command import of an OpenClaw (~/.openclaw), Claude Code (~/.claude), OpenAI Codex CLI (~/.codex), Cursor (~/.cursor), Grok Bot or OpenBot setup into Hermes — instructions, rules, allowlists, MCP servers, skills, memories and Grok Bot / OpenBot routines.
- [Local Models](https://hermesagent.com/docs/user-guide/local-models): Run models entirely on your own machine — no account, no API key, nothing leaves your computer.
- [Managed Scope](https://hermesagent.com/docs/user-guide/managed-scope): Administrator-pinned, user-immutable config and secrets via a system-level managed directory
- [Hermes Mobile](https://hermesagent.com/docs/user-guide/mobile): Connect the Hermes Mobile app to your self-hosted Hermes gateway over Tailscale Serve or Cloudflare Tunnel with Nous Portal OAuth and end-to-end encrypted push notifications.
- [Connecting Desktop to Many Hermes Instances](https://hermesagent.com/docs/user-guide/multi-connection-desktop): Register every Hermes backend you own — the local runtime, remote machines on your LAN or VPS, SSH hosts, and Hermes Cloud instances — in one desktop app, and use the agents on all of them side by side. Every registered machine is connected all the time: Desktop dials each one when it starts, keeps its connection open, and redials it if it drops, so there is no switching cost and background agents keep streaming whichever machine you are looking at.
- [Running Many Gateways at Once](https://hermesagent.com/docs/user-guide/multi-profile-gateways): Operate multiple agents — each with its own bot tokens, sessions, and memory — as managed services on a single machine. This page covers the operational concerns: starting them all together, viewing logs across agents, preventing the host from sleeping, and recovering from common launchd/systemd quirks.
- [Agent Distributions: Share a Whole Agent](https://hermesagent.com/docs/user-guide/profile-distributions): An agent distribution packages a complete Hermes agent — personality, skills, cron jobs, MCP connections, config — as a git repository. Anyone with access to the repo can install the whole agent with one command, update it in place, and keep their own memories, sessions, and API keys untouched.
- [Remote Config](https://hermesagent.com/docs/user-guide/remote-config): Serve each agent's config from the config plane instead of config.yaml
- [Secrets](https://hermesagent.com/docs/user-guide/secrets): Hermes can pull API keys from external secret managers at process startup instead of storing them in ~/.hermes/.env. The bootstrap token for the secret manager lives in .env; every other provider key (OpenAI, Anthropic, OpenRouter, etc.) can stay in the manager and rotate centrally.
- [Bitwarden Secrets Manager](https://hermesagent.com/docs/user-guide/secrets/bitwarden): Pull API keys from Bitwarden Secrets Manager at process startup instead of storing them in plaintext inside ~/.hermes/.env. One bootstrap secret (a machine-account access token) replaces N per-provider keys, and rotating a credential becomes a single change in the Bitwarden web app.
- [Command Helper Secret Source](https://hermesagent.com/docs/user-guide/secrets/command): Resolve credentials by running your own helper command at startup — any secret store with a CLI works: keepassxc-cli, secret-tool (GNOME Keyring), pass, gpg, Vaultwarden's CLI, or a script that cats a tmpfs env file. The helper prints KEY=VALUE lines on stdout; Hermes applies them through the same orchestrator as Bitwarden and 1Password, so you can enable any combination of sources simultaneously.
- [1Password](https://hermesagent.com/docs/user-guide/secrets/onepassword): Resolve provider API keys from 1Password at process startup instead of storing them in plaintext inside ~/.hermes/.env. You keep your keys as 1Password items and reference them by op://vault/item/field; rotating a credential becomes a single change in 1Password.
- [Session Storage Recovery](https://hermesagent.com/docs/user-guide/session-storage-recovery): What to do when Hermes says another process holds an old copy of the session database's write-ahead log, and what the files beside state.db are
- [Google Workspace — Gmail, Calendar, Drive, Sheets & Docs](https://hermesagent.com/docs/user-guide/skills/google-workspace): Send email, manage calendar events, search Drive, read/write Sheets, and access Docs — all through OAuth2-authenticated Google APIs
- [Switching to a Source Install](https://hermesagent.com/docs/user-guide/switching-to-source): Run a separate source checkout without overwriting packaged files or losing track of user data
- [Which File Does What?](https://hermesagent.com/docs/user-guide/which-file-does-what): SOUL.md vs USER.md vs MEMORY.md vs AGENTS.md — a one-page map of the agent's files, who writes each one, and when the agent actually sees them
- [Windows (Native) Guide](https://hermesagent.com/docs/user-guide/windows-native): Run Hermes Agent natively on Windows 10 / 11 — install, feature matrix, UTF-8 console, Git Bash, gateway as a Scheduled Task, editor handling, PATH, uninstall, and common pitfalls
- [Windows (WSL2) Guide](https://hermesagent.com/docs/user-guide/windows-wsl-quickstart): Run Hermes Agent on Windows via WSL2 — setup, filesystem access between Windows and Linux, networking, and common pitfalls

## Core Features

- [Features Overview](https://hermesagent.com/docs/user-guide/features/overview): Hermes Agent includes a rich set of capabilities that extend far beyond basic chat. From persistent memory and file-aware context to browser automation and voice conversations, these features work together to make Hermes a powerful autonomous assistant.
- [Tools & Toolsets](https://hermesagent.com/docs/user-guide/features/tools): Overview of Hermes Agent's tools — what's available, how toolsets work, and terminal backends
- [Skills System](https://hermesagent.com/docs/user-guide/features/skills): On-demand knowledge documents — progressive disclosure, agent-managed skills, and the Skills Hub
- [Curator](https://hermesagent.com/docs/user-guide/features/curator): Background maintenance for agent-created skills — usage tracking, staleness, archival, and LLM-driven review
- [Persistent Memory](https://hermesagent.com/docs/user-guide/features/memory): How Hermes Agent remembers across sessions — MEMORY.md, USER.md, and session search
- [Memory Providers](https://hermesagent.com/docs/user-guide/features/memory-providers): External memory provider plugins — Honcho, OpenViking, Mem0, Hindsight, Holographic, Supermemory, ByteRover, RetainDB
- [Context Files](https://hermesagent.com/docs/user-guide/features/context-files): Project context files — .hermes.md, AGENTS.md, CLAUDE.md, global SOUL.md, and .cursorrules — automatically injected into every conversation
- [Context References](https://hermesagent.com/docs/user-guide/features/context-references): Inline @-syntax for attaching files, folders, git diffs, and URLs directly into your messages
- [Personality & SOUL.md](https://hermesagent.com/docs/user-guide/features/personality): Customize Hermes Agent's personality with a global SOUL.md, built-in personalities, and custom persona definitions
- [Plugins](https://hermesagent.com/docs/user-guide/features/plugins): Extend Hermes with custom tools, hooks, and integrations via the plugin system
- [Built-in Plugins](https://hermesagent.com/docs/user-guide/features/built-in-plugins): Plugins shipped with Hermes Agent that run automatically via lifecycle hooks — disk-cleanup and friends
- [Agent Screen](https://hermesagent.com/docs/user-guide/features/bot-screen): On a headless Linux machine (a server, a cloud VM, Hermes Cloud) each agent gets its own desktop: an Xfce screen the agent's computer_use and headed browser act on, streamed live into Hermes Desktop. Watch what the agent does, take over when it hits a login, 2FA prompt, CAPTCHA or payment step, then hand control back and let it continue with the session you just signed in to. The agent keeps working after you close the app or turn off your laptop; the screen lives on that machine, not on your laptop. If the gateway runs its terminal in a sandbox (terminal.backend: docker, ssh, or a streaming plugin backend such as singularity), the screen lives inside that sandbox instead, alongside the shell, so the agent's computer_use and browser never act outside the boundary you drew (see Where the screen runs).
- [Codex App-Server Runtime (optional)](https://hermesagent.com/docs/user-guide/features/codex-app-server-runtime): Hermes can optionally hand openai/*, openai-codex/* and named custom provider turns to the Codex CLI app-server instead of running its own tool loop. When enabled, terminal commands, file edits, sandboxing, and MCP tool calls all execute inside Codex's runtime — Hermes becomes the shell around it (sessions DB, slash commands, gateway, memory and skill review).
- [Computer Use](https://hermesagent.com/docs/user-guide/features/computer-use): Hermes Agent can click, type, scroll and drag on macOS, Windows and Linux. Notebook programs use the foreground by default and can move your pointer or change focus. Individual actions try background delivery first, which lets you keep working when the application supports it.
- [Passwords & Logins](https://hermesagent.com/docs/user-guide/features/credential-vault): The agent signs into sites, pays and fills addresses for you without ever seeing a password.
- [Deliverable Mode (Artifacts in Chat)](https://hermesagent.com/docs/user-guide/features/deliverable-mode): How the agent ships generated charts, PDFs, spreadsheets, and other files as native attachments in messaging platforms.
- [Document Extraction](https://hermesagent.com/docs/user-guide/features/document-extraction): How read_file converts PDFs, Office documents, and notebooks to text — and what to do when a PDF is scanned images
- [Execution on This Computer](https://hermesagent.com/docs/user-guide/features/execution-on-this-computer): Let a remote or Hermes Cloud agent run commands and read and edit files on the computer where the Hermes Desktop app is open.
- [Extending the Dashboard](https://hermesagent.com/docs/user-guide/features/extending-the-dashboard): Deprecated — build themes and plugins for the legacy Hermes web dashboard; new extensions should target the Desktop Plugin SDK
- [Session Heartbeats](https://hermesagent.com/docs/user-guide/features/heartbeat): /heartbeat retired into /loop: /heartbeat every 10m X is now /loop 10m X --later --forever.
- [Kanban Multi-Gateway Deployment](https://hermesagent.com/docs/user-guide/features/kanban-multi-gateway): How one dispatcher serves a shared Kanban board and which gateway sends notifications
- [Kanban worker lanes](https://hermesagent.com/docs/user-guide/features/kanban-worker-lanes): A worker lane is a class of process that the kanban dispatcher can route tasks to. Each lane has an identity (the assignee string), a spawn mechanism, and a contract for what it must do with the task once spawned.
- [Language Packs](https://hermesagent.com/docs/user-guide/features/language-packs): Add or override UI languages for the CLI, gateway, TUI and Desktop with a plugin or a personal overlay
- [Recurring Loops](https://hermesagent.com/docs/user-guide/features/loops): Re-run a prompt on a recurring interval inside your session — Hermes' take on Claude Code's /loop.
- [LSP — Semantic Diagnostics](https://hermesagent.com/docs/user-guide/features/lsp): Real language servers (ty, tsrs, gopls, rust-analyzer, …) wired into the post-write lint check used by write_file and patch.
- [Mixture of Agents](https://hermesagent.com/docs/user-guide/features/mixture-of-agents): Create named MoA presets that appear as selectable models under the Mixture of Agents provider
- [Pets (Petdex Mascots)](https://hermesagent.com/docs/user-guide/features/pets): Adopt an animated mascot that reacts to agent activity across the CLI, TUI, and desktop app
- [Plugin Catalog](https://hermesagent.com/docs/user-guide/features/plugin-catalog): Give Hermes new powers with reviewed plugins you can install in one click
- [Skins & Themes](https://hermesagent.com/docs/user-guide/features/skins): Customize the Hermes CLI with built-in and user-defined skins
- [Spotify](https://hermesagent.com/docs/user-guide/features/spotify): Hermes can control Spotify — playback, queue, search, playlists, saved tracks/albums, and listening history — through the official spotify plugin from the plugin catalog. It uses Spotify's Web API with PKCE OAuth. The plugin is maintained by Nous Research in NousResearch/hermes-official-plugins and is not part of Hermes core. Tokens are stored in ~/.hermes/auth.json and refreshed automatically on 401; you only log in once per machine (refresh tokens expire after ~6 months; re-run hermes spotify login when they do).
- [Subscription Proxy](https://hermesagent.com/docs/user-guide/features/subscription-proxy): Use your Nous Portal subscription (or other OAuth provider) as an OpenAI-compatible endpoint for external apps
- [Nous Tool Gateway](https://hermesagent.com/docs/user-guide/features/tool-gateway): One subscription, every tool. Web search, image generation, TTS, and cloud browsers — all routed through Nous Portal with no extra API keys.
- [Tool Search](https://hermesagent.com/docs/user-guide/features/tool-search): When you have many MCP servers or non-core plugin tools attached to a session, their JSON schemas can consume a substantial fraction of the context window on every turn — even when only a few of them are relevant to what the user actually asked for.
- [Wake Word](https://hermesagent.com/docs/user-guide/features/wake-word): Hands-free 'Hey Hermes' wake word — start a voice session by speaking, the 'Hey Siri' way
- [Hermes Web Dashboard](https://hermesagent.com/docs/user-guide/features/web-dashboard): Deprecated browser-based administration panel — replaced by the gateway Webapp (hermes webapp) and Hermes Desktop
- [Web Search & Extract](https://hermesagent.com/docs/user-guide/features/web-search): Search the web and extract page content with multiple backend providers — including free self-hosted SearXNG.
- [Webapp Authentication](https://hermesagent.com/docs/user-guide/features/webapp-auth): Configure remote sign-in for the Hermes gateway Webapp and remote Desktop connections — Nous Portal OAuth, username/password, deployment session tokens, and self-hosted OIDC
- [X (Twitter) Search](https://hermesagent.com/docs/user-guide/features/x-search): Search X (Twitter) posts and threads from within the agent using xAI's built-in x_search Responses tool — works with either a SuperGrok OAuth login or an XAI_API_KEY.

## Automation

- [Scheduled Tasks (Cron)](https://hermesagent.com/docs/user-guide/features/cron): Schedule automated tasks with natural language, manage them with one cron tool, and attach one or more skills
- [Subagent Delegation](https://hermesagent.com/docs/user-guide/features/delegation): Spawn isolated child agents for parallel workstreams with delegate_task
- [Kanban (Multi-Agent Board)](https://hermesagent.com/docs/user-guide/features/kanban): Durable SQLite-backed task board for coordinating multiple Hermes agents
- [Kanban tutorial](https://hermesagent.com/docs/user-guide/features/kanban-tutorial): A walkthrough of the four use-cases the Hermes Kanban system was designed for, with the dashboard open in a browser. If you haven't read the Kanban overview yet, start there — this assumes you know what a task, run, assignee, and dispatcher are.
- [Persistent Goals](https://hermesagent.com/docs/user-guide/features/goals): Set a standing goal and let Hermes keep working across turns until it's done. Our take on the Ralph loop.
- [Code Execution](https://hermesagent.com/docs/user-guide/features/code-execution): Programmatic Python execution with RPC tool access — collapse multi-step workflows into a single turn
- [Event Hooks](https://hermesagent.com/docs/user-guide/features/hooks): Run custom code at key lifecycle points — log activity, send alerts, post to webhooks
- [Batch Processing](https://hermesagent.com/docs/user-guide/features/batch-processing): Generate agent trajectories at scale — parallel processing, checkpointing, and toolset distributions

## Media & Web

- [Voice Mode](https://hermesagent.com/docs/user-guide/features/voice-mode): Real-time voice conversations with Hermes Agent — CLI, Telegram, Discord (DMs, text channels, and voice channels)
- [Browser Automation](https://hermesagent.com/docs/user-guide/features/browser): Drive a real browser with browser_exec — Hermes-launched Chromium, cloud browsers, Lightpanda, or your own Chrome via CDP — for web interaction, form filling, scraping, and more.
- [Vision & Image Paste](https://hermesagent.com/docs/user-guide/features/vision): Paste images from your clipboard into the Hermes CLI for multimodal vision analysis.
- [Image Generation](https://hermesagent.com/docs/user-guide/features/image-generation): Generate images via FAL.ai — models including FLUX 2, GPT Image 2, Nano Banana Pro, Nano Banana 3, Ideogram, Recraft V4 Pro, Krea 2, and more, selectable via `hermes tools`.
- [Voice & TTS](https://hermesagent.com/docs/user-guide/features/tts): Text-to-speech and voice message transcription across all platforms

## Messaging Platforms

- [Messaging Gateway](https://hermesagent.com/docs/user-guide/messaging): Chat with Hermes from Telegram, Discord, Slack, WhatsApp, Signal, SMS, Email, Home Assistant, Mattermost, Matrix, DingTalk, Yuanbao, Microsoft Teams, LINE, Raft, Webhooks, or any OpenAI-compatible frontend via the API server — architecture and setup overview
- [Telegram](https://hermesagent.com/docs/user-guide/messaging/telegram): Set up Hermes Agent as a Telegram bot
- [Discord](https://hermesagent.com/docs/user-guide/messaging/discord): Set up Hermes Agent as a Discord bot
- [Slack](https://hermesagent.com/docs/user-guide/messaging/slack): Set up Hermes Agent as a Slack bot using Socket Mode
- [WhatsApp](https://hermesagent.com/docs/user-guide/messaging/whatsapp): Set up Hermes Agent as a WhatsApp bot via the built-in Baileys bridge
- [Signal](https://hermesagent.com/docs/user-guide/messaging/signal): Set up Hermes Agent as a Signal messenger bot via signal-cli daemon
- [Email](https://hermesagent.com/docs/user-guide/messaging/email): Set up Hermes Agent as an email assistant via IMAP/SMTP
- [SMS (Twilio)](https://hermesagent.com/docs/user-guide/messaging/sms): Set up Hermes Agent as an SMS chatbot via Twilio
- [Matrix](https://hermesagent.com/docs/user-guide/messaging/matrix): Set up Hermes Agent as a Matrix bot
- [Mattermost](https://hermesagent.com/docs/user-guide/messaging/mattermost): Set up Hermes Agent as a Mattermost bot
- [Home Assistant](https://hermesagent.com/docs/user-guide/messaging/homeassistant): Control your smart home with Hermes Agent via the Home Assistant plugin from the plugin catalog.
- [Webhooks](https://hermesagent.com/docs/user-guide/messaging/webhooks): Receive events from GitHub, GitLab, and other services to trigger Hermes agent runs
- [A2A (Agent-to-Agent)](https://hermesagent.com/docs/user-guide/messaging/a2a): A2A is the open Agent2Agent protocol (v1.0, stewarded by the Linux Foundation) for communication between independent AI agents. The Hermes A2A plugin works in both directions: your agent can call other A2A agents as tools, and other agents can send tasks to your Hermes over HTTP.
- [BlueBubbles (iMessage)](https://hermesagent.com/docs/user-guide/messaging/bluebubbles): Connect Hermes to Apple iMessage via BlueBubbles — a free, open-source macOS server that bridges iMessage to any device.
- [Buzz](https://hermesagent.com/docs/user-guide/messaging/buzz): The Buzz adapter connects Hermes to a Buzz community — Block's open-source human+agent collaboration platform built on the Nostr protocol — and relays messages between Buzz channels (or DMs) and the agent. Outbound traffic shells out to the buzz CLI binary ("JSON in, JSON out"); inbound uses a native Nostr WebSocket subscription (via the already-bundled websockets package) with CLI polling as fallback. No extra Python packages are required — just the buzz binary.
- [DingTalk](https://hermesagent.com/docs/user-guide/messaging/dingtalk): DingTalk moved out of Hermes core into the dingtalk Hermes Labs plugin
- [Feishu / Lark](https://hermesagent.com/docs/user-guide/messaging/feishu): Feishu / Lark moved out of Hermes core into the official feishu plugin
- [Google Chat](https://hermesagent.com/docs/user-guide/messaging/google_chat): Set up Hermes Agent as a Google Chat bot using Cloud Pub/Sub
- [IRC](https://hermesagent.com/docs/user-guide/messaging/irc): The IRC adapter connects Hermes to any IRC server and relays messages between an IRC channel (or direct messages) and the agent. It speaks the IRC protocol over Python's stdlib asyncio — no external dependencies, no SDK, no daemon. It works with public networks like Libera.Chat and any self-hosted ircd.
- [LINE](https://hermesagent.com/docs/user-guide/messaging/line): Set up Hermes Agent as a LINE Messaging API bot
- [Microsoft Graph Webhook Listener](https://hermesagent.com/docs/user-guide/messaging/msgraph-webhook): Receive Microsoft Graph change notifications (meetings, calendar, chat, etc.) in Hermes
- [ntfy](https://hermesagent.com/docs/user-guide/messaging/ntfy): ntfy is a simple HTTP-based pub-sub notification service. It works with the free public server at ntfy.sh or any self-hosted instance, and supports any client that can make HTTP requests — phones, browsers, scripts, watches.
- [Open WebUI](https://hermesagent.com/docs/user-guide/messaging/open-webui): Connect Open WebUI to Hermes Agent via the OpenAI-compatible API server
- [Photon iMessage](https://hermesagent.com/docs/user-guide/messaging/photon): Connect Hermes to iMessage through Photon, a managed service that handles the Apple line allocation and abuse-prevention layer so you don't have to run your own Mac relay.
- [QQ Bot](https://hermesagent.com/docs/user-guide/messaging/qqbot): QQ Bot moved out of Hermes core into the official qqbot plugin, installed by default
- [Raft](https://hermesagent.com/docs/user-guide/messaging/raft): Connect Hermes Agent to Raft as an external agent via wake-channel bridge
- [Hermes Relay](https://hermesagent.com/docs/user-guide/messaging/relay): Connect Hermes to messaging platforms through a relay connector that owns the platform credentials — enrollment, capabilities, config, and troubleshooting
- [SimpleX Chat](https://hermesagent.com/docs/user-guide/messaging/simplex): SimpleX Chat is a private, decentralised messaging platform where users own their contacts and groups. Unlike other platforms, SimpleX assigns no persistent user IDs — every contact is identified by an opaque internal ID generated at connection time, which makes it one of the most private messengers available.
- [Microsoft Teams](https://hermesagent.com/docs/user-guide/messaging/teams): Set up Hermes Agent as a Microsoft Teams bot
- [Teams Meetings](https://hermesagent.com/docs/user-guide/messaging/teams-meetings): Set up the Microsoft Teams meeting summary pipeline with Microsoft Graph webhooks
- [WeCom (Enterprise WeChat)](https://hermesagent.com/docs/user-guide/messaging/wecom): WeCom moved out of Hermes core into the wecom Hermes Labs plugin
- [WeCom Callback (Self-Built App)](https://hermesagent.com/docs/user-guide/messaging/wecom-callback): WeCom callback mode moved out of Hermes core into the wecom Hermes Labs plugin
- [Weixin (WeChat)](https://hermesagent.com/docs/user-guide/messaging/weixin): Weixin (personal WeChat) moved out of Hermes core into the official weixin plugin, installed by default
- [WhatsApp Business (Cloud API)](https://hermesagent.com/docs/user-guide/messaging/whatsapp-cloud): Set up Hermes Agent as a WhatsApp bot via Meta's official Business Cloud API
- [Yuanbao](https://hermesagent.com/docs/user-guide/messaging/yuanbao): Yuanbao moved out of Hermes core into the yuanbao Hermes Labs plugin

## Integrations

- [Integrations](https://hermesagent.com/docs/integrations): Hermes Agent connects to external systems for AI inference, tool servers, IDE workflows, programmatic access, and more. These integrations extend what Hermes can do and where it can run.
- [LLM and Model Providers](https://hermesagent.com/docs/integrations/providers): This page covers setting up inference providers for Hermes Agent — from cloud APIs like OpenRouter and Anthropic, to self-hosted endpoints like Ollama and vLLM, to advanced routing and fallback configurations. You need at least one provider configured to use Hermes.
- [MCP (Model Context Protocol)](https://hermesagent.com/docs/user-guide/features/mcp): Connect Hermes Agent to external tool servers via MCP — and control exactly which MCP tools Hermes loads
- [ACP Host Integration](https://hermesagent.com/docs/user-guide/features/acp): Use Hermes Agent inside ACP-compatible editors and collaboration platforms
- [API Server](https://hermesagent.com/docs/user-guide/features/api-server): Expose hermes-agent as an OpenAI-compatible API for any frontend
- [Honcho Memory](https://hermesagent.com/docs/user-guide/features/honcho): AI-native persistent memory via Honcho — dialectic reasoning, multi-agent user modeling, and deep personalization
- [Provider Routing](https://hermesagent.com/docs/user-guide/features/provider-routing): Configure OpenRouter provider preferences to optimize for cost, speed, or quality.
- [Fallback Providers](https://hermesagent.com/docs/user-guide/features/fallback-providers): Configure automatic failover to backup LLM providers when your primary model is unavailable.
- [Credential Pools](https://hermesagent.com/docs/user-guide/features/credential-pools): Pool multiple API keys or OAuth tokens per provider for automatic rotation and rate limit recovery.
- [Buzz Integration](https://hermesagent.com/docs/integrations/buzz): All three ways to connect Hermes Agent to Buzz — Block's Nostr-based human+agent workspace
- [NeMo Relay](https://hermesagent.com/docs/integrations/nemo-relay): Record Hermes model and tool calls, export traces, and configure NeMo Relay plugins
- [Nous Portal](https://hermesagent.com/docs/integrations/nous-portal): One subscription, 300+ frontier models, and the Tool Gateway — the recommended way to run Hermes Agent

## Guides & Tutorials

- [Tips & Best Practices](https://hermesagent.com/docs/guides/tips): Practical advice to get the most out of Hermes Agent — prompt tips, CLI shortcuts, context files, memory, cost optimization, and security
- [Run Local LLMs on Mac](https://hermesagent.com/docs/guides/local-llm-on-mac): Set up a local OpenAI-compatible LLM server on macOS with llama.cpp or MLX, including model selection, memory optimization, and real benchmarks on Apple Silicon
- [Tutorial: Daily Briefing Bot](https://hermesagent.com/docs/guides/daily-briefing-bot): Build an automated daily briefing bot that researches topics, summarizes findings, and delivers them to Telegram or Discord every morning
- [Tutorial: Team Telegram Assistant](https://hermesagent.com/docs/guides/team-telegram-assistant): Step-by-step guide to setting up a Telegram bot that your whole team can use for code help, research, system admin, and more
- [Using Hermes as a Python Library](https://hermesagent.com/docs/guides/python-library): Embed AIAgent in your own Python scripts, web apps, or automation pipelines — no CLI required
- [Use MCP with Hermes](https://hermesagent.com/docs/guides/use-mcp-with-hermes): A practical guide to connecting MCP servers to Hermes Agent, filtering their tools, and using them safely in real workflows
- [Use Voice Mode with Hermes](https://hermesagent.com/docs/guides/use-voice-mode-with-hermes): A practical guide to setting up and using Hermes voice mode across CLI, Telegram, Discord, and Discord voice channels
- [Use SOUL.md with Hermes](https://hermesagent.com/docs/guides/use-soul-with-hermes): How to use SOUL.md to shape Hermes Agent's default voice, what belongs there, and how it differs from AGENTS.md and /personality
- [Automate Anything with Cron](https://hermesagent.com/docs/guides/automate-with-cron): Real-world automation patterns using Hermes cron — monitoring, reports, pipelines, and multi-skill workflows
- [Working with Skills](https://hermesagent.com/docs/guides/work-with-skills): Find, install, use, and create skills — on-demand knowledge that teaches Hermes new workflows
- [Delegation & Parallel Work](https://hermesagent.com/docs/guides/delegation-patterns): When and how to use subagent delegation — patterns for parallel research, code review, and multi-file work
- [Tutorial: GitHub PR Review Agent](https://hermesagent.com/docs/guides/github-pr-review-agent): Build an automated AI code reviewer that monitors your repos, reviews pull requests, and delivers feedback — hands-free
- [Give Your Agent Its Own Email Address](https://hermesagent.com/docs/guides/agent-email-address): Set up a dedicated mailbox your agent can read and send from using the bundled Himalaya skill, with a cron polling pattern and safety notes
- [Automation Blueprints](https://hermesagent.com/docs/guides/automation-blueprints): Ready-to-use automation blueprints — scheduled tasks, GitHub event triggers, API webhooks, and multi-skill workflows
- [AWS Bedrock](https://hermesagent.com/docs/guides/aws-bedrock): Use Hermes Agent with Amazon Bedrock — native Converse API, Anthropic SDK routing, OpenAI models via Bedrock Mantle, IAM authentication, Guardrails, and cross-region inference
- [Microsoft Foundry](https://hermesagent.com/docs/guides/azure-foundry): Use Hermes Agent with Microsoft Foundry — OpenAI-style and Anthropic-style endpoints, auto-detection of transport and deployed models
- [Script-Only Cron Jobs (No LLM)](https://hermesagent.com/docs/guides/cron-script-only): Classic watchdog cron jobs that skip the LLM entirely — a script runs on schedule and its stdout gets delivered to your messaging platform. Memory alerts, disk alerts, CI pings, periodic health checks.
- [Cron Troubleshooting](https://hermesagent.com/docs/guides/cron-troubleshooting): Diagnose and fix common Hermes cron issues — jobs not firing, delivery failures, skill loading errors, and performance problems
- [Desktop Native Sign-In (RFC 8252)](https://hermesagent.com/docs/guides/desktop-native-signin): How the Hermes Desktop app signs in to a gated machine using your system browser and PKCE, and how Hermes Cloud accounts and machines are signed in
- [Hermes Agent with Gemini](https://hermesagent.com/docs/guides/google-gemini): Run Gemini models from Google in Hermes Agent using your Google AI Ultra plan or a Gemini API key — setup, models, thinking levels, monthly allowance, remote SSH sign-in, and data terms
- [Google Vertex AI](https://hermesagent.com/docs/guides/google-vertex): Use Hermes Agent with Gemini on Google Cloud Vertex AI — OAuth2 service account or ADC, GCP billing and quotas, no static API key
- [Run Hermes Locally with Ollama — Zero API Cost](https://hermesagent.com/docs/guides/local-ollama-setup): Step-by-step guide to running Hermes Agent entirely on your own machine with Ollama and open-weight models like Gemma 4, no cloud API keys or paid subscriptions needed
- [Manage Hermes Cloud with MCP](https://hermesagent.com/docs/guides/manage-hermes-cloud-with-mcp): Connect Hermes Agent to the Nous Portal MCP server so your local agent can list, start, stop, and manage your Hermes Cloud instances conversationally
- [Register a Microsoft Graph Application](https://hermesagent.com/docs/guides/microsoft-graph-app-registration): Azure portal walkthrough for creating the app registration that powers the Teams meeting pipeline
- [Migrate from OpenClaw](https://hermesagent.com/docs/guides/migrate-from-openclaw): Complete guide to migrating your OpenClaw / Clawdbot setup to Hermes Agent — what gets migrated, how config maps, and what to check after.
- [MiniMax OAuth](https://hermesagent.com/docs/guides/minimax-oauth): Log into MiniMax via browser OAuth and use MiniMax-M2.7 models in Hermes Agent — no API key required
- [OAuth over SSH / Remote Hosts](https://hermesagent.com/docs/guides/oauth-over-ssh): How to complete browser-based OAuth (Spotify, MCP servers) when Hermes runs on a remote machine, container, or behind a jump box
- [Operate the Teams Meeting Pipeline](https://hermesagent.com/docs/guides/operate-teams-meeting-pipeline): Runbook, go-live checklist, and operator worksheet for the Microsoft Teams meeting pipeline
- [Pipe Script Output to Messaging Platforms](https://hermesagent.com/docs/guides/pipe-script-output): Send text from any shell script, cron job, CI hook, or monitoring daemon to Telegram, Discord, Slack, Signal, and other platforms using `hermes send`.
- [Run Hermes Agent with Nous Portal](https://hermesagent.com/docs/guides/run-hermes-with-nous-portal): Start-to-finish walkthrough: subscribe, set up, switch models, enable gateway tools, and verify routing
- [Run Nemotron 3 Ultra in Hermes Agent](https://hermesagent.com/docs/guides/run-nemotron-3-ultra-free): Use NVIDIA Nemotron 3 Ultra in Hermes Agent through OpenRouter's free variant or NVIDIA Build
- [Running Hermes on a Personal or Work Machine](https://hermesagent.com/docs/guides/secure-hermes-on-a-work-machine): A security-posture walkthrough for running Hermes Agent on the machine you live on — what the defaults protect, how to tighten further, and how to undo mistakes
- [Troubleshooting: "My Agent Feels Dumber"](https://hermesagent.com/docs/guides/troubleshooting-agent-quality): A diagnostic checklist for when Hermes seems less capable than before or forgets things mid-session — model switches, context pressure, wrong context detection, and the frozen memory snapshot
- [Automated GitHub PR Comments with Webhooks](https://hermesagent.com/docs/guides/webhook-github-pr-review): Connect Hermes to GitHub so it automatically fetches PR diffs, reviews code changes, and posts comments — triggered by webhooks with no manual prompting
- [xAI Grok OAuth (SuperGrok / X Premium+)](https://hermesagent.com/docs/guides/xai-grok-oauth): Sign in with your SuperGrok or X Premium+ subscription to use Grok models in Hermes Agent — no API key required

## Developer Guide

- [Contributing](https://hermesagent.com/docs/developer-guide/contributing): How to contribute to Hermes Agent — dev setup, code style, PR process
- [Architecture](https://hermesagent.com/docs/developer-guide/architecture): Hermes Agent internals — major subsystems, execution paths, data flow, and where to read next
- [Agent Loop Internals](https://hermesagent.com/docs/developer-guide/agent-loop): Detailed walkthrough of AIAgent execution, API modes, tools, callbacks, and fallback behavior
- [Prompt Assembly](https://hermesagent.com/docs/developer-guide/prompt-assembly): How Hermes builds the system prompt, preserves cache stability, and injects ephemeral layers
- [Context Compression and Caching](https://hermesagent.com/docs/developer-guide/context-compression-and-caching): Hermes Agent uses a dual compression system and Anthropic prompt caching to manage context window usage efficiently across long conversations.
- [Gateway Internals](https://hermesagent.com/docs/developer-guide/gateway-internals): How the messaging gateway boots, authorizes users, routes sessions, and delivers messages
- [Session Storage](https://hermesagent.com/docs/developer-guide/session-storage): Hermes Agent uses a SQLite database (~/.hermes/state.db) to persist session metadata, full message history, and model configuration across CLI and gateway sessions. This replaces the earlier per-session JSONL file approach.
- [Provider Runtime Resolution](https://hermesagent.com/docs/developer-guide/provider-runtime): How Hermes resolves providers, credentials, API modes, and auxiliary models at runtime
- [Write a Python plugin](https://hermesagent.com/docs/developer-guide/plugins/sdk-guide): Build a tool and a reply hook, prepare plugin.yaml, and migrate a register(ctx) plugin without moving its data.
- [Adding Tools](https://hermesagent.com/docs/developer-guide/adding-tools): How to add a new tool to Hermes Agent — schemas, handlers, registration, and toolsets
- [Adding Providers](https://hermesagent.com/docs/developer-guide/adding-providers): How to add a new inference provider to Hermes Agent — auth, runtime resolution, CLI flows, adapters, tests, and docs
- [Adding a Platform Adapter](https://hermesagent.com/docs/developer-guide/adding-platform-adapters): This guide covers adding a new messaging platform to the Hermes gateway. A platform adapter connects Hermes to an external messaging service (Telegram, Discord, WeCom, etc.) so users can interact with the agent through that service.
- [Creating Skills](https://hermesagent.com/docs/developer-guide/creating-skills): How to create skills for Hermes Agent — SKILL.md format, guidelines, and publishing
- [Extending the CLI](https://hermesagent.com/docs/developer-guide/extending-the-cli): Build wrapper CLIs that extend the Hermes TUI with custom widgets, keybindings, and layout changes
- [ACP Internals](https://hermesagent.com/docs/developer-guide/acp-internals): How the ACP adapter works: lifecycle, sessions, event bridge, approvals, and tool rendering
- [Billing Lifecycle (TUI)](https://hermesagent.com/docs/developer-guide/billing-lifecycle): Map from every billing/subscription state and typed refusal to the exact TUI copy and recovery action
- [Browser Provider Plugins](https://hermesagent.com/docs/developer-guide/browser-provider-plugin): How to build a cloud browser backend plugin for Hermes Agent
- [Browser CDP Supervisor](https://hermesagent.com/docs/developer-guide/browser-supervisor): How Hermes detects and responds to native JS dialogs and interacts with cross-origin iframes via a persistent CDP connection.
- [Browser Vault Plugins](https://hermesagent.com/docs/developer-guide/browser-vault-plugin): Add a password manager to browser_vault with ctx.register_login_backend, and the isolation rules it runs under
- [Chronos Managed-Cron Contract](https://hermesagent.com/docs/developer-guide/chronos-managed-cron-contract): Agent ↔ NAS wire contract for the Chronos cron provider
- [CLI Internals](https://hermesagent.com/docs/developer-guide/cli-internals): How hermes_cli is shaped: slash dispatch, config loaders, the skin engine, the transactional update pipeline, and process-identity rules
- [Codebase Ownership Map](https://hermesagent.com/docs/developer-guide/codebase-ownership): Which directories belong to which subsystem, and where the right docs entry point lives for each
- [Background completion backlogs](https://hermesagent.com/docs/developer-guide/completion-backlog-delivery): Interactive surfaces coalesce consecutive background-process completions that are already ready for one conversation into a single notification turn. This does not add a delay or promise to combine jobs that finish at different times. Failures and successful outputs remain in the batch; one completion keeps its original text.
- [Config Backend Seam](https://hermesagent.com/docs/developer-guide/config-backend): Where an agent's user config.yaml is read and written: the ConfigBackend seam, the file and remote backends, and the CI lints that keep every caller on it
- [Context Engine Plugins](https://hermesagent.com/docs/developer-guide/context-engine-plugin): How to build a context engine plugin that replaces the built-in ContextCompressor
- [Cron Internals](https://hermesagent.com/docs/developer-guide/cron-internals): How Hermes stores, schedules, edits, pauses, skill-loads, and delivers cron jobs
- [Delegation Provider Plugins](https://hermesagent.com/docs/developer-guide/delegation-provider-plugin): A delegation provider decides how each delegate_task task becomes a child run: which model, provider, endpoint and reasoning effort the subagent uses, or which Hermes agent it runs as. It can also add per-task parameters to the delegate_task schema, such as an enum of agent names or of titled model options, so the model picks a route per task.
- [Desktop Plugin SDK (@hermes/plugin-sdk)](https://hermesagent.com/docs/developer-guide/desktop-plugin-sdk): Extend the native Hermes Desktop app — panes, pages, sidebar nav, status bar, palette commands, keybinds, themes, and a scoped backend namespace, with one import and no build step.
- [Desktop Rig: Before/After Screenshots and Live Tests](https://hermesagent.com/docs/developer-guide/desktop-rig): One command that starts headless Desktop legs at any git ref, fake remote machines at any version and a spend-free model, drives scenario scripts over CDP and publishes the shots
- [Egress proxy internals](https://hermesagent.com/docs/developer-guide/egress-internals): How the iron-proxy egress firewall integrates with Hermes — module layout, lifecycle, security invariants, and extension points
- [Classic gateway client](https://hermesagent.com/docs/developer-guide/gateway-classic-cli): How hermes chat / --cli attach to the gateway authority
- [Gateway command parity](https://hermesagent.com/docs/developer-guide/gateway-command-parity): What each local client does with every slash command on the shared gateway
- [Gateway local sessions](https://hermesagent.com/docs/developer-guide/gateway-local-sessions): Local CLI/TUI sessions as canonical gateway admissions
- [Gateway Monitoring](https://hermesagent.com/docs/developer-guide/gateway-monitoring): Health export, structured diagnostics, fleet queries and how to extend the monitoring plane
- [Gateway Session Lifecycle](https://hermesagent.com/docs/developer-guide/gateway-session-lifecycle): SessionSource, SessionEntry, SessionStore, session-key rules and multi-user isolation in the gateway
- [Gateway over SSH: client contract](https://hermesagent.com/docs/developer-guide/gateway-ssh-clients): How an SSH-tunnel client (Desktop or mobile SSH mode) reaches the gateway with hermes gateway attach and hermes gateway tickets
- [Hosted rooms across local agent owners](https://hermesagent.com/docs/developer-guide/hosted-profile-owners): Hosted room execution uses the canonical session authority. Each agent runs its own ordinary gateway process and owns only its own state database. The source room driver contacts destination owners through their private OS-authenticated control sockets; it never launches a legacy session worker or opens a destination database.
- [Image Generation Provider Plugins](https://hermesagent.com/docs/developer-guide/image-gen-provider-plugin): How to build an image-generation backend plugin for Hermes Agent
- [macOS bundle updates](https://hermesagent.com/docs/developer-guide/macos-bundle-updates): Tagged macOS bundles use electron-updater. The bundled and Light stamps name that owner. Stable and canary are separate application identities; each updates within its baked channel. Development and bootstrap installs keep checkout updates.
- [Memory Provider Plugins](https://hermesagent.com/docs/developer-guide/memory-provider-plugin): How to build a memory provider plugin for Hermes Agent
- [Micro-compaction](https://hermesagent.com/docs/developer-guide/micro-compaction): How micro-compaction amortizes context compression cost: triggers, tail sizing, the cached-prefix trade-off
- [Middleware](https://hermesagent.com/docs/developer-guide/middleware): Behavior-changing plugin middleware for LLM and tool calls: contract, execution order, examples
- [Model Provider Plugins](https://hermesagent.com/docs/developer-guide/model-provider-plugin): How to build a model provider (inference backend) plugin for Hermes Agent
- [Multiplexing Gateway Internals](https://hermesagent.com/docs/developer-guide/multiplexing-gateway): Design of the one-gateway-for-all-agents mode: scope composition, secret scope, inbound routing, persistence
- [Observer Hooks](https://hermesagent.com/docs/developer-guide/observer-hooks): Read-only telemetry contract for plugins: event families, correlation IDs, payload safety
- [Plugin LLM Access](https://hermesagent.com/docs/developer-guide/plugin-llm-access): Run any LLM call from inside a plugin via ctx.llm — chat or structured, sync or async. Host-owned auth, fail-closed trust gate, optional JSON Schema validation.
- [Build a Hermes Plugin](https://hermesagent.com/docs/developer-guide/plugins): Step-by-step guide to building a complete Hermes plugin with tools, hooks, data files, and skills
- [Application declarations](https://hermesagent.com/docs/developer-guide/plugins/application-declarations): A plugin whose MCP server fronts a desktop application declares which application that is and what the server needs of it. The core evaluates the declaration on the host and gates the server's tools, and any skill that names the application, on the answer. The parser imports only the standard library and hermes_platform.
- [Submitting to the Plugin Catalog](https://hermesagent.com/docs/developer-guide/plugins/catalog-submission): The full admission guidelines for the Hermes plugin catalog: what to check before you submit, the rules every entry follows, and what reviewers look at
- [Public plugin API](https://hermesagent.com/docs/developer-guide/plugins/public-api): The Hermes modules and names a plugin may import; hermes plugins validate warns on any other Hermes import
- [Python plugin SDK reference](https://hermesagent.com/docs/developer-guide/plugins/sdk): Public Python declarations for Hermes plugins.
- [Commands and RPC](https://hermesagent.com/docs/developer-guide/plugins/sdk/commands): Commands and RPC in the Python plugin SDK.
- [Context engines](https://hermesagent.com/docs/developer-guide/plugins/sdk/context): Context engines in the Python plugin SDK.
- [Gemini helpers](https://hermesagent.com/docs/developer-guide/plugins/sdk/gemini): Gemini helpers in the Python plugin SDK.
- [Hook events and results](https://hermesagent.com/docs/developer-guide/plugins/sdk/hook-types): Hook events and results in the Python plugin SDK.
- [Hook targets](https://hermesagent.com/docs/developer-guide/plugins/sdk/hooks): Hook targets in the Python plugin SDK.
- [Memory providers](https://hermesagent.com/docs/developer-guide/plugins/sdk/memory): Memory providers in the Python plugin SDK.
- [Middleware](https://hermesagent.com/docs/developer-guide/plugins/sdk/middleware): Middleware in the Python plugin SDK.
- [Model providers and CLI logins](https://hermesagent.com/docs/developer-guide/plugins/sdk/models): Model providers and CLI logins in the Python plugin SDK.
- [Gateway platforms](https://hermesagent.com/docs/developer-guide/plugins/sdk/platform): Gateway platforms in the Python plugin SDK.
- [Core plugin API](https://hermesagent.com/docs/developer-guide/plugins/sdk/plugin): Core plugin API in the Python plugin SDK.
- [Model provider profile](https://hermesagent.com/docs/developer-guide/plugins/sdk/provider-profile): Model provider profile in the Python plugin SDK.
- [Provider interfaces](https://hermesagent.com/docs/developer-guide/plugins/sdk/providers): Provider interfaces in the Python plugin SDK.
- [Profile services and media](https://hermesagent.com/docs/developer-guide/plugins/sdk/services): Profile services and media in the Python plugin SDK.
- [Approvals, prompts and session settings](https://hermesagent.com/docs/developer-guide/plugins/sdk/surface): Approvals, prompts and session settings in the Python plugin SDK.
- [Terminal environments](https://hermesagent.com/docs/developer-guide/plugins/sdk/terminal): Terminal environments in the Python plugin SDK.
- [Testing a plugin offline](https://hermesagent.com/docs/developer-guide/plugins/sdk/testing): Testing a plugin offline in the Python plugin SDK.
- [PM audit remediation status](https://hermesagent.com/docs/developer-guide/pm-audit-status): This is a historical audit record, not a current-head release status page. Counts and native receipts below apply only to the revisions they name. Subsequent work adds shared bundle assembly, signed-package E2E, the stable release gate, Termux APT distribution, and Python 3.14. Those changes do not retroactively extend earlier test receipts.
- [Programmatic Integration](https://hermesagent.com/docs/developer-guide/programmatic-integration): Three protocols for driving hermes-agent from external programs: ACP, the TUI gateway JSON-RPC, and the OpenAI-compatible HTTP API
- [Relay ↔ Connector Contract](https://hermesagent.com/docs/developer-guide/relay-connector-contract): Wire contract between the Hermes gateway relay adapter and external connectors (experimental)
- [Relay Shared Metrics](https://hermesagent.com/docs/developer-guide/relay-shared-metrics): NeMo Relay shared metrics: what is exported, consent and retention, staging validation
- [Secret Source Plugins](https://hermesagent.com/docs/developer-guide/secret-source-plugin): How to build a secret-manager backend plugin for Hermes Agent
- [Shared bundle builds](https://hermesagent.com/docs/developer-guide/shared-bundle-builds): Hermes separates dependency preparation, product builds, and distribution packaging. The compiler and agent-assembly interfaces live in scripts/build/README.md. These are current interfaces, not proof that every distribution passed native acceptance.
- [Plugin-served skill catalogs](https://hermesagent.com/docs/developer-guide/skill-catalog-provider): Expose a plugin catalog in Skills with provider-owned consent and installation
- [Source update completion ownership](https://hermesagent.com/docs/developer-guide/source-update-completion): The command process owns admission, the update lock and output lifetime, pre-update inventory, all-agent snapshots, gateway pause, Git selection/stash/restore and syntax/HEAD guards, and the ZIP download/stage/dirty recheck/release graft/swap. It imports the completion transport before swapping code. Once the final tree is selected (including upstream merge), Git, already-current retry and ZIP all send one versioned JSON request to update_completion.py from that tree. No cached application module is evicted or reloaded in the command process.
- [Stable release admission and promotion](https://hermesagent.com/docs/developer-guide/stable-releases): Stable Release is the release gate. A successful builder alone is not a stable release. Stable releases use attempt refs as locks and final tags as publish receipts; neither tag is a workflow trigger. Canary builds have their own scheduled workflow.
- [State DB Recovery](https://hermesagent.com/docs/developer-guide/state-db-recovery): How Hermes recovers state.db when the FTS index or the file itself is corrupt
- [Streaming TTS Internals](https://hermesagent.com/docs/developer-guide/streaming-tts): Sentence chunker, streaming provider ABC, capability matrix and how to add a streaming TTS provider
- [Public Subagent Lifecycle API](https://hermesagent.com/docs/developer-guide/subagent-lifecycle-api): Plugins can launch and supervise fresh Hermes child sessions without importing agent.subagents.spawn, gateway internals, TUI state, or AIAgent fields. The service resolves its parent from the current agent turn, so it works in CLI, gateway, non-interactive, and kanban-worker sessions. Launching outside an active agent turn fails closed with No active Hermes parent session. The facade also works when a plugin runs under plugins.isolation: host.
- [Terminal Environment Provider Plugins](https://hermesagent.com/docs/developer-guide/terminal-environment-plugin): Hermes runs shell commands through a pluggable set of terminal backends. The built-in backends (local, Docker, Modal, Daytona, Vercel Sandbox, SSH) live in the core repo under terminal_backends/. The official Singularity/Apptainer plugin is a complete worked example of this page. Third-party sandbox vendors integrate as plugins instead — a standalone plugin repo installed under ~/.hermes/plugins/, registering a backend the user selects exactly like a built-in one via terminal.backend in config.yaml.
- [Tools Runtime](https://hermesagent.com/docs/developer-guide/tools-runtime): Runtime behavior of the tool registry, toolsets, dispatch, and terminal environments
- [Trajectory Format](https://hermesagent.com/docs/developer-guide/trajectory-format): Hermes Agent saves conversation trajectories in ShareGPT-compatible JSONL format for use as training data, debugging artifacts, and reinforcement learning datasets.
- [Video Generation Provider Plugins](https://hermesagent.com/docs/developer-guide/video-gen-provider-plugin): How to build a video-generation backend plugin for Hermes Agent
- [Web Search Provider Plugins](https://hermesagent.com/docs/developer-guide/web-search-provider-plugin): How to build a web-search/extract/crawl backend plugin for Hermes Agent
- [TUI & Desktop from Worktrees](https://hermesagent.com/docs/developer-guide/worktree-ui-dev): Run the Ink TUI and Electron desktop app from a git worktree without a full pnpm install per checkout

## Reference

- [CLI Commands Reference](https://hermesagent.com/docs/reference/cli-commands): Authoritative reference for Hermes terminal commands and command families
- [Slash Commands Reference](https://hermesagent.com/docs/reference/slash-commands): Complete reference for interactive CLI and messaging slash commands
- [Agent Commands Reference](https://hermesagent.com/docs/reference/profile-commands): This page covers all commands related to Hermes agents. For general CLI commands, see CLI Commands Reference.
- [Environment Variables](https://hermesagent.com/docs/reference/environment-variables): Complete reference of all environment variables used by Hermes Agent
- [Built-in Tools Reference](https://hermesagent.com/docs/reference/tools-reference): Authoritative reference for Hermes built-in tools, grouped by toolset
- [Toolsets Reference](https://hermesagent.com/docs/reference/toolsets-reference): Reference for Hermes core, composite, platform, and dynamic toolsets
- [MCP Config Reference](https://hermesagent.com/docs/reference/mcp-config-reference): Reference for Hermes Agent MCP configuration keys, filtering semantics, and utility-tool policy
- [Model Catalog](https://hermesagent.com/docs/reference/model-catalog): Remotely-hosted manifest driving curated model picker lists for OpenRouter and Nous Portal.
- [Bundled Skills Catalog](https://hermesagent.com/docs/reference/skills-catalog): Catalog of bundled skills that ship with Hermes Agent
- [Optional Skills Catalog](https://hermesagent.com/docs/reference/optional-skills-catalog): Official optional skills shipped with hermes-agent — install via hermes skills install official/<category>/<skill>
- [FAQ & Troubleshooting](https://hermesagent.com/docs/reference/faq): Frequently asked questions and solutions to common issues with Hermes Agent
- [Advanced settings](https://hermesagent.com/docs/reference/advanced-settings): Look up configuration defaults for session recovery, automation, tools, gateways and diagnostics.
- [Automation Blueprints Catalog](https://hermesagent.com/docs/reference/automation-blueprints-catalog): Ready-to-run automation blueprints — set one up from the dashboard, CLI, TUI, any messenger, or the desktop app.
- [CLI Symbols Glossary](https://hermesagent.com/docs/reference/cli-symbols): What every symbol in the Hermes terminal UI means — transcript markers, status-bar badges, overlay glyphs, and approval prompts.
- [Package Management](https://hermesagent.com/docs/reference/package-management): PM tool pins, Python environments, optional dependencies, and installation ownership

## More

- [User Stories & Use Cases](https://hermesagent.com/docs/user-stories): Real stories from the Hermes Agent community — what people are actually building, scraped from X, GitHub, Reddit, Hacker News, YouTube, blogs, and podcasts.
