> Source: https://hermes-agent.nousresearch.com/docs/guides/run-nemotron-3-ultra-free/



# <a href="#run-nemotron-3-ultra-free-in-hermes-agent" data-card="">Run Nemotron 3 Ultra free in Hermes Agent</a><span class="sr-only">Copy Anchor Link</span>

Nous Research has been inducted into the **Nemotron Coalition** of leading AI labs working with **NVIDIA** to advance open frontier foundation models. In honor of this, we've partnered with **Nebius** to provide **Nemotron 3 Ultra** free on <a href="https://portal.nousresearch.com" target="_blank" rel="noreferrer noopener">Nous Portal</a> for two weeks (**June 4th – June 18th**). Follow the instructions below to try the model in your Hermes Agent today.


Limited-time offer


The `nvidia/nemotron-3-ultra:free` tier is available from **June 4th to June 18th**. The `:free` tag is what keeps it on the no-cost plan — pick that exact variant.


Pick whichever install fits you. The **desktop app** is the easiest — no terminal required. If you live in a terminal, the **command-line** install is right below it.

## <a href="#option-a--desktop-app-recommended" data-card="">Option A — Desktop app (recommended)</a><span class="sr-only">Copy Anchor Link</span>

The simplest path: a one-click installer with a guided, point-and-click setup. No terminal needed.

### <a href="#1-download-and-install" data-card="">1. Download and install</a><span class="sr-only">Copy Anchor Link</span>

<a href="https://hermesagent.com/" target="_blank" rel="noreferrer noopener">Download the Hermes Desktop installer</a> for macOS or Windows, then open it. On first launch it finishes setting itself up (usually under a minute).

### <a href="#2-connect-nous-portal" data-card="">2. Connect Nous Portal</a><span class="sr-only">Copy Anchor Link</span>

When the app opens, you'll see a "Let's get you set up" screen. Click **Nous Portal** (marked **Recommended**). Your browser opens — create a <a href="https://portal.nousresearch.com" target="_blank" rel="noreferrer noopener">Nous Portal</a> account (or sign in), choose the **Free** plan, and authorize Hermes. The app connects automatically.

### <a href="#3-pick-the-free-nemotron-3-ultra-model" data-card="">3. Pick the free Nemotron 3 Ultra model</a><span class="sr-only">Copy Anchor Link</span>

After connecting, the app shows a **Default model** card. Click **Change**, search for **nemotron 3 ultra**, and select the variant tagged **Free tier**:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>nvidia/nemotron-3-ultra:free</code></pre>
</figure>

The `:free` tag is what keeps it on the no-cost tier — pick that variant.

### <a href="#4-start-chatting" data-card="">4. Start chatting</a><span class="sr-only">Copy Anchor Link</span>

Click **Start chatting**. That's it — you're talking to Nemotron 3 Ultra, free.

## <a href="#option-b--command-line" data-card="">Option B — Command line</a><span class="sr-only">Copy Anchor Link</span>

Prefer the terminal?

### <a href="#1-install-hermes-agent" data-card="">1. Install Hermes Agent</a><span class="sr-only">Copy Anchor Link</span>

On macOS/Linux/WSL2/Android, run

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>curl -fsSL https://hermesagent.com/install.sh | bash</code></pre>
</figure>

On Windows, run

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>iex (irm https://hermesagent.com/install.ps1)</code></pre>
</figure>

Prefer to review first? Download <a href="https://hermesagent.com/install.sh" target="_blank" rel="noreferrer noopener"><code>install.sh</code></a>, inspect it, then run it.

After it finishes, reload your shell:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>source ~/.bashrc   # or source ~/.zshrc</code></pre>
</figure>

### <a href="#2-run-setup" data-card="">2. Run setup</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes setup</code></pre>
</figure>

At **How do you want to power Hermes?**, select **Sign in to Nous Portal**. Hermes opens a browser tab and waits for you to finish the next steps.

### <a href="#3-create-a-nous-portal-account" data-card="">3. Create a Nous Portal account</a><span class="sr-only">Copy Anchor Link</span>

In the browser, create a <a href="https://portal.nousresearch.com" target="_blank" rel="noreferrer noopener">Nous Portal</a> account (or sign in) and choose the **Free** plan.

### <a href="#4-connect-your-account" data-card="">4. Connect your account</a><span class="sr-only">Copy Anchor Link</span>

When prompted to connect your account to Hermes Agent, click **Connect**. You'll see a confirmation once it's linked.

### <a href="#5-select-the-free-nemotron-3-ultra-model" data-card="">5. Select the free Nemotron 3 Ultra model</a><span class="sr-only">Copy Anchor Link</span>

Return to your terminal. From the model list, select:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>nvidia/nemotron-3-ultra:free</code></pre>
</figure>

The `:free` tag is what keeps it on the no-cost tier, so make sure you pick that variant.

### <a href="#6-start-chatting" data-card="">6. Start chatting</a><span class="sr-only">Copy Anchor Link</span>

Setup finishes with a short list of next steps. Then run:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes</code></pre>
</figure>

That's it — you're talking to Nemotron 3 Ultra, free.

## <a href="#switching-to-it-later" data-card="">Switching to it later</a><span class="sr-only">Copy Anchor Link</span>

Already set up with another model?

- **Desktop app:** open the model picker, search for **nemotron 3 ultra**, and select the **Free tier** variant.
- **CLI / TUI:** switch any time from inside a session with `/model nvidia/nemotron-3-ultra:free`, or run `/model` to open the picker and choose it from the list.

## <a href="#troubleshooting" data-card="">Troubleshooting</a><span class="sr-only">Copy Anchor Link</span>

- **Don't see the model in the list?** Make sure you finished the Nous Portal connection and that you're on the **Free** plan. In the CLI, `hermes portal info` confirms you're logged in and routing through Nous.
- **Picked the wrong variant?** Re-select `nvidia/nemotron-3-ultra:free` — the `:free` suffix is required to stay on the no-cost tier.
- **Browser didn't open / you're on a remote host (CLI)?** See [OAuth over SSH / Remote Hosts](/docs/guides/oauth-over-ssh) for port-forwarding workarounds.

## <a href="#see-also" data-card="">See also</a><span class="sr-only">Copy Anchor Link</span>

- **[Desktop App](/docs/user-guide/desktop)** — The native one-click app (macOS, Windows, Linux)
- **[Run Hermes Agent with Nous Portal](/docs/guides/run-hermes-with-nous-portal)** — Full Portal walkthrough: models, Tool Gateway, and verification
- **[Nous Portal integration](/docs/integrations/nous-portal)** — What's in the subscription
- **[Quickstart](/docs/getting-started/quickstart)** — Install-to-chat in under 5 minutes


<a href="https://github.com/NousResearch/hermes-agent/edit/main/apps/docs/content/en/guides/run-nemotron-3-ultra-free.md" class="text-sm text-fd-muted-foreground hover:text-fd-foreground" target="_blank" rel="noreferrer noopener">Edit this page on GitHub</a>


<a href="/docs/user-guide/features/credential-pools" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full"></a>


Credential Pools


Previous Page

<a href="/docs/guides/run-hermes-with-nous-portal" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full text-end"></a>


Run Hermes Agent with Nous Portal


Next Page


