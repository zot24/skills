> Source: https://hermes-agent.nousresearch.com/docs/guides/run-nemotron-3-ultra-free/



Copy Markdown

Open in AI


# <a href="#run-nemotron-3-ultra-in-hermes-agent" data-card="">Run Nemotron 3 Ultra in Hermes Agent</a><span class="sr-only">Copy Anchor Link</span>

**Nemotron 3 Ultra** is NVIDIA's open frontier model, and Hermes Agent supports it out of the box.


The Nous Portal free promotion has ended


Nemotron 3 Ultra was free on <a href="https://portal.nousresearch.com" target="_blank" rel="noreferrer noopener">Nous Portal</a> for a limited time (June 4–18, 2026). That offer is over, and the `:free` variant is not part of the Nous Portal model list. Use one of the routes below instead.


| Route | Provider | Model ID | Cost |
|----|----|----|----|
| OpenRouter | `openrouter` | `nvidia/nemotron-3-ultra-550b-a55b:free` | Free variant (OpenRouter's free-tier limits apply) |
| NVIDIA Build | `nvidia` | `nvidia/nemotron-3-ultra-550b-a55b` | NVIDIA Build API key; see NVIDIA's pricing and limits |


## <a href="#option-a--openrouter-free-variant" data-card="">Option A — OpenRouter (free variant)</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#1-install-hermes-agent" data-card="">1. Install Hermes Agent</a><span class="sr-only">Copy Anchor Link</span>

On macOS/Linux/WSL2/Android, run

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>curl -fsSL https://hermesagent.com/install.sh | bash</code></pre>
</figure>

On Windows, run

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>iex (irm https://hermesagent.com/install.ps1)</code></pre>
</figure>

Prefer to review first? Download <a href="https://hermesagent.com/install.sh" target="_blank" rel="noreferrer noopener"><code>install.sh</code></a>, inspect it, then run it. You can also use the [Desktop App](/docs/user-guide/desktop) and pick OpenRouter during its setup.

### <a href="#2-add-your-openrouter-key" data-card="">2. Add your OpenRouter key</a><span class="sr-only">Copy Anchor Link</span>

Create a key at <a href="https://openrouter.ai/keys" target="_blank" rel="noreferrer noopener">openrouter.ai/keys</a>, then run `hermes model`, choose **OpenRouter**, and paste the key when prompted. You can also add it to `~/.hermes/.env` yourself:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>OPENROUTER_API_KEY=sk-or-...</code></pre>
</figure>

### <a href="#3-select-the-free-variant" data-card="">3. Select the free variant</a><span class="sr-only">Copy Anchor Link</span>

In `hermes model`, pick:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>nvidia/nemotron-3-ultra-550b-a55b:free</code></pre>
</figure>

The `:free` suffix selects OpenRouter's no-cost variant; without it you use the paid listing.

### <a href="#4-start-chatting" data-card="">4. Start chatting</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes</code></pre>
</figure>

## <a href="#option-b--nvidia-build" data-card="">Option B — NVIDIA Build</a><span class="sr-only">Copy Anchor Link</span>

Create an API key at <a href="https://build.nvidia.com/settings/api-keys" target="_blank" rel="noreferrer noopener">build.nvidia.com/settings/api-keys</a> and add it to `~/.hermes/.env`:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>NVIDIA_API_KEY=nvapi-...</code></pre>
</figure>

Then run:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes chat --provider nvidia --model nvidia/nemotron-3-ultra-550b-a55b</code></pre>
</figure>

To make it your default, run `hermes model`, choose **NVIDIA NIM**, and select the model. See [NVIDIA NIM](/docs/integrations/providers#nvidia-nim) for local and on-premises NIM endpoints.

## <a href="#switching-to-it-later" data-card="">Switching to it later</a><span class="sr-only">Copy Anchor Link</span>

- **Desktop app:** open the model picker, search for **nemotron 3 ultra**, and select it under the provider you connected.
- **CLI / TUI:** inside a session, run `/model nvidia/nemotron-3-ultra-550b-a55b:free --provider openrouter` (or the NVIDIA Build ID with `--provider nvidia`), or run `/model` to open the picker.

## <a href="#troubleshooting" data-card="">Troubleshooting</a><span class="sr-only">Copy Anchor Link</span>

- **Don't see the model in the list?** Check that the matching key (`OPENROUTER_API_KEY` or `NVIDIA_API_KEY`) is set, then run `hermes model` again.
- **Being billed on OpenRouter?** Re-select the ID ending in `:free`.

## <a href="#see-also" data-card="">See also</a><span class="sr-only">Copy Anchor Link</span>

- **[AI Providers](/docs/integrations/providers)** — Every supported provider and its setup
- **[Run Hermes Agent with Nous Portal](/docs/guides/run-hermes-with-nous-portal)** — Portal models, Tool Gateway, and verification
- **[Quickstart](/docs/getting-started/quickstart)** — Install-to-chat in under 5 minutes


<a href="https://github.com/NousResearch/hermes-agent/edit/main/apps/docs/content/en/guides/run-nemotron-3-ultra-free.md" class="inline-flex items-center justify-center rounded-md p-2 font-medium transition-colors duration-100 disabled:pointer-events-none disabled:opacity-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-fd-ring border bg-fd-secondary text-fd-secondary-foreground hover:bg-fd-accent hover:text-fd-accent-foreground px-2 py-1.5 text-xs gap-1.5 not-prose" target="_blank" rel="noreferrer noopener">Edit on GitHub</a>


