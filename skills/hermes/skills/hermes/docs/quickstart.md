> Source: https://hermes-agent.nousresearch.com/docs/getting-started/quickstart/



Copy Markdown

Open in AI


# <a href="#hermes-agent-quickstart" data-card="">Hermes Agent Quickstart</a><span class="sr-only">Copy Anchor Link</span>

Python dependency commands on this page use a [PM-prepared source checkout](/docs/reference/package-management#developer-workflow). After a dependency change, reactivate the checkout and restart Hermes.

This guide gets you from zero to a working Hermes setup that survives real use. Install, choose a provider, verify a working chat, and know exactly what to do when something breaks.

## <a href="#prefer-to-watch" data-card="">Prefer to watch?</a><span class="sr-only">Copy Anchor Link</span>

**Onchain AI Garage** put together a Masterclass walkthrough of installation, setup, and basic commands — a good companion to this page if you'd rather follow along on video. For more, see the full <a href="https://www.youtube.com/playlist?list=PLmpUb_PWAkDxewld5ZYyKifuHxgIbiq2d" target="_blank" rel="noreferrer noopener">Hermes Agent Tutorials &amp; Use Cases</a> playlist.


# An error occurred.


Unable to execute JavaScript.


## <a href="#who-this-is-for" data-card="">Who this is for</a><span class="sr-only">Copy Anchor Link</span>

- Brand new and want the shortest path to a working setup
- Switching providers and don't want to lose time to config mistakes
- Setting up Hermes for a team, bot, or always-on workflow
- Tired of "it installed, but it still does nothing"

## <a href="#the-fastest-path" data-card="">The fastest path</a><span class="sr-only">Copy Anchor Link</span>

Pick the row that matches your goal:


| Goal | Do this first | Then do this |
|----|----|----|
| I just want Hermes working on my machine | `hermes setup` | Run a real chat and verify it responds |
| I already know my provider | `hermes model` | Save the config, then start chatting |
| I want a bot or always-on setup | `hermes gateway setup` after CLI works | Connect Telegram, Discord, Slack, or another platform |
| I want a local or self-hosted model | `hermes model` → custom endpoint | Verify the endpoint, model name, and context length |
| I want multi-provider fallback | `hermes model` first | Add routing and fallback only after the base chat works |


**Rule of thumb:** if Hermes cannot complete a normal chat, do not add more features yet. Get one clean conversation working first, then layer on gateway, cron, skills, voice, or routing.

------------------------------------------------------------------------

## <a href="#1-install-hermes-agent" data-card="">1. Install Hermes Agent</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#with-the-hermes-desktop-installer-on-macos-or-windows-recommended" data-card="">With the Hermes Desktop installer on macOS or Windows (recommended)</a><span class="sr-only">Copy Anchor Link</span>

To easily install the command-line and desktop applications, <a href="https://hermesagent.com/" target="_blank" rel="noreferrer noopener">download the Hermes Desktop installer</a> from our website and run it.

### <a href="#without-hermes-desktop" data-card="">Without Hermes Desktop:</a><span class="sr-only">Copy Anchor Link</span>

For a command-line only install without Hermes Desktop, run:

For aarch64 Android devices, use the separate [Termux APT guide](/docs/getting-started/termux).

#### <a href="#linux--macos--wsl2" data-card="">Linux / macOS / WSL2</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>curl -fsSL https://hermesagent.com/install.sh | bash</code></pre>
</figure>

#### <a href="#windows-native" data-card="">Windows (native)</a><span class="sr-only">Copy Anchor Link</span>

Run in powershell:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>iex (irm https://hermesagent.com/install.ps1) </code></pre>
</figure>

After it finishes, reload your shell:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>source ~/.bashrc   # or source ~/.zshrc</code></pre>
</figure>

For detailed installation options, prerequisites, and troubleshooting, see the [Installation guide](/docs/getting-started/installation).

## <a href="#2-choose-a-provider" data-card="">2. Choose a Provider</a><span class="sr-only">Copy Anchor Link</span>

On a fresh install, `hermes` offers setup and opens the chat when setup finishes with a provider configured.

An API key is the only thing Hermes needs. If one is already in your environment or in `~/.hermes/.env` (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `OPENROUTER_API_KEY`, …), just run `hermes`: it uses the provider that key belongs to and that provider's default model. Everything else has a default.

To pick a provider or model yourself, use `hermes model`:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes model</code></pre>
</figure>


Easiest path: Nous Portal


One subscription covers 300+ models plus the [Tool Gateway](/docs/user-guide/features/tool-gateway) (web search, image generation, TTS, cloud browser). On a fresh install:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes setup --portal</code></pre>
</figure>

That logs you in, sets Nous as your provider, and turns on the Tool Gateway in one command.


Setup modes


Coming from OpenClaw, Claude Code, Codex CLI or Cursor? When a fresh `hermes setup` finds one of them on your computer it first offers to import your setup (it installs the `agent-importers` plugin for that; see [Import from Other Agents](/docs/user-guide/import-from-other-agents)).

On a fresh install, `hermes setup` asks one question, **How do you want to power Hermes?**, then gives everything else its recommended default and prints where to go next:

- **Use the key you already have**: shown first when an API key is already set. It names the provider and the model it will use; Enter accepts it.
- **Free, start now**: no account and no API key. Runs on the free `nous/welcome` model, once per OS user, when you answer setup yourself in a terminal (never in a container, CI or a scripted run). Shown only when it is available.
- **Sign in to Nous Portal**: OAuth login, 300+ models plus the [Tool Gateway](/docs/user-guide/features/tool-gateway) tools, billed to your [Nous Portal subscription](/docs/integrations/nous-portal).
- **Use my own API key or a subscription**: the `hermes model` picker, including ChatGPT/Codex and OpenCode Go subscription logins, Claude, OpenRouter, local models and every other provider.
- **Full Setup**: walk through every provider, tool, and option yourself.
- **Blank Slate**: everything starts **off** except the bare minimum needed to run an agent: **provider & model, the File Operations toolset, and the Terminal toolset**. No web, browser, code execution, vision, memory, delegation, cron, skills, plugins, or MCP servers — and compression, checkpoints, and memory capture are all disabled. After the minimal baseline is applied, you choose one of two paths: **start with everything disabled** (finish now with the minimal agent), or **walk through all configurations** (opt in to tools, skills, plugins, MCP, and messaging). Pick this when you want a minimal, fully-controlled agent and intend to enable only exactly what you need.

After an agent import that brought a working model, the first choice keeps it. Every choice above Full Setup skips the terminal backend, messaging and service screens; add them later with `hermes setup terminal`, `hermes setup gateway` and `hermes tools`.

Blank Slate writes an explicit `platform_toolsets.cli` list plus `agent.disabled_toolsets`, so nothing you didn't choose ever loads — not even after `hermes update`. Re-enable anything later with `hermes tools`, seed skills with `hermes skills opt-in --sync`, or tune settings with `hermes setup agent`.


Good defaults:


| Provider | What it is | How to set up |
|----|----|----|
| **Nous Portal** | Subscription-based, zero-config | OAuth login via `hermes model` |
| **OpenAI Codex** | ChatGPT or Codex subscription, uses Codex models | Device code auth via `hermes model` → **ChatGPT or Codex Subscription** |
| **Anthropic** | Claude models directly — Max plan + extra usage credits (OAuth), or API key for pay-per-token | `hermes model` → OAuth login (requires Max + extra credits), or an Anthropic API key |
| **OpenRouter** | Multi-provider routing across many models | Enter your API key |
| **Fireworks AI** | Direct OpenAI-compatible model API | Set `FIREWORKS_API_KEY` |
| **Z.AI** | GLM / Zhipu-hosted models | Set `GLM_API_KEY` / `ZAI_API_KEY` (also accepts `Z_AI_API_KEY`) |
| **Kimi / Moonshot** | Moonshot-hosted coding and chat models | Set `KIMI_API_KEY` (or the Kimi-Coding-specific `KIMI_CODING_API_KEY`) |
| **Kimi / Moonshot China** | China-region Moonshot endpoint | Set `KIMI_CN_API_KEY` |
| **Arcee AI** | Trinity models | Set `ARCEEAI_API_KEY` |
| **GMI Cloud** | Multi-model direct API | Set `GMI_API_KEY` |
| **Actual Computer** | Your own hardware as a private inference cluster — hosted relay or local daemon | Set `ACTUAL_API_KEY` (relay) or `ACTUAL_BASE_URL=http://127.0.0.1:8080` (local, no key) |
| **MiniMax (OAuth)** | MiniMax frontier model via browser OAuth — no API key needed (model name in `hermes_cli/models.py` may change between releases) | `hermes model` → MiniMax (OAuth) |
| **MiniMax** | International MiniMax endpoint | Set `MINIMAX_API_KEY` |
| **MiniMax China** | China-region MiniMax endpoint | Set `MINIMAX_CN_API_KEY` |
| **Alibaba Cloud** | Qwen models via DashScope | Set `DASHSCOPE_API_KEY` (Qwen Coding Plan also accepts `ALIBABA_CODING_PLAN_API_KEY`) |
| **Hugging Face** | 20+ open models via unified router (Qwen, DeepSeek, Kimi, etc.) | Set `HF_TOKEN` |
| **AWS Bedrock** | Claude, Nova, Llama, DeepSeek via native Converse API | IAM role or `aws configure` ([guide](/docs/guides/aws-bedrock)) |
| **Azure Foundry** | Azure AI Foundry-hosted models | Set `AZURE_FOUNDRY_API_KEY` + `AZURE_FOUNDRY_BASE_URL` |
| **Google (Google AI Ultra plan or Gemini API key)** | Gemini models from Google via your Google AI Ultra plan or a Gemini API key | `hermes model` → `Sign in with Google (AI Ultra)`, or set `GOOGLE_API_KEY` / `GEMINI_API_KEY` ([guide](/docs/guides/google-gemini)) |
| **xAI** | Grok models via direct API | Set `XAI_API_KEY` |
| **xAI Grok OAuth** | SuperGrok / Premium+ subscription, no API key needed | `hermes model` → xAI Grok OAuth |
| **NovitaAI** | Multi-model API gateway | Set `NOVITA_API_KEY` |
| **Ramp Router** | Responses-native LLM gateway routing across OpenAI/Anthropic/xAI/... | Set `RAMP_ROUTER_API_KEY` |
| **Nebius Token Factory** | Open models on Nebius AI cloud | Set `NEBIUS_API_KEY` |
| **StepFun** | Step Plan models | Set `STEPFUN_API_KEY` |
| **Xiaomi MiMo** | Xiaomi-hosted models | Set `XIAOMI_API_KEY` |
| **Tencent TokenHub** | Tencent-hosted models | Set `TOKENHUB_API_KEY` |
| **Tencent TokenPlan** | Tencent Hy models via Anthropic-style endpoint | Set `TOKENPLAN_API_KEY` |
| **Ollama Cloud** | Managed Ollama-hosted models | Set `OLLAMA_API_KEY` |
| **LM Studio** | Local desktop app exposing an OpenAI-compatible API | Set `LM_API_KEY` (and `LM_BASE_URL` if non-default) |
| **Qwen OAuth** | Discontinued (free tier ended 2026-04-15); use Alibaba Cloud (Token Plan / Coding Plan) or Qwen Cloud | Existing Qwen CLI token only |
| **Kilo Code** | KiloCode-hosted models | Set `KILOCODE_API_KEY` |
| **OpenCode Zen** | Pay-as-you-go access to curated models | Set `OPENCODE_ZEN_API_KEY` |
| **OpenCode Go** | \$10/month subscription for open models | Set `OPENCODE_GO_API_KEY` |
| **DeepSeek** | Direct DeepSeek API access | Set `DEEPSEEK_API_KEY` |
| **NVIDIA NIM** | Nemotron models via build.nvidia.com or local NIM | Set `NVIDIA_API_KEY` (optional: `NVIDIA_BASE_URL`) |
| **Vercel AI Gateway** | Vercel AI Gateway routing | Set `AI_GATEWAY_API_KEY` |
| **Custom Endpoint** | VLLM, SGLang, Ollama, or any OpenAI-compatible API | Set base URL + API key |


For most first-time users: choose a provider, accept the defaults unless you know why you're changing them. The full provider catalog with env vars and setup steps lives on the [Providers](/docs/integrations/providers) page.


Minimum context: 64K tokens


Hermes Agent requires a model with at least **64,000 tokens** of context. Models with smaller windows cannot maintain enough working memory for multi-step tool-calling workflows and will be rejected at startup. Most hosted models (Claude, GPT, Gemini, Qwen, DeepSeek) meet this easily. If you're running a local model, set its context size to at least 64K (e.g. `--ctx-size 65536` for llama.cpp or `-c 65536` for Ollama).


You can switch providers at any time with `hermes model` — no lock-in. For a full list of all supported providers and setup details, see [AI Providers](/docs/integrations/providers).


### <a href="#how-settings-are-stored" data-card="">How settings are stored</a><span class="sr-only">Copy Anchor Link</span>

Hermes separates secrets from normal config:

- **Secrets and tokens** → `~/.hermes/.env`
- **Non-secret settings** → `~/.hermes/config.yaml`

The easiest way to set values correctly is through the CLI:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes config set model anthropic/claude-opus-4.6
hermes config set terminal.backend docker
hermes config set OPENROUTER_API_KEY sk-or-...</code></pre>
</figure>

The right value goes to the right file automatically.

## <a href="#3-run-your-first-chat" data-card="">3. Run Your First Chat</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes            # classic CLI
hermes --tui      # modern TUI (recommended)</code></pre>
</figure>

You'll see a welcome banner with your model, available tools, and skills. Use a prompt that's specific and easy to verify:


Pick your interface


Hermes ships with two terminal interfaces: the classic `prompt_toolkit` CLI and a newer [TUI](/docs/user-guide/tui) with modal overlays, mouse selection, and non-blocking input. Both share the same sessions, slash commands, and config — try each with `hermes` vs `hermes --tui`.


<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Summarize this repo in 5 bullets and tell me what the main entrypoint is.</code></pre>
</figure>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Check my current directory and tell me what looks like the main project file.</code></pre>
</figure>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Help me set up a clean GitHub PR workflow for this codebase.</code></pre>
</figure>

**What success looks like:**

- The banner shows your chosen model/provider
- Hermes replies without error
- It can use a tool if needed (terminal, file read, web search)
- The conversation continues normally for more than one turn

If that works, you're past the hardest part.

## <a href="#4-verify-sessions-work" data-card="">4. Verify Sessions Work</a><span class="sr-only">Copy Anchor Link</span>

Before moving on, make sure resume works:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes --continue    # Resume the most recent session
hermes -c            # Short form</code></pre>
</figure>

That should bring you back to the session you just had. If it doesn't, check whether you're in the same agent and whether the session actually saved. This matters later when you're juggling multiple setups or machines.

## <a href="#5-try-key-features" data-card="">5. Try Key Features</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#use-the-terminal" data-card="">Use the terminal</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>❯ What&#39;s my disk usage? Show the top 5 largest directories.</code></pre>
</figure>

The agent runs terminal commands on your behalf and shows results.

### <a href="#slash-commands" data-card="">Slash commands</a><span class="sr-only">Copy Anchor Link</span>

Type `/` to see an autocomplete dropdown of all commands:


| Command               | What it does                |
|-----------------------|-----------------------------|
| `/help`               | Show all available commands |
| `/tools`              | List available tools        |
| `/model`              | Switch models interactively |
| `/personality pirate` | Try a fun personality       |
| `/save`               | Save the conversation       |


### <a href="#multi-line-input" data-card="">Multi-line input</a><span class="sr-only">Copy Anchor Link</span>

Press `Alt+Enter`, `Ctrl+J`, or `Shift+Enter` to add a new line. `Shift+Enter` requires a terminal that sends it as a distinct sequence (Kitty / foot / WezTerm / Ghostty by default; iTerm2 / Alacritty / VS Code terminal once the Kitty keyboard protocol is enabled). `Alt+Enter` and `Ctrl+J` work in every terminal.

### <a href="#interrupt-the-agent" data-card="">Interrupt the agent</a><span class="sr-only">Copy Anchor Link</span>

If the agent is taking too long, type a new message and press Enter — it interrupts the current task and switches to your new instructions. `Ctrl+C` also works.

## <a href="#6-add-the-next-layer" data-card="">6. Add the Next Layer</a><span class="sr-only">Copy Anchor Link</span>

Only after the base chat works. Pick what you need:

### <a href="#bot-or-shared-assistant" data-card="">Bot or shared assistant</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes gateway setup    # Interactive platform configuration</code></pre>
</figure>

Connect [Telegram](/docs/user-guide/messaging/telegram), [Discord](/docs/user-guide/messaging/discord), [Slack](/docs/user-guide/messaging/slack), [WhatsApp](/docs/user-guide/messaging/whatsapp), [Signal](/docs/user-guide/messaging/signal), [Email](/docs/user-guide/messaging/email), [Home Assistant](/docs/user-guide/messaging/homeassistant) (plugin), or [Microsoft Teams](/docs/user-guide/messaging/teams).

### <a href="#automation-and-tools" data-card="">Automation and tools</a><span class="sr-only">Copy Anchor Link</span>

- `hermes tools` — tune tool access per platform
- `hermes skills` — browse and install reusable workflows
- Cron — only after your bot or CLI setup is stable

### <a href="#sandboxed-terminal" data-card="">Sandboxed terminal</a><span class="sr-only">Copy Anchor Link</span>

For safety, run the agent in a Docker container or on a remote server:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes config set terminal.backend docker    # Docker isolation
hermes config set terminal.backend ssh       # Remote server</code></pre>
</figure>

For Docker sandboxes, you can also enable the **egress credential-injection proxy** so the sandbox never sees your real API keys — only opaque proxy tokens that work exclusively from behind a local TLS-intercepting daemon. See [Egress proxy](/docs/user-guide/egress/iron-proxy). Setup is `hermes egress setup && hermes egress start`; `hermes setup terminal` also points Docker users at it. Modal, SSH, Daytona, and Singularity are not wired yet.

### <a href="#voice-mode" data-card="">Voice mode</a><span class="sr-only">Copy Anchor Link</span>

Run `hermes tools` and configure the Voice providers. Then enable `/voice on` in the CLI and press `Ctrl+B` to record. PM handles missing supported requirements; a dependency change can require a restart. Speech is turned into text on your own machine by default, with no API key. See [Voice Mode](/docs/user-guide/features/voice-mode).

### <a href="#skills" data-card="">Skills</a><span class="sr-only">Copy Anchor Link</span>

Skills are on-demand instruction documents that teach Hermes how to do a specific task — deploy to Kubernetes, open a GitHub PR, fine-tune a model, search for GIFs. Each is a `SKILL.md` file with a name, a description, and a step-by-step procedure. The agent reads the short descriptions for free and only loads a skill's full content when a task actually calls for it, so adding skills doesn't bloat every request.

Hermes ships with a catalog of bundled skills already installed in `~/.hermes/skills/`. You can add more from the Skills Hub, or write your own.

**Browse and install from the hub:**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes skills browse                      # list everything available
hermes skills search kubernetes           # find skills by keyword
hermes skills install openai/skills/k8s   # install one (runs a security scan first)</code></pre>
</figure>

The install argument is a `source/path` slug from the hub — `openai/skills/k8s` means the `k8s` skill from OpenAI's catalog. `hermes skills browse` shows the exact slugs to use.

**Use a skill** — every installed skill becomes a slash command automatically:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/k8s deploy the staging manifest          # run the skill with a request
/k8s                                       # load it and let Hermes ask what you need</code></pre>
</figure>

This works in the CLI and in any connected messaging platform. You don't have to install everything up front — the agent picks the right bundled skill on its own during normal conversation when a task matches one.

See [Skills System](/docs/user-guide/features/skills) for writing your own, external skill directories, and the full hub source list.

### <a href="#mcp-servers" data-card="">MCP servers</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Add to ~/.hermes/config.yaml
mcp_servers:
  github:
    command: npx
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-github&quot;]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: &quot;ghp_xxx&quot;</code></pre>
</figure>

### <a href="#editor-integration-acp" data-card="">Editor integration (ACP)</a><span class="sr-only">Copy Anchor Link</span>

ACP support ships with the standard `[all]` extras, so the curl installer already includes it. Just run:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes acp</code></pre>
</figure>

(If you installed without `[all]`, run `cd ~/.hermes/hermes-agent && python -c "import pm; pm.sync_venv(['acp'], explicit=True)"` first.)

See [ACP Editor Integration](/docs/user-guide/features/acp).

------------------------------------------------------------------------

## <a href="#common-failure-modes" data-card="">Common Failure Modes</a><span class="sr-only">Copy Anchor Link</span>

These are the problems that waste the most time:


| Symptom | Likely cause | Fix |
|----|----|----|
| Hermes opens but gives empty or broken replies | Provider auth or model selection is wrong | Run `hermes model` again and confirm provider, model, and auth |
| Custom endpoint "works" but returns garbage | Wrong base URL, model name, or not actually OpenAI-compatible | Verify the endpoint in a separate client first |
| Gateway starts but nobody can message it | Bot token, allowlist, or platform setup is incomplete | Re-run `hermes gateway setup` and check `hermes gateway status` |
| `hermes --continue` can't find old session | Switched agents or session never saved | Check `hermes sessions list` and confirm you're in the right agent |
| Model unavailable or odd fallback behavior | Provider routing or fallback settings are too aggressive | Keep routing off until the base provider is stable |
| `hermes doctor` flags config problems | Config values are missing or stale | Fix the config, retest a plain chat before adding features |


## <a href="#recovery-toolkit" data-card="">Recovery Toolkit</a><span class="sr-only">Copy Anchor Link</span>

When something feels off, use this order:

1.  `hermes doctor`
2.  `hermes model`
3.  `hermes setup`
4.  `hermes sessions list`
5.  `hermes --continue`
6.  `hermes gateway status`

That sequence gets you from "broken vibes" back to a known state fast.

------------------------------------------------------------------------

## <a href="#quick-reference" data-card="">Quick Reference</a><span class="sr-only">Copy Anchor Link</span>


| Command             | Description                                       |
|---------------------|---------------------------------------------------|
| `hermes`            | Start chatting                                    |
| `hermes model`      | Choose your LLM provider and model                |
| `hermes tools`      | Configure which tools are enabled per platform    |
| `hermes setup`      | Full setup wizard (configures everything at once) |
| `hermes doctor`     | Diagnose issues                                   |
| `hermes update`     | Update to latest version                          |
| `hermes gateway`    | Start the messaging gateway                       |
| `hermes --continue` | Resume last session                               |


## <a href="#next-steps" data-card="">Next Steps</a><span class="sr-only">Copy Anchor Link</span>

- **[User Stories](/docs/user-stories)**: real setups from the community, a good place to start if you're not sure what to hand Hermes first
- **[CLI Guide](/docs/user-guide/cli)** — Master the terminal interface
- **[Configuration](/docs/user-guide/configuration)** — Customize your setup
- **[Messaging Gateway](/docs/user-guide/messaging)** — Connect Telegram, Discord, Slack, WhatsApp, Signal, Email, Home Assistant, Teams, and more
- **[Tools & Toolsets](/docs/user-guide/features/tools)** — Explore available capabilities
- **[AI Providers](/docs/integrations/providers)** — Full provider list and setup details
- **[Skills System](/docs/user-guide/features/skills)** — Reusable workflows and knowledge
- **[Tips & Best Practices](/docs/guides/tips)** — Power user tips
- **[Moving to another machine](/docs/reference/faq#exporting-hermes-to-another-machine)** — `hermes backup` migrates your whole setup (or [a single agent](/docs/reference/faq#moving-a-single-profile-to-another-machine)); no need to rebuild from scratch


<a href="https://github.com/NousResearch/hermes-agent/edit/main/apps/docs/content/en/getting-started/quickstart.mdx" class="inline-flex items-center justify-center rounded-md p-2 font-medium transition-colors duration-100 disabled:pointer-events-none disabled:opacity-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-fd-ring border bg-fd-secondary text-fd-secondary-foreground hover:bg-fd-accent hover:text-fd-accent-foreground px-2 py-1.5 text-xs gap-1.5 not-prose" target="_blank" rel="noreferrer noopener">Edit on GitHub</a>


