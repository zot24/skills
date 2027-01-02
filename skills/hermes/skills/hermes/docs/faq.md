> Source: https://hermes-agent.nousresearch.com/docs/reference/faq/



Copy Markdown

Open in AI


# <a href="#faq--troubleshooting" data-card="">FAQ &amp; Troubleshooting</a><span class="sr-only">Copy Anchor Link</span>

Python dependency commands on this page use a [PM-prepared source checkout](/docs/reference/package-management#developer-workflow). After a dependency change, reactivate the checkout and restart Hermes.

Quick answers and fixes for the most common questions and issues.

------------------------------------------------------------------------

## <a href="#frequently-asked-questions" data-card="">Frequently Asked Questions</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#what-llm-providers-work-with-hermes" data-card="">What LLM providers work with Hermes?</a><span class="sr-only">Copy Anchor Link</span>

Hermes Agent works with any OpenAI-compatible API. Supported providers include:

- **<a href="https://openrouter.ai/" target="_blank" rel="noreferrer noopener">OpenRouter</a>** — access hundreds of models through one API key (recommended for flexibility)
- **[Nous Portal](/docs/integrations/nous-portal)** — Nous Research's subscription gateway — 300+ models plus web/image/TTS/browser through one OAuth login (recommended for newcomers)
- **OpenAI** — GPT-5.4, GPT-5-codex, GPT-4.1, GPT-4o, etc.
- **Anthropic** — Claude models (direct API, OAuth via `hermes auth add anthropic`, OpenRouter, or any compatible proxy)
- **Google** — Gemini models (direct API via `gemini` provider, OpenRouter, or compatible proxy)
- **z.ai / ZhipuAI** — GLM models
- **Kimi / Moonshot AI** — Kimi models
- **MiniMax** — global and China endpoints
- **Local models** — via <a href="https://ollama.com/" target="_blank" rel="noreferrer noopener">Ollama</a>, <a href="https://docs.vllm.ai/" target="_blank" rel="noreferrer noopener">vLLM</a>, <a href="https://github.com/ggerganov/llama.cpp" target="_blank" rel="noreferrer noopener">llama.cpp</a>, <a href="https://github.com/sgl-project/sglang" target="_blank" rel="noreferrer noopener">SGLang</a>, or any OpenAI-compatible server

Set your provider with `hermes model` or by editing `~/.hermes/.env`. See the [Environment Variables](/docs/reference/environment-variables) reference for all provider keys.

### <a href="#does-it-work-on-windowsandroidmy-platform" data-card="">Does it work on Windows/Android/my platform??</a><span class="sr-only">Copy Anchor Link</span>

See **[Platform Support](/docs/getting-started/platform-support)** for the full platform availability matrix.

### <a href="#i-run-hermes-in-wsl2-whats-the-best-way-to-control-my-normal-windows-chrome" data-card="">I run Hermes in WSL2. What's the best way to control my normal Windows Chrome?</a><span class="sr-only">Copy Anchor Link</span>

Prefer an MCP bridge over `/browser connect`.

Recommended pattern:

- run Hermes inside WSL2
- keep using your normal signed-in Chrome on Windows
- add `chrome-devtools-mcp` as an MCP server through `cmd.exe` or `powershell.exe`
- let Hermes use the resulting MCP browser tools

This is more reliable than trying to force Hermes core browser transport to attach directly across the WSL2/Windows boundary.

See:

- [Use MCP with Hermes](/docs/guides/use-mcp-with-hermes#wsl2-bridge-hermes-in-wsl-to-windows-chrome)
- [Browser Automation](/docs/user-guide/features/browser#wsl2--windows-chrome-prefer-mcp-over-browser-connect)

### <a href="#is-my-data-sent-anywhere" data-card="">Is my data sent anywhere?</a><span class="sr-only">Copy Anchor Link</span>

API calls go **only to the LLM provider you configure** (e.g., OpenRouter, your local Ollama instance). Hermes Agent does not collect telemetry, usage data, or analytics. Your conversations, memory, and skills are stored locally in `~/.hermes/`.

### <a href="#can-i-use-it-offline--with-local-models" data-card="">Can I use it offline / with local models?</a><span class="sr-only">Copy Anchor Link</span>

Yes. Run `hermes model`, select **Custom endpoint**, and enter your server's URL:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes model
# Select: Custom endpoint (enter URL manually)
# API base URL: http://localhost:11434/v1
# API key: ollama
# Model name: qwen3.5:27b
# Context length: 64000   ← Hermes minimum; set this to match your server&#39;s actual context window</code></pre>
</figure>

Or configure it directly in `config.yaml`:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>model:
  default: qwen3.5:27b
  provider: custom
  base_url: http://localhost:11434/v1</code></pre>
</figure>

Hermes persists the endpoint, provider, and base URL in `config.yaml` so it survives restarts. If your local server has exactly one model loaded, `/model custom` auto-detects it. You can also set `provider: custom` in config.yaml — it's a first-class provider, not an alias for anything else.

This works with Ollama, vLLM, llama.cpp server, SGLang, LocalAI, and others. See the [Configuration guide](/docs/user-guide/configuration) for details.


Ollama users


If you set a custom `num_ctx` in Ollama (e.g., `ollama run --num_ctx 64000`), make sure to set the matching context length in Hermes — Ollama's `/api/show` reports the model's *maximum* context, not the effective `num_ctx` you configured.


Timeouts with local models


Hermes auto-detects local endpoints and relaxes streaming timeouts (read timeout raised from 120s to 1800s, stale stream detection disabled). If you still hit timeouts on very large contexts, set `HERMES_STREAM_READ_TIMEOUT=1800` in your `.env`. See the [Local LLM guide](/docs/guides/local-llm-on-mac#timeouts) for details.


### <a href="#how-much-does-it-cost" data-card="">How much does it cost?</a><span class="sr-only">Copy Anchor Link</span>

Hermes Agent itself is **free and open-source** (MIT license). You pay only for the LLM API usage from your chosen provider. Local models are completely free to run.

### <a href="#can-multiple-people-use-one-instance" data-card="">Can multiple people use one instance?</a><span class="sr-only">Copy Anchor Link</span>

Yes. The [messaging gateway](/docs/user-guide/messaging) lets multiple users interact with the same Hermes Agent instance via Telegram, Discord, Slack, WhatsApp, or Home Assistant. Access is controlled through allowlists (specific user IDs) and DM pairing (first user to message claims access).

### <a href="#whats-the-difference-between-memory-and-skills" data-card="">What's the difference between memory and skills?</a><span class="sr-only">Copy Anchor Link</span>

- **Memory** stores **facts** — things the agent knows about you, your projects, and preferences. Memories are retrieved automatically based on relevance.
- **Skills** store **procedures** — step-by-step instructions for how to do things. Skills are recalled when the agent encounters a similar task.

Both persist across sessions. See [Memory](/docs/user-guide/features/memory) and [Skills](/docs/user-guide/features/skills) for details.

### <a href="#can-i-use-it-in-my-own-python-project" data-card="">Can I use it in my own Python project?</a><span class="sr-only">Copy Anchor Link</span>

Yes. Import the `AIAgent` class and use Hermes programmatically:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>from run_agent import AIAgent

agent = AIAgent(model=&quot;anthropic/claude-opus-4.7&quot;)
response = agent.chat(&quot;Explain quantum computing briefly&quot;)</code></pre>
</figure>

See the [Python Library guide](/docs/user-guide/features/code-execution) for full API usage.

------------------------------------------------------------------------

## <a href="#troubleshooting" data-card="">Troubleshooting</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#installation-issues" data-card="">Installation Issues</a><span class="sr-only">Copy Anchor Link</span>

#### <a href="#hermes-command-not-found-after-installation" data-card=""><code>hermes: command not found</code> after installation</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** Your shell hasn't reloaded the updated PATH.

**Solution:**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Reload your shell profile
source ~/.bashrc    # bash
source ~/.zshrc     # zsh

# Or start a new terminal session</code></pre>
</figure>

If it still doesn't work, verify the install location:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>which hermes
ls ~/.local/bin/hermes</code></pre>
</figure>


The installer adds `~/.local/bin` to your PATH. If you use a non-standard shell config, add `export PATH="$HOME/.local/bin:$PATH"` manually.


#### <a href="#unsupported-python-version" data-card="">Unsupported Python version</a><span class="sr-only">Copy Anchor Link</span>

Current first-party installations require **Python 3.14**, not an arbitrary newer version. The `>=3.11,<3.15` range in `pyproject.toml` allows older installations to run the updater before switching to 3.14; it does not mean the current runtime supports 3.11–3.13. The installer and packaged distributions provide their pinned interpreter.

For a manual source environment, use the [development setup](/docs/developer-guide/contributing#development-setup). Do not replace the interpreter inside an installed app or container. For a managed-install error, run `hermes doctor` and use that installation's [update method](/docs/getting-started/updating).

#### <a href="#terminal-commands-say-node-command-not-found-or-nvm-pyenv-asdf-" data-card="">Terminal commands say <code>node: command not found</code> (or <code>nvm</code>, <code>pyenv</code>, <code>asdf</code>, …)</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** Hermes builds a per-session environment snapshot by running `bash -l` once at startup. A bash login shell reads `/etc/profile`, `~/.bash_profile`, and `~/.profile`, but **does not source `~/.bashrc`** — so tools that install themselves there (`nvm`, `asdf`, `pyenv`, `cargo`, custom `PATH` exports) stay invisible to the snapshot. This most commonly happens when Hermes runs under systemd or in a minimal shell where nothing has pre-loaded the interactive shell profile.

**Solution:** Hermes auto-sources `~/.bashrc` by default. If that's not enough — e.g. you're a zsh user whose PATH lives in `~/.zshrc`, or you init `nvm` from a standalone file — list the extra files to source in `~/.hermes/config.yaml`:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>terminal:
  shell_init_files:
    - ~/.zshrc                     # zsh users: pulls zsh-managed PATH into the bash snapshot
    - ~/.nvm/nvm.sh                # direct nvm init (works regardless of shell)
    - /etc/profile.d/cargo.sh      # system-wide rc files
  # When this list is set, the default ~/.bashrc auto-source is NOT added —
  # include it explicitly if you want both:
  #   - ~/.bashrc
  #   - ~/.zshrc</code></pre>
</figure>

Missing files are skipped silently. Sourcing happens in bash, so files that rely on zsh-only syntax may error — if that's a concern, source just the PATH-setting portion (e.g. nvm's `nvm.sh` directly) rather than the whole rc file.

Independently of the init files, every terminal command's `PATH` is completed with the standard system directories (`/usr/local/bin`, `/opt/homebrew/bin`, …), the Hermes-managed runtime dirs, and `~/.local/bin` when it exists (the `pip --user` / `pipx` / `uv tool` install target) — appended after your own entries, so precedence is unchanged. This covers backends started with a thin non-interactive PATH (systemd, GUI launchers, the Desktop SSH remote backend) without any configuration.

To disable the auto-source behaviour (strict login-shell semantics only):

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>terminal:
  auto_source_bashrc: false</code></pre>
</figure>

#### <a href="#uv-command-not-found" data-card=""><code>uv: command not found</code></a><span class="sr-only">Copy Anchor Link</span>

**Cause:** The `uv` package manager isn't installed or not in PATH.

**Solution:**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc</code></pre>
</figure>

#### <a href="#permission-denied-errors-during-install" data-card="">Permission denied errors during install</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** Insufficient permissions to write to the install directory.

**Solution:**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Don&#39;t use sudo with the installer — it installs to ~/.local/bin
# If you previously installed with sudo, clean up:
sudo rm /usr/local/bin/hermes
# Then re-run the standard installer
curl -fsSL https://hermesagent.com/install.sh | bash</code></pre>
</figure>

------------------------------------------------------------------------

### <a href="#provider--model-issues" data-card="">Provider &amp; Model Issues</a><span class="sr-only">Copy Anchor Link</span>

#### <a href="#the-agent-says-hermes-policy-or-hermes-guardrails-refused-my-request" data-card="">The agent says "Hermes policy" or "Hermes guardrails" refused my request</a><span class="sr-only">Copy Anchor Link</span>

A model cannot reliably identify why it refused a request. If the refusal appears only in the assistant's prose, its claim that a hidden Hermes runtime policy caused it may be a hallucinated explanation or a restriction applied by the selected model or provider.

Hermes enforcement is explicit: a blocked tool action returns a tool error naming the denied command or path, and an approval-required action shows an approval prompt. Hermes does not silently turn those execution controls into a general content-refusal layer. Provider-level controls can still apply when configured, such as Amazon Bedrock Guardrails.

To isolate the source:

1.  Run `/status` to confirm the active model and provider.
2.  Check whether the refusal includes an actual Hermes tool error or approval prompt. If it is prose only, do not treat the model's attribution as runtime evidence.
3.  Retry in a fresh session with another configured model or provider. A refusal that changes with the model is model/provider behavior, not a Hermes execution control.
4.  If an explicit tool error appears, use its exact text when reporting the problem.

See [Security](/docs/user-guide/security) for Hermes' documented execution controls and [Providers](/docs/integrations/providers) for provider configuration.

#### <a href="#refused-this-request-because-of-a-policy-on-your-account" data-card="">"…refused this request because of a policy on your account"</a><span class="sr-only">Copy Anchor Link</span>

**Meaning:** the provider rejected the request for an account-level reason that retrying cannot change — an aggregator's data/privacy settings excluded every endpoint for the model, or the model's upstream provider has blocked the account (for example `this user has been blocked for a previous policy violation`, which OpenRouter can relay inside an otherwise successful HTTP 200 stream). Hermes sends the request once, does not retry it or rotate credentials, and moves to your fallback chain if one is configured.

**Solution:** check the account's status and data/privacy settings with the provider named in the reply, or switch to another model or provider with `/model`. `hermes fallback add` routes future blocks to a backup automatically.

#### <a href="#could-not-open-a-stream-to-host-after-n-attempts-request-x-kb" data-card="">"Could not open a stream to <code>&lt;host&gt;</code> after N attempts (request X KB)"</a><span class="sr-only">Copy Anchor Link</span>

**Meaning:** every connect attempt to that endpoint failed before a single stream event arrived, so nothing was billed; the normal retry/fallback chain still runs afterwards. The line names the host actually contacted, how many attempts were made, and the serialized request size — the three things that separate an outage from a request-size limit.

**Solution:** if the request is large (hundreds of KB — long coding sessions reach this once the context grows) and short new chats work, the endpoint or a proxy in front of it is likely rejecting bodies that size: raise its body limit, or run `/compress` to shrink the context. If the request is small, the endpoint is unreachable — check the `base_url`, then retry with `/retry`. `logs/agent.log` records the exception chain for each attempt.

#### <a href="#messaging-replies-interrupted-mid-request-vs-not-running-or-is-unreachable-vs-could-not-reach" data-card="">Messaging replies: "interrupted mid-request" vs "not running or is unreachable" vs "could not reach"</a><span class="sr-only">Copy Anchor Link</span>

Chat surfaces (Telegram, Discord, Slack, …) never show the raw transport exception; the gateway maps it to one of three short replies, and the difference tells you where to look:


| Reply | What happened | What to do |
|----|----|----|
| "The connection to the AI model service was **interrupted mid-request** — usually transient." | An established connection was cut (`Connection reset by peer`, EOF, `RemoteProtocolError`). The endpoint answered the connect, so it is running. | `/retry`. If it recurs on large requests, see the "stream" entry above. |
| "The AI model service isn't reachable right now — the configured model endpoint is **not running or is unreachable**." | Nothing accepted the connection (`Connection refused`, no route to host, DNS failure). | Start the model server / check `base_url`, then `/retry`; `hermes doctor` on the host. |
| "Hermes **could not reach** the AI model service (no further detail from the SDK)." | The SDK reported a generic `APIConnectionError` and kept no cause; neither of the above is certain. | `/retry`; `hermes doctor` if it persists. The raw exception is in `hermes logs`. |


#### <a href="#model-only-shows-one-provider--cant-switch-providers" data-card=""><code>/model</code> only shows one provider / can't switch providers</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** `/model` (inside a chat session) can only switch between providers you've **already configured**. If you've only set up OpenRouter, that's all `/model` will show.

**Solution:** Exit your session and use `hermes model` from your terminal to add new providers:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Exit the Hermes chat session first (Ctrl+C or /quit)

# Run the full provider setup wizard
hermes model

# This lets you: add providers, run OAuth, enter API keys, configure endpoints</code></pre>
</figure>

After adding a new provider via `hermes model`, start a new chat session — `/model` will now show all your configured providers.


Quick reference


| Want to... | Use |
|----|----|
| Add a new provider | `hermes model` (from terminal) |
| Enter/change API keys | `hermes model` (from terminal) |
| Switch model mid-session | `/model <name>` (inside session) |
| Switch to different configured provider | `/model provider:model` (inside session) |


#### <a href="#api-key-not-working" data-card="">API key not working</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** Key is missing, expired, incorrectly set, or for the wrong provider.

**Solution:**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Check your configuration
hermes config show

# Re-configure your provider
hermes model

# Or set directly
hermes config set OPENROUTER_API_KEY sk-or-v1-xxxxxxxxxxxx</code></pre>
</figure>


Make sure the key matches the provider. An OpenAI key won't work with OpenRouter and vice versa. Check `~/.hermes/.env` for conflicting entries.


#### <a href="#model-not-available--model-not-found" data-card="">Model not available / model not found</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** The model identifier is incorrect or not available on your provider.

**Solution:**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># List available models for your provider
hermes model

# Set a valid model
hermes config set model.default anthropic/claude-opus-4.7

# Or specify per-session
hermes chat --model openrouter/meta-llama/llama-3.1-70b-instruct</code></pre>
</figure>

#### <a href="#rate-limiting-429-errors" data-card="">Rate limiting (429 errors)</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** You've exceeded your provider's rate limits.

**Solution:** Wait a moment and retry. For sustained usage, consider:

- Upgrading your provider plan
- Switching to a different model or provider
- Using `hermes chat --provider <alternative>` to route to a different backend

#### <a href="#context-length-exceeded" data-card="">Context length exceeded</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** The conversation has grown too long for the model's context window, or Hermes detected the wrong context length for your model.

**Solution:**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Compress the current session
/compress

# Or start a fresh session
hermes chat

# Use a model with a larger context window
hermes chat --model openrouter/google/gemini-3-flash-preview</code></pre>
</figure>

If this happens on the first long conversation, Hermes may have the wrong context length for your model. Check what it detected:

Look at the CLI startup line — it shows the detected context length (e.g., `📊 Context limit: 128000 tokens`). You can also check with `/usage` during a session.

**Local servers (llama.cpp, Ollama) that go silent instead of erroring:** when a provider rejects a request as too large, Hermes compacts the conversation and rebuilds the request. Hermes re-measures the *complete* rebuilt request (system prompt + tool schemas + messages) before retrying, and runs further bounded compaction passes if it is still over the threshold, unless the rejection confirmed the context length Hermes uses and the rebuilt request, corrected by how far the estimate missed the rejected one, fits it with room for the reply. If the request still cannot fit, the turn ends with `Context length exceeded: compression could not reduce the rebuilt request below the safe threshold` rather than sending an oversized request that llama.cpp would silently truncate (`stop processing: n_tokens = 65535, truncated = 1` in the server log). If you hit that message, the fix is almost always the configured `context_length` above: make it match the server's actual `-c` / `--ctx-size`.

**"The model server rejected this request as too large, but this conversation is only about N tokens…":** a local server (localhost, LAN, Tailscale) said "context exceeded" without quoting any measurement, while Hermes's own estimate of the request is far below the window it knows for the model — so it does **not** compress or blame the conversation, and the turn stays retryable. On single-slot local servers (LM Studio, Ollama) this is almost always another request holding the server's context at that moment — typically a background memory review from an earlier session (`thread=bg-review` in `logs/agent.log`). Wait a moment and `/retry`. If it recurs with no other Hermes process running, the server is loading the model with a smaller window than Hermes assumes: raise the server's context setting or lower `model.context_length` to match it. Hosted providers never get this message, including external-process providers such as the Claude subscription DirectSDK plugin: they have no shared slot to wait out, so the same rejection there means the route's real window is smaller than Hermes assumes, and Hermes compresses and retries instead.

To fix context detection, set it explicitly:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># In ~/.hermes/config.yaml
model:
  default: your-model-name
  context_length: 131072  # your model&#39;s actual context window</code></pre>
</figure>

Or for custom endpoints, add it per-model on the provider entry:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>providers:
  my-server:
    api: &quot;http://localhost:11434/v1&quot;
    models:
      qwen3.5:27b:
        context_length: 64000</code></pre>
</figure>

(Older configs use the legacy `custom_providers:` list — still supported and auto-migrated to `providers:`.)

See [Context Length Detection](/docs/integrations/providers#context-length-detection) for how auto-detection works and all override options.

------------------------------------------------------------------------

### <a href="#terminal-issues" data-card="">Terminal Issues</a><span class="sr-only">Copy Anchor Link</span>

#### <a href="#command-blocked-as-dangerous" data-card="">Command blocked as dangerous</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** Hermes detected a potentially destructive command (e.g., `rm -rf`, `DROP TABLE`). This is a safety feature.

**Solution:** When prompted, review the command and type `y` to approve it. You can also:

- Ask the agent to use a safer alternative
- See the full list of dangerous patterns in the [Security docs](/docs/user-guide/security)


This is working as intended — Hermes never silently runs destructive commands. The approval prompt shows you exactly what will execute.


#### <a href="#sudo-not-working-via-messaging-gateway" data-card=""><code>sudo</code> not working via messaging gateway</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** The messaging gateway runs without an interactive terminal, so `sudo` cannot prompt for a password.

**Solution:**

- Avoid `sudo` in messaging — ask the agent to find alternatives
- If you must use `sudo`, configure passwordless sudo for specific commands in `/etc/sudoers`
- Or switch to the terminal interface for administrative tasks: `hermes chat`

#### <a href="#docker-backend-not-connecting" data-card="">Docker backend not connecting</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** Docker daemon isn't running or the user lacks permissions.

**Solution:**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Check Docker is running
docker info

# Add your user to the docker group
sudo usermod -aG docker $USER
newgrp docker

# Verify
docker run hello-world</code></pre>
</figure>

------------------------------------------------------------------------

### <a href="#messaging-issues" data-card="">Messaging Issues</a><span class="sr-only">Copy Anchor Link</span>

#### <a href="#bot-not-responding-to-messages" data-card="">Bot not responding to messages</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** The bot isn't running, isn't authorized, or your user isn't in the allowlist.

**Solution:**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Check if the gateway is running
hermes gateway status

# Start the gateway
hermes gateway start

# Check logs for errors
cat ~/.hermes/logs/gateway.log | tail -50</code></pre>
</figure>

#### <a href="#messages-not-delivering" data-card="">Messages not delivering</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** Network issues, bot token expired, or platform webhook misconfiguration.

**Solution:**

- Verify your bot token is valid with `hermes gateway setup`
- Check gateway logs: `cat ~/.hermes/logs/gateway.log | tail -50`
- For webhook-based platforms (Slack, WhatsApp), ensure your server is publicly accessible

#### <a href="#allowlist-confusion--who-can-talk-to-the-bot" data-card="">Allowlist confusion — who can talk to the bot?</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** Authorization mode determines who gets access.

**Solution:**


| Mode           | How it works                                         |
|----------------|------------------------------------------------------|
| **Allowlist**  | Only user IDs listed in config can interact          |
| **DM pairing** | First user to message in DM claims exclusive access  |
| **Open**       | Anyone can interact (not recommended for production) |


Configure in `~/.hermes/config.yaml` under your gateway's settings. See the [Messaging docs](/docs/user-guide/messaging).

#### <a href="#gateway-wont-start" data-card="">Gateway won't start</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** Missing dependencies, port conflicts, or misconfigured tokens.

**Solution:**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Install core messaging gateway dependencies
cd ~/.hermes/hermes-agent &amp;&amp; python -c &quot;import pm; pm.sync_venv([&#39;messaging&#39;], explicit=True)&quot;  # Telegram, Discord, Slack, and shared gateway deps

# Check for port conflicts
lsof -i :8080

# Verify configuration
hermes config show</code></pre>
</figure>

#### <a href="#wsl-gateway-keeps-disconnecting-or-hermes-gateway-start-fails" data-card="">WSL: Gateway keeps disconnecting or <code>hermes gateway start</code> fails</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** WSL's systemd support is unreliable. Many WSL2 installations don't have systemd enabled, and even when enabled, services may not survive WSL restarts or Windows idle shutdowns.

**Solution:** Use foreground mode instead of the systemd service:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Option 1: Direct foreground (simplest)
hermes gateway run

# Option 2: Persistent via tmux (survives terminal close)
tmux new -s hermes &#39;hermes gateway run&#39;
# Reattach later: tmux attach -t hermes

# Option 3: Background via nohup
nohup hermes gateway run &gt; ~/.hermes/logs/gateway.log 2&gt;&amp;1 &amp;</code></pre>
</figure>

If you want to try systemd anyway, make sure it's enabled:

1.  Open `/etc/wsl.conf` (create it if it doesn't exist)
2.  Add:
    <figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
    <div class="empty:hidden absolute top-3 right-2 z-2 backdrop-blur-lg rounded-lg text-fd-muted-foreground">
    <span class="sr-only">Copy Text</span>
    </div>
    <div class="text-[0.8125rem] py-3.5 overflow-auto max-h-[600px] fd-scroll-container focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-fd-ring" role="region" tabindex="0" style="--padding-right:calc(var(--spacing) * 8)">
    <pre class="min-w-full w-max *:flex *:flex-col"><code>[boot]
    systemd=true</code></pre>
    </div>
    </figure>
3.  From PowerShell: `wsl --shutdown`
4.  Reopen your WSL terminal
5.  Verify: `systemctl is-system-running` should say "running" or "degraded"


Auto-start on Windows boot


For reliable auto-start, use Windows Task Scheduler to launch WSL + the gateway on login:

1.  Create a task that runs `wsl -d Ubuntu -- bash -lc 'hermes gateway run'`
2.  Set it to trigger on user logon


#### <a href="#macos-nodejs--ffmpeg--other-tools-not-found-by-gateway" data-card="">macOS: Node.js / ffmpeg / other tools not found by gateway</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** launchd services inherit a minimal PATH (`/usr/bin:/bin:/usr/sbin:/sbin`) that doesn't include Homebrew, nvm, cargo, or other user-installed tool directories. This commonly breaks the WhatsApp bridge (`node not found`) or voice transcription (`ffmpeg not found`).

**Solution:** The gateway captures your shell PATH when you run `hermes gateway install`. If you installed tools after setting up the gateway, re-run the install to capture the updated PATH:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes gateway install    # Re-snapshots your current PATH
hermes gateway start      # Detects the updated plist and reloads</code></pre>
</figure>

You can verify the plist has the correct PATH:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/usr/libexec/PlistBuddy -c &quot;Print :EnvironmentVariables:PATH&quot; \
  ~/Library/LaunchAgents/ai.hermes.gateway.plist</code></pre>
</figure>

------------------------------------------------------------------------

### <a href="#performance-issues" data-card="">Performance Issues</a><span class="sr-only">Copy Anchor Link</span>

#### <a href="#slow-responses" data-card="">Slow responses</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** Large model, distant API server, or heavy system prompt with many tools.

**Solution:**

- Try a faster/smaller model: `hermes chat --model openrouter/meta-llama/llama-3.1-8b-instruct`
- Reduce active toolsets: `hermes chat -t "terminal"`
- Check your network latency to the provider
- For local models, ensure you have enough GPU VRAM

#### <a href="#high-token-usage" data-card="">High token usage</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** Long conversations, verbose system prompts, or many tool calls accumulating context.

**Solution:**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># See exactly what the fixed prompt costs — breakdown by block
# (system prompt, skills index, memory, tool schemas). Runs offline.
hermes prompt-size

# Compress the conversation to reduce tokens
/compress

# Check session token usage
/usage</code></pre>
</figure>

If the baseline looks high before you've typed anything, that's the fixed prompt budget — the system prompt plus tool schemas sent on every call. Run [`hermes prompt-size`](/docs/reference/cli-commands#hermes-prompt-size) to measure it, then trim: disable toolsets you don't use (`hermes tools`) and uninstall or disable skills you don't need (`hermes skills`).


Use `/compress` regularly during long sessions. It summarizes the conversation history and reduces token usage significantly while preserving context.


#### <a href="#session-getting-too-long" data-card="">Session getting too long</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** Extended conversations accumulate messages and tool outputs, approaching context limits.

**Solution:**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Compress current session (preserves key context)
/compress

# Start a new session with a reference to the old one
hermes chat

# Resume a specific session later if needed
hermes chat --continue</code></pre>
</figure>

------------------------------------------------------------------------

### <a href="#mcp-issues" data-card="">MCP Issues</a><span class="sr-only">Copy Anchor Link</span>

#### <a href="#mcp-server-not-connecting" data-card="">MCP server not connecting</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** Server binary not found, wrong command path, or missing runtime.

**Solution:**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Ensure MCP dependencies are installed (already included in standard install)
cd ~/.hermes/hermes-agent &amp;&amp; python -c &quot;import pm; pm.sync_venv([&#39;mcp&#39;], explicit=True)&quot;

# For npm-based servers, ensure Node.js is available
node --version
npx --version

# Test the server manually
npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir</code></pre>
</figure>

Verify your `~/.hermes/config.yaml` MCP configuration:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  filesystem:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-filesystem&quot;, &quot;/home/user/docs&quot;]</code></pre>
</figure>

#### <a href="#tools-not-showing-up-from-mcp-server" data-card="">Tools not showing up from MCP server</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** Server started but tool discovery failed, tools were filtered out by config, or the server does not support the MCP capability you expected.

**Solution:**

- Check gateway/agent logs for MCP connection errors
- Ensure the server responds to the `tools/list` RPC method
- Review any `tools.include`, `tools.exclude`, `tools.resources`, `tools.prompts`, or `enabled` settings under that server
- Remember that resource/prompt utility tools are only registered when the session actually supports those capabilities
- Use `/reload mcp` after changing config

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Verify MCP servers are configured
hermes config show | grep -A 12 mcp_servers

# Restart Hermes or reload MCP after config changes
hermes chat</code></pre>
</figure>

See also:

- [MCP (Model Context Protocol)](/docs/user-guide/features/mcp)
- [Use MCP with Hermes](/docs/guides/use-mcp-with-hermes)
- [MCP Config Reference](/docs/reference/mcp-config-reference)

#### <a href="#mcp-timeout-errors" data-card="">MCP timeout errors</a><span class="sr-only">Copy Anchor Link</span>

**Cause:** The MCP server is taking too long to respond, or it crashed during execution.

**Solution:**

- Increase the timeout in your MCP server config if supported
- Check if the MCP server process is still running
- For remote HTTP MCP servers, check network connectivity


If an MCP server crashes mid-request, Hermes will report a timeout. Check the server's own logs (not just Hermes logs) to diagnose the root cause.


------------------------------------------------------------------------

## <a href="#profiles" data-card="">Agents</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#how-do-profiles-differ-from-just-setting-hermes_home" data-card="">How do agents differ from just setting HERMES_HOME?</a><span class="sr-only">Copy Anchor Link</span>

Agents are a managed layer on top of `HERMES_HOME`. You *could* manually set `HERMES_HOME=/some/path` before every command, but agents handle all the plumbing for you: creating the directory structure, generating shell aliases (`hermes-work`), tracking the active agent in `~/.hermes/active_profile`, and syncing skill updates across all agents automatically. They also integrate with tab completion so you don't have to remember paths.

### <a href="#can-two-profiles-share-the-same-bot-token" data-card="">Can two agents share the same bot token?</a><span class="sr-only">Copy Anchor Link</span>

No. Each messaging platform (Telegram, Discord, etc.) requires exclusive access to a bot token. If two agents try to use the same token simultaneously, the second gateway will fail to connect. Create a separate bot per agent — for Telegram, talk to <a href="https://t.me/BotFather" target="_blank" rel="noreferrer noopener">@BotFather</a> to make additional bots.

### <a href="#do-profiles-share-memory-or-sessions" data-card="">Do agents share memory or sessions?</a><span class="sr-only">Copy Anchor Link</span>

No. Each agent has its own memory store, session database, and skills directory. They are completely isolated. If you want to start a new agent with existing memories and sessions, use `hermes profile create newname --clone-all` to copy everything from the current agent, or add `--clone-from <profile>` to copy from a specific source agent.

This isolation is also the reason to never run two agent processes against the *same* agent or Hermes home: both write memory automatically and each loads the other's writes at session start, so their stored state degrades with every session. One running process per agent; for genuinely shared memory across agents, use an [external memory provider](/docs/user-guide/features/memory-providers).

### <a href="#what-happens-when-i-run-hermes-update" data-card="">What happens when I run <code>hermes update</code>?</a><span class="sr-only">Copy Anchor Link</span>

`hermes update` pulls the latest code and reinstalls dependencies **once** (not per-agent). It then syncs updated skills to all agents automatically. You only need to run `hermes update` once — it covers every agent on the machine.

### <a href="#how-many-profiles-can-i-run" data-card="">How many agents can I run?</a><span class="sr-only">Copy Anchor Link</span>

There is no hard limit. Each agent is a directory under `~/.hermes/profiles/` that carries at least one identity file (`config.yaml`, `.env`, `SOUL.md`, `profile.yaml`, `auth.json` or `state.db`); a bare directory without one (a leftover from a log rotation or cron tick) is not an agent — it is not listed or served, `-p <name>` reports it as missing, and `hermes profile create <name>` refuses to overwrite it until you move or remove it. The practical limit depends on your disk space and how many concurrent gateways your system can handle (each gateway is a lightweight Python process). Running dozens of agents is fine; each idle agent uses no resources.

------------------------------------------------------------------------

## <a href="#workflows--patterns" data-card="">Workflows &amp; Patterns</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#using-different-models-for-different-tasks-multi-model-workflows" data-card="">Using different models for different tasks (multi-model workflows)</a><span class="sr-only">Copy Anchor Link</span>

**Scenario:** You use GPT-5.4 as your daily driver, but Gemini or Grok writes better social media content. Manually switching models every time is tedious.

**Solution: Delegation config.** Hermes can route subagents to a different model automatically. Set this in `~/.hermes/config.yaml`:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>delegation:
  model: &quot;google/gemini-3-flash-preview&quot;   # subagents use this model
  provider: &quot;openrouter&quot;                    # provider for subagents</code></pre>
</figure>

Now when you tell Hermes "write me a Twitter thread about X" and it spawns a `delegate_task` subagent, that subagent runs on Gemini instead of your main model. Your primary conversation stays on GPT-5.4.

You can also be explicit in your prompt: *"Delegate a task to write social media posts about our product launch. Use your subagent for the actual writing."* The agent will use `delegate_task`, which automatically picks up the delegation config.

For one-off model switches without delegation, use `/model` in the CLI:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/model google/gemini-3-flash-preview    # switch for this session
# ... write your content ...
/model openai/gpt-5.4                   # switch back</code></pre>
</figure>


Each `/model` switch resets the prompt cache — the cache key includes the model, so the first message after every switch re-reads the whole conversation at full input price. On long sessions, prefer delegation (subagents get their own fresh context) or a new session over repeated back-and-forth switching.


See [Subagent Delegation](/docs/user-guide/features/delegation) for more on how delegation works.

### <a href="#running-multiple-agents-on-one-whatsapp-number-per-chat-binding" data-card="">Running multiple agents on one WhatsApp number (per-chat binding)</a><span class="sr-only">Copy Anchor Link</span>

**Scenario:** In OpenClaw, you had multiple independent agents bound to specific WhatsApp chats — one for a family shopping list group, another for your private chat. Can Hermes do this?

**Current limitation:** Hermes agents each require their own WhatsApp number/session. You cannot bind multiple agents to different chats on the same WhatsApp number — the WhatsApp bridge (Baileys) uses one authenticated session per number.

**Workarounds:**

1.  **Use a single agent with personality switching.** Create different `AGENTS.md` context files or use the `/personality` command to change behavior per chat. The agent sees which chat it's in and can adapt.

2.  **Use cron jobs for specialized tasks.** For a shopping list tracker, set up a cron job that monitors a specific chat and manages the list — no separate agent needed.

3.  **Use separate numbers.** If you need truly independent agents, pair each agent with its own WhatsApp number. Virtual numbers from services like Google Voice work for this.

4.  **Use Telegram or Discord instead.** These platforms support per-chat binding more naturally — each Telegram group or Discord channel gets its own session, and you can run multiple bot tokens (one per agent) on the same account.

See [Agents](/docs/user-guide/profiles) and [WhatsApp setup](/docs/user-guide/messaging/whatsapp) for more details.

### <a href="#controlling-what-shows-up-in-telegram-hiding-logs-and-reasoning" data-card="">Controlling what shows up in Telegram (hiding logs and reasoning)</a><span class="sr-only">Copy Anchor Link</span>

**Scenario:** You see gateway exec logs, Hermes reasoning, and tool call details in Telegram instead of just the final output.

**Solution:** The `display.tool_progress` setting in `config.yaml` controls how much tool activity is shown:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>display:
  tool_progress: &quot;off&quot;   # options: off, new, all, verbose</code></pre>
</figure>

- **`off`** — Only the final response. No tool calls, no reasoning, no logs.
- **`new`** — Shows new tool calls as they happen (brief one-liners).
- **`all`** — Shows all tool activity including results.
- **`verbose`** — Full detail including tool arguments and outputs.

For messaging platforms, `off` or `new` is usually what you want. After editing `config.yaml`, restart the gateway for changes to take effect.

You can also toggle this per-session with the `/verbose` command (if enabled):

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>display:
  tool_progress_command: true   # enables /verbose in the gateway</code></pre>
</figure>

### <a href="#managing-skills-on-telegram-slash-command-limit" data-card="">Managing skills on Telegram (slash command limit)</a><span class="sr-only">Copy Anchor Link</span>

**Scenario:** Telegram has a 100 slash command limit, and your skills are pushing past it. You want to disable skills you don't need on Telegram, but `hermes skills config` settings don't seem to take effect.

**Solution:** Use `hermes skills config` to disable skills per-platform. This writes to `config.yaml`:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>skills:
  disabled: []                    # globally disabled skills
  platform_disabled:
    telegram: [skill-a, skill-b]  # disabled only on telegram</code></pre>
</figure>

After changing this, **restart the gateway** (`hermes gateway restart` or kill and relaunch). The Telegram bot command menu rebuilds on startup.


Skills with very long descriptions are truncated to 40 characters in the Telegram menu to stay within payload size limits. If skills aren't appearing, it may be a total payload size issue rather than the 100 command count limit — disabling unused skills helps with both.


### <a href="#shared-thread-sessions-multiple-users-one-conversation" data-card="">Shared thread sessions (multiple users, one conversation)</a><span class="sr-only">Copy Anchor Link</span>

**Scenario:** You have a Telegram or Discord thread where multiple people mention the bot. You want all mentions in that thread to be part of one shared conversation, not separate per-user sessions.

**Current behavior:** Hermes creates sessions keyed by user ID on most platforms, so each person gets their own conversation context. This is by design for privacy and context isolation.

**Workarounds:**

1.  **Use Slack.** Slack sessions are keyed by thread, not by user. Multiple users in the same thread share one conversation — exactly the behavior you're describing. This is the most natural fit.

2.  **Use a group chat with a single user.** If one person is the designated "operator" who relays questions, the session stays unified. Others can read along.

3.  **Use a Discord channel.** Discord sessions are keyed by channel, so all users in the same channel share context. Use a dedicated channel for the shared conversation.

### <a href="#exporting-hermes-to-another-machine" data-card="">Exporting Hermes to another machine</a><span class="sr-only">Copy Anchor Link</span>

**Scenario:** You've built up skills, cron jobs, and memories on one machine and want to move everything to a new dedicated Linux box.

**Solution:**

1.  Install Hermes Agent on the new machine:

    <figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
    <div class="empty:hidden absolute top-3 right-2 z-2 backdrop-blur-lg rounded-lg text-fd-muted-foreground">
    <span class="sr-only">Copy Text</span>
    </div>
    <div class="text-[0.8125rem] py-3.5 overflow-auto max-h-[600px] fd-scroll-container focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-fd-ring" role="region" tabindex="0" style="--padding-right:calc(var(--spacing) * 8)">
    <pre class="min-w-full w-max *:flex *:flex-col"><code>curl -fsSL https://hermesagent.com/install.sh | bash</code></pre>
    </div>
    </figure>

2.  On the **source machine**, create a full backup:

    <figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
    <div class="empty:hidden absolute top-3 right-2 z-2 backdrop-blur-lg rounded-lg text-fd-muted-foreground">
    <span class="sr-only">Copy Text</span>
    </div>
    <div class="text-[0.8125rem] py-3.5 overflow-auto max-h-[600px] fd-scroll-container focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-fd-ring" role="region" tabindex="0" style="--padding-right:calc(var(--spacing) * 8)">
    <pre class="min-w-full w-max *:flex *:flex-col"><code>hermes backup</code></pre>
    </div>
    </figure>

    This saves a zip archive at `~/hermes-backup-<timestamp>.zip`. The full backup covers configuration, credentials, memories, skills, sessions, and agents under the Hermes data root. It is not an application or runtime image.

3.  Copy the zip to the new machine and import it:

    <figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
    <div class="empty:hidden absolute top-3 right-2 z-2 backdrop-blur-lg rounded-lg text-fd-muted-foreground">
    <span class="sr-only">Copy Text</span>
    </div>
    <div class="text-[0.8125rem] py-3.5 overflow-auto max-h-[600px] fd-scroll-container focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-fd-ring" role="region" tabindex="0" style="--padding-right:calc(var(--spacing) * 8)">
    <pre class="min-w-full w-max *:flex *:flex-col"><code># On the source machine
    scp ~/hermes-backup-&lt;timestamp&gt;.zip newmachine:~/

    # On the new machine
    hermes import ~/hermes-backup-&lt;timestamp&gt;.zip</code></pre>
    </div>
    </figure>

4.  On the new machine, run `hermes setup` to verify API keys and provider config are working.

### <a href="#moving-a-single-profile-to-another-machine" data-card="">Moving a single agent to another machine</a><span class="sr-only">Copy Anchor Link</span>

**Scenario:** You want to move or share one specific agent — not your full installation.

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># On the source machine
hermes profile export work -o ./work-backup.tar.gz

# Copy the file to the target machine, then:
hermes profile import ./work-backup.tar.gz work</code></pre>
</figure>

The imported agent will have all config, memories, sessions, and skills from the export. You may need to update paths or re-authenticate with providers if the new machine has a different setup.

### <a href="#hermes-backup-vs-hermes-profile-export" data-card=""><code>hermes backup</code> vs <code>hermes profile export</code></a><span class="sr-only">Copy Anchor Link</span>


| Feature | `hermes backup` | `hermes profile export` |
|:---|:---|:---|
| **Use Case** | **Full machine migration** | **Porting/sharing a specific agent** |
| **Scope** | Hermes data root, with the exclusions listed below | Single agent directory |
| **Includes** | All agents, global config, API keys, sessions | Single agent: SOUL.md, memories, sessions, skills |
| **Credentials** | **Included** (`.env` and `auth.json`) | **Excluded** (stripped for safe sharing) |
| **Format** | `.zip` | `.tar.gz` |


The full backup excludes:

- The source checkout, dependency environments, and downloaded tools, models, and runtimes.
- Build caches, checkpoints, previous backups, and quick snapshots.
- Browser profiles, including copies of real-browser credentials.
- Bytecode, SQLite sidecars, `gateway.pid`, `cron.pid`, and `.backup.lock`.

`hermes backup --quick` saves selected state files instead of a full archive. It is not a replacement for the full backup before a machine migration.

Full backups report files that fail to copy. An archive can therefore exist with missing data. Review the skipped-file report before you remove the source installation. Restored package declarations let PM download dependencies again. Bytecode and SQLite sidecars regenerate locally. The exclusions do not remove `.env` or `auth.json` from the full backup.

**Manual fallback (rsync):** If you prefer to copy files directly, exclude the code repo:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>rsync -av --exclude=&#39;hermes-agent&#39; ~/.hermes/ newmachine:~/.hermes/</code></pre>
</figure>


`hermes backup` produces a consistent snapshot even while Hermes is actively running. The restored archive excludes machine-local runtime files like `gateway.pid` and `cron.pid`.


### <a href="#permission-denied-when-reloading-shell-after-install" data-card="">Permission denied when reloading shell after install</a><span class="sr-only">Copy Anchor Link</span>

**Scenario:** After running the Hermes installer, `source ~/.zshrc` gives a permission denied error.

**Cause:** This usually happens when `~/.zshrc` (or `~/.bashrc`) has incorrect file permissions, or when the installer couldn't write to it cleanly. It's not a Hermes-specific issue — it's a shell config permissions problem.

**Solution:**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Check permissions
ls -la ~/.zshrc

# Fix if needed (should be -rw-r--r-- or 644)
chmod 644 ~/.zshrc

# Then reload
source ~/.zshrc

# Or just open a new terminal window — it picks up PATH changes automatically</code></pre>
</figure>

If the installer added the PATH line but permissions are wrong, you can add it manually:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>echo &#39;export PATH=&quot;$HOME/.local/bin:$PATH&quot;&#39; &gt;&gt; ~/.zshrc</code></pre>
</figure>

### <a href="#error-400-on-first-agent-run" data-card="">Error 400 on first agent run</a><span class="sr-only">Copy Anchor Link</span>

**Scenario:** Setup completes fine, but the first chat attempt fails with HTTP 400.

**Cause:** Usually a model name mismatch — the configured model doesn't exist on your provider, or the API key doesn't have access to it.

**Solution:**

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Check what model and provider are configured
hermes config show | head -20

# Re-run model selection
hermes model

# Or test with a known-good model
hermes chat -q &quot;hello&quot; --model anthropic/claude-opus-4.7</code></pre>
</figure>

If using OpenRouter, make sure your API key has credits. A 400 from OpenRouter often means the model requires a paid plan or the model ID has a typo.

------------------------------------------------------------------------

## <a href="#still-stuck" data-card="">Still Stuck?</a><span class="sr-only">Copy Anchor Link</span>

If your issue isn't covered here:

1.  **Search existing issues:** <a href="https://github.com/NousResearch/hermes-agent/issues" target="_blank" rel="noreferrer noopener">GitHub Issues</a>
2.  **Ask the community:** <a href="https://discord.gg/nousresearch" target="_blank" rel="noreferrer noopener">Nous Research Discord</a>
3.  **File a bug report:** Include your OS, Python version (`python3 --version`), Hermes version (`hermes --version`), and the full error message


<a href="https://github.com/NousResearch/hermes-agent/edit/main/apps/docs/content/en/reference/faq.md" class="inline-flex items-center justify-center rounded-md p-2 font-medium transition-colors duration-100 disabled:pointer-events-none disabled:opacity-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-fd-ring border bg-fd-secondary text-fd-secondary-foreground hover:bg-fd-accent hover:text-fd-accent-foreground px-2 py-1.5 text-xs gap-1.5 not-prose" target="_blank" rel="noreferrer noopener">Edit on GitHub</a>


