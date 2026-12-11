> Source: https://hermes-agent.nousresearch.com/docs/integrations/



# <a href="#integrations" data-card="">Integrations</a><span class="sr-only">Copy Anchor Link</span>

Hermes Agent connects to external systems for AI inference, tool servers, IDE workflows, programmatic access, and more. These integrations extend what Hermes can do and where it can run.


Start here


If you only have time to set up one integration, set up [Nous Portal](/docs/integrations/nous-portal) — a single OAuth login covers 300+ models plus the four Tool Gateway tools (web search, image generation, TTS, and browser automation).


## <a href="#ai-providers--routing" data-card="">AI Providers &amp; Routing</a><span class="sr-only">Copy Anchor Link</span>

Hermes supports multiple AI inference providers out of the box. Use `hermes model` to configure interactively, or set them in `config.yaml`.

- **[AI Providers](/docs/integrations/providers)** — OpenRouter, Anthropic, OpenAI, Google, and any OpenAI-compatible endpoint. Hermes auto-detects capabilities like vision, streaming, and tool use per provider.
- **[Provider Routing](/docs/user-guide/features/provider-routing)** — Fine-grained control over which underlying providers handle your OpenRouter requests. Optimize for cost, speed, or quality with sorting, whitelists, blacklists, and explicit priority ordering.
- **[Fallback Providers](/docs/user-guide/features/fallback-providers)** — Automatic failover to backup LLM providers when your primary model encounters errors. Includes primary model fallback and independent fallback for auxiliary tasks such as vision, compression, and title generation.

## <a href="#tool-servers-mcp" data-card="">Tool Servers (MCP)</a><span class="sr-only">Copy Anchor Link</span>

- **[MCP Servers](/docs/user-guide/features/mcp)** — Connect Hermes to external tool servers via Model Context Protocol. Access tools from GitHub, databases, file systems, browser stacks, internal APIs, and more without writing native Hermes tools. Supports both stdio and SSE transports, per-server tool filtering, and capability-aware resource/prompt registration.

## <a href="#web-search-backends" data-card="">Web Search Backends</a><span class="sr-only">Copy Anchor Link</span>

The `web_search` and `web_extract` tools support eight backend providers, configured via `config.yaml` or `hermes tools`:


| Backend                 | Env Var                | Search | Extract | Crawl |
|-------------------------|------------------------|--------|---------|-------|
| **Firecrawl** (default) | `FIRECRAWL_API_KEY`    | ✔      | ✔       | ✔     |
| **SearXNG**             | `SEARXNG_URL`          | ✔      | —       | —     |
| **Brave** (free tier)   | `BRAVE_SEARCH_API_KEY` | ✔      | —       | —     |
| **DuckDuckGo** (ddgs)   | *(none)*               | ✔      | —       | —     |
| **Exa**                 | `EXA_API_KEY`          | ✔      | ✔       | —     |
| **Parallel**            | `PARALLEL_API_KEY`     | ✔      | ✔       | —     |
| **xAI**                 | `XAI_API_KEY`          | ✔      | —       | —     |


Quick setup example:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>web:
  backend: firecrawl    # firecrawl | searxng | brave-free | ddgs | tavily | perplexity | keenable | exa | parallel | xai</code></pre>
</figure>

If `web.backend` is not set, the backend is auto-detected from whichever API key is available. Self-hosted Firecrawl is also supported via `FIRECRAWL_API_URL`.

## <a href="#browser-automation" data-card="">Browser Automation</a><span class="sr-only">Copy Anchor Link</span>

Hermes includes full browser automation through `browser_exec` (Python over CDP) for navigating websites, filling forms, and extracting information, with several places the browser can run:

- **Browser Use Cloud** — Managed Chromium with stealth, residential proxies, CAPTCHA solving, and reusable browser profiles
- **Browserbase** — Alternative cloud browser provider with managed browsers, anti-bot tooling, CAPTCHA solving, and residential proxies
- **Local Chromium-family CDP** — Connect to your running Chrome, Brave, Chromium, or Edge browser using `/browser connect`
- **Local Chromium** — Headless local Chromium that Hermes launches itself (the default)

The Camofox anti-detection browser is a catalog plugin: `hermes plugins install camofox`.

See [Browser Automation](/docs/user-guide/features/browser) for setup and usage.

## <a href="#voice--tts-providers" data-card="">Voice &amp; TTS Providers</a><span class="sr-only">Copy Anchor Link</span>

Text-to-speech and speech-to-text across all messaging platforms:


