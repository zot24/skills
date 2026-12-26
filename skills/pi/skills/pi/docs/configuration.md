> Source: https://pi.dev/docs/latest/configuration



# Configuration


Pi supports user-level and project configuration. User-level configuration lives in the agent directory, which defaults to `~/.pi/agent`. Project configuration lives in `.pi` under the working directory and loads after <a href="/pi/latest/security#understand-project-trust" class="link-module_root__svb26" data-variant="default">project trust</a> is granted. The only exception is `sessionDir`, which Pi reads before resolving trust so it can locate sessions.

In interactive mode, use `/settings` to change common preferences. For other options, ask Pi to update the configuration or edit the relevant files directly. Run `/reload` after manually changing settings, keybindings, instructions, or resources.


## Agent directory


The agent directory is shown as `<agent-dir>` below. Set its location with the `PI_CODING_AGENT_DIR` environment variable or the SDK's <a href="/pi/latest/sdk" class="link-module_root__svb26" data-variant="default"><code class="inline-code-module_root__fGvLx" data-variant="soft">agentDir</code></a> option.


| Path | Responsibility |
|----|----|
| `<agent-dir>/settings.json` | User-level <a href="/pi/latest/settings" class="link-module_root__svb26" data-variant="default">settings</a>, including preferences, defaults, resource paths, and Pi package declarations. |
| `<agent-dir>/keybindings.json` | Custom terminal UI and application <a href="/pi/latest/keybindings" class="link-module_root__svb26" data-variant="default">keybindings</a>. |
| `<agent-dir>/mcp.json` | <a href="/pi/latest/mcp" class="link-module_root__svb26" data-variant="default">MCP servers</a> available in every project. |
| `<agent-dir>/models.json` | <a href="/pi/latest/models#configure-a-compatible-endpoint" class="link-module_root__svb26" data-variant="default">Compatible endpoints, models, and model overrides</a>. |
| `<agent-dir>/auth.json` | Saved API keys and OAuth credentials. |
| `<agent-dir>/AGENTS.override.md`, `AGENTS.md`, `AGENTS.MD`, `CLAUDE.md`, or `CLAUDE.MD` | User instructions applied across working directories. |
| `<agent-dir>/SYSTEM.md` | Replaces Pi’s default system prompt. |
| `<agent-dir>/APPEND_SYSTEM.md` | Adds instructions to Pi’s system prompt. |
| `<agent-dir>/extensions/` | User <a href="/pi/latest/extensions" class="link-module_root__svb26" data-variant="default">extensions</a>. |
| `<agent-dir>/skills/` | User <a href="/pi/latest/skills" class="link-module_root__svb26" data-variant="default">skills</a> and supporting files. |
| `<agent-dir>/prompts/` | User <a href="/pi/latest/prompt-templates" class="link-module_root__svb26" data-variant="default">prompt templates</a> exposed as slash commands. |
| `<agent-dir>/themes/` | User <a href="/pi/latest/themes" class="link-module_root__svb26" data-variant="default">theme</a> files. |


## Project `.pi` directory


| Path | Responsibility |
|----|----|
| `.pi/settings.json` | Project-level <a href="/pi/latest/settings" class="link-module_root__svb26" data-variant="default">settings</a>, resource paths, and Pi package declarations. |
| `.pi/mcp.json` | Project <a href="/pi/latest/mcp" class="link-module_root__svb26" data-variant="default">MCP servers</a>. |
| `.pi/SYSTEM.md` | Replaces the system prompt for the project. |
| `.pi/APPEND_SYSTEM.md` | Adds project-specific instructions to the system prompt. |
| <a href="https://github.com/earendil-works/pi/tree/f925ebc1f8d8ed718a105937e4647ceff3642ac2/.pi/extensions" class="link-module_root__svb26" data-variant="default"><code class="inline-code-module_root__fGvLx" data-variant="soft">.pi/extensions/</code></a> | Project extensions. |
| <a href="https://github.com/earendil-works/pi/tree/f925ebc1f8d8ed718a105937e4647ceff3642ac2/.pi/skills" class="link-module_root__svb26" data-variant="default"><code class="inline-code-module_root__fGvLx" data-variant="soft">.pi/skills/</code></a> | Project skills and supporting files. |
| <a href="https://github.com/earendil-works/pi/tree/f925ebc1f8d8ed718a105937e4647ceff3642ac2/.pi/prompts" class="link-module_root__svb26" data-variant="default"><code class="inline-code-module_root__fGvLx" data-variant="soft">.pi/prompts/</code></a> | Project prompt templates exposed as slash commands. |
| `.pi/themes/` | Project theme files. |


For `SYSTEM.md` and `APPEND_SYSTEM.md`, the trusted project file takes precedence over the corresponding agent-directory file. Files with the same name are not combined.


## Context files


Context files are separate from project `.pi` configuration. Pi loads them from the agent directory, the working directory, and its parent directories. A context file applies whenever Pi runs in its directory or anywhere below it.

An `AGENTS.override.md` replaces `AGENTS.md` or `CLAUDE.md` only in the same directory. It does not suppress context files from the agent directory or other directories.

Context-file discovery does not require project trust.


