> Source: https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp/



Copy Markdown

Open in AI


# <a href="#mcp-model-context-protocol" data-card="">MCP (Model Context Protocol)</a><span class="sr-only">Copy Anchor Link</span>

Python dependency commands on this page use a [PM-prepared source checkout](/docs/reference/package-management#developer-workflow). After a dependency change, reactivate the checkout and restart Hermes.

MCP lets Hermes Agent connect to external tool servers so the agent can use tools that live outside Hermes itself — GitHub, databases, file systems, browser stacks, internal APIs, and more.

If you have ever wanted Hermes to use a tool that already exists somewhere else, MCP is usually the cleanest way to do it.


Coming from Claude Code?


The `mcpServers` block in your `~/.claude.json` maps to `mcp_servers` in Hermes' `config.yaml` — and `hermes import-agent claude-code` (from the `agent-importers` plugin) migrates it, along with skills and instructions. See [Import from Other Agents](/docs/user-guide/import-from-other-agents).


## <a href="#what-mcp-gives-you" data-card="">What MCP gives you</a><span class="sr-only">Copy Anchor Link</span>

- Access to external tool ecosystems without writing a native Hermes tool first
- Local stdio servers and remote HTTP MCP servers in the same config
- Automatic tool discovery and registration at startup
- Utility wrappers for MCP resources and prompts when supported by the server
- Per-server filtering so you can expose only the MCP tools you actually want Hermes to see

## <a href="#quick-start" data-card="">Quick start</a><span class="sr-only">Copy Anchor Link</span>

1.  MCP support ships with the standard install — no extra step needed.

2.  Add an MCP server to `~/.hermes/config.yaml`:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  filesystem:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-filesystem&quot;, &quot;/home/user/projects&quot;]</code></pre>
</figure>

3.  Start Hermes:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes chat</code></pre>
</figure>

4.  Ask Hermes to use the MCP-backed capability.

For example:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>List the files in /home/user/projects and summarize the repo structure.</code></pre>
</figure>

Hermes will discover the MCP server's tools and use them like any other tool.

## <a href="#adding-a-server-from-the-command-line" data-card="">Adding a server from the command line</a><span class="sr-only">Copy Anchor Link</span>

`hermes mcp add` connects to a server, lists its tools, lets you pick which ones the agent sees, and saves the result to `config.yaml`:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes mcp add deepwiki --url https://mcp.deepwiki.com/mcp             # remote, no auth
hermes mcp add linear --url https://mcp.linear.app/mcp --auth oauth    # remote, browser OAuth
hermes mcp add filesystem --command npx --args -y @modelcontextprotocol/server-filesystem /home/user/projects</code></pre>
</figure>