| Provider               | Quality   | Cost | API Key                  |
|------------------------|-----------|------|--------------------------|
| **Edge TTS** (default) | Good      | Free | None needed              |
| **ElevenLabs**         | Excellent | Paid | `ELEVENLABS_API_KEY`     |
| **OpenAI TTS**         | Good      | Paid | `VOICE_TOOLS_OPENAI_KEY` |
| **MiniMax**            | Good      | Paid | `MINIMAX_API_KEY`        |
| **xAI TTS**            | Good      | Paid | `XAI_API_KEY`            |
| **NeuTTS**             | Good      | Free | None needed              |


Speech-to-text supports eight providers: local faster-whisper (free, runs on-device), a local command wrapper, Groq, OpenAI Whisper API, Mistral, xAI, ElevenLabs Scribe, and DeepInfra. Voice message transcription works across Telegram, Discord, WhatsApp, and other messaging platforms. See [Voice & TTS](/docs/user-guide/features/tts) and [Voice Mode](/docs/user-guide/features/voice-mode) for details.

## <a href="#ide--editor-integration" data-card="">IDE &amp; Editor Integration</a><span class="sr-only">Copy Anchor Link</span>

- **[IDE Integration (ACP)](/docs/user-guide/features/acp)** — Use Hermes Agent inside ACP-compatible editors such as VS Code, Zed, and JetBrains. Hermes runs as an ACP server, rendering chat messages, tool activity, file diffs, and terminal commands inside your editor.

## <a href="#programmatic-access" data-card="">Programmatic Access</a><span class="sr-only">Copy Anchor Link</span>

- **[API Server](/docs/user-guide/features/api-server)** — Expose Hermes as an OpenAI-compatible HTTP endpoint. Any frontend that speaks the OpenAI format — Open WebUI, LobeChat, LibreChat, NextChat, ChatBox — can connect and use Hermes as a backend with its full toolset.

## <a href="#memory--personalization" data-card="">Memory &amp; Personalization</a><span class="sr-only">Copy Anchor Link</span>

- **[Built-in Memory](/docs/user-guide/features/memory)** — Persistent, curated memory via `MEMORY.md` and `USER.md` files. The agent maintains bounded stores of personal notes and user profile data that survive across sessions.
- **[Memory Providers](/docs/user-guide/features/memory-providers)** — Plug in external memory backends for deeper personalization. Honcho (dialectic reasoning), Hindsight (knowledge graphs), Supermemory (semantic recall), Mem0 (cloud extraction), OpenViking (tiered retrieval) and Holographic (local SQLite) are available from the plugin catalog via `hermes plugins install <name>`, as are ByteRover (CLI-based) and RetainDB (hybrid search), now unsupported Hermes Labs plugins.

## <a href="#messaging-platforms" data-card="">Messaging Platforms</a><span class="sr-only">Copy Anchor Link</span>

Hermes runs as a gateway bot on 27+ messaging platforms, all configured through the same `gateway` subsystem:

- **[Telegram](/docs/user-guide/messaging/telegram)**, **[Discord](/docs/user-guide/messaging/discord)**, **[Slack](/docs/user-guide/messaging/slack)**, **[WhatsApp](/docs/user-guide/messaging/whatsapp)**, **[Signal](/docs/user-guide/messaging/signal)**, **[Matrix](/docs/user-guide/messaging/matrix)**, **[Mattermost](/docs/user-guide/messaging/mattermost)**, **[Email](/docs/user-guide/messaging/email)**, **[SMS](/docs/user-guide/messaging/sms)**, **[DingTalk](/docs/user-guide/messaging/dingtalk)**, **[Feishu/Lark](/docs/user-guide/messaging/feishu)**, **[WeCom](/docs/user-guide/messaging/wecom)**, **[WeCom Callback](/docs/user-guide/messaging/wecom-callback)**, **[Weixin](/docs/user-guide/messaging/weixin)**, **[BlueBubbles](/docs/user-guide/messaging/bluebubbles)**, **[Buzz](/docs/user-guide/messaging/buzz)**, **[QQ Bot](/docs/user-guide/messaging/qqbot)**, **[Yuanbao](/docs/user-guide/messaging/yuanbao)**, **[Home Assistant](/docs/user-guide/messaging/homeassistant)** (plugin), **[Microsoft Teams](/docs/user-guide/messaging/teams)**, **[Microsoft Teams Meetings](/docs/user-guide/messaging/teams-meetings)**, **[Microsoft Graph Webhook](/docs/user-guide/messaging/msgraph-webhook)**, **[Google Chat](/docs/user-guide/messaging/google_chat)**, **[LINE](/docs/user-guide/messaging/line)**, **[ntfy](/docs/user-guide/messaging/ntfy)**, **[SimpleX](/docs/user-guide/messaging/simplex)**, **[Open WebUI](/docs/user-guide/messaging/open-webui)**, **[Webhooks](/docs/user-guide/messaging/webhooks)**

