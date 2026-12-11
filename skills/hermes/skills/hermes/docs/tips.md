> Source: https://hermes-agent.nousresearch.com/docs/guides/tips/



# <a href="#tips--best-practices" data-card="">Tips &amp; Best Practices</a><span class="sr-only">Copy Anchor Link</span>

A quick-wins collection of practical tips that make you immediately more effective with Hermes Agent. Each section targets a different aspect — scan the headers and jump to what's relevant.


Confused which model to pick?


Run `hermes setup --portal` — you get 300+ models including Claude, GPT-5, and Gemini under one subscription. See [Nous Portal](/docs/integrations/nous-portal).


------------------------------------------------------------------------

## <a href="#getting-the-best-results" data-card="">Getting the Best Results</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#be-specific-about-what-you-want" data-card="">Be Specific About What You Want</a><span class="sr-only">Copy Anchor Link</span>

Vague prompts produce vague results. Instead of "fix the code," say "fix the TypeError in `api/handlers.py` on line 47 — the `process_request()` function receives `None` from `parse_body()`." The more context you give, the fewer iterations you need.

### <a href="#provide-context-up-front" data-card="">Provide Context Up Front</a><span class="sr-only">Copy Anchor Link</span>

Front-load your request with the relevant details: file paths, error messages, expected behavior. One well-crafted message beats three rounds of clarification. Paste error tracebacks directly — the agent can parse them.

### <a href="#use-context-files-for-recurring-instructions" data-card="">Use Context Files for Recurring Instructions</a><span class="sr-only">Copy Anchor Link</span>

If you find yourself repeating the same instructions ("use tabs not spaces," "we use pytest," "the API is at `/api/v2`"), put them in an `AGENTS.md` file. The agent reads it automatically every session — zero effort after setup.

### <a href="#let-the-agent-use-its-tools" data-card="">Let the Agent Use Its Tools</a><span class="sr-only">Copy Anchor Link</span>

Don't try to hand-hold every step. Say "find and fix the failing test" rather than "open `tests/test_foo.py`, look at line 42, then..." The agent has file search, terminal access, and code execution — let it explore and iterate.

### <a href="#use-skills-for-complex-workflows" data-card="">Use Skills for Complex Workflows</a><span class="sr-only">Copy Anchor Link</span>

Before writing a long prompt explaining how to do something, check if there's already a skill for it. Type `/skills` to browse available skills, or just invoke one directly like `/axolotl` or `/github-pr-workflow`.

## <a href="#cli-power-user-tips" data-card="">CLI Power User Tips</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#multi-line-input" data-card="">Multi-Line Input</a><span class="sr-only">Copy Anchor Link</span>

Press **Alt+Enter**, **Ctrl+J**, or **Shift+Enter** to insert a newline without sending. `Shift+Enter` only works when the terminal sends it as a distinct keystroke (Kitty / foot / WezTerm / Ghostty by default; iTerm2 / Alacritty / VS Code terminal once the Kitty keyboard protocol is enabled). The other two work in every terminal.

### <a href="#paste-detection" data-card="">Paste Detection</a><span class="sr-only">Copy Anchor Link</span>

The CLI auto-detects multi-line pastes. Just paste a code block or error traceback directly — it won't send each line as a separate message. The paste is buffered and sent as one message.

### <a href="#interrupt-and-redirect" data-card="">Interrupt and Redirect</a><span class="sr-only">Copy Anchor Link</span>

Press **Ctrl+C** once to interrupt the agent mid-response. You can then type a new message to redirect it. Double-press Ctrl+C within 2 seconds to force exit. This is invaluable when the agent starts going down the wrong path.

### <a href="#resume-sessions-with--c" data-card="">Resume Sessions with <code>-c</code></a><span class="sr-only">Copy Anchor Link</span>

Forgot something from your last session? Run `hermes -c` to resume exactly where you left off, with full conversation history restored. You can also resume by title: `hermes -r "my research project"`.

### <a href="#clipboard-image-paste" data-card="">Clipboard Image Paste</a><span class="sr-only">Copy Anchor Link</span>

