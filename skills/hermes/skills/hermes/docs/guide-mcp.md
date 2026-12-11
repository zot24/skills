> Source: https://hermes-agent.nousresearch.com/docs/guides/use-mcp-with-hermes/



# <a href="#use-mcp-with-hermes" data-card="">Use MCP with Hermes</a><span class="sr-only">Copy Anchor Link</span>

Python dependency commands on this page use a [PM-prepared source checkout](/docs/reference/package-management#developer-workflow). After a dependency change, reactivate the checkout and restart Hermes.

This guide shows how to actually use MCP with Hermes Agent in day-to-day workflows.

If the feature page explains what MCP is, this guide is about how to get value from it quickly and safely.

## <a href="#when-should-you-use-mcp" data-card="">When should you use MCP?</a><span class="sr-only">Copy Anchor Link</span>

Use MCP when:

- a tool already exists in MCP form and you do not want to build a native Hermes tool
- you want Hermes to operate against a local or remote system through a clean RPC layer
- you want fine-grained per-server exposure control
- you want to connect Hermes to internal APIs, databases, or company systems without modifying Hermes core

Do not use MCP when:

- a built-in Hermes tool already solves the job well
- the server exposes a huge dangerous tool surface and you are not prepared to filter it
- you only need one very narrow integration and a native tool would be simpler and safer

## <a href="#mental-model" data-card="">Mental model</a><span class="sr-only">Copy Anchor Link</span>

Think of MCP as an adapter layer:

- Hermes remains the agent
- MCP servers contribute tools
- Hermes discovers those tools at startup or reload time
- the model can use them like normal tools
- you control how much of each server is visible

That last part matters. Good MCP usage is not just “connect everything.” It is “connect the right thing, with the smallest useful surface.”

## <a href="#step-1-install-mcp-support" data-card="">Step 1: install MCP support</a><span class="sr-only">Copy Anchor Link</span>

If you installed Hermes with the standard install script, MCP support is already included. PM selects the declared `all` extra.

If you installed without extras and need to add MCP separately:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>cd ~/.hermes/hermes-agent
python -c &quot;import pm; pm.sync_venv([&#39;mcp&#39;], explicit=True)&quot;</code></pre>
</figure>

For npm-based servers, make sure Node.js and `npx` are available.

For many Python MCP servers, `uvx` is a nice default.

## <a href="#step-2-add-one-server-first" data-card="">Step 2: add one server first</a><span class="sr-only">Copy Anchor Link</span>

Start with a single, safe server.

Example: filesystem access to one project directory only.

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  project_fs:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-filesystem&quot;, &quot;/home/user/my-project&quot;]</code></pre>
</figure>

Then start Hermes:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes chat</code></pre>
</figure>

Now ask something concrete:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Inspect this project and summarize the repo layout.</code></pre>
</figure>

## <a href="#step-3-verify-mcp-loaded" data-card="">Step 3: verify MCP loaded</a><span class="sr-only">Copy Anchor Link</span>

You can verify MCP in a few ways:

- Hermes banner/status should show MCP integration when configured
- ask Hermes what tools it has available
- use `/reload mcp` after config changes
- check logs if the server failed to connect
- run `hermes mcp test <server>` from a shell — it connects, lists the discovered tools, and exits `0` on a completed connect, `1` when the connection fails, and `3` when the server is not in your config (`2` is argparse's usage error), so health probes and cron watchdogs can branch on `$?` instead of parsing the output

A practical test prompt:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Tell me which MCP-backed tools are available right now.</code></pre>
</figure>

## <a href="#step-4-start-filtering-immediately" data-card="">Step 4: start filtering immediately</a><span class="sr-only">Copy Anchor Link</span>

Do not wait until later if the server exposes a lot of tools.

### <a href="#example-whitelist-only-what-you-want" data-card="">Example: whitelist only what you want</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  github:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-github&quot;]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: &quot;***&quot;
    tools:
      include: [list_issues, create_issue, search_code]</code></pre>
</figure>

This is usually the best default for sensitive systems.

## <a href="#wsl2-bridge-hermes-in-wsl-to-windows-chrome" data-card="">WSL2: bridge Hermes in WSL to Windows Chrome</a><span class="sr-only">Copy Anchor Link</span>

This is the practical setup when:

- Hermes runs inside WSL2
- the browser you want to control is your normal signed-in Chrome on Windows
- `/browser connect` is awkward or unreliable from WSL

In this setup, Hermes does **not** connect to Chrome directly. Instead:

- Hermes runs in WSL
- Hermes starts a local stdio MCP server
- that MCP server is launched through Windows interop (`cmd.exe` or `powershell.exe`)
- the MCP server attaches to your live Windows Chrome session

Mental model:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Hermes (WSL) -&gt; MCP stdio bridge -&gt; Windows Chrome</code></pre>
</figure>

### <a href="#why-this-mode-is-useful" data-card="">Why this mode is useful</a><span class="sr-only">Copy Anchor Link</span>

- you keep your real Windows browser profile, cookies, and logins
- Hermes stays in its supported Unix environment (WSL2)
- browser control is exposed as MCP tools instead of relying on Hermes core browser transport

### <a href="#recommended-server" data-card="">Recommended server</a><span class="sr-only">Copy Anchor Link</span>

Use `chrome-devtools-mcp`.

If your Windows Chrome already has live remote debugging enabled from `chrome://inspect/#remote-debugging`, add it like this from WSL:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes mcp add chrome-devtools-win --command cmd.exe --args /c npx -y chrome-devtools-mcp@latest --autoConnect --no-usage-statistics</code></pre>
</figure>

After saving the server:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes mcp test chrome-devtools-win</code></pre>
</figure>

Then start a fresh Hermes session or run:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/reload mcp</code></pre>
</figure>

### <a href="#typical-prompt" data-card="">Typical prompt</a><span class="sr-only">Copy Anchor Link</span>

Once loaded, Hermes can use the MCP-prefixed browser tools directly. For example:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>调用 MCP 工具 mcp_chrome_devtools_win_list_pages，列出当前浏览器标签页。</code></pre>
</figure>

### <a href="#when-browser-connect-is-the-wrong-tool" data-card="">When <code>/browser connect</code> is the wrong tool</a><span class="sr-only">Copy Anchor Link</span>

If Hermes runs in WSL and Chrome runs on Windows, `/browser connect` may fail even though Chrome is open and debuggable.

Common reasons:

- WSL cannot reach the same host-local endpoint Chrome exposes to Windows tools
- newer Chrome live-debugging flows are not the same as a classic `ws://localhost:9222`
- the browser is easier to attach to from a Windows-side helper like `chrome-devtools-mcp`

In those cases, keep `/browser connect` for same-environment setups and use MCP for WSL-to-Windows browser bridging.

### <a href="#known-pitfalls" data-card="">Known pitfalls</a><span class="sr-only">Copy Anchor Link</span>

- Start Hermes from a Windows-mounted path like `/mnt/c/Users/<you>` or `/mnt/c/workspace/...` when using Windows stdio executables through MCP.
- If you start Hermes from `/root` or `/home/...`, Windows may emit a `UNC` current-directory warning before the MCP server starts.
- If `chrome-devtools-mcp --autoConnect` times out while enumerating pages, reduce background/frozen tabs in Chrome and retry.

### <a href="#example-blacklist-dangerous-actions" data-card="">Example: blacklist dangerous actions</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  stripe:
    url: &quot;https://mcp.stripe.com&quot;
    headers:
      Authorization: &quot;Bearer ***&quot;
    tools:
      exclude: [delete_customer, refund_payment]</code></pre>
</figure>

### <a href="#example-disable-utility-wrappers-too" data-card="">Example: disable utility wrappers too</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  docs:
    url: &quot;https://mcp.docs.example.com&quot;
    tools:
      prompts: false
      resources: false</code></pre>
</figure>

## <a href="#what-does-filtering-actually-affect" data-card="">What does filtering actually affect?</a><span class="sr-only">Copy Anchor Link</span>

There are two categories of MCP-exposed functionality in Hermes:

1.  Server-native MCP tools

- filtered with:
  - `tools.include`
  - `tools.exclude`

2.  Hermes-added utility wrappers

- filtered with:
  - `tools.resources`
  - `tools.prompts`

### <a href="#utility-wrappers-you-may-see" data-card="">Utility wrappers you may see</a><span class="sr-only">Copy Anchor Link</span>

Resources:

- `list_resources`
- `read_resource`

Prompts:

- `list_prompts`
- `get_prompt`

These wrappers only appear if:

- your config allows them, and
- the MCP server session actually supports those capabilities

So Hermes will not pretend a server has resources/prompts if it does not.

## <a href="#common-patterns" data-card="">Common patterns</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#pattern-1-local-project-assistant" data-card="">Pattern 1: local project assistant</a><span class="sr-only">Copy Anchor Link</span>

Use MCP for a repo-local filesystem or git server when you want Hermes to reason over a bounded workspace.

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  fs:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-filesystem&quot;, &quot;/home/user/project&quot;]

  git:
    command: &quot;uvx&quot;
    args: [&quot;mcp-server-git&quot;, &quot;--repository&quot;, &quot;/home/user/project&quot;]</code></pre>
</figure>

Good prompts:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Review the project structure and identify where configuration lives.</code></pre>
</figure>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Check the local git state and summarize what changed recently.</code></pre>
</figure>

### <a href="#pattern-2-repo-native-work-record-with-open-scaffold" data-card="">Pattern 2: repo-native work record with Open Scaffold</a><span class="sr-only">Copy Anchor Link</span>

Use <a href="https://github.com/graphanov/open-scaffold" target="_blank" rel="noreferrer noopener">Open Scaffold</a> when you want Hermes to read a repository's durable AI-work record: mission, plans, evidence notes, handoff packets, and review/gate results. Hermes remains the agent; Open Scaffold remains the repo-local record.

Add the server for one scaffolded repository:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes mcp add open_scaffold --command npx --args -y open-scaffold@latest mcp serve --repo /absolute/path/to/repo
hermes mcp test open_scaffold</code></pre>
</figure>

Then keep the exposed surface read-oriented. Choose `select` in the `hermes mcp add` prompt, or edit `config.yaml` afterward:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  open_scaffold:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;open-scaffold@latest&quot;, &quot;mcp&quot;, &quot;serve&quot;, &quot;--repo&quot;, &quot;/absolute/path/to/repo&quot;]
    tools:
      include:
        - list_plans
        - get_plan
        - get_mission
        - list_evidence
        - get_evidence
        - get_status
        - search_plans
        - list_amendments
        - get_handoff
        - analyze_loop
        - gate_loop
      prompts: false</code></pre>
</figure>

Good prompts:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Use the Open Scaffold MCP tools to compile the current handoff packet and tell me the next legal action.</code></pre>
</figure>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Inspect the active plans and evidence notes, then say whether this repo is ready for human review or needs another attempt.</code></pre>
</figure>

Boundary notes:

- Open Scaffold MCP is local-first and read-only by default.
- Its write tools require the server to be started with `--allow-write`; do not enable that until you explicitly want Hermes to mutate `.osc` files.
- Open Scaffold records and gates work; it does not authorize Hermes to merge, publish, deploy, or spawn runtimes.
- Pin `open-scaffold@<version>` instead of `@latest` if you need reproducible tool schemas.

### <a href="#pattern-3-github-triage-assistant" data-card="">Pattern 3: GitHub triage assistant</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  github:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-github&quot;]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: &quot;***&quot;
    tools:
      include: [list_issues, create_issue, update_issue, search_code]
      prompts: false
      resources: false</code></pre>
</figure>

Good prompts:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>List open issues about MCP, cluster them by theme, and draft a high-quality issue for the most common bug.</code></pre>
</figure>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Search the repo for uses of _discover_and_register_server and explain how MCP tools are registered.</code></pre>
</figure>

### <a href="#pattern-4-internal-api-assistant" data-card="">Pattern 4: internal API assistant</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  internal_api:
    url: &quot;https://mcp.internal.example.com&quot;
    headers:
      Authorization: &quot;Bearer ***&quot;
    tools:
      include: [list_customers, get_customer, list_invoices]
      resources: false
      prompts: false</code></pre>
</figure>

Good prompts:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Look up customer ACME Corp and summarize recent invoice activity.</code></pre>
</figure>

This is the sort of place where a strict whitelist is far better than an exclude list.

### <a href="#pattern-4-documentation--knowledge-servers" data-card="">Pattern 4: documentation / knowledge servers</a><span class="sr-only">Copy Anchor Link</span>

Some MCP servers expose prompts or resources that are more like shared knowledge assets than direct actions.

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  docs:
    url: &quot;https://mcp.docs.example.com&quot;
    tools:
      prompts: true
      resources: true</code></pre>
</figure>

Good prompts:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>List available MCP resources from the docs server, then read the onboarding guide and summarize it.</code></pre>
</figure>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>List prompts exposed by the docs server and tell me which ones would help with incident response.</code></pre>
</figure>

## <a href="#tutorial-end-to-end-setup-with-filtering" data-card="">Tutorial: end-to-end setup with filtering</a><span class="sr-only">Copy Anchor Link</span>

Here is a practical progression.

### <a href="#phase-1-add-github-mcp-with-a-tight-whitelist" data-card="">Phase 1: add GitHub MCP with a tight whitelist</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  github:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-github&quot;]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: &quot;***&quot;
    tools:
      include: [list_issues, create_issue, search_code]
      prompts: false
      resources: false</code></pre>
</figure>

Start Hermes and ask:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Search the codebase for references to MCP and summarize the main integration points.</code></pre>
</figure>

### <a href="#phase-2-expand-only-when-needed" data-card="">Phase 2: expand only when needed</a><span class="sr-only">Copy Anchor Link</span>

If you later need issue updates too:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>tools:
  include: [list_issues, create_issue, update_issue, search_code]</code></pre>
</figure>

Then reload:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/reload mcp</code></pre>
</figure>

### <a href="#phase-3-add-a-second-server-with-different-policy" data-card="">Phase 3: add a second server with different policy</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  github:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-github&quot;]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: &quot;***&quot;
    tools:
      include: [list_issues, create_issue, update_issue, search_code]
      prompts: false
      resources: false

  filesystem:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-filesystem&quot;, &quot;/home/user/project&quot;]</code></pre>
