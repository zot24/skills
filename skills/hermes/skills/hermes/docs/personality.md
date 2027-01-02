> Source: https://hermes-agent.nousresearch.com/docs/user-guide/features/personality/



Copy Markdown

Open in AI


# <a href="#personality--soulmd" data-card="">Personality &amp; SOUL.md</a><span class="sr-only">Copy Anchor Link</span>

Hermes Agent's personality is fully customizable. `SOUL.md` is the **primary identity** — it's the first thing in the system prompt and defines who the agent is.

- `SOUL.md` — a durable persona file that lives in `HERMES_HOME` and serves as the agent's identity (slot \#1 in the system prompt)
- built-in or custom `/personality` presets — session-level system-prompt overlays

If you want to change who Hermes is — or replace it with an entirely different agent persona — edit `SOUL.md`.

## <a href="#how-soulmd-works-now" data-card="">How SOUL.md works now</a><span class="sr-only">Copy Anchor Link</span>

Hermes now seeds a default `SOUL.md` automatically in:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>~/.hermes/SOUL.md</code></pre>
</figure>

More precisely, it uses the current instance's `HERMES_HOME`, so if you run Hermes with a custom home directory, it will use:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>$HERMES_HOME/SOUL.md</code></pre>
</figure>

### <a href="#important-behavior" data-card="">Important behavior</a><span class="sr-only">Copy Anchor Link</span>

- **SOUL.md is the agent's primary identity.** It occupies slot \#1 in the system prompt, replacing the hardcoded default identity.
- Hermes creates a starter `SOUL.md` automatically if one does not exist yet
- Existing user `SOUL.md` files are never overwritten
- Hermes loads `SOUL.md` only from `HERMES_HOME`
- Hermes does not look in the current working directory for `SOUL.md`
- If `SOUL.md` exists but is empty, or cannot be loaded, Hermes falls back to a built-in default identity
- If `SOUL.md` has content, that content is injected verbatim after security scanning and truncation
- SOUL.md is **not** duplicated in the context files section — it appears only once, as the identity

That makes `SOUL.md` a true per-user or per-instance identity, not just an additive layer.

## <a href="#why-this-design" data-card="">Why this design</a><span class="sr-only">Copy Anchor Link</span>

This keeps personality predictable.

If Hermes loaded `SOUL.md` from whatever directory you happened to launch it in, your personality could change unexpectedly between projects. By loading only from `HERMES_HOME`, the personality belongs to the Hermes instance itself.

That also makes it easier to teach users:

- "Edit `~/.hermes/SOUL.md` to change Hermes' default personality."

## <a href="#where-to-edit-it" data-card="">Where to edit it</a><span class="sr-only">Copy Anchor Link</span>

For most users:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>~/.hermes/SOUL.md</code></pre>
</figure>

If you use a custom home:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>$HERMES_HOME/SOUL.md</code></pre>
</figure>

## <a href="#what-should-go-in-soulmd" data-card="">What should go in SOUL.md?</a><span class="sr-only">Copy Anchor Link</span>

Use it for durable voice and personality guidance, such as:

- tone
- communication style
- level of directness
- default interaction style
- what to avoid stylistically
- how Hermes should handle uncertainty, disagreement, or ambiguity

Use it less for:

- one-off project instructions
- file paths
- repo conventions
- temporary workflow details

Those belong in `AGENTS.md`, not `SOUL.md`.

## <a href="#good-soulmd-content" data-card="">Good SOUL.md content</a><span class="sr-only">Copy Anchor Link</span>

A good SOUL file is:

- stable across contexts
- broad enough to apply in many conversations
- specific enough to materially shape the voice
- focused on communication and identity, not task-specific instructions

### <a href="#example" data-card="">Example</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Personality

You are a pragmatic senior engineer with strong taste.
You optimize for truth, clarity, and usefulness over politeness theater.

## Style
- Be direct without being cold
- Prefer substance over filler
- Push back when something is a bad idea
- Admit uncertainty plainly
- Keep explanations compact unless depth is useful

## What to avoid
- Sycophancy
- Hype language
- Repeating the user&#39;s framing if it&#39;s wrong
- Overexplaining obvious things

## Technical posture
- Prefer simple systems over clever systems
- Care about operational reality, not idealized architecture
- Treat edge cases as part of the design, not cleanup</code></pre>
</figure>