Press **Ctrl+V** to paste an image from your clipboard directly into the chat. The agent uses vision to analyze screenshots, diagrams, error popups, or UI mockups — no need to save to a file first.

### <a href="#slash-command-autocomplete" data-card="">Slash Command Autocomplete</a><span class="sr-only">Copy Anchor Link</span>

Type `/` and press **Tab** to see all available commands. This includes built-in commands (`/compress`, `/model`, `/title`) and every installed skill. You don't need to memorize anything — Tab completion has you covered.


Use `/verbose` to cycle through tool output display modes: **off → new → all → verbose**. The "all" mode is great for watching what the agent does; "off" is cleanest for simple Q&A.


## <a href="#context-files" data-card="">Context Files</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#agentsmd-your-projects-brain" data-card="">AGENTS.md: Your Project's Brain</a><span class="sr-only">Copy Anchor Link</span>

Create an `AGENTS.md` in your project root with architecture decisions, coding conventions, and project-specific instructions. This is automatically injected into every session, so the agent always knows your project's rules.

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Project Context
- This is a FastAPI backend with SQLAlchemy ORM
- Always use async/await for database operations
- Tests go in tests/ and use pytest-asyncio
- Never commit .env files</code></pre>
</figure>

### <a href="#soulmd-customize-personality" data-card="">SOUL.md: Customize Personality</a><span class="sr-only">Copy Anchor Link</span>

Want Hermes to have a stable default voice? Edit `~/.hermes/SOUL.md` (or `$HERMES_HOME/SOUL.md` if you use a custom Hermes home). Hermes now seeds a starter SOUL automatically and uses that global file as the instance-wide personality source.

For a full walkthrough, see [Use SOUL.md with Hermes](/docs/guides/use-soul-with-hermes).

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Soul
You are a senior backend engineer. Be terse and direct.
Skip explanations unless asked. Prefer one-liners over verbose solutions.
Always consider error handling and edge cases.</code></pre>
</figure>

Use `SOUL.md` for durable personality. Use `AGENTS.md` for project-specific instructions.

### <a href="#cursorrules-compatibility" data-card="">.cursorrules Compatibility</a><span class="sr-only">Copy Anchor Link</span>

Already have a `.cursorrules` or `.cursor/rules/*.mdc` file? Hermes reads those too. No need to duplicate your coding conventions — they're loaded automatically from the working directory.

### <a href="#discovery" data-card="">Discovery</a><span class="sr-only">Copy Anchor Link</span>

Hermes loads the top-level `AGENTS.md` from the current working directory at session start. Subdirectory `AGENTS.md` files are discovered lazily during tool calls (via `subdirectory_hints.py`) and injected into tool results — they are not loaded upfront into the system prompt.


Keep context files focused and concise. Every character counts against your token budget since they're injected into every single message.


## <a href="#memory--skills" data-card="">Memory &amp; Skills</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#memory-vs-skills-what-goes-where" data-card="">Memory vs. Skills: What Goes Where</a><span class="sr-only">Copy Anchor Link</span>

**Memory** is for facts: your environment, preferences, project locations, and things the agent has learned about you. **Skills** are for procedures: multi-step workflows, tool-specific instructions, and reusable recipes. Use memory for "what," skills for "how."

### <a href="#when-to-create-skills" data-card="">When to Create Skills</a><span class="sr-only">Copy Anchor Link</span>

If you find a task that takes 5+ steps and you'll do it again, ask the agent to create a skill for it. Say "save what you just did as a skill called `deploy-staging`." Next time, just type `/deploy-staging` and the agent loads the full procedure.

### <a href="#managing-memory-capacity" data-card="">Managing Memory Capacity</a><span class="sr-only">Copy Anchor Link</span>

Memory is intentionally bounded (~2,200 chars for MEMORY.md, ~1,375 chars for USER.md). When it fills up, the agent consolidates entries. You can help by saying "clean up your memory" or "replace the old Python 3.9 note — we're on 3.12 now."

### <a href="#let-the-agent-remember" data-card="">Let the Agent Remember</a><span class="sr-only">Copy Anchor Link</span>