</figure>

Now Hermes can combine them:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Inspect the local project files, then create a GitHub issue summarizing the bug you find.</code></pre>
</figure>

That is where MCP gets powerful: multi-system workflows without changing Hermes core.

## <a href="#safe-usage-recommendations" data-card="">Safe usage recommendations</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#prefer-allowlists-for-dangerous-systems" data-card="">Prefer allowlists for dangerous systems</a><span class="sr-only">Copy Anchor Link</span>

For anything financial, customer-facing, or destructive:

- use `tools.include`
- start with the smallest set possible

### <a href="#disable-unused-utilities" data-card="">Disable unused utilities</a><span class="sr-only">Copy Anchor Link</span>

If you do not want the model browsing server-provided resources/prompts, turn them off:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>tools:
  resources: false
  prompts: false</code></pre>
</figure>

### <a href="#keep-servers-scoped-narrowly" data-card="">Keep servers scoped narrowly</a><span class="sr-only">Copy Anchor Link</span>

Examples:

- filesystem server rooted to one project dir, not your whole home directory
- git server pointed at one repo
- internal API server with read-heavy tool exposure by default

### <a href="#reload-after-config-changes" data-card="">Reload after config changes</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/reload mcp</code></pre>
</figure>

Do this after changing:

- include/exclude lists
- enabled flags
- resources/prompts toggles
- auth headers / env

