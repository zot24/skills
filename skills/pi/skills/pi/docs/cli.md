> Source: https://pi.dev/docs/latest/cli



# Command Line


This page documents Pi's built-in command-line commands and options. Run `pi --help` or append `--help` to a command for the exact interface in your installed version. The top-level help also includes options registered by loaded extensions.

``` code-snippet-module_root__tK5do
pi [options] [--] [@files...] [messages...]
pi install <source> [options]
pi remove <source> [options]
pi uninstall <source> [options]
pi update [target] [options]
pi list
pi config [options]
pi auth login <provider> [--api-key] [--no-browser]
pi auth logout <provider>
pi auth <check|print-api-key|print-bearer-token> [options]
pi mcp <add|remove|list|login|logout> [options]
```


## Invocation and output


``` code-snippet-module_root__tK5do
pi
pi --print "Summarize this repository"
git diff | pi --print "Review this change"
pi --mode json "Inspect this repository" > events.jsonl
```

With terminal stdin and stdout, Pi opens the terminal UI unless `--print`, `--mode json`, or `--mode rpc` selects another interface. When either stream is redirected and neither JSON nor RPC mode is selected, Pi uses print mode. See <a href="/pi/latest/cli-integration" class="link-module_root__svb26" data-variant="default">CLI Integration</a> for choosing between interactive, print, JSON, RPC, and SDK integration.


| Input       | Behavior                                           |
|-------------|----------------------------------------------------|
| `message`   | Provide an initial prompt                          |
| `@path`     | Include a text file or image in the first prompt   |
| Piped stdin | Prepend its contents to the first prompt           |
| `--`        | Stop option parsing so a prompt can begin with `-` |


Pi resolves `@path` from the current working directory. The working directory also controls project configuration, resource discovery, and session grouping.

`--print` controls whether Pi runs once and exits. `--mode` selects the output interface. `--mode text` does not force one-shot execution when stdin and stdout are terminals; use `--print` for that behavior.


| Option | Behavior |
|----|----|
| `-p`, `--print` | Run the supplied prompts, write the final assistant text to stdout, then exit |
| `--mode text` | Select text output; still open the terminal UI when stdin and stdout are terminals |
| `--mode json` | Run the supplied prompts, write JSONL events to stdout, then exit |
| `--mode rpc` | Read JSONL commands from stdin and write responses and events to stdout until shutdown |
| `--export <input> [output]` | Export a session file to HTML and exit; derive the destination when `output` is omitted |


RPC mode rejects `@file` arguments. JSON and RPC modes reserve stdout for protocol records. See <a href="/pi/latest/json" class="link-module_root__svb26" data-variant="default">JSON Event Stream</a> and <a href="/pi/latest/rpc" class="link-module_root__svb26" data-variant="default">RPC Protocol</a>.


## Models


``` code-snippet-module_root__tK5do
pi --model sonnet:high
```

See <a href="/pi/latest/models" class="link-module_root__svb26" data-variant="default">Choose a Model</a> for model selection and <a href="/pi/latest/providers" class="link-module_root__svb26" data-variant="default">Providers</a> for credentials.

- `--provider <name>`  
  Restricts `--model` lookup to one provider. It requires `--model`.
- `--model <pattern>`  
  Selects by exact ID or fuzzy ID/name match. It accepts `provider/id` and an optional `:<thinking>` suffix. If several providers match, Pi prefers the one with credentials, otherwise it asks for `--provider`.
- `--api-key <key>`  
  Uses a non-persistent API-key override. It requires a model selected through `--model` or `--models`. It does not choose between providers that offer the same model.
