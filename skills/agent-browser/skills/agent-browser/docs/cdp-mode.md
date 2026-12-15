> Source: https://agent-browser.dev/cdp-mode



Menu


# CDP Mode


Copy for LLM


View Markdown


Connect to an existing browser via Chrome DevTools Protocol:


``` m-0
# Start Chrome with: google-chrome --remote-debugging-port=9222

# Connect once, then run commands without --cdp
agent-browser connect 9222
agent-browser snapshot
agent-browser tab
agent-browser close

# Or pass --cdp on each command
agent-browser --cdp 9222 snapshot
```


The session stays attached until `agent-browser close`. Later commands without a connection flag run against the same browser, as if you passed `--cdp` again. If that browser goes away, commands fail instead of launching a local one.

If the debugging port is not open yet, `connect` and `--cdp` wait up to 2 seconds for it before failing.

## <a href="#remote-websocket-urls" class="peer" data-card="">Remote WebSocket URLs</a>

Connect to remote browser services via WebSocket URL:


``` m-0
# Connect to remote browser service
agent-browser --cdp "wss://browser-service.com/cdp?token=..." snapshot

# Works with any CDP-compatible service
agent-browser --cdp "ws://localhost:9222/devtools/browser/abc123" open example.com

# Authenticated CDP WebSocket (e.g. Cloudflare Browser Rendering)
agent-browser --cdp "wss://api.cloudflare.com/.../devtools/browser" \
  --cdp-headers '{"Authorization":"Bearer YOUR_API_TOKEN"}' snapshot
```


The `--cdp` flag and `connect` accept:

- A port number (e.g., `9222`), which maps to `http://127.0.0.1:{port}/`
- An `http://` or `https://` URL
- A WebSocket URL (`ws://` or `wss://`) for remote browser services

Use `--cdp-headers` (or `AGENT_BROWSER_CDP_HEADERS`) when the service authenticates the WebSocket handshake instead of the URL. It takes a JSON object with string values and is sent on CDP HTTP discovery (`/json/version`, `/json/list`) and the WebSocket handshake, on direct BiDi WebSocket handshakes, and on WebDriver `/status` and session HTTP requests, for URLs and port numbers alike. It is separate from `--headers`, which sets HTTP headers on page requests. Headers go only to the endpoint they were given for: `AGENT_BROWSER_CDP_HEADERS` follows `AGENT_BROWSER_CDP`, so `--cdp <other>` or `connect <other>` does not send them to `<other>`. `--cdp-headers` goes with the endpoint the same command names, and alone it updates the endpoint the session is attached to. If the endpoint a command names is skipped because the session stays attached to another, its headers are dropped rather than sent to the attached endpoint.

A CDP target set in the environment (`AGENT_BROWSER_CDP`) or config (`cdp`) is a session default: it does not replace a browser that `connect` attached the session to.

For an `https://` CDP URL, discovery keeps the encryption of the input: requests go over `https://`/`wss://`, so credentials are never sent in plaintext, and there is no fallback to an unencrypted scheme. Only pass `--cdp-headers` with `http://`/`ws://` targets on networks you trust.

Root WebSocket endpoints accept query strings with or without an explicit slash, so both `wss://browser-service.com?token=...` and `wss://browser-service.com/?token=...` work.

## <a href="#webdriver-servers" class="peer" data-card="">WebDriver servers</a>

WebDriver Classic servers, such as Selenium Grid or Appium, work with `connect` and `--cdp` too. Pass the W3C WebDriver capabilities the server needs with `--capabilities <json>`:


``` m-0
agent-browser connect "http://grid.example.com:4444" --capabilities '{"browserName":"firefox"}'
```


agent-browser asks a WebDriver server for a BiDi session first and falls back to WebDriver Classic when the server does not offer BiDi. Classic sessions cover the core agent loop, including `set viewport`. Network interception, console and error streaming, and emulation beyond `set viewport` need CDP or WebDriver BiDi, while tracing and profiling require CDP. `AGENT_BROWSER_CAPABILITIES` (and config `capabilities`) applies only to the configured default `--cdp` or `--provider` endpoint; an ad hoc `connect <target>` needs an explicit `--capabilities <json>`.

## <a href="#attach-to-firefox" class="peer" data-card="">Attach to Firefox</a>

Firefox 150 or newer exposes WebDriver BiDi. Start it with a remote debugging port, then connect to that port. No Firefox preferences are needed:


``` m-0
firefox --remote-debugging-port 9222
agent-browser connect 9222
```


agent-browser detects the protocol on the wire, so you do not name it. A `ws://` or `wss://` URL is probed as CDP or BiDi. A port, or an `http://` URL with an explicit port, probes CDP discovery, then WebDriver `/status`, then a direct BiDi `/session` WebSocket. A root `http://` URL without an explicit port tries the root as a WebSocket first, then the same sequence. The session starts on the tab selected in Firefox, or on the first tab when none reports itself visible. `close` ends the BiDi session but leaves Firefox running. Firefox allows one BiDi client at a time, and `--auto-connect` does not support Firefox.