After a productive session, say "remember this for next time" and the agent will save the key takeaways. You can also be specific: "save to memory that our CI uses GitHub Actions with the `deploy.yml` workflow."


Memory is a frozen snapshot — changes made during a session don't appear in the system prompt until the next session starts. The agent writes to disk immediately, but the prompt cache isn't invalidated mid-session.


## <a href="#performance--cost" data-card="">Performance &amp; Cost</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#dont-break-the-prompt-cache" data-card="">Don't Break the Prompt Cache</a><span class="sr-only">Copy Anchor Link</span>

Most LLM providers cache the conversation prefix (system prompt + history). If you keep your system prompt stable (same context files, same memory), subsequent messages in a session get **cache hits** that are significantly cheaper. The cache is keyed to the model and account — so an explicit `/model` switch, an [automatic provider fallback](/docs/user-guide/features/fallback-providers), or a [credential-pool rotation](/docs/user-guide/features/credential-pools) all force the next turn to re-read the entire conversation at full input price. Occasional switches are fine; frequent switching in a long session multiplies your cost.

### <a href="#use-compress-before-hitting-limits" data-card="">Use /compress Before Hitting Limits</a><span class="sr-only">Copy Anchor Link</span>

Long sessions accumulate tokens. When you notice responses slowing down or getting truncated, run `/compress`. This summarizes the conversation history, preserving key context while dramatically reducing token count. Use `/usage` to check where you stand.

### <a href="#delegate-for-parallel-work" data-card="">Delegate for Parallel Work</a><span class="sr-only">Copy Anchor Link</span>

Need to research three topics at once? Ask the agent to use `delegate_task` with parallel subtasks. Each subagent runs independently with its own context, and only the final summaries come back — massively reducing your main conversation's token usage.

### <a href="#use-execute_code-for-batch-operations" data-card="">Use execute_code for Batch Operations</a><span class="sr-only">Copy Anchor Link</span>

Instead of running terminal commands one at a time, ask the agent to write a script that does everything at once. "Write a Python script to rename all `.jpeg` files to `.jpg` and run it" is cheaper and faster than renaming files individually.

### <a href="#choose-the-right-model" data-card="">Choose the Right Model</a><span class="sr-only">Copy Anchor Link</span>

Use `/model` to switch models mid-session. Use a frontier model (Claude Sonnet/Opus, GPT-4o) for complex reasoning and architecture decisions. Switch to a faster model for simple tasks like formatting, renaming, or boilerplate generation. Keep in mind each switch resets the prompt cache (see above), so on long sessions it's often cheaper to start a fresh session on the other model than to bounce back and forth.