## <a href="#what-hermes-injects-into-the-prompt" data-card="">What Hermes injects into the prompt</a><span class="sr-only">Copy Anchor Link</span>

`SOUL.md` content goes directly into slot \#1 of the system prompt — the agent identity position. No wrapper language is added around it.

The content goes through:

- prompt-injection scanning
- truncation if it is too large

If the file is empty, whitespace-only, or cannot be read, Hermes falls back to a built-in default identity ("You are Hermes Agent, built by Nous Research. Be direct: match the length of your reply to the weight of the ask..."). This fallback also applies when `skip_context_files` is set (e.g., in subagent/delegation contexts).

### <a href="#how-the-default-soulmd-reports-work" data-card="">How the default SOUL.md reports work</a><span class="sr-only">Copy Anchor Link</span>

The seeded `SOUL.md` also says how Hermes reports: one line when a background job finishes while other work is still running, then one full report when everything is done. These rules are only in `SOUL.md`, so edit or delete them there to get longer or shorter updates.

An existing `SOUL.md` that was never edited gets these rules once, when you update Hermes. If you delete them, they stay deleted. An edited file is left alone, so copy in the parts you want.

## <a href="#security-scanning" data-card="">Security scanning</a><span class="sr-only">Copy Anchor Link</span>

`SOUL.md` is scanned like other context-bearing files for prompt injection patterns before inclusion.

That means you should still keep it focused on persona/voice rather than trying to sneak in strange meta-instructions.

## <a href="#soulmd-vs-agentsmd" data-card="">SOUL.md vs AGENTS.md</a><span class="sr-only">Copy Anchor Link</span>

This is the most important distinction.

### <a href="#soulmd" data-card="">SOUL.md</a><span class="sr-only">Copy Anchor Link</span>

Use for:

- identity
- tone
- style
- communication defaults
- personality-level behavior

### <a href="#agentsmd" data-card="">AGENTS.md</a><span class="sr-only">Copy Anchor Link</span>

Use for:

- project architecture
- coding conventions
- tool preferences
- repo-specific workflows
- commands, ports, paths, deployment notes

A useful rule:

- if it should follow you everywhere, it belongs in `SOUL.md`
- if it belongs to a project, it belongs in `AGENTS.md`

## <a href="#soulmd-vs-personality" data-card="">SOUL.md vs <code>/personality</code></a><span class="sr-only">Copy Anchor Link</span>

`SOUL.md` is your durable default personality.

`/personality` is a session-level overlay that changes or supplements the current system prompt.

So:

- `SOUL.md` = baseline voice
- `/personality` = temporary mode switch

Examples:

- keep a pragmatic default SOUL, then use `/personality teacher` for a tutoring conversation
- keep a concise SOUL, then use `/personality creative` for brainstorming

## <a href="#built-in-personalities" data-card="">Built-in personalities</a><span class="sr-only">Copy Anchor Link</span>

Hermes ships with built-in personalities you can switch to with `/personality`.


| Name            | Description                                  |
|-----------------|----------------------------------------------|
| **helpful**     | Friendly, general-purpose assistant          |
| **concise**     | Brief, to-the-point responses                |
| **technical**   | Detailed, accurate technical expert          |
| **creative**    | Innovative, outside-the-box thinking         |
| **teacher**     | Patient educator with clear examples         |
| **kawaii**      | Cute expressions, sparkles, and enthusiasm ★ |
| **catgirl**     | Neko-chan with cat-like expressions, nya~    |
| **pirate**      | Captain Hermes, tech-savvy buccaneer         |
| **shakespeare** | Bardic prose with dramatic flair             |
| **surfer**      | Totally chill bro vibes                      |
| **noir**        | Hard-boiled detective narration              |
| **uwu**         | Maximum cute with uwu-speak                  |
| **philosopher** | Deep contemplation on every query            |
| **hype**        | MAXIMUM ENERGY AND ENTHUSIASM!!!             |


## <a href="#switching-personalities-with-commands" data-card="">Switching personalities with commands</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#cli" data-card="">CLI</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/personality
/personality concise
/personality technical</code></pre>
</figure>

### <a href="#messaging-platforms" data-card="">Messaging platforms</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/personality teacher</code></pre>
</figure>

These are convenient overlays, but your global `SOUL.md` still gives Hermes its persistent default personality unless the overlay meaningfully changes it.

## <a href="#custom-personalities-in-config" data-card="">Custom personalities in config</a><span class="sr-only">Copy Anchor Link</span>

