> Source: https://hermes-agent.nousresearch.com/docs/guides/run-hermes-with-nous-portal/



# <a href="#run-hermes-agent-with-nous-portal" data-card="">Run Hermes Agent with Nous Portal</a><span class="sr-only">Copy Anchor Link</span>

This guide walks you through running Hermes Agent on a <a href="https://portal.nousresearch.com" target="_blank" rel="noreferrer noopener">Nous Portal</a> subscription end to end — from signing up to verifying that every tool routes correctly. If you just want the overview of what the Portal is and what's in the subscription, see the [Nous Portal integration page](/docs/integrations/nous-portal). This page is the task script.

## <a href="#prerequisites" data-card="">Prerequisites</a><span class="sr-only">Copy Anchor Link</span>

- Hermes Agent installed ([Quickstart](/docs/getting-started/quickstart))
- A web browser on the machine you're setting up (or SSH port forwarding — see [OAuth over SSH](/docs/guides/oauth-over-ssh))
- About 5 minutes

You do **not** need: an OpenAI key, an Anthropic key, a web search account, a FAL account, a Browser Use account, or any other per-vendor credential. That's the whole point.

## <a href="#1-get-a-subscription" data-card="">1. Get a subscription</a><span class="sr-only">Copy Anchor Link</span>

Open <a href="https://portal.nousresearch.com/manage-subscription" target="_blank" rel="noreferrer noopener">portal.nousresearch.com/manage-subscription</a>, sign up, and pick a plan.

Already subscribed? Skip to step 2.

## <a href="#2-run-the-one-shot-setup" data-card="">2. Run the one-shot setup</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes setup --portal</code></pre>
</figure>

This single command does five things:

1.  Opens your browser to portal.nousresearch.com for OAuth login
2.  Stores the refresh token at `~/.hermes/auth.json`
3.  Sets `model.provider: nous` in `~/.hermes/config.yaml`
4.  Picks a default agentic model (`anthropic/claude-sonnet-4.6` or similar)
5.  Turns on the Tool Gateway for web search, image generation, TTS, and browser automation

When it finishes, you're back at your terminal ready to chat.

### <a href="#what-if-im-sshd-into-a-server" data-card="">What if I'm SSH'd into a server?</a><span class="sr-only">Copy Anchor Link</span>

OAuth needs a browser, but the loopback callback runs on the machine where Hermes is running. Two options:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Option A: SSH port forwarding (preferred)
ssh -N -L 8642:127.0.0.1:8642 user@remote-host    # in a local terminal
hermes setup --portal                              # on the remote, open the printed URL in your local browser

# Option B: device-code login (works from Cloud Shell, Codespaces, EC2 Instance Connect)
hermes auth add nous --type oauth
# Then re-run `hermes setup --portal` to wire the provider + gateway</code></pre>
</figure>

See [OAuth over SSH / Remote Hosts](/docs/guides/oauth-over-ssh) for the full walkthrough including ProxyJump chains, mosh/tmux, and ControlMaster gotchas.

## <a href="#3-verify-it-worked" data-card="">3. Verify it worked</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes portal info</code></pre>
</figure>

You should see:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>  Nous Portal
  ───────────
  Auth:    ✓ logged in
  Portal:  https://portal.nousresearch.com
  Model:   ✓ using Nous as inference provider

  Tool Gateway
  ────────────
  Web search &amp; extract  via Nous Portal
  Image generation      via Nous Portal
  Text-to-speech        via Nous Portal
  Browser automation    via Nous Portal</code></pre>
</figure>