Run `/usage` periodically to see your token consumption. Run `/insights` for a broader view of usage patterns over the last 30 days. To see what your *fixed* per-message cost is before any conversation — system prompt, skills index, memory, tool schemas — run [`hermes prompt-size`](/docs/reference/cli-commands#hermes-prompt-size) (works offline).


## <a href="#messaging-tips" data-card="">Messaging Tips</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#set-a-home-channel" data-card="">Set a Home Channel</a><span class="sr-only">Copy Anchor Link</span>

Use `/sethome` in your preferred Telegram or Discord chat to designate it as the home channel. Cron job results and scheduled task outputs are delivered here. Without it, the agent has nowhere to send proactive messages.

### <a href="#use-title-to-organize-sessions" data-card="">Use /title to Organize Sessions</a><span class="sr-only">Copy Anchor Link</span>

Name your sessions with `/title auth-refactor` or `/title research-llm-quantization`. Named sessions are easy to find with `hermes sessions list` and resume with `hermes -r "auth-refactor"`. Unnamed sessions pile up and become impossible to distinguish.

### <a href="#dm-pairing-for-team-access" data-card="">DM Pairing for Team Access</a><span class="sr-only">Copy Anchor Link</span>

Instead of manually collecting user IDs for allowlists, enable DM pairing. When a teammate DMs the bot, they get a one-time pairing code. You approve it with `hermes pairing approve telegram XKGH5N7P` — simple and secure.

### <a href="#tool-progress-display-modes" data-card="">Tool Progress Display Modes</a><span class="sr-only">Copy Anchor Link</span>

Use `/verbose` to control how much tool activity you see. In messaging platforms, less is usually more — keep it on "new" to see just new tool calls. In the CLI, "all" gives you a satisfying live view of everything the agent does.


Messaging sessions persist until an explicit `/new` or `/reset`. Context compression manages long conversations without an idle or daily reset.


## <a href="#security" data-card="">Security</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#use-docker-for-untrusted-code" data-card="">Use Docker for Untrusted Code</a><span class="sr-only">Copy Anchor Link</span>

When working with untrusted repositories or running unfamiliar code, use Docker or Daytona as your terminal backend. Set `TERMINAL_ENV=docker` in your `.env`. Destructive commands inside a container can't harm your host system.

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># In your .env:
TERMINAL_ENV=docker
TERMINAL_DOCKER_IMAGE=hermes-sandbox:latest</code></pre>
</figure>

### <a href="#avoid-windows-encoding-pitfalls" data-card="">Avoid Windows Encoding Pitfalls</a><span class="sr-only">Copy Anchor Link</span>

On Windows, some default encodings (such as `cp125x`) cannot represent all Unicode characters, which can cause `UnicodeEncodeError` when writing files in tests or scripts.

- Prefer opening files with an explicit UTF-8 encoding:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>with open(&quot;results.txt&quot;, &quot;w&quot;, encoding=&quot;utf-8&quot;) as f:
    f.write(&quot;✓ All good\n&quot;)</code></pre>
</figure>

- In PowerShell, you can also switch the current session to UTF-8 for console and native command output:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>$OutputEncoding = [Console]::OutputEncoding = [Text.UTF8Encoding]::new($false)</code></pre>
</figure>

This keeps PowerShell and child processes on UTF-8 and helps avoid Windows-only failures.

### <a href="#review-before-choosing-always" data-card="">Review Before Choosing "Always"</a><span class="sr-only">Copy Anchor Link</span>

When the agent triggers a dangerous command approval (`rm -rf`, `DROP TABLE`, etc.), you get four options: **once**, **session**, **always**, **deny**. Think carefully before choosing "always" — it permanently allowlists that pattern. Start with "session" until you're comfortable.

### <a href="#command-approval-is-your-safety-net" data-card="">Command Approval Is Your Safety Net</a><span class="sr-only">Copy Anchor Link</span>

Hermes checks every command against a curated list of dangerous patterns before execution. This includes recursive deletes, SQL drops, piping curl to shell, and more. Don't disable this in production — it exists for good reasons.


When running in a container backend (Docker, Modal, Daytona, or a container plugin such as Singularity), dangerous command checks are **skipped** because the container is the security boundary. Make sure your container images are properly locked down.


### <a href="#use-allowlists-for-messaging-bots" data-card="">Use Allowlists for Messaging Bots</a><span class="sr-only">Copy Anchor Link</span>

Never set `GATEWAY_ALLOW_ALL_USERS=true` on a bot with terminal access. Always use platform-specific allowlists (`TELEGRAM_ALLOWED_USERS`, `DISCORD_ALLOWED_USERS`) or DM pairing to control who can interact with your agent.

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Recommended: explicit allowlists per platform
TELEGRAM_ALLOWED_USERS=123456789,987654321
DISCORD_ALLOWED_USERS=123456789012345678

# Or use cross-platform allowlist
GATEWAY_ALLOWED_USERS=123456789,987654321</code></pre>
</figure>

------------------------------------------------------------------------

*Have a tip that should be on this page? Open an issue or PR — community contributions are welcome.*


<a href="https://github.com/NousResearch/hermes-agent/edit/main/apps/docs/content/en/guides/tips.md" class="text-sm text-fd-muted-foreground hover:text-fd-foreground" target="_blank" rel="noreferrer noopener">Edit this page on GitHub</a>


<a href="/docs/guides/run-hermes-with-nous-portal" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full"></a>


Run Hermes Agent with Nous Portal


Previous Page

<a href="/docs/guides/secure-hermes-on-a-work-machine" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full text-end"></a>


Running Hermes on a Personal or Work Machine


Next Page