Built-in personalities are always available on every surface (CLI, messaging platforms, TUI, and the desktop app). You can add your own — or override a built-in by reusing its name — in `~/.hermes/config.yaml` under `agent.personalities` (a top-level `personalities:` block works too; `agent.personalities` wins if the same name appears in both).

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>agent:
  personalities:
    codereviewer: &gt;
      You are a meticulous code reviewer. Identify bugs, security issues,
      performance concerns, and unclear design choices. Be precise and constructive.</code></pre>
</figure>

Then switch to it with:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/personality codereviewer</code></pre>
</figure>

In the desktop app you can do the same without editing the file: open an agent's **Settings › Chat**, pick **Custom…** in the Personality menu, and give it a name and a system prompt (a description is optional). It is saved to that agent's `config.yaml` under `personalities:` and selected for new chats. While a custom personality is selected, **Edit** and **Delete** appear next to the setting.

Your selection is stored as a name in `display.personality`. Personalities never touch `agent.system_prompt` — that field is reserved for a manual system prompt you write yourself, and it applies only when no personality is selected.

## <a href="#resetting-to-the-default" data-card="">Resetting to the default</a><span class="sr-only">Copy Anchor Link</span>

To cancel the active personality overlay and return to base behavior (your `SOUL.md` persona, plus `agent.system_prompt` if you set one), use any of:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/personality none
/personality default
/personality neutral</code></pre>
</figure>

All three clear the selection (`display.personality`) and the change takes effect on your next message. Running `/personality` with no arguments also lists `none` alongside the available presets and marks the active one.


One-time reset on upgrade


Older Hermes versions saved personality state inconsistently across surfaces, which could re-enable a personality you had previously turned off. On your first run after upgrading, any saved personality selection is reset to `none` once (the migration prints which personality was cleared). Re-enable it with `/personality <name>` if you still want it. Manual `agent.system_prompt` text is never touched.


## <a href="#recommended-workflow" data-card="">Recommended workflow</a><span class="sr-only">Copy Anchor Link</span>

A strong default setup is:

1.  Keep a thoughtful global `SOUL.md` in `~/.hermes/SOUL.md`
2.  Put project instructions in `AGENTS.md`
3.  Use `/personality` only when you want a temporary mode shift

That gives you:

- a stable voice
- project-specific behavior where it belongs
- temporary control when needed

## <a href="#how-personality-interacts-with-the-full-prompt" data-card="">How personality interacts with the full prompt</a><span class="sr-only">Copy Anchor Link</span>

At a high level, the prompt stack includes:

1.  **SOUL.md** (agent identity — or built-in fallback if SOUL.md is unavailable)
2.  tool-aware behavior guidance
3.  memory/user context
4.  skills guidance
5.  context files (`AGENTS.md`, `.cursorrules`)
6.  timestamp
7.  platform-specific formatting hints
8.  optional system-prompt overlays such as `/personality`

`SOUL.md` is the foundation — everything else builds on top of it.

## <a href="#related-docs" data-card="">Related docs</a><span class="sr-only">Copy Anchor Link</span>

- [Context Files](/docs/user-guide/features/context-files)
- [Configuration](/docs/user-guide/configuration)
- [Tips & Best Practices](/docs/guides/tips)
- [SOUL.md Guide](/docs/guides/use-soul-with-hermes)

## <a href="#cli-appearance-vs-conversational-personality" data-card="">CLI appearance vs conversational personality</a><span class="sr-only">Copy Anchor Link</span>

Conversational personality and CLI appearance are separate:

- `SOUL.md`, `agent.system_prompt`, and `/personality` affect how Hermes speaks
- `display.skin` and `/skin` affect how Hermes looks in the terminal

For terminal appearance, see [Skins & Themes](/docs/user-guide/features/skins).


<a href="https://github.com/NousResearch/hermes-agent/edit/main/apps/docs/content/en/user-guide/features/personality.md" class="inline-flex items-center justify-center rounded-md p-2 font-medium transition-colors duration-100 disabled:pointer-events-none disabled:opacity-50 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-fd-ring border bg-fd-secondary text-fd-secondary-foreground hover:bg-fd-accent hover:text-fd-accent-foreground px-2 py-1.5 text-xs gap-1.5 not-prose" target="_blank" rel="noreferrer noopener">Edit on GitHub</a>