The BiDi connection is unencrypted. For remote Firefox, forward its port through an encrypted tunnel and connect to `127.0.0.1`. Firefox attach rejects `--allowed-domains`, `--pin-tab`, and `--ca-cert`, and ignores the options that describe a browser agent-browser launches (`--profile`, `--args`, `--extension`, `--allow-file-access`, `--webgpu`, `--headed`, `--executable-path`, `--no-xvfb`). `--user-agent` and `--download-path` apply to the attached Firefox in place, and `close` puts Firefox's own user agent and download location back.

## <a href="#auto-connect" class="peer" data-card="">Auto-Connect</a>

Use `--auto-connect` to automatically discover and connect to a running Chrome instance without specifying a port:


``` m-0
# Auto-discover running Chrome with remote debugging
agent-browser --auto-connect open example.com
agent-browser --auto-connect snapshot

# Or via environment variable
AGENT_BROWSER_AUTO_CONNECT=1 agent-browser snapshot
```


Auto-connect discovers Chrome by:

1.  Reading Chrome's `DevToolsActivePort` file from the default user data directory and connecting to its WebSocket endpoint, then HTTP discovery (`/json/version`, `/json/list`) for older Chrome versions
2.  Falling back to probing common debugging ports (9222, 9229)

Chrome 144+ shows a remote-debugging permission prompt on the first connection. Auto-connect waits up to 20 seconds for approval. If the prompt is still open after that, the command fails with a message asking you to approve it and retry, without opening a second prompt.

This is useful when:

- Chrome 144+ has remote debugging enabled via `chrome://inspect/#remote-debugging` (which uses a dynamic port)
- You want a zero-configuration connection to your existing browser
- You don't want to track which port Chrome is using

## <a href="#tab-pinning" class="peer" data-card="">Tab pinning</a>

When several sessions share one browser over CDP, each session remembers which tab it is bound to (by CDP target id, persisted across daemon restarts). A restarted daemon reattaches to the session's own tab instead of adopting whatever tab is currently active, which in a shared browser is usually another session's.

Pass `--pin-tab` (or set `AGENT_BROWSER_PIN_TAB=1`) to make the binding strict:


``` m-0
# Two agents sharing one Chrome, each pinned to its own tab
agent-browser --session agent1 --cdp 9222 --pin-tab open https://site-a.com
agent-browser --session agent2 --cdp 9222 --pin-tab open https://site-b.com
```


With `--pin-tab`:

- Attaching with no binding opens a fresh tab instead of adopting an existing one
- If the bound tab is closed, commands fail with a `tab_gone` error instead of silently acting on another tab. JSON responses carry `"code": "tab_gone"`, `data.targetId`, and optional `data.lastUrl`
- `tab list`, `tab new`, and `tab <ref>` still work in that state, so an agent can recover by binding a new tab
- Tabs opened by other sessions or the user never steal the pinned session's active tab
- Another session cannot take a pinned tab with `tab <ref>` while the pinning session is running; the switch fails with `tab_locked` naming the owner

Chrome throttles a pinned tab that is not the front tab of its window: its timers slow to about one per second and animation frames stop. Run `agent-browser tab keep live` in that session to keep the tab running while it is hidden. See <a href="/commands#background-tab-modes" class="font-normal text-gray-1000! underline decoration-1 decoration-gray-700 underline-offset-4 hover:text-gray-1000! hover:decoration-gray-1000 hover:opacity-100!">Background tab modes</a> for the cost, and for the Chrome flag that gives a browser you started yourself the full timer rate.

The flag is sticky per session: pass it once and later commands keep the strict semantics. Daemon restarts keep the pin; an explicit close releases it so other sessions can take the tab, and the next pinned command pins again. Pass `--no-pin-tab` to explicitly turn the pin off again. See <a href="/sessions" class="font-normal text-gray-1000! underline decoration-1 decoration-gray-700 underline-offset-4 hover:text-gray-1000! hover:decoration-gray-1000 hover:opacity-100!">Sessions</a> for the multi-session workflow and <a href="/commands" class="font-normal text-gray-1000! underline decoration-1 decoration-gray-700 underline-offset-4 hover:text-gray-1000! hover:decoration-gray-1000 hover:opacity-100!">Commands</a> for tab refs by CDP target id.

The structured `lastUrl` is emitted only for sanitized HTTP(S) URLs and `about:blank`. Credentials, query strings, and fragments are removed from HTTP(S) URLs, while opaque URLs such as `data:` are omitted. Batch JSON exposes the recovery object under `result`.

When re-running a shared-tab script such as the repro from \#1530, add `--pin-tab` to the first command for every session. Without it, `open` intentionally preserves the legacy behavior and navigates the shared active tab, so the original script still collides. The same rule applies when sessions attach with `--auto-connect` instead of `--cdp`.

## <a href="#color-scheme" class="peer" data-card="">Color scheme</a>