- `--thinking <level>`  
  Sets `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, or `max`. It overrides a `--model` suffix and is clamped to the model's capabilities.
- `--models <patterns>`  
  Sets a comma-separated scope for startup and cycling. It accepts exact IDs, fuzzy matches, case-insensitive globs, and optional `:<thinking>` suffixes. A model offered by several providers is added for each, with a warning.
- `--list-models [search]`  
  Lists available models, optionally filtered by a fuzzy search, then exits.


## Sessions


``` code-snippet-module_root__tK5do
pi --continue
```

See <a href="/pi/latest/sessions" class="link-module_root__svb26" data-variant="default">Sessions and Context</a> for resuming, forking, naming, and storing sessions.

- `-c`, `--continue`  
  Continues the most recent session for the current directory.
- `-r`, `--resume`  
  Opens the session selector and resumes the chosen session in its working directory. Press Tab to include sessions from other directories.
- `--session <path|id>`  
  Opens a session by file path or full/partial ID, and resumes it in its working directory. If the ID only matches sessions stored for another directory, Pi offers to fork it into the current directory instead.
- `--session-id <id>`  
  Opens the current directory's existing session with the ID, or creates it otherwise. IDs accept letters, numbers, `.`, `_`, and `-`.
- `--fork <path|id>`  
  Forks a session, chosen by file path or full/partial ID, into a new session in the current directory.
- `--session-dir <dir>`  
  Overrides storage and lookup. It takes precedence over `PI_CODING_AGENT_SESSION_DIR` and the `sessionDir` setting.
- `--agent-dir <dir>`  
  Uses `<dir>` as the config directory (settings, auth, models, resources, and the default session storage) instead of `~/.pi/agent`. It takes precedence over `PI_CODING_AGENT_DIR` and is passed on to processes Pi starts. Works with subcommands too, such as `pi --agent-dir <dir> install <source>`.
- `--no-session`  
  Uses an in-memory session that is not persisted.
- `-n`, `--name <name>`  
  Sets the session display name.

Constraints:

- Session IDs must start and end with a letter or number.
- `--fork` cannot be combined with `--session`, `--continue`, `--resume`, or `--no-session`.
- `--session-id` cannot be combined with `--session`, `--continue`, or `--resume`. Combine it with `--fork` to choose the new ID.


## Tools


``` code-snippet-module_root__tK5do
pi --tools read,grep,find,ls --print "Review this project"
```

See <a href="/pi/latest/settings#tools" class="link-module_root__svb26" data-variant="default">Settings</a> for configuring the default tool selection.

- `-t`, `--tools <list>`  
  Replaces the default selection with a comma-separated allowlist of built-in, extension, or custom tools. Entries are tool names or patterns where `*` matches any characters. MCP tools are kept unless an entry starts with `mcp__` (see <a href="#mcp-tools" class="link-module_root__svb26" data-variant="default">MCP tools</a>). A list of only `+name` and `-name` entries is not an allowlist; it changes the default selection instead.
- `-xt`, `--exclude-tools <list>`  
  Disables comma-separated tool names or patterns after all other selection options, MCP tools included.
- `-nbt`, `--no-builtin-tools`  
  Disables default built-in tools while retaining extension and custom tools.
- `-nt`, `--no-tools`  
  Starts with all built-in, extension, custom, and MCP tools disabled.

Default enabled tools are `read`, `bash`, `edit`, and `write`, unless `defaultTools` changes them. `--tools` with plain names replaces the whole selection, so name every tool you want. Like `defaultTools`, it also accepts a list of only `+name` and `-name` entries, which adds tools to or removes them from the default selection: `pi --tools +codemode,-write` keeps the other default tools, enables `codemode`, and disables `write`. These entries take exact tool names, not `*` patterns; use `--exclude-tools` to disable tools by pattern. Plain names and `+name`/`-name` entries cannot be mixed. `/reload` enables tools newly added to `defaultTools`, but a tool removed with `-name` stays removed.


`--tools` selects the tools declared to the model. It does not remove MCP tools, whose reach is set by their <a href="/pi/latest/mcp#control-tool-exposure" class="link-module_root__svb26" data-variant="default">exposure</a>: `pi --tools read,codemode` keeps every MCP tool callable from codemode scripts. An MCP tool that no entry names or matches is never declared directly, whatever its exposure; only `tool_search`, if listed, can load it. Once an entry starts with `mcp__`, `--tools` filters MCP tools too, so this keeps only the tools of the `radius` server:

``` code-snippet-module_root__tK5do
pi --tools read,bash,codemode,'mcp__radius__*'
```

The MCP resource tools (`list_mcp_resources`, `list_mcp_resource_templates`, `read_mcp_resource`) count as MCP tools. To remove MCP tools, use `--exclude-tools 'mcp__*'` or <a href="#resource-options" class="link-module_root__svb26" data-variant="default"><code class="inline-code-module_root__fGvLx" data-variant="soft">--no-mcp</code></a>.


| Built-in     | Purpose                                           |
|--------------|---------------------------------------------------|
| `read`       | Read text files and supported images              |
| `bash`       | Run shell commands                                |
| `powershell` | Run PowerShell commands on Windows                |
| `edit`       | Apply exact text replacements to an existing file |
| `write`      | Create or overwrite a file                        |
| `grep`       | Search file contents                              |
| `find`       | Find paths using glob patterns                    |
| `ls`         | List directory contents                           |


Built-in extensions add two more tools. They are off by default; the MCP extension turns them on when an MCP server needs them (see <a href="/pi/latest/mcp#control-tool-exposure" class="link-module_root__svb26" data-variant="default">MCP</a>). To enable them yourself, name them in `--tools` or `defaultTools`.


| Built-in extension | Purpose |
|----|----|
| `codemode` | Run JavaScript that calls the other tools, for example in parallel with `Promise.allSettled`; only the script's output reaches the model |
| `tool_search` | Search tools that are not declared to the model (`codemode` and `deferred` exposure, such as MCP tools) and declare the matches for the next call |


### Enable codemode


To turn on `codemode` for every session, add it to the default tools in `~/.pi/agent/settings.json` or a project's `.pi/settings.json`:

``` code-snippet-module_root__tK5do
{
  "defaultTools": ["+codemode"]
}
```

This keeps `read`, `bash`, `edit`, and `write` and adds `codemode`. For one invocation, add it with `--tools`:

``` code-snippet-module_root__tK5do
pi --tools +codemode
```

Codemode is useful without MCP: scripts can run several tool calls in parallel, filter large output before it reaches the model, call decision models such as TypeSafe's Jev through `models.classify()` (see <a href="/pi/latest/models#use-decision-models" class="link-module_root__svb26" data-variant="default">Use decision models</a>), and generate images through `models.generateImages()` (see <a href="/pi/latest/models#use-image-models" class="link-module_root__svb26" data-variant="default">Use image models</a>).


### How codemode works


Scripts run in a QuickJS sandbox and reach the other tools through `tools.<name>(args)`. <a href="/pi/latest/codemode" class="link-module_root__svb26" data-variant="default">Codemode</a> describes the script API, how tools are listed and found, the `store()` and `models` globals, and the limits.


### Tool search


`tool_search` is off by default; enable it with `"defaultTools": ["+tool_search"]` or `--tools`. It uses the same ranking as `searchTools()` over tools that are not declared yet and declares the matches for the next model call. Loaded tools are recorded in the session like other tool changes, so they stay declared on that branch.


## Resources


``` code-snippet-module_root__tK5do
pi --extension ./review.ts
```

See <a href="/pi/latest/configuration" class="link-module_root__svb26" data-variant="default">Configuration</a> for conventional directories and project trust, <a href="/pi/latest/settings#resources" class="link-module_root__svb26" data-variant="default">Settings</a> for configured paths, and <a href="/pi/latest/packages" class="link-module_root__svb26" data-variant="default">Pi Packages</a> for package sources.

- `-e`, `--extension <path>`  
  Loads an extension file or directory, or a built-in extension such as `builtin:mcp`, and is repeatable.
- `-ne`, `--no-extensions`  
  Disables discovered, configured, and built-in extensions. Explicit `-e` paths still load, so `pi -ne -e builtin:mcp` keeps only the built-in MCP support.
- `--no-mcp`  
  Disables the built-in MCP support for this run: no servers connect, and there are no MCP tools or `/mcp`. It does not affect an extension that replaces the built-in MCP support.
- `--skill <path>`  
  Loads a skill file or directory and is repeatable.
- `-ns`, `--no-skills`  
  Disables discovered and configured skills. Explicit `--skill` paths still load.
- `--prompt-template <path>`  
  Loads a prompt-template file or directory and is repeatable.
- `-np`, `--no-prompt-templates`  
  Disables discovered and configured templates. Explicit `--prompt-template` paths still load.
- `--theme <path>`  
  Loads a theme file or directory and is repeatable.
- `--use-theme <name[/name]>`  
  Selects the initial interactive theme for this run.
- `--no-themes`  
  Disables discovered and configured themes. Explicit `--theme` paths still load.
- `-nc`, `--no-context-files`  
  Disables `AGENTS.md` and `CLAUDE.md` discovery.

Resource paths apply only to the current process. Relative paths resolve from the current working directory.


## Prompts and process


``` code-snippet-module_root__tK5do
pi --append-system-prompt ./instructions.md
```

See <a href="/pi/latest/configuration" class="link-module_root__svb26" data-variant="default">Configuration</a> for saved configuration, <a href="/pi/latest/security#understand-project-trust" class="link-module_root__svb26" data-variant="default">Security</a> for project trust, and <a href="/pi/latest/environment-variables" class="link-module_root__svb26" data-variant="default">Environment Variables</a> for process controls.

- `--system-prompt <text|path>`  
  Replaces the default system prompt with text or the contents of an existing file.
- `--append-system-prompt <text|path>`  
  Appends text or an existing file to the system prompt and is repeatable.
- `--tui-mode <mode>`  
  Uses `fullscreen` (default) or `regular` terminal mode.
- `--verbose`  
  Shows verbose interactive startup information, overriding `quietStartup`.
- `-a`, `--approve`  
  Trusts project-local configuration and resources for this process.
- `-na`, `--no-approve`  
  Ignores trust-gated project-local configuration and resources for this process.
- `--offline`  
  Disables automatic network activity, including model catalog refreshes. Equivalent to `PI_OFFLINE=1`.
- `-h`, `--help`  
  Shows help, including flags registered by loaded extensions, then exits.
- `-v`, `--version`  
  Shows the Pi version, then exits.

Extensions may register additional long-form options. Unknown short options are rejected.


## Package commands


``` code-snippet-module_root__tK5do
pi install npm:@scope/package
```

See <a href="/pi/latest/packages" class="link-module_root__svb26" data-variant="default">Pi Packages</a> for source formats, filtering, installation, and project scope.


### Common tasks


| Task                                    | Command               |
|-----------------------------------------|-----------------------|
| Install a package                       | `pi install <source>` |
| List configured packages                | `pi list`             |
| Remove a package and its settings entry | `pi remove <source>`  |
| Configure which package resources load  | `pi config`           |


Add `--local` or `-l` to `install`, `remove`, `uninstall`, or `config` to use project settings instead of global settings.


### Update Pi or packages


Running `pi update` without a target updates Pi itself.


| Task                                 | Command                  |
|--------------------------------------|--------------------------|
| Update Pi                            | `pi update`              |
| Update all installed packages        | `pi update --extensions` |
| Update one installed package         | `pi update <source>`     |
| Refresh model catalogs               | `pi update --models`     |
| Update Pi and all installed packages | `pi update --all`        |


Add `--force` to reinstall Pi when the selected update includes Pi.

`pi update` cannot update Pi when another package manager provides it, such as Nix. Update Pi with that package manager, for example `nix profile upgrade pi`. Package and model catalog updates still work.


#### Custom update command


If a wrapper or another package manager provides Pi, set `PI_SELF_UPDATE_COMMAND` so `pi update` runs its update command:

``` code-snippet-module_root__tK5do
export PI_SELF_UPDATE_COMMAND="mise use -g npm:{packageName}@{version}"
```

`pi update` runs it only when pi.dev has a newer release, replacing `{packageName}`, `{version}`, and `{installSpec}` (`{packageName}@{version}`) with that release. The value is split on spaces. For arguments with spaces, use the `selfUpdateCommand` setting in `~/.pi/agent/settings.json` instead, an argv array such as `["nix", "profile", "upgrade", "pi"]`.


### Aliases and command options


- `pi uninstall <source>` is an alias for `pi remove <source>`.
- `pi update --self`, `pi update self`, and `pi update pi` are aliases for `pi update`.
- `pi update --extension <source>` is an alias for `pi update <source>`.
- `-a`, `--approve` trusts project-local files for one command. `-na`, `--no-approve` ignores trust-gated project-local files.
- Append `-h` or `--help` to a command for its exact usage and option constraints.


## Credential commands


`pi auth login <provider>` logs in to a provider in the terminal and exits, without starting a session. It signs in with an account and opens the browser, like `/login <provider>`. Providers without account sign-in ask for an API key. Logging in to Radius also adds the Radius MCP server to `~/.pi/agent/mcp.json` when no global server uses that login yet. It requires an interactive terminal.


| Option | Description |
|----|----|
| `--api-key` | Save an API key instead of signing in with an account; the key is read without echoing it |
| `--no-browser` | Do not open a browser; use the provider's other sign-in method, such as a device code, for example over SSH. Asks when there are several. Not allowed with `--api-key` |


`pi auth logout <provider>` removes the credentials that `pi auth login` or `/login` stored, like `/logout`. Environment variables and `models.json` config are unchanged. It exits with status `0` when nothing is stored, so it is safe to repeat.

``` code-snippet-module_root__tK5do
pi auth login radius
pi auth logout radius
pi auth check --provider openai --json
```

The other authentication commands require `--provider <provider>` or `--model <model>`. See <a href="/pi/latest/providers" class="link-module_root__svb26" data-variant="default">Providers</a> for supported methods.


| Command | Description |
|----|----|
| `pi auth check` | Print `ready`, `not_ready`, or `invalid`; exit with status `0`, `1`, or `2`, respectively |
| `pi auth print-api-key` | Print the resolved API key |
| `pi auth print-bearer-token` | Print a resolved OAuth bearer token |


| Option | Applies to | Description |
|----|----|----|
| `--provider <provider>` | All | Resolve credentials for a provider |
| `--model <model>` | All | Resolve credentials from a model; may be combined with `--provider` |
| `--json` | `auth check` | Write the structured result as JSON |
| `--credentials` | `auth check` | Emit the resolved credential when ready |
| `--no-refresh` | `auth check` | Do not refresh expired OAuth credentials; refresh is the default |
| `--min-expiry <duration>` | `print-bearer-token` | Require remaining token lifetime using `ms`, `s`, `m`, or `h`, such as `30m` |


Credential-printing commands write secrets to stdout.


## MCP commands


These commands work outside a session, so agents can run them through `bash`. See <a href="/pi/latest/mcp" class="link-module_root__svb26" data-variant="default">MCP Servers</a>.


| Command | Description |
|----|----|
| `pi mcp add <server> [options] -- <command> [args...]` | Add or replace a stdio server in `mcp.json`; `--env KEY=VALUE` (repeatable) and `--cwd <dir>` set its environment and working directory. Arguments after the command are passed to it |
| `pi mcp add <server> [options] --url <url>` | Add or replace a streamable HTTP server; `--header KEY=VALUE` (repeatable), `--bearer-token-env-var <NAME>` (sends `Authorization: Bearer ${NAME}`), `--oauth-client-id`, `--oauth-client-secret`, `--oauth-callback-port`, `--oauth-client-name`, and `--oauth-client-registration` (`auto`, `cimd`, or `dcr`) configure authentication |
| `pi mcp remove <server>` | Remove a server from `mcp.json`; stored OAuth credentials are kept |
| `pi mcp list [--json]` | Connect to every enabled server and print its state, tools, and errors; exit with `1` when a config entry is invalid or an enabled server is not connected |
| `pi mcp login <server> [-l] [--timeout <seconds>]` | Sign in to an OAuth server: open the authorization page and wait for the browser; a terminal also accepts the pasted redirect URL. `--timeout` limits the whole sign-in, including requests to the authorization server (default 300 seconds). `-l` requires the server to be defined in the project's `.pi/mcp.json` |
| `pi mcp logout <server> [-l]` | Delete the stored OAuth credentials of a server |


`add` and `remove` change `~/.pi/agent/mcp.json`, or `.pi/mcp.json` in the current directory with `--local` (`-l`). `add` also takes `--exposure <mode>` (see <a href="/pi/latest/mcp#control-tool-exposure" class="link-module_root__svb26" data-variant="default">Exposure</a>) and `--description <text>` and does not connect; run `pi mcp list` to check the server.

Project `.pi/mcp.json` files are only read for projects that are already trusted.