See the [Messaging Gateway overview](/docs/user-guide/messaging) for the platform comparison table and setup guide.

### <a href="#quick-connect-links" data-card="">Quick connect links</a><span class="sr-only">Copy Anchor Link</span>

The big platforms have a canonical "create your bot/app" URL, and some accept parameters that pre-open the right form. Skip the console-hunting and go straight there:


| Platform | Direct link | What it opens |
|----|----|----|
| **Telegram** | <a href="https://t.me/BotFather" target="_blank" rel="noreferrer noopener">t.me/BotFather</a> | Chat with BotFather — send `/newbot` to mint a bot token |
| **Discord** | <a href="https://discord.com/developers/applications?new_application=true" target="_blank" rel="noreferrer noopener">discord.com/developers/applications?new_application=true</a> | Developer Portal with the **New Application** dialog pre-opened |
| **Slack** | <a href="https://api.slack.com/apps?new_app=1" target="_blank" rel="noreferrer noopener">api.slack.com/apps?new_app=1</a> | The **Create New App** dialog — pick *From an app manifest* and paste the manifest `hermes slack manifest --agent-view` generates |
| **LINE** | <a href="https://developers.line.biz/console/" target="_blank" rel="noreferrer noopener">developers.line.biz/console</a> | LINE Developers Console for creating a Messaging API channel |
| **Feishu/Lark** | <a href="https://open.feishu.cn/app" target="_blank" rel="noreferrer noopener">open.feishu.cn/app</a> | Feishu open-platform console for creating a custom app |


Each platform's setup page walks through what to do once you're there.

## <a href="#collaboration-workspaces" data-card="">Collaboration Workspaces</a><span class="sr-only">Copy Anchor Link</span>

- **[Buzz](/docs/integrations/buzz)** — Block's Nostr-based human+agent workspace. Three integration paths: Buzz Desktop spawns Hermes as a managed ACP runtime, the `buzz-acp` relay bridge hosts a Hermes identity server-side, or the native gateway platform joins Buzz channels with full Hermes memory/skills/approvals/cron. The overview page compares all three.

## <a href="#home-automation" data-card="">Home Automation</a><span class="sr-only">Copy Anchor Link</span>

- **[Home Assistant](/docs/user-guide/messaging/homeassistant)** — Control smart home devices via four dedicated tools (`ha_list_entities`, `ha_get_state`, `ha_list_services`, `ha_call_service`) and react to real-time state changes through the gateway. Ships as the `homeassistant` catalog plugin (`hermes plugins install homeassistant`); its toolset activates automatically when `HASS_TOKEN` is configured.

## <a href="#plugins" data-card="">Plugins</a><span class="sr-only">Copy Anchor Link</span>

- **[Plugin System](/docs/user-guide/features/plugins)** — Extend Hermes with custom tools, lifecycle hooks, and CLI commands without modifying core code. Plugins are discovered from `~/.hermes/plugins/`, project-local `.hermes/plugins/`, and pip-installed entry points.
- **[Build a Plugin](/docs/developer-guide/plugins)** — Step-by-step guide for creating Hermes plugins with tools, hooks, and CLI commands.

## <a href="#observability" data-card="">Observability</a><span class="sr-only">Copy Anchor Link</span>

- **[NeMo Relay](/docs/integrations/nemo-relay)** — Inspect model and tool calls, export ATOF or ATIF data, send OpenTelemetry traces, and configure Relay plugins.

## <a href="#training--evaluation" data-card="">Training &amp; Evaluation</a><span class="sr-only">Copy Anchor Link</span>

- **[Batch Processing](/docs/user-guide/features/batch-processing)** — Run the agent across hundreds of prompts in parallel, generating structured ShareGPT-format trajectory data for training data generation or evaluation.


<a href="https://github.com/NousResearch/hermes-agent/edit/main/apps/docs/content/en/integrations/index.md" class="text-sm text-fd-muted-foreground hover:text-fd-foreground" target="_blank" rel="noreferrer noopener">Edit this page on GitHub</a>


<a href="/docs/user-guide/messaging/webhooks" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full"></a>


Webhooks


Previous Page

<a href="/docs/integrations/nous-portal" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full text-end"></a>


Nous Portal


Next Page