## <a href="#troubleshooting-by-symptom" data-card="">Troubleshooting by symptom</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#the-server-connects-but-the-tools-i-expected-are-missing" data-card="">"The server connects but the tools I expected are missing"</a><span class="sr-only">Copy Anchor Link</span>

Possible causes:

- filtered by `tools.include`
- excluded by `tools.exclude`
- utility wrappers disabled via `resources: false` or `prompts: false`
- server does not actually support resources/prompts

### <a href="#the-server-is-configured-but-nothing-loads" data-card="">"The server is configured but nothing loads"</a><span class="sr-only">Copy Anchor Link</span>

Check:

- `enabled: false` was not left in config
- command/runtime exists (`npx`, `uvx`, etc.)
- HTTP endpoint is reachable
- auth env or headers are correct

### <a href="#why-do-i-see-fewer-tools-than-the-mcp-server-advertises" data-card="">"Why do I see fewer tools than the MCP server advertises?"</a><span class="sr-only">Copy Anchor Link</span>

Because Hermes now respects your per-server policy and capability-aware registration. That is expected, and usually desirable.

### <a href="#how-do-i-remove-an-mcp-server-without-deleting-the-config" data-card="">"How do I remove an MCP server without deleting the config?"</a><span class="sr-only">Copy Anchor Link</span>