Use `--color-scheme` to set a persistent preference when connecting via CDP:


``` m-0
agent-browser --cdp 9222 --color-scheme dark open https://example.com
agent-browser --cdp 9222 snapshot  # stays in dark mode
```


Or set it globally via config or environment variable:


``` m-0
AGENT_BROWSER_COLOR_SCHEME=dark agent-browser --cdp 9222 open https://example.com
```


## <a href="#use-cases" class="peer" data-card="">Use cases</a>

This enables control of:

- Electron apps
- Chrome/Chromium with remote debugging
- WebView2 applications
- Remote browser services (via WebSocket URL)
- Any browser exposing a CDP endpoint

## <a href="#global-options" class="peer" data-card="">Global options</a>

| Option | Description |
|----|----|
| `--session <name>` | Use isolated session |
| `--profile <path>` | Persistent browser profile directory |
| `-p <provider>` | Browser provider (`browserbase`, `browseruse`, `kernel`, `browserless`, `agentcore`, or a configured `browser.provider` plugin) |
| `--headers <json>` | HTTP headers scoped to origin |
| `--executable-path` | Custom browser executable |
| `--args <args>` | Browser launch args. Commas inside a value are kept. |
| `--user-agent <ua>` | Custom User-Agent string |
| `--proxy <url>` | Proxy server URL |
| `--proxy-bypass <hosts>` | Hosts to bypass proxy |
| `--json` | JSON output for scripts |
| `--name, -n` | Locator name filter |
| `--exact` | Exact, case-sensitive match (accessible name for role) |
| `--headed` | Show browser window |
| `--cdp <port|url>` | CDP, WebDriver BiDi, or WebDriver Classic connection (port, `http(s)` URL, or WebSocket URL) |
| `--capabilities <json>` | W3C WebDriver capabilities for a WebDriver server, such as Selenium Grid or Appium |
| `--auto-connect` | Auto-discover and connect to running Chrome |
| `--no-auto-connect` | Return a session attached with `--auto-connect` to a local launch; also `--auto-connect false`. Overrides `AGENT_BROWSER_AUTO_CONNECT` and config `autoConnect` |
| `--pin-tab` | Pin the session to its bound tab (CDP, owned Firefox/BiDi and local Classic launches; rejected on attached external BiDi or WebDriver sessions) |
| `--no-pin-tab` | Disable a sticky pin previously enabled with `--pin-tab` |
| `--color-scheme <scheme>` | Persistent color scheme (`dark`, `light`, `no-preference`) |
| `--debug` | Debug output |

## <a href="#cloud-providers" class="peer" data-card="">Cloud providers</a>

Use the `-p` flag to connect to a cloud browser provider or configured `browser.provider` plugin instead of launching a local browser:


``` m-0
agent-browser -p browserbase open https://example.com
```


A `browser.provider` plugin that returns `directPage: true` connects to a page socket instead of a browser endpoint. Console messages, network requests, HAR recording, tracing, and profiling apply to that page.

See the <a href="/providers/browser-use" class="font-normal text-gray-1000! underline decoration-1 decoration-gray-700 underline-offset-4 hover:text-gray-1000! hover:decoration-gray-1000 hover:opacity-100!">Providers</a> section for setup and configuration of each built-in provider: <a href="/providers/browser-use" class="font-normal text-gray-1000! underline decoration-1 decoration-gray-700 underline-offset-4 hover:text-gray-1000! hover:decoration-gray-1000 hover:opacity-100!">Browser Use</a>, <a href="/providers/browserbase" class="font-normal text-gray-1000! underline decoration-1 decoration-gray-700 underline-offset-4 hover:text-gray-1000! hover:decoration-gray-1000 hover:opacity-100!">Browserbase</a>, <a href="/providers/browserless" class="font-normal text-gray-1000! underline decoration-1 decoration-gray-700 underline-offset-4 hover:text-gray-1000! hover:decoration-gray-1000 hover:opacity-100!">Browserless</a>, <a href="/providers/kernel" class="font-normal text-gray-1000! underline decoration-1 decoration-gray-700 underline-offset-4 hover:text-gray-1000! hover:decoration-gray-1000 hover:opacity-100!">Kernel</a>, and <a href="/providers/agentcore" class="font-normal text-gray-1000! underline decoration-1 decoration-gray-700 underline-offset-4 hover:text-gray-1000! hover:decoration-gray-1000 hover:opacity-100!">AgentCore</a>.


<a href="/network" class="group grid w-fit grid-cols-[auto_1fr] items-center gap-x-1.5 gap-y-1 text-gray-1000"><span class="text-gray-900 text-sm col-start-2">Previous</span><span class="row-start-2 font-medium col-start-2">Network</span></a><a href="/webmcp" class="group grid w-fit grid-cols-[1fr_auto] items-center gap-x-1.5 gap-y-1 justify-self-end text-right text-gray-1000"><span class="text-gray-900 text-sm col-start-1">Next</span><span class="row-start-2 font-medium col-start-1">WebMCP</span></a>