If any line shows something other than "via Nous Portal" or the auth line says "not logged in", jump to [Troubleshooting](#troubleshooting) below.

## <a href="#4-run-your-first-conversation" data-card="">4. Run your first conversation</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes chat</code></pre>
</figure>

Try something that exercises both the model and the Tool Gateway:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Hey, search the web for &quot;Hermes Agent release notes&quot; and summarize the top 3 hits.</code></pre>
</figure>

You should see Hermes call `web_search` (through the gateway) and respond with a summary. If the search runs and the response makes sense, you're done — the Portal is wired up end to end.

## <a href="#5-pick-the-model-you-actually-want" data-card="">5. Pick the model you actually want</a><span class="sr-only">Copy Anchor Link</span>

`hermes setup --portal` lets you pick a model during setup, but the whole point of the subscription is access to the full catalog — switch any time with `/model` mid-session:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/model anthropic/claude-sonnet-4.6     # best general-purpose agentic
/model openai/gpt-5.4                  # strong reasoning + tool calling
/model google/gemini-3.8-flash         # huge context window
/model deepseek/deepseek-v3.2          # cost-effective coder
/model anthropic/claude-opus-4.6       # heavyweight for hard problems</code></pre>
</figure>

Or pop the picker to browse:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/model</code></pre>
</figure>

Pick a different default permanently:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># in your terminal, outside any session
hermes config set model.default anthropic/claude-sonnet-4.6</code></pre>
</figure>

### <a href="#dont-pick-hermes-4-for-agent-work" data-card="">Don't pick Hermes-4 for agent work</a><span class="sr-only">Copy Anchor Link</span>

Hermes-4-70B and Hermes-4-405B are available on the Portal at deep discounts, but they're **chat/reasoning models**, not tool-call-tuned. They will struggle with multi-step agent loops. Use them for conversation/research work through the [subscription proxy](/docs/user-guide/features/subscription-proxy) from non-agent tools. For Hermes Agent itself, stick to the frontier agentic models above.

The Portal's own <a href="https://portal.nousresearch.com/info" target="_blank" rel="noreferrer noopener">info page</a> carries this warning too — it's the official Nous guidance, not just a Hermes-side opinion.

## <a href="#6-optional-customize-tool-gateway-routing" data-card="">6. (Optional) Customize Tool Gateway routing</a><span class="sr-only">Copy Anchor Link</span>

The gateway is opt-in per tool, not all-or-nothing. If you already have a Browserbase account and want to keep using it while routing web search and image generation through Nous, that's supported:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes tools
# → Web search       → &quot;Nous Subscription&quot;     (recommended)
# → Image generation → &quot;Nous Subscription&quot;     (recommended)
# → Browser          → &quot;Browserbase&quot;           (your existing key)
# → TTS              → &quot;Nous Subscription&quot;     (recommended)</code></pre>
</figure>

These rows appear in `hermes tools` even before you've logged into Nous Portal — if you pick "Nous Subscription" without an active session, Hermes runs the Portal login inline (without changing your inference provider or your other tools).

Verify your mix with:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes portal tools</code></pre>
</figure>

You'll see per-tool routing — `via Nous Portal` for the ones routed through the subscription, and the partner name (`browserbase`, `firecrawl`, etc.) for the ones using your own keys.

## <a href="#7-optional-enable-voice-mode" data-card="">7. (Optional) Enable voice mode</a><span class="sr-only">Copy Anchor Link</span>

Because the Tool Gateway includes OpenAI TTS, [voice mode](/docs/user-guide/features/voice-mode) works without a separate OpenAI key:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes setup tts
# → pick &quot;Nous Subscription&quot; for TTS
# → pick a speech-to-text backend (local faster-whisper is free, no setup)</code></pre>
</figure>

Then in any messaging-platform session (Telegram, Discord, Signal, etc.), send a voice message and Hermes will transcribe it, respond, and reply with synthesized voice — all on your Portal subscription.

## <a href="#8-optional-cron--always-on-workflows" data-card="">8. (Optional) Cron + always-on workflows</a><span class="sr-only">Copy Anchor Link</span>

The Portal subscription works for [cron jobs](/docs/user-guide/features/cron) and [batch processing](/docs/user-guide/features/batch-processing) the same way it works for interactive chat — the OAuth refresh token is reused automatically. No additional setup; just schedule cron jobs and they'll bill against your subscription.

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes cron create &quot;0 9 * * *&quot; \
  &quot;Search the web for top AI news and summarize the 5 most important stories&quot; \
  --name &quot;Daily AI news&quot;</code></pre>
</figure>

The cron job runs unattended, calls the model + web search + summarization all through your Portal subscription.

## <a href="#profiles-and-multi-user-setups" data-card="">Agents and multi-user setups</a><span class="sr-only">Copy Anchor Link</span>

If you use [Hermes agents](/docs/user-guide/profiles) (e.g. a separate config per project), each agent is an independent credential island: an agent that has never signed in to the Portal fails closed instead of adopting another agent's session. Sign in once per agent with `hermes -p <name> portal` — when a shared Portal session already exists on the machine it offers to import it without a browser round-trip, and from then on the shared token store keeps that agent's token current. See [Agent setup](/docs/integrations/nous-portal#profile-setup).

For team setups where multiple humans share a machine, each human has their own Portal account → each home directory holds its own `~/.hermes/auth.json` → no token sharing across users. This is the right boundary.

## <a href="#troubleshooting" data-card="">Troubleshooting</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#hermes-portal-info-shows-not-logged-in-after-hermes-setup---portal" data-card=""><code>hermes portal info</code> shows "not logged in" after <code>hermes setup --portal</code></a><span class="sr-only">Copy Anchor Link</span>

The OAuth flow didn't complete. Re-run it:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes portal</code></pre>
</figure>

If your browser doesn't open or the callback fails, you're likely on a remote/headless host — see [OAuth over SSH](/docs/guides/oauth-over-ssh) for the port-forwarding workarounds.

### <a href="#model-currently-openrouter-or-some-other-provider-instead-of-using-nous-as-inference-provider" data-card="">"Model: currently openrouter" (or some other provider) instead of "using Nous as inference provider"</a><span class="sr-only">Copy Anchor Link</span>

Your local config drifted. The OAuth worked but `model.provider` is still pointing at a different provider. Fix:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes config set model.provider nous</code></pre>
</figure>

Or interactively:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes model
# pick Nous Portal</code></pre>
</figure>

Re-verify with `hermes portal info`.

### <a href="#tool-gateway-tools-showing-partner-names-instead-of-via-nous-portal" data-card="">Tool Gateway tools showing partner names instead of "via Nous Portal"</a><span class="sr-only">Copy Anchor Link</span>

Per-tool config is overriding the gateway. Run:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes tools
# pick &quot;Nous Subscription&quot; for any tool you want gateway-routed</code></pre>
</figure>

Some users intentionally mix — e.g. routing web through Nous but using their own Browserbase key for browser. If that's intentional, leave it alone. If not, this command fixes it.

### <a href="#re-authentication-required-mid-session" data-card="">"Re-authentication required" mid-session</a><span class="sr-only">Copy Anchor Link</span>

Your Portal refresh token was invalidated (password change, manual revoke, session expiry). The token is now quarantined locally so Hermes doesn't replay it endlessly. Just log in again:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes auth add nous</code></pre>
</figure>

The quarantine clears automatically on successful re-login.

### <a href="#model-i-want-isnt-in-the-model-picker" data-card="">Model I want isn't in the <code>/model</code> picker</a><span class="sr-only">Copy Anchor Link</span>

The Portal catalog draws on OpenRouter's model list (300+) plus models served through proprietary or secondary providers. If a model is missing, try typing the OpenRouter-style slug directly:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/model anthropic/claude-opus-4.6
/model openai/o1-2025-12-17</code></pre>
</figure>

If a model is genuinely unavailable, <a href="https://github.com/NousResearch/hermes-agent/issues" target="_blank" rel="noreferrer noopener">open an issue</a> — most gaps are routing config we can update.

### <a href="#billing-not-appearing-on-my-portal-account" data-card="">Billing not appearing on my Portal account</a><span class="sr-only">Copy Anchor Link</span>

`hermes portal info` will tell you whether you're actually routing through the Portal or some other provider. Common causes:

- `model.provider` set to `openrouter`/`anthropic`/etc. instead of `nous`
- An OAuth refresh failure that fell back to a different configured provider
- Multiple Hermes agents where you're using the wrong one (check `hermes profile list`)

### <a href="#want-to-revoke-and-start-clean" data-card="">Want to revoke and start clean</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes auth logout nous       # wipes the local refresh token
# Then re-run setup or remove the subscription from the Portal web UI</code></pre>
</figure>

## <a href="#what-this-gets-you-in-plain-numbers" data-card="">What this gets you, in plain numbers</a><span class="sr-only">Copy Anchor Link</span>


| Without Portal | With Portal |
|----|----|
| 1× OpenRouter / Anthropic / OpenAI key in `.env` | 1× OAuth refresh token, no `.env` keys |
| 1× web search key | Web routed through gateway |
| 1× FAL key for image gen | Image gen routed through gateway |
| 1× Browser Use / Browserbase key for browser | Browser routed through gateway |
| 1× OpenAI key for TTS / voice mode | TTS routed through gateway |
| 5 separate dashboards, top-ups, invoices | 1 subscription, 1 invoice |
| Cross-machine: replicate all 5 keys | Cross-machine: re-OAuth once |


That's the deal. If you're using more than two of those backends anyway, the subscription pays for itself.

## <a href="#see-also" data-card="">See also</a><span class="sr-only">Copy Anchor Link</span>

- **[Nous Portal integration page](/docs/integrations/nous-portal)** — Overview of what's in the subscription
- **[Tool Gateway](/docs/user-guide/features/tool-gateway)** — Full details on every gateway-routed tool
- **[Subscription proxy](/docs/user-guide/features/subscription-proxy)** — Use your Portal subscription from non-Hermes tools
- **[Voice mode](/docs/user-guide/features/voice-mode)** — Set up voice conversations on the Portal subscription
- **[OAuth over SSH](/docs/guides/oauth-over-ssh)** — Remote / headless login patterns
- **[Agents](/docs/user-guide/profiles)** — Share one Portal login across multiple Hermes configurations


<a href="https://github.com/NousResearch/hermes-agent/edit/main/apps/docs/content/en/guides/run-hermes-with-nous-portal.md" class="text-sm text-fd-muted-foreground hover:text-fd-foreground" target="_blank" rel="noreferrer noopener">Edit this page on GitHub</a>


<a href="/docs/guides/run-nemotron-3-ultra-free" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full"></a>


Run Nemotron 3 Ultra free in Hermes Agent


Previous Page

<a href="/docs/guides/tips" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full text-end"></a>


Tips & Best Practices


Next Page