Use:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>enabled: false</code></pre>
</figure>

That keeps the config around but prevents connection and registration.

## <a href="#recommended-first-mcp-setups" data-card="">Recommended first MCP setups</a><span class="sr-only">Copy Anchor Link</span>

Good first servers for most users:

- filesystem
- git
- GitHub
- fetch / documentation MCP servers
- one narrow internal API

Not-great first servers:

- giant business systems with lots of destructive actions and no filtering
- anything you do not understand well enough to constrain

## <a href="#related-docs" data-card="">Related docs</a><span class="sr-only">Copy Anchor Link</span>

- [MCP (Model Context Protocol)](/docs/user-guide/features/mcp)
- [FAQ](/docs/reference/faq)
- [Slash Commands](/docs/reference/slash-commands)


<a href="https://github.com/NousResearch/hermes-agent/edit/main/apps/docs/content/en/guides/use-mcp-with-hermes.md" class="text-sm text-fd-muted-foreground hover:text-fd-foreground" target="_blank" rel="noreferrer noopener">Edit this page on GitHub</a>


<a href="/docs/guides/python-library" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full"></a>


Using Hermes as a Python Library


Previous Page

<a href="/docs/guides/manage-hermes-cloud-with-mcp" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full text-end"></a>


Manage Hermes Cloud with MCP


Next Page