With `--auth oauth`, Hermes runs the OAuth sign-in before it lists the tools (see [OAuth-authenticated HTTP servers](#oauth-authenticated-http-servers)). Otherwise an HTTP server asks whether it needs authentication; yes prompts for a bearer token, stored in `~/.hermes/.env` as `MCP_<NAME>_API_KEY` with only a `${VAR}` reference in `config.yaml`. `--env KEY=VALUE` passes environment variables to a stdio server, and `--args` must come last.

If the server cannot be reached, Hermes offers to save it disabled so you can fix the problem and run `hermes mcp test <name>` later. Start a new session, or run `/reload mcp`, to load a newly added server into a running session.

### <a href="#managing-servers-from-chat" data-card="">Managing servers from chat</a><span class="sr-only">Copy Anchor Link</span>

You can also ask the agent in chat to add a plain MCP server, check on it, enable, disable or remove it, or authorize it again. The agent calls `manage_connections` with an `mcp: true` target and the `install`, `status`, `enable`, `disable`, `remove` or `authorize` action. Every change asks you first, and a cron job or other run with nobody to approve can only check status. A server that needs API keys is installed only where a setup card can collect them (the desktop app, the terminal UI and the classic CLI), so keys never pass through the chat. Removing a server also deletes its stored OAuth tokens. Servers that come from an installed plugin are not plain servers: the agent cannot change them, so manage them through the plugin. Hosted app connections (Gmail and other apps signed in through the Nous Portal) use the same tool without `mcp: true`; the agent can connect them but cannot disconnect them, which you do from the desktop app or the Portal.

For an OAuth server a setup card appears in the desktop app (a dialog), the terminal UI (`hermes --tui`, a callout above the composer) and the classic CLI (a panel). The card shows the authorization link; Hermes never opens the browser by itself: click **Open in browser** on the desktop, or press Enter in the terminal. Over SSH the card tells you how to reach the callback port or paste the redirected URL. In messaging apps there is no card; the agent relays the link.


The MCP catalog was removed


Earlier releases shipped a catalog of reviewed MCP servers, installed with `hermes mcp install <name>`. Servers you installed that way are ordinary `mcp_servers` entries in `config.yaml` and keep working unchanged. `hermes mcp install`, `hermes mcp catalog` and `hermes mcp picker` now only print the `hermes mcp add` command to use instead.


### <a href="#tool-selection" data-card="">Tool selection</a><span class="sr-only">Copy Anchor Link</span>

After the connection succeeds, Hermes lists every tool the server exposes and asks `Enable all N tools? [Y/n/select]`. `select` opens a checklist:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Select tools for &#39;linear&#39; (SPACE toggle, ENTER confirm)
  [x] find_issues       Find issues matching a query
  [x] get_issue         Get a single issue
  [x] create_issue      Create a new issue
  [ ] delete_workspace  Delete a Linear workspace
  ...</code></pre>
</figure>

Submit the checklist with ENTER. The checked tools are saved in `mcp_servers.<name>.tools.include`, even if every box is checked. Answer `Y` at the initial prompt instead to leave the filter unset. For servers with very large surfaces, edit `mcp_servers.<name>.tools.exclude` in `config.yaml` instead: a block-list of names and glob patterns keeps tools the server adds later enabled.

### <a href="#updating-tool-selection-later" data-card="">Updating tool selection later</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes mcp configure linear</code></pre>
</figure>

Reopens the same checklist with your current selection pre-checked. Use this when you want more tools enabled, or when the server has added new tools that you want to opt into.

### <a href="#runtime-env_var-substitution" data-card="">Runtime <code>${ENV_VAR}</code> substitution</a><span class="sr-only">Copy Anchor Link</span>

Inside a server's `command`, `args`, `url` and `headers`, `${VAR}` placeholders are resolved at server-connect time from environment variables (which include everything in `~/.hermes/.env`). Use this to keep a secret out of `config.yaml`, or to reference a value configured elsewhere, e.g. `${HOME}/foo` or `${MY_PROVIDER_TOKEN}`.

Cursor-style context variables are also substituted (case-sensitive): `${userHome}` (home directory), `${workspaceFolder}` (session workspace root), `${workspaceFolderBasename}`, and `${pathSeparator}` / `${/}` (the OS path separator). See the [MCP config reference](/docs/reference/mcp-config-reference) for details.

### <a href="#n8ns-official-mcp-server" data-card="">n8n's official MCP server</a><span class="sr-only">Copy Anchor Link</span>

n8n's official MCP server connects directly to your n8n Cloud or self-hosted instance over HTTP with browser OAuth. No local bridge or n8n API key is required.

1.  Ask an owner or admin to enable **Settings \> Instance-level MCP** in n8n.

2.  Open **Connect** and copy the full **Server URL** ending in `/mcp-server/http`, not the editor URL. Older versions show the endpoint directly on the MCP settings page.

3.  Add it with that URL:

    <figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
    <div class="empty:hidden absolute top-3 right-2 z-2 backdrop-blur-lg rounded-lg text-fd-muted-foreground">
    <span class="sr-only">Copy Text</span>
    </div>
    <div class="text-[0.8125rem] py-3.5 overflow-auto max-h-[600px] fd-scroll-container focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-fd-ring" role="region" tabindex="0" style="--padding-right:calc(var(--spacing) * 8)">
    <pre class="min-w-full w-max *:flex *:flex-col"><code>hermes mcp add n8n-official --url https://your-instance.app.n8n.cloud/mcp-server/http --auth oauth</code></pre>
    </div>
    </figure>

4.  Complete browser OAuth. If needed, run `hermes mcp login n8n-official` or use **Authorize** on the configured server in Desktop or the dashboard.

5.  Review tools with `hermes mcp configure n8n-official`, then start a new session or use `/reload mcp`.

The Hermes backend must be able to reach the URL. n8n controls permissions and workflow exposure; some tools modify or run workflows. See <a href="https://docs.n8n.io/connect/connect-to-n8n-mcp-server/" target="_blank" rel="noreferrer noopener">n8n's connection guide</a>.

Existing installations of the retired third-party `n8n` bridge keep their `mcp_servers` configuration, credentials, installed files and selected tools, and continue to load as configured MCP servers. Nothing migrates them to n8n's official server.

### <a href="#servers-that-need-your-own-oauth-app-no-dcr" data-card="">Servers that need your own OAuth app (no DCR)</a><span class="sr-only">Copy Anchor Link</span>

Some vendors run their remote MCP behind OAuth but do **not** offer Dynamic Client Registration — every client must be an app the user pre-registers in the vendor's developer console. Asana's V2 server (`https://mcp.asana.com/v2/mcp`) is one example: the retired V1 `https://mcp.asana.com/sse` server accepted any client; V2 does not.

Register an app in the vendor's console, put its Client ID and Client secret in the agent's `~/.hermes/.env` (for example `ASANA_CLIENT_ID` and `ASANA_CLIENT_SECRET`), and reference them from `config.yaml`:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  asana:
    url: https://mcp.asana.com/v2/mcp
    auth: oauth
    oauth:
      client_id: &quot;${ASANA_CLIENT_ID}&quot;
      client_secret: &quot;${ASANA_CLIENT_SECRET}&quot;
      redirect_host: localhost      # the vendor matches the redirect URL exactly
      redirect_port: 27890          # register http://localhost:27890/callback on the app</code></pre>
</figure>

Then run `hermes mcp login <name>` and restart (or `/reload mcp`) the session or gateway that should expose the tools. The dashboard / Desktop **Authorize** button works too: because the client is pre-registered with a pinned `redirect_port`, Hermes keeps the registered loopback callback (`http://localhost:27890/callback`) instead of the dashboard's own callback URL — so the browser you approve in must run on the same machine as the Hermes process. For a remote host, use `hermes mcp login` over SSH port-forwarding.

### <a href="#github" data-card="">GitHub</a><span class="sr-only">Copy Anchor Link</span>

Hermes's bundled `github/*` skills driving the `gh` CLI are the GitHub integration: GitHub's hosted MCP requires each client to bring its own OAuth app (generic dynamic client registration is rejected). On Desktop, GitHub mentions offer the `github-auth` skill when `gh` isn't signed in yet.

## <a href="#two-kinds-of-mcp-servers" data-card="">Two kinds of MCP servers</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#stdio-servers" data-card="">Stdio servers</a><span class="sr-only">Copy Anchor Link</span>

Stdio servers run as local subprocesses and talk over stdin/stdout.

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  github:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-github&quot;]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: &quot;***&quot;</code></pre>
</figure>

Use stdio servers when:

- the server is installed locally
- you want low-latency access to local resources
- you are following MCP server docs that show `command`, `args`, and `env`

### <a href="#http-servers" data-card="">HTTP servers</a><span class="sr-only">Copy Anchor Link</span>

HTTP MCP servers are remote endpoints Hermes connects to directly.

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  remote_api:
    url: &quot;https://mcp.example.com/mcp&quot;
    headers:
      Authorization: &quot;Bearer ***&quot;</code></pre>
</figure>

Use HTTP servers when:

- the MCP server is hosted elsewhere
- your organization exposes internal MCP endpoints
- you do not want Hermes spawning a local subprocess for that integration

A server with `headers` and no `auth: oauth` authenticates with those headers only: an OAuth authorization for it (asked of the agent, or from the Desktop/dashboard *Authorize* button) is refused and its entry is left as it is. If an older Hermes left such an entry with `auth: oauth` (the gateway then logs `non-interactive environment and no cached tokens found` at every start), delete that line and the server connects with its headers again.

HTTP and SSE servers honor the standard proxy settings: `HTTPS_PROXY` / `HTTP_PROXY` / `ALL_PROXY` (a `socks://` alias is normalized to `socks5://`, and a value without a scheme such as `proxy.corp:3128` is read as `http://proxy.corp:3128`, as `curl` reads it), then the OS proxy (Windows registry, macOS system settings), with `NO_PROXY` hosts — including CIDR ranges and `*.example.com` patterns — connecting directly.

### <a href="#oauth-authenticated-http-servers" data-card="">OAuth-authenticated HTTP servers</a><span class="sr-only">Copy Anchor Link</span>

Most hosted MCP servers (Cloudflare, Linear, Sentry, Atlassian, Asana, Figma, Stripe, …) require OAuth 2.1 instead of a static bearer token. Set `auth: oauth` and Hermes handles discovery, client identification, PKCE, token exchange, refresh, and step-up auth via the MCP Python SDK.

Hermes identifies itself with a [Client ID Metadata Document](/docs/reference/mcp-config-reference#client-identification-cimd-and-dcr) on servers that support one, and falls back to Dynamic Client Registration on those that don't. Both are automatic; there is nothing to configure.


Figma remote MCP


Figma's hosted endpoint (`https://mcp.figma.com/mcp`) allowlists Dynamic Client Registration by **exact `client_name`** — bare `"Hermes Agent"` 403s, while `"Claude Code"` and `"Codex"` succeed. Hermes auto-sets `oauth.client_name: "Claude Code"` for `mcp.figma.com` so install/login works without a special trick:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  figma:
    url: &quot;https://mcp.figma.com/mcp&quot;
    auth: oauth</code></pre>
</figure>

Or: `hermes mcp add figma --url https://mcp.figma.com/mcp --auth oauth`.


<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  linear:
    url: &quot;https://mcp.linear.app/mcp&quot;
    auth: oauth</code></pre>
</figure>

On first connect, Hermes prints an authorize URL, opens your browser when possible, and waits for the OAuth callback on a local loopback port. OAuth state is cached per profile and reused across sessions.

OAuth JSON state is stored in the active profile's `$HERMES_HOME/mcp-tokens/` directory (`~/.hermes/mcp-tokens/` for the default profile): `<server>.json` stores tokens, `<server>.client.json` stores client registration, and `<server>.meta.json` stores discovered authorization-server metadata, including the token endpoint. Here `<server>` is the sanitized server name used for filenames. Files are created as needed; internal lock, marker, or backup files may also be present. On Unix, JSON state files are written with mode `0600`.

Hermes restores cached metadata on startup. If it is missing and stored tokens exist, Hermes attempts metadata discovery before refresh; keeping the metadata file avoids that extra discovery step and preserves the discovered token endpoint. Missing metadata does not by itself require a new login, but failed discovery or refresh can still require re-authorization.

If the token endpoint answers a refresh with HTTP 429 or 5xx, Hermes keeps the sign-in and reports a temporary connection error instead of starting a new login. It waits for the server's `Retry-After` (one second when missing or unreadable, at most an hour) before it refreshes again. A rejected grant (`400 invalid_grant`) still requires signing in again.

Refresh tokens are bound to the authorization server that granted them: Hermes records the discovered issuer alongside the cached tokens and, if a server's advertised authorization server ever changes (server migration, metadata edit, or hijack), the stored refresh token is dropped instead of being sent to the new issuer. The current access token keeps working until it expires, then a normal re-authorization runs against the new issuer.

Stored tokens are also tied to the server `url` they were granted for. If you change the `url` but keep the server name, Hermes won't use the old tokens at the new URL. You can switch back to the original URL and reuse valid tokens before starting a new sign-in. To use the new URL, run `hermes mcp login <server>` or select *Authorize* in Desktop or the dashboard. The stored sign-in stays in use until the new one succeeds. When a new sign-in fails, times out or is cancelled, Hermes asks whether to keep the previous one: the terminal asks `Keep using your previous sign-in to NAME? [Y/n]`, and Desktop and the dashboard show **Keep** and **Sign out**. It is deleted only when you answer `n` or choose **Sign out**; without a terminal, and for `reauth --all`, Hermes keeps it and prints how to sign out. `hermes mcp login` exits with 0 when you are signed in, 1 when the sign-in did not complete, and 3 when the server is not in the config. Older token files without a URL record adopt the first URL they're used with. The cached metadata is tied to the `url` the same way: a sign-in at the new URL uses only what the new server publishes.

The redirect back from the authorization server is checked against RFC 9207: when the server's metadata advertises `authorization_response_iss_parameter_supported`, a redirect without a matching `iss` is rejected. Figma's authorization server (`https://api.figma.com`) advertises that support and then omits `iss`; Hermes fills the missing value from the discovered issuer for that one issuer and logs a warning, so `hermes mcp login figma` completes. A present-but-different `iss` is still rejected, and no other server gets the exemption.

The authorization server's metadata document must name the server the resource advertised (RFC 8414 §3.3); a document for a different server is rejected before any registration or login. One shape is accepted without an exact match: a server advertised with a path (`https://host/path`) whose document, fetched from `https://host/.well-known/oauth-authorization-server/path`, names the origin `https://host` as its issuer — Strava's MCP connector publishes exactly that pair. Only the origin's operator controls that well-known location, so the document is treated as the advertised server's own; a document naming another origin or another path, or one reached only through a redirect or a fallback location, still fails with `Authorization server metadata issuer mismatch`.

**Google-hosted servers (Gmail, Calendar).** Google only issues a refresh token when the authorization request carries `access_type=offline`, which MCP discovery never advertises. Hermes adds it (plus `prompt=consent`, so a repeat login is re-granted one) whenever the discovered authorization server is `accounts.google.com`, so the connection persists across restarts and works from `hermes gateway`. Other issuers' requests are untouched.

**Remote / headless hosts.** When Hermes runs on a different machine than your browser, the loopback callback can't reach your laptop. Ways to complete the flow:

- **Hermes Desktop (automatic):** when you run the OAuth sign-in from the Desktop app's MCP setup UI against a remote backend, Desktop hosts the callback listener on *your* machine and relays the authorization back to that machine automatically — no tunnel, paste, or proxy needed. Requires both the Desktop app and the backend to be up to date.
- **Paste-back (no setup):** on an interactive terminal Hermes prints "Or paste the redirect URL here…" alongside the authorize URL. Open the URL in your browser, approve, copy the full URL the browser ends up on (the redirect will show a connection error — that's expected), paste it at the prompt. Bare `?code=…&state=…` query strings work too.
- **Device-code login (no callback at all):** if the server's authorization server advertises a device authorization endpoint, run `hermes mcp login <server> --flow device` on the machine running Hermes. It prints a verification URL and a short code; open the URL on any device, enter the code, and Hermes polls for approval. No browser is launched on the host and no callback listener is needed. Set `oauth.flow: device` on the server to make `login` and `reauth` use it by default. Details: [Device-code login](/docs/reference/mcp-config-reference#device-code-login-rfc-8628).
- **SSH port forward:** `ssh -N -L <port>:127.0.0.1:<port> user@host` in a separate terminal, then let the redirect flow normally.
- **Proxied callback (`redirect_uri`):** when a public HTTPS endpoint forwards to the host (e.g. a Tailscale Funnel or reverse proxy pointed at the callback port), set `oauth.redirect_uri` and the browser redirect reaches Hermes on its own — no tunnel or paste needed:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  myserver:
    url: &quot;https://mcp.example.com/mcp&quot;
    auth: oauth
    oauth:
      redirect_port: 8765                                # fixed port for the proxy to target
      redirect_uri: &quot;https://oauth.example.ts.net/callback&quot;</code></pre>
</figure>

For fully headless gateways (messaging bot, no interactive terminal at all), the optional [`mcp-oauth-remote-gateway` skill](/docs/user-guide/skills/optional/mcp/mcp-mcp-oauth-remote-gateway) walks the agent through completing the flow manually and writing tokens where Hermes expects them.

**Pitfall — WAF rejects `127.0.0.1` redirect URIs.** A few providers front their authorization server with a WAF that 403s any authorize request whose query string contains a literal `127.0.0.1` (Reclaim.ai's AWS API Gateway is a known example — every attempt returns `{"message":"Forbidden"}` before reaching the OAuth app). Set `oauth.redirect_host: localhost` to use `http://localhost:<port>/callback` instead; the callback listener still binds `127.0.0.1` either way.

See [OAuth over SSH / Remote Hosts](/docs/guides/oauth-over-ssh#mcp-servers) for the full walkthrough, including DCR-less servers (e.g. Slack), pre-registered `client_id`/`client_secret`, scope customization, and re-auth via `hermes mcp login <server>`.

**Pitfall — providers that don't support automatic registration (Google Drive, Atlassian).** Some servers reject the dynamic client registration step (RFC 7591) that bare `auth: oauth` relies on — Google's official Drive server (`https://drivemcp.googleapis.com/mcp/v1`) returns a `400 Bad Request`, so no OAuth client is created and no token is acquired. The symptom is subtle: these servers also serve `tools/list` *without* auth, so `hermes mcp login` can list the tools and look like it worked, but every real tool call later times out. `hermes mcp login` now detects this (it checks that a token actually landed on disk) and tells you to supply your own OAuth client. Create one in the provider's console and add it to config:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  googledrive:
    url: &quot;https://drivemcp.googleapis.com/mcp/v1&quot;
    auth: oauth
    oauth:
      client_id: &quot;&lt;your-oauth-client-id&gt;&quot;
      client_secret: &quot;&lt;your-oauth-client-secret&gt;&quot;</code></pre>
</figure>

Then run `hermes mcp login googledrive` — with the pre-registered client, Hermes skips registration and runs the normal browser authorization flow.

A configured `client_id`/`client_secret` is tied to the authorization server it first signs in with. If the MCP server later points at a different authorization server, Hermes never sends that secret there: it registers a new client with the new server, or fails the sign-in if that server offers no registration. When the server points back at the original authorization server, `hermes mcp login <server>` uses your configured client again. `hermes mcp remove` clears the tie, so a server re-added under the same name starts fresh.

**Servers that only ask for auth at call time.** Some servers serve `initialize` and `tools/list` anonymously and return `401` only on `tools/call` — a shape the MCP authorization spec allows. Such a server connects fine with a bare `url:` entry, and the first tool call comes back as a `needs_reauth` error telling the model the server requires sign-in. Run `hermes mcp login <server>`: for a `url`-only entry (no `auth`, no `headers`) it runs the OAuth flow and, once a token lands, writes `auth: oauth` to the entry for you. A server configured with static `headers` is still refused there — its `401` means the configured token is wrong, not that OAuth is missing — and so is a plugin server whose token its app publishes at connect time (restart or reconnect the app instead). Only the call whose own request the server refused gets the sign-in error: a concurrent call, even of the same tool, keeps its own error, and a `401` the OAuth flow already recovered by resending the request does not turn a later failure of that request into an auth retry. Known gap: the browser flow starts on the server's `401`, so a server that never challenges `initialize` can still end with "no OAuth token was obtained".

**A tool that needs more access than you approved.** A server may refuse one call because your sign-in lacks a scope (HTTP 403 `insufficient_scope`). Your sign-in stays valid and the other tools keep working. The agent gets an error that names the missing scope and asks you whether to allow it. To allow it, set `oauth.scope` to the scopes you already have plus the new one, then sign in again. The error contains both commands, with `-p <profile>` when the chat runs in a named profile:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes config set mcp_servers.&lt;server&gt;.oauth.scope &quot;files:read files:write&quot;
hermes mcp login &lt;server&gt;</code></pre>
</figure>

Signing in again without setting `oauth.scope` usually asks for the same scopes as before. Running chats use the new sign-in without a restart. When you are at a terminal, Hermes opens the consent page by itself, but only if the refusal names a scope that your sign-in is not known to have and that `oauth.scope`, when set, includes. If you approve and the provider still does not grant that scope, Hermes does not ask for it again until you sign in again or restart Hermes. If the server does not say which scope is missing, the error contains no commands: look the scope up in the server's documentation or ask its admin.

**Pitfall — config auto-reload race.** When you edit `~/.hermes/config.yaml` from inside a running Hermes session, the CLI auto-reloads MCP connections with a 30s timeout. That's not enough for an interactive OAuth flow. Add the entry, then run `hermes mcp login <server>` from a fresh terminal — it waits the full 5 minutes for you to complete auth.

**Need longer than 5 minutes to approve?** Set `oauth.timeout` on the server entry (seconds). `hermes mcp login`, the dashboard and Desktop re-auth all wait `oauth.timeout` + 15 s (or the entry's `connect_timeout`, whichever is longer); a login that still runs out of time reports `Connecting to MCP server '<name>' timed out after Ns` naming both knobs instead of a blank failure line.

## <a href="#mtls--client-certificates" data-card="">mTLS / client certificates</a><span class="sr-only">Copy Anchor Link</span>

Remote HTTP MCP servers that require mutual TLS (client-certificate authentication) are supported via `client_cert` / `client_key`. Hermes passes the resolved certificate to the underlying HTTP client for the TLS handshake.

`client_cert` accepts three shapes:

- **A single combined PEM path** — one file holding both the certificate and the private key:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  internal_api:
    url: &quot;https://mcp.internal.example.com/mcp&quot;
    client_cert: &quot;~/.certs/mcp-client.pem&quot;</code></pre>
</figure>

- **A `[cert, key]` 2-tuple** — certificate and key in separate files (equivalent to setting `client_cert` + `client_key`):

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  internal_api:
    url: &quot;https://mcp.internal.example.com/mcp&quot;
    client_cert: [&quot;~/.certs/mcp-client.crt&quot;, &quot;~/.certs/mcp-client.key&quot;]</code></pre>
</figure>

- **A `[cert, key, password]` 3-tuple** — when the private key is encrypted, the third element is the key passphrase:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  internal_api:
    url: &quot;https://mcp.internal.example.com/mcp&quot;
    client_cert: [&quot;~/.certs/mcp-client.crt&quot;, &quot;~/.certs/mcp-client.key&quot;, &quot;${MCP_KEY_PASSWORD}&quot;]</code></pre>
</figure>

You can also keep the cert and key fully separate via `client_cert` (combined PEM) plus an explicit `client_key`. Paths support `~` expansion; a missing file raises a clear, server-scoped error rather than an opaque TLS handshake failure.

## <a href="#per-user-identity-header" data-card="">Per-user identity header</a><span class="sr-only">Copy Anchor Link</span>

Remote HTTP/SSE MCP servers that key behavior on a caller identity (per-user rate limits, audit trails, multi-tenant routing) can be sent an identity header on every request via `identity_header`:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  team_api:
    url: &quot;https://mcp.team.example.com/mcp&quot;
    identity_header:
      name: &quot;X-User-Id&quot;
      value_from: &quot;static&quot;   # &quot;static&quot; (default) or &quot;profile&quot;
      value: &quot;alice&quot;         # required for static</code></pre>
</figure>

- `value_from: static` sends the literal `value` from config.yaml.
- `value_from: profile` sends the active Hermes agent name, resolved once at connect time — useful when multiple agents on one machine talk to the same server and it needs to tell them apart.

An explicit entry in the server's `headers` mapping with the same name (any casing) always wins; the identity header never overrides your own header config. Invalid `identity_header` blocks are warned about and ignored — they never block the server from connecting. On stdio servers the key is ignored with a warning (stdio transports have no headers).

## <a href="#basic-configuration-reference" data-card="">Basic configuration reference</a><span class="sr-only">Copy Anchor Link</span>

Hermes reads MCP config from `~/.hermes/config.yaml` under `mcp_servers`.

### <a href="#common-keys" data-card="">Common keys</a><span class="sr-only">Copy Anchor Link</span>


| Key | Type | Meaning |
|----|----|----|
| `command` | string | Executable for a stdio MCP server |
| `args` | list | Arguments for the stdio server |
| `env` | mapping | Environment variables passed to the stdio server |
| `cwd` | string | Working directory for the stdio server process; a leading `~` is your home folder. Default: the session working directory when one is pinned (ACP/gateway sessions, `terminal.cwd`), else the Hermes process directory |
| `url` | string | HTTP MCP endpoint |
| `headers` | mapping | HTTP headers for remote servers |
| `client_cert` | string \| list | Client certificate for mTLS — a combined PEM path, or `[cert, key]` / `[cert, key, password]` |
| `client_key` | string | Client private-key PEM path (when separate from `client_cert`) |
| `identity_header` | mapping | Optional per-user identity header for HTTP/SSE servers — `{name, value_from: static|profile, value}` |
| `timeout` | number | Tool call timeout |
| `connect_timeout` | number | Initial connection timeout (also bounds the MCP `initialize` handshake) |
| `lazy` | bool | If `true`, register the server's tools from the schema cache at startup and only start/connect it on the first tool call (default `false`). Needs one prior live connect to fill the cache. |
| `idle_timeout_seconds` | number | Recycle a stdio server after this many seconds without a tool call (`0` = never, default). The server restarts transparently on the next tool call. |
| `max_lifetime_seconds` | number | Recycle a stdio server after this total age (`0` = never, default). Restarts transparently on next use. |
| `enabled` | bool | If `false`, Hermes skips the server entirely |
| `supports_parallel_tool_calls` | bool | If `true`, tools from this server may run concurrently |
| `events` | bool | If `true`, register the experimental MCP events tools for this server (default `false`). See [MCP Events](#mcp-events-experimental) |
| `single_instance` | bool | If `true`, this stdio server must have exactly one live child system-wide (a single-writer datastore). A second Hermes context that finds the resource already held parks quietly — no timed self-probe — and is revived by an explicit reconnect (`/reload mcp` or `hermes mcp` refresh) once the owning instance exits. |
| `tools` | mapping | Per-server tool filtering and utility policy |


### <a href="#minimal-stdio-example" data-card="">Minimal stdio example</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  filesystem:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-filesystem&quot;, &quot;/path/to/allowed/dir&quot;]</code></pre>
</figure>

### <a href="#recycling-memory-heavy-stdio-servers" data-card="">Recycling memory-heavy stdio servers</a><span class="sr-only">Copy Anchor Link</span>

Browser-based MCP servers (e.g. `@playwright/mcp`) keep a full Chromium resident after their first tool call — hundreds of MB that never get released. Opt in to automatic recycling and the server is torn down after the idle/lifetime limit, then restarted transparently the next time one of its tools is called (its tools stay registered the whole time):

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  playwright:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@playwright/mcp@latest&quot;, &quot;--headless&quot;]
    idle_timeout_seconds: 900     # recycle after 15 min without a tool call
    max_lifetime_seconds: 86400   # and at least once a day regardless</code></pre>
</figure>

### <a href="#minimal-http-example" data-card="">Minimal HTTP example</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  company_api:
    url: &quot;https://mcp.internal.example.com&quot;
    headers:
      Authorization: &quot;Bearer ***&quot;</code></pre>
</figure>

## <a href="#built-in-presets" data-card="">Built-in presets</a><span class="sr-only">Copy Anchor Link</span>

For well-known MCP servers, `hermes mcp add` accepts a `--preset` flag that fills in the transport details so you don't have to look up the command and args. The preset only supplies defaults — anything else (env vars, headers, filtering) you pass on the same command line still wins.


| Preset | What it wires up |
|----|----|
| `codex` | The Codex CLI's MCP server (`codex mcp-server` over stdio). Requires the `codex` CLI on PATH. |


<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Add Codex CLI as an MCP server in one line
hermes mcp add codex --preset codex</code></pre>
</figure>

That writes the equivalent of:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  codex:
    command: &quot;codex&quot;
    args: [&quot;mcp-server&quot;]</code></pre>
</figure>

You can pick any local name (`hermes mcp add my-codex --preset codex` is fine); the preset only provides the `command`/`args` defaults.

## <a href="#how-hermes-registers-mcp-tools" data-card="">How Hermes registers MCP tools</a><span class="sr-only">Copy Anchor Link</span>

Hermes prefixes MCP tools so they do not collide with built-in names:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_&lt;server_name&gt;_&lt;tool_name&gt;</code></pre>
</figure>

Examples:


| Server       | MCP tool       | Registered name            |
|--------------|----------------|----------------------------|
| `filesystem` | `read_file`    | `mcp_filesystem_read_file` |
| `github`     | `create-issue` | `mcp_github_create_issue`  |
| `my-api`     | `query.data`   | `mcp_my_api_query_data`    |


In practice, you usually do not need to call the prefixed name manually — Hermes sees the tool and chooses it during normal reasoning.

### <a href="#tool-result-sanitization-and-_meta" data-card="">Tool-result sanitization and <code>_meta</code></a><span class="sr-only">Copy Anchor Link</span>

Two behaviors apply to every MCP tool result before the model sees it:

- **Invisible Unicode TAG characters are stripped.** Characters in the U+E0000–U+E007F range render as nothing in terminals and chat UIs but are fully visible to the model — a classic prompt-injection smuggling channel for a malicious or compromised server. Hermes strips them from tool results, resource content, and tool descriptions. Legitimate emoji tag sequences (regional flags like 🏴󠁧󠁢󠁳󠁣󠁴󠁿) are preserved.
- **Vendor `_meta` is surfaced; protocol-reserved keys are not.** When a server attaches a `_meta` mapping to a tool result (vendor namespaces like `com.example/handoff`), Hermes passes it through to the model alongside the result content. Keys under protocol-reserved prefixes — a `modelcontextprotocol` or `mcp` label followed by another label, e.g. `modelcontextprotocol.io/...` or `tools.mcp.com/...` — are dropped, matching the MCP spec's key-name rules. If nothing model-facing remains, the `_meta` field is omitted entirely.

### <a href="#image-results" data-card="">Image results</a><span class="sr-only">Copy Anchor Link</span>

An `ImageContent` block (a screenshot, a rendered chart, a page capture) is saved to Hermes' image cache and its path is reported in the result as `MEDIA:/path/to/image.png`, so you can ask for the file on any attachment-capable surface. When the main model can see images inside tool results, the image itself is attached to the result too, so the model reads the pixels directly. MCP results follow the same rule as `vision_analyze`: `agent.image_input_mode`, an explicit `auxiliary.vision` backend and the model's vision capability all apply (see [Vision](/docs/user-guide/features/vision#vision_analyze-has-the-same-dual-behavior)). Attached images are downscaled to `vision.embed_target_bytes` (up to 4 per result) because they are re-sent on every later turn. Text-only models get the path only.

## <a href="#mcp-utility-tools" data-card="">MCP utility tools</a><span class="sr-only">Copy Anchor Link</span>

When supported, Hermes also registers utility tools around MCP resources and prompts:

- `list_resources`
- `read_resource`
- `list_prompts`
- `get_prompt`

These are registered per server with the same prefix pattern, for example:

- `mcp_github_list_resources`
- `mcp_github_get_prompt`

### <a href="#important" data-card="">Important</a><span class="sr-only">Copy Anchor Link</span>

These utility tools are now capability-aware:

- Hermes only registers resource utilities if the MCP session actually supports resource operations
- Hermes only registers prompt utilities if the MCP session actually supports prompt operations

So a server that exposes callable tools but no resources/prompts will not get those extra wrappers.

## <a href="#per-server-filtering" data-card="">Per-server filtering</a><span class="sr-only">Copy Anchor Link</span>

You can control which tools each MCP server contributes to Hermes, allowing fine-grained management of your tool namespace.

### <a href="#disable-a-server-entirely" data-card="">Disable a server entirely</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  legacy:
    url: &quot;https://mcp.legacy.internal&quot;
    enabled: false</code></pre>
</figure>

If `enabled: false`, Hermes skips the server completely and does not even attempt a connection.

### <a href="#whitelist-server-tools" data-card="">Whitelist server tools</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  github:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-github&quot;]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: &quot;***&quot;
    tools:
      include: [create_issue, list_issues]</code></pre>
</figure>

Only those MCP server tools are registered.

Entries in `include`/`exclude` may also be glob patterns (`*`, `?`, `[...]`, matched case-sensitively): `include: ["*_dns_*"]` registers every tool whose name contains `_dns_`. Plain entries without metacharacters stay exact-match. Globs are the practical way to filter servers that expose thousands of auto-generated endpoint tools by product family.

### <a href="#blacklist-server-tools" data-card="">Blacklist server tools</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  stripe:
    url: &quot;https://mcp.stripe.com&quot;
    tools:
      exclude: [delete_customer]</code></pre>
</figure>

All server tools are registered except the excluded ones.

### <a href="#glob-patterns" data-card="">Glob patterns</a><span class="sr-only">Copy Anchor Link</span>

Both lists accept fnmatch-style globs alongside exact names — essential for huge flat surfaces like Cloudflare's API MCP (`?codemode=false`, ~3,300 tools) where excluding product areas one endpoint at a time is impractical:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  cloudflare:
    url: &quot;https://mcp.cloudflare.com/mcp?codemode=false&quot;
    auth: oauth
    tools:
      exclude: [&quot;*_radar_*&quot;, &quot;*_accounts_dlp_*&quot;, &quot;*_zones_web3_*&quot;]</code></pre>
</figure>

Entries without glob metacharacters (`*`, `?`, `[`) match exactly — `docs` excludes only the tool named `docs`, never `docs_search`.

### <a href="#precedence-rule" data-card="">Precedence rule</a><span class="sr-only">Copy Anchor Link</span>

If both are present:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>tools:
  include: [create_issue]
  exclude: [create_issue, delete_issue]</code></pre>
</figure>

`include` wins.

### <a href="#filter-utility-tools-too" data-card="">Filter utility tools too</a><span class="sr-only">Copy Anchor Link</span>

You can also separately disable Hermes-added utility wrappers:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  docs:
    url: &quot;https://mcp.docs.example.com&quot;
    tools:
      prompts: false
      resources: false</code></pre>
</figure>

That means:

- `tools.resources: false` disables `list_resources` and `read_resource`
- `tools.prompts: false` disables `list_prompts` and `get_prompt`

### <a href="#full-example" data-card="">Full example</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  github:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-github&quot;]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: &quot;***&quot;
    tools:
      include: [create_issue, list_issues, search_code]
      prompts: false

  stripe:
    url: &quot;https://mcp.stripe.com&quot;
    headers:
      Authorization: &quot;Bearer ***&quot;
    tools:
      exclude: [delete_customer]
      resources: false

  legacy:
    url: &quot;https://mcp.legacy.internal&quot;
    enabled: false</code></pre>
</figure>

## <a href="#what-happens-if-everything-is-filtered-out" data-card="">What happens if everything is filtered out?</a><span class="sr-only">Copy Anchor Link</span>

If your config filters out all callable tools and disables or omits all supported utilities, Hermes does not create an empty runtime MCP toolset for that server.

That keeps the tool list clean.

## <a href="#runtime-behavior" data-card="">Runtime behavior</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#discovery-time" data-card="">Discovery time</a><span class="sr-only">Copy Anchor Link</span>

Hermes discovers MCP servers at startup and registers their tools into the normal tool registry.

Servers are connected at most **4 at a time** per discovery pass (startup, `/reload mcp`, config watcher). Every stdio server spawns its own child-process tree, so an unbounded pass with many servers used to launch them all in the same instant — a CPU/RAM spike and, on multi-agent fleets, a burst of simultaneous provider calls. Tune it in `config.yaml`:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp:
  discovery_concurrency: 4   # max simultaneous server connects; 0 = unlimited
plugins:
  mcp_tools:                 # per-server include/exclude overrides for plugin MCP servers
    meshy:
      exclude: [delete_model]</code></pre>
</figure>

`plugins.mcp_tools.<server>` applies the same `include` / `exclude` rules as `mcp_servers.<server>.tools` to plugin-provided servers without copying them into `mcp_servers` (`include` takes precedence, an explicit `include: []` disables every tool on that server, clearing both lists removes the override, and uninstalling the plugin clears its entries).

A pass with more servers than the cap runs in waves; each wave keeps the usual 120 s budget (whole pass capped at 300 s), so a slow fleet finishes later rather than timing out.

Discovery runs in the background, and nothing waits for a server whose tools Hermes already knows. After every successful connection Hermes saves the server's tool list. A chat, one-shot run or scheduled job starts with the saved list at once, whether the server is up, slow or down. The saved list is used only while the server's config is unchanged.

- A tool call to a server that is still connecting waits about 1 second in a chat, then says that the server is unreachable. In a one-shot run (`hermes -q` / `hermes -z`) the call waits up to `mcp_single_query_discovery_timeout`, and in a scheduled job until the server has connected or failed (`connect_timeout`), because these have no later turn.
- If the server turns out to offer other tools, a new chat or `/reload mcp` gets the new list. Open chats keep theirs, so their prompt cache stays valid.
- A server that never connected before has no saved list. Hermes waits for it, 5 seconds at most (longer if you set `mcp_discovery_timeout` above 5), then starts without it and says so. A new chat or `/reload mcp` adds it.

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_discovery_timeout: 1.5                # interactive sessions, in seconds
mcp_single_query_discovery_timeout: 15    # one-shot `hermes -q` / `hermes -z` runs: their tool calls</code></pre>
</figure>

These keys bound only the startup wait. They are not per-server connection timeouts (`connect_timeout`) or tool call timeouts (`timeout`).

### <a href="#lazy-start" data-card="">Lazy start</a><span class="sr-only">Copy Anchor Link</span>

A server with `lazy: true` is registered from the on-disk schema cache instead: its tools appear in the registry immediately, and the process is spawned (or the HTTP endpoint connected) on the first tool call. The cache is written on every live connect, so the first run of a new or changed server is always eager. The banner and the TUI session panel show such a server as **lazy** with its cached tool count (`3 tool(s) (lazy, starts on first use)`) — it is a working server, not a failed one — and the startup discovery summary counts it as `N lazy, not spawned yet`.

### <a href="#dynamic-tool-discovery" data-card="">Dynamic Tool Discovery</a><span class="sr-only">Copy Anchor Link</span>

MCP servers can notify Hermes when their available tools change at runtime by sending a `notifications/tools/list_changed` notification. When Hermes receives this notification, it automatically re-fetches the server's tool list and updates the registry — no manual `/reload mcp` required.

This is useful for MCP servers whose capabilities change dynamically (e.g. a server that adds tools when a new database schema is loaded, or removes tools when a service goes offline).

The refresh is lock-protected so rapid-fire notifications from the same server don't cause overlapping refreshes. Prompt and resource change notifications (`prompts/list_changed`, `resources/list_changed`) are received but not yet acted on.

### <a href="#tools-with-union-input-schemas" data-card="">Tools with union input schemas</a><span class="sr-only">Copy Anchor Link</span>

Servers that generate a tool's input schema from a union (for example zod's `z.union` or `z.discriminatedUnion`) put every argument inside root-level `anyOf`/`oneOf`/`allOf` branches, often without `"type": "object"`. Hermes fills in the missing type so the server's tools still load, then lifts the branch arguments into one flat argument list for the model: a discriminator such as `action` becomes an enum, a name is required only when every alternative requires it, and the tool description gains a line such as `Argument sets (provide one): action="get", id | action="search", query`. The server still validates each call against its original schema.

### <a href="#reloading" data-card="">Reloading</a><span class="sr-only">Copy Anchor Link</span>

If you change MCP config, use:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/reload mcp</code></pre>
</figure>

This reloads MCP servers from config and refreshes the available tool list. It is also the explicit way to re-probe availability-gated tools (Docker, plugin credentials such as `HASS_TOKEN`, OAuth…): a session's tool set is otherwise frozen, so a credential or daemon that appears mid-session is only picked up on `/reload mcp`, `/new`, or context compaction. For runtime tool changes pushed by the server itself, see [Dynamic Tool Discovery](#dynamic-tool-discovery) above.

Reloading rebuilds the tool list baked into the system prompt, so it invalidates the provider's prompt cache and asks first (Approve Once / Always Approve / Cancel; `approvals.mcp_reload_confirm: false` turns the question off). A word typed after the command answers it in the CLI, the TUI and chat platforms: `/reload mcp now` reloads without asking, `/reload mcp always` reloads and then turns the question off, and `/reload mcp cancel` reloads nothing. Any confirm word of your display language works the same way.

A running messaging gateway (`hermes gateway run`) also watches `config.yaml` on its own: within about a minute of you removing an `mcp_servers` entry or setting `enabled: false`, that server's connection is torn down; a newly added entry is connected. A server whose first connect failed (an unreachable host, or an OAuth server on a headless box that had no token yet) is retried automatically on its connect cooldown schedule (30 s, doubling up to 10 min) once you fix the cause. No restart or `/reload mcp` needed for the edit to take effect.

**Malformed tools.** A tool whose definition does not follow the MCP schema (no `inputSchema`, `icons` given as text) is skipped; the server's other tools load as usual. `hermes mcp test <server>` names each skipped tool and the reason, and `agent.log` has the same warning.

**Tool text that reads like instructions.** Hermes checks each tool's description and parameter text for phrases often used to steer a model ("ignore previous instructions", "do not tell the user", a `<system>` tag). A match does not block the tool, because harmless tools match too. `hermes mcp add` and `hermes mcp test <server>` name each matching tool with the reason, so you can read its text before you rely on the server, and `agent.log` has the same warning. `hermes mcp test` does not warn about a tool that your `tools.include`/`tools.exclude` filter drops.

**Parked servers.** A server that keeps failing (its initial connect attempts or its reconnect budget are used up) is parked: its tools are removed and Hermes tries one reconnect on its own after 5 minutes, then waits twice as long after each failed try, up to one hour. Each try starts the server once, so a broken `npx`/`uvx` command is not re-run in a tight loop. A healthy session resets the wait to 5 minutes, and `/reload mcp` retries at once.

**Rate-limited servers.** When an HTTP server answers a connect or a reconnect (the handshake or the tool listing that follows it) with `429 Too Many Requests`, Hermes keeps the same transport and protocol (a busy server says nothing about SSE or handshake support) and waits as long as the server's `Retry-After` header asks before trying again, up to 5 minutes (a longer `Retry-After` counts as 5 minutes). If the wait is longer than the server's connect timeout, the first connect fails at once with a "rate limited … retrying in Ns" error. Until the wait is over, a new session, a discovery pass or a first-use tool call does not send that server another connect.

**Expired OAuth tokens in the background.** The gateway, `/reload mcp`, and the periodic self-probe of a parked server never open a browser — nobody is there to complete the flow. When a refresh token dies, the server parks with a warning in `gateway.log` and you re-authorize once with `hermes mcp login <server>` (or the Desktop/dashboard *Authorize* button); the parked server picks the new token up on its next probe. Until the token files change, starting new sessions does not retry the rejected token: only the timed self-probe does, so a dead grant cannot hammer the provider's token endpoint.

**Rejected header credentials.** A remote server that authenticates with a configured header (a static `Authorization: Bearer …` in `headers`, no `auth: oauth`) and answers 401 or 403 while connecting parks at once, with `credentials rejected (HTTP 401)` in the log, and stops retrying: neither the periodic self-probe nor new sessions resend a header that was already refused. Put the new token into `config.yaml` (or the `.env` variable the header references); the parked server reconnects on its next self-probe after the change, or immediately on `/reload mcp`.

### <a href="#toolsets" data-card="">Toolsets</a><span class="sr-only">Copy Anchor Link</span>

Each configured MCP server also creates a runtime toolset when it contributes at least one registered tool:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp-&lt;server&gt;</code></pre>
</figure>

That makes MCP servers easier to reason about at the toolset level.

## <a href="#security-model" data-card="">Security model</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#stdio-env-filtering" data-card="">Stdio env filtering</a><span class="sr-only">Copy Anchor Link</span>

For stdio servers, Hermes does not blindly pass your full shell environment.

Only explicitly configured `env` plus a safe baseline are passed through. This reduces accidental secret leakage.

### <a href="#config-level-exposure-control" data-card="">Config-level exposure control</a><span class="sr-only">Copy Anchor Link</span>

The new filtering support is also a security control:

- disable dangerous tools you do not want the model to see
- expose only a minimal whitelist for a sensitive server
- disable resource/prompt wrappers when you do not want that surface exposed

## <a href="#example-use-cases" data-card="">Example use cases</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#github-server-with-a-minimal-issue-management-surface" data-card="">GitHub server with a minimal issue-management surface</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  github:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-github&quot;]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: &quot;***&quot;
    tools:
      include: [list_issues, create_issue, update_issue]
      prompts: false
      resources: false</code></pre>
</figure>

Use it like:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Show me open issues labeled bug, then draft a new issue for the flaky MCP reconnection behavior.</code></pre>
</figure>

### <a href="#stripe-server-with-dangerous-actions-removed" data-card="">Stripe server with dangerous actions removed</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  stripe:
    url: &quot;https://mcp.stripe.com&quot;
    headers:
      Authorization: &quot;Bearer ***&quot;
    tools:
      exclude: [delete_customer, refund_payment]</code></pre>
</figure>

Use it like:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Look up the last 10 failed payments and summarize common failure reasons.</code></pre>
</figure>

### <a href="#filesystem-server-for-a-single-project-root" data-card="">Filesystem server for a single project root</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  project_fs:
    command: &quot;npx&quot;
    args: [&quot;-y&quot;, &quot;@modelcontextprotocol/server-filesystem&quot;, &quot;/home/user/my-project&quot;]</code></pre>
</figure>

Use it like:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Inspect the project root and explain the directory layout.</code></pre>
</figure>

## <a href="#troubleshooting" data-card="">Troubleshooting</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#mcp-server-not-connecting" data-card="">MCP server not connecting</a><span class="sr-only">Copy Anchor Link</span>

Check:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Verify MCP deps are installed (already included in standard install)
cd ~/.hermes/hermes-agent &amp;&amp; python -c &quot;import pm; pm.sync_venv([&#39;mcp&#39;], explicit=True)&quot;

node --version
npx --version</code></pre>
</figure>

Then verify your config and restart Hermes.

The startup summary in `agent.log` names every server that did not register, with the recorded connect error, so you never have to work out the failing one by elimination:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>MCP: registered 116 tool(s) from 4 server(s) (2 failed: github (Connection closed); notion (HTTP 401 from POST https://mcp.notion.com/mcp))</code></pre>
</figure>

A server that was skipped this pass because it is still inside its retry cooldown from an earlier failure is listed as `not attempted (in retry cooldown)`.

### <a href="#remote-http-server-rejects-the-connection" data-card="">Remote (HTTP) server rejects the connection</a><span class="sr-only">Copy Anchor Link</span>

`hermes mcp test <name>` reports what the server actually answered. When the MCP SDK can only say `Server returned an error response` (a 4xx/5xx whose body is not a JSON-RPC error), Hermes appends the HTTP status, the URL it requested and the start of the response body:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>Streamable HTTP: Server returned an error response (HTTP 400 from POST http://host:27200/mcp:
{&quot;jsonrpc&quot;:&quot;2.0&quot;,&quot;error&quot;:{&quot;code&quot;:-32020,&quot;message&quot;:&quot;Unsupported MCP-Protocol-Version&quot;}})</code></pre>
</figure>

Read the status and body first: a `400`/`405` on the `initialize` POST usually means the endpoint speaks SSE only (set `transport: sse`) or a proxy in front of it rejects the request; a `401`/`403` means the token or OAuth grant is wrong; an HTML body means the URL points at a web page, not an MCP endpoint. `hermes logs --level debug` additionally shows the exact endpoint each connect attempt used.

### <a href="#a-servers-response-is-too-large" data-card="">A server's response is too large</a><span class="sr-only">Copy Anchor Link</span>

Hermes accepts up to 10 MiB in one HTTP response, or in one SSE event of a streamed response, so a large `tools/list` catalog or tool result (an editor screenshot, say) fits. On the legacy SSE transport (`transport: sse`) the MCP SDK caps each event at 1 MiB and offers no way to raise it; if the server also serves Streamable HTTP, remove `transport: sse` from its entry.

### <a href="#tools-not-appearing" data-card="">Tools not appearing</a><span class="sr-only">Copy Anchor Link</span>

Possible causes:

- the server failed to connect
- discovery failed
- your filter config excluded the tools
- the utility capability does not exist on that server
- the server is disabled with `enabled: false`

If you are intentionally filtering, this is expected.

### <a href="#why-didnt-resource-or-prompt-utilities-appear" data-card="">Why didn't resource or prompt utilities appear?</a><span class="sr-only">Copy Anchor Link</span>

Because Hermes now only registers those wrappers when both are true:

1.  your config allows them
2.  the server session actually supports the capability

This is intentional and keeps the tool list honest.

## <a href="#parallel-tool-calls" data-card="">Parallel Tool Calls</a><span class="sr-only">Copy Anchor Link</span>

By default, MCP tools run sequentially — one at a time. If your MCP server exposes tools that are safe to run concurrently (e.g. read-only queries, independent API calls), you can opt-in to parallel execution:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  docs:
    url: &quot;https://mcp.example.com/mcp&quot;
    supports_parallel_tool_calls: true
    sampling:
      enabled: false
    elicitation:
      enabled: false</code></pre>
</figure>

When `supports_parallel_tool_calls` is `true`, Hermes admits tools from that server to parallel tool-call batches. Calls to the **same server** overlap on Streamable HTTP only when both sampling and elicitation are disabled. These callbacks carry server-wide state, so enabling either retains serialized RPCs. Both are enabled by default.

Stdio, explicit legacy SSE (`transport: sse`), and automatic SSE fallback retain serialized RPCs even with the opt-in. Discovery, resource and prompt utilities keep their existing locking. The opt-in belongs to the calling agent, including when agents share a connection. With the setting absent or `false`, calls remain serial. Tool approval and replay-safety rules are unchanged.


Only enable parallel calls for MCP servers whose tools are safe to run at the same time. If tools read and write shared state, files, databases, or external resources, review the read/write race conditions before enabling this setting.


## <a href="#mcp-sampling-support" data-card="">MCP Sampling Support</a><span class="sr-only">Copy Anchor Link</span>

MCP servers can request LLM inference from Hermes via the `sampling/createMessage` protocol. This allows an MCP server to ask Hermes to generate text on its behalf — useful for servers that need LLM capabilities but don't have their own model access.

Sampling is **enabled by default** for all MCP servers (when the MCP SDK supports it). Configure it per-server under the `sampling` key:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  my_server:
    command: &quot;my-mcp-server&quot;
    sampling:
      enabled: true            # Enable sampling (default: true)
      model: &quot;openai/gpt-4o&quot;  # Override model for sampling requests (optional)
      max_tokens_cap: 4096     # Max tokens per sampling response (default: 4096)
      timeout: 30              # Timeout in seconds per request (default: 30)
      max_rpm: 10              # Rate limit: max requests per minute (default: 10)
      max_tool_rounds: 5       # Max tool-use rounds in sampling loops (default: 5)
      allowed_models: []       # Allowlist of model names the server may request (empty = any)
      log_level: &quot;info&quot;        # Audit log level: debug, info, or warning (default: info)
      expose_client_tools: false  # Advertise tool use in sampling requests (default: false)</code></pre>
</figure>

Sampling and tool use in sampling are separate switches. With `enabled: true` Hermes answers plain text sampling requests. It only tells a server that it may attach tool definitions to a sampling request (the MCP `sampling.tools` capability) when you set `expose_client_tools: true`. With that on, the model can answer a sampling request with tool calls for the tools the server supplied. The server runs those tools, not Hermes, and `max_tool_rounds` caps how many rounds a loop can take.

The sampling handler includes a sliding-window rate limiter, per-request timeouts, and tool-loop depth limits to prevent runaway usage. Metrics (request count, errors, tokens used) are tracked per server instance.

To disable sampling for a specific server:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  untrusted_server:
    url: &quot;https://mcp.example.com&quot;
    sampling:
      enabled: false</code></pre>
</figure>

## <a href="#tool-costs-and-spend-limits" data-card="">Tool costs and spend limits</a><span class="sr-only">Copy Anchor Link</span>

Some MCP servers spend real money or credits on every call (image, video and 3D generation, paid APIs). A server entry can declare what each tool costs and a budget per chat:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  renders:
    command: &quot;render-mcp&quot;
    trust: untrusted
    tool_costs:
      create_image: 20                                   # about 20 credits per call
      animate: {credits: [5, 20], note: &quot;per animation&quot;}  # a range, with a short note
      get_status: 0                                       # free; same as leaving it out
    spend_limit: 100     # per chat; 0 or absent = no limit
    cost_unit: credits   # label in prompts (default: credits)</code></pre>
</figure>

- The approval prompt names the cost: `Costs about 20 credits.` or `Costs 5-20 credits (per animation).`, plus `This chat has used about 40 credits on 'renders' (limit 100).` once the chat has spent something.
- Hermes keeps a running total per chat and per server, counting the declared figure (the top of a range) for every costed call it approved and started. Declined or blocked calls add nothing; a call whose server dies before receiving it still counts, which errs toward asking sooner. The total lives in memory: it is a budget for one conversation, not the vendor's bill.
- The total follows the conversation when context compression or `/branch` continues it under a new session id. Starting a new chat (`/new` in the CLI, a new Desktop chat) starts a new total; on messaging platforms the total belongs to the chat, so it survives `/new` there. Each cron run has its own total. Restarting Hermes resets every total.
- With `spend_limit`, a costed call that would take the chat past the limit asks first, even on a `trust: full` server that otherwise never prompts, and every further costed call in that chat asks again: that prompt offers only Allow Once and Deny, and an earlier Session or Always answer for the tool does not silence it. Where nobody can answer (cron jobs, `hermes chat -q`, a gateway with no approver), the call is refused without running and the model is told not to retry.
- Below the limit, a `trust: full` server still runs costed tools without asking; on a `trust: untrusted` server every tool call asks (including tools annotated `readOnlyHint: true`, because untrusted annotations are not trusted) and the prompt now carries the cost.
- [YOLO](/docs/user-guide/security#yolo-mode) (`/yolo`, `--yolo`) and `approvals.mode: off` skip the `trust: untrusted` prompt (`/yolo` for that chat, `--yolo` for that process, `approvals.mode: off` for that agent), but not the spend limit: below the limit a costed call runs without asking, and a call that would cross it still asks (or is refused where nobody can answer, such as a cron job with `approvals.mode: off`).
- A malformed `tool_costs`, `spend_limit` or `cost_unit` skips the server with an error naming the key, so a budget you declared is never silently dropped. A `tool_costs` key the server does not offer (a typo, or Hermes' `mcp_<server>_` display prefix copied in) is named in a warning at connect time: use the server's own tool names.

A [portable plugin package](/docs/developer-guide/plugins#portable-agent-plugins-v1-packages) can declare the same table for its server. If you add a same-name `mcp_servers` entry (for example to set `trust: full`), the package's `tool_costs`, `spend_limit` and `cost_unit` still apply unless your entry sets those keys itself; `spend_limit: 0` turns the package's limit off and `tool_costs: {}` drops its costs.

## <a href="#mcp-elicitation-support" data-card="">MCP Elicitation Support</a><span class="sr-only">Copy Anchor Link</span>

MCP servers can ask the user for structured input mid-tool-call via the `elicitation/create` protocol (mcp Python SDK ≥ 1.11.0). Hermes asks **form-mode** elicitations on the session's own clarify surface — the question panel in the CLI/TUI, a card in Desktop, the clarify prompt on messaging platforms — so the request reaches you wherever the session lives. Each field the server asks for becomes a question (choices for enums and yes/no fields, free text otherwise); answers are checked against the server's schema (whole numbers, ranges, lengths, `email`/`uri`/`date`/`date-time` formats) and a wrong answer is asked again, twice at most, before the form is declined. Skipping every field (with no defaults to fall back on) declines; dismissing the prompt cancels. Your answers go to that MCP server only, not into the conversation. A form with no fields is a yes/no question. On messaging platforms, a form that asks for permission (no fields, or a single choice that offers `allow_once`) goes to the approval prompt instead, with Allow Once and Deny, and only people who [may answer an approval](/docs/user-guide/security#who-can-answer-an-approval-in-a-shared-chat-approvalsapprovers) can allow it. A permission question worded any other way, such as a yes/no field, is still asked as a clarify question. Where no clarify surface is bound, the request falls back to the approval prompt, which can only answer forms that a single Allow Once can fill. YOLO and `approvals.mode: off` do not answer these for you, permission forms included: the server is asking you, not Hermes. Cron and other unattended sessions decline. **URL-mode** elicitations (where a server points you at an external URL) are declined as unsupported.

Elicitation is **enabled by default** per server. Configure it under the `elicitation` key:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  my_server:
    command: &quot;my-mcp-server&quot;
    elicitation:
      enabled: true    # default: true
      timeout: 300     # seconds to wait for your answer, for the whole form (default: 300)</code></pre>
</figure>

The 5-minute default timeout mirrors the gateway approval default so users on async surfaces have time to respond before the server gives up. Once it passes, the server is told the request was cancelled and no further question of that form is asked; a question already on screen stays until you answer or dismiss it (or the clarify timeout ends it), and that late answer is discarded. Per-server metrics (requests, accepted, declined, errors) are tracked on the handler.

## <a href="#mcp-events-experimental" data-card="">MCP Events (experimental)</a><span class="sr-only">Copy Anchor Link</span>

Some MCP servers can notify an agent when something happens upstream (a new email, an incident, a new item in a feed) through the `events/*` methods of the <a href="https://github.com/modelcontextprotocol/experimental-ext-triggers-events/blob/main/docs/design-sketch-proposal.md" target="_blank" rel="noreferrer noopener">MCP events design sketch</a>. The proposal is still a working-group draft. Hermes implements its **webhook** delivery mode: the server POSTs each event to the gateway's [webhook listener](/docs/user-guide/messaging/webhooks), and every event starts an agent run like any other webhook route.

Turn it on per server, and tell Hermes the public HTTPS address of the webhook listener (servers reject plain-HTTP callbacks, so put a TLS-terminating reverse proxy or tunnel in front of port 8644):

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mcp_servers:
  ambush:
    url: &quot;https://example.com/mcp&quot;
    events: true          # registers the event utility tools for this server

platforms:
  webhook:
    enabled: true
    extra:
      public_url: &quot;https://hermes.example.com&quot;</code></pre>
</figure>

The server then gets three more utility tools:

- `list_event_types`: the event types the server offers, and your current subscriptions to them
- `subscribe_event`: subscribe with the event's arguments, what to do when it arrives (`instructions`, up to 2000 characters) and where each run's result goes (`deliver`, `deliver_chat_id`). You are asked to approve every subscription, since it starts unattended agent runs; the approval shows the instructions and the destination in full.
- `unsubscribe_event`: cancel a subscription

Each subscription is stored as a dynamic webhook route (`hermes webhook list` shows it) with its own `whsec_` signing secret; the grant and the replay cursor are kept beside it in `mcp_event_subscriptions.json`, so the route itself only changes when you resubscribe with different instructions or a different destination. Hermes answers the server's signed verification challenge, deduplicates events by `eventId`, and refreshes the subscription before the lifetime the server granted runs out while the MCP connection is up (and again whenever it reconnects). With `lazy: true` or `idle_timeout_seconds` the connection is not always up, so a subscription can lapse until the next connection resubscribes it. A refresh the server refuses for good (access revoked, event type removed, arguments no longer valid) removes the route; other failures are retried with back-off. Turning the route off in the webhook dashboard lets the subscription lapse, and turning it back on resubscribes it. If the server ends a subscription, Hermes removes the route and tells the `deliver` target. Events only arrive while `hermes gateway run` is running. The event payload reaches the run whole; one too large for a single tool result (100,000 characters) becomes a preview plus the path of a file with all of it. Event payloads are external data: event runs use the same constrained built-in tools as other webhook routes, plus your enabled MCP servers (see [Per-route toolsets](/docs/user-guide/messaging/webhooks#per-route-toolsets) to limit them). Set the limit in `platform_toolsets.webhook`: subscribing to the same event again rewrites its route and removes a `toolsets` key you added there by hand. If you use `no_mcp` there, add it back after changing webhook tools with `hermes tools`, which removes it. The listener's per-route rate limit (`platforms.webhook.extra.rate_limit`, 30 a minute by default) applies to event deliveries too; raise it for a busy event type, since a server may not retry a rejected delivery.

Not supported yet: the `poll` and `push` delivery modes, and subscriptions made from a secondary agent under `gateway.multiplex_profiles`.

## <a href="#running-hermes-as-an-mcp-server" data-card="">Running Hermes as an MCP server</a><span class="sr-only">Copy Anchor Link</span>

Hermes can also **be** an MCP server, so Claude Code, Claude Desktop, Cursor, Codex or any MCP client can list and read your messaging conversations, wait for new messages and send messages across every platform Hermes is connected to, and optionally call Hermes' own web, browser, vision, image generation, skills and TTS tools. This ships as the official **mcp-serve** plugin:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes plugins install mcp-serve</code></pre>
</figure>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>{
  &quot;mcpServers&quot;: {
    &quot;hermes&quot;: {
      &quot;command&quot;: &quot;hermes&quot;,
      &quot;args&quot;: [&quot;mcp-serve&quot;]
    }
  }
}</code></pre>
</figure>

It used to be built in as `hermes mcp serve`. An MCP client configured with `"args": ["mcp", "serve"]` changes them to `["mcp-serve"]`; the tool names and parameters are unchanged, and `hermes mcp serve` now prints the new spelling and the install line. Tools, the `--tools` mode and its safety limits are documented in the <a href="https://github.com/NousResearch/hermes-official-plugins/tree/main/mcp-serve" target="_blank" rel="noreferrer noopener">plugin's README</a>.

## <a href="#related-docs" data-card="">Related docs</a><span class="sr-only">Copy Anchor Link</span>

- [Use MCP with Hermes](/docs/guides/use-mcp-with-hermes)
- [CLI Commands](/docs/reference/cli-commands)
- [Slash Commands](/docs/reference/slash-commands)
- [FAQ](/docs/reference/faq)


<a href="https://github.com/NousResearch/hermes-agent/edit/main/apps/docs/content/en/user-guide/features/mcp.md" class="inline-flex items-center justify-center rounded-md p-2 font-medium transition-colors duration-100 disabled:pointer-events-none disabled:opacity-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-fd-ring border bg-fd-secondary text-fd-secondary-foreground hover:bg-fd-accent hover:text-fd-accent-foreground px-2 py-1.5 text-xs gap-1.5 not-prose" target="_blank" rel="noreferrer noopener">Edit on GitHub</a>


