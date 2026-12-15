> Source: https://honcho.dev/docs/v3/documentation/reference/cli.md

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://honcho.dev/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://honcho.dev/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# CLI Reference

> Command-line interface for Honcho — inspect workspaces, peers, sessions, and memory from your terminal

## Install

```bash uv (recommended) theme={null}
uv tool install honcho-cli
```

```bash uvx (ephemeral) theme={null}
uvx honcho-cli
```

This only installs the `honcho` command. It does not start a server. Use `honcho start --setup` (Docker + an LLM provider key) when you want a local stack.

## Quick Start

```bash theme={null}
honcho init                 # Honcho API key or browser login + server URL (talk *to* Honcho)
honcho install              # add Honcho to the AI agents on this machine (Claude Code, Codex, Hermes, OpenClaw, Pi, …)
honcho start --setup basic  # local stack: LLM provider key + Docker (not set by init)
honcho doctor               # verify your config + connectivity
honcho                      # show banner + command list
```

`honcho init` authenticates the CLI against a Honcho server. It does **not** configure the LLM key a local stack needs — that is `honcho start --setup`.

## Local stack

`honcho start --setup basic` is the fastest way to run Honcho on your machine. It does **not** require cloning the Honcho repo. The wizard prompts for an LLM provider and API key, writes them into the profile `.env`, pulls `ghcr.io/plastic-labs/honcho:latest`, **pins that digest**, and starts API + deriver + Postgres + Redis via Docker.

Default profile is `local` (`--profile` / `HONCHO_PROFILE`). First start copies the image `config.toml.example` into the profile directory; later starts leave that file alone so your edits persist — including when you re-pin the image. Delete `config.toml` yourself if you want a fresh copy from a new image. Pass `--image` to pin a different tag or digest. Ports bind to `127.0.0.1`; if 8000/5432/6379 are taken, the CLI remaps them (or pass `--api-port` / `--db-port` / `--redis-port`). Auth is off (`AUTH_USE_AUTH=false`).

Pass `--setup basic` or `--setup advanced` for an interactive wizard that writes curated LLM/feature overrides into the profile `.env` (environment variables win over `config.toml`). This is TTY-only. `basic` covers provider and chat model; `advanced` also covers embeddings, deriver/dialectic models, dreams, and deriver flush. Re-running `--setup` while the stack is up recreates the API and deriver containers.

This does **not** change `environmentUrl` in the shared config file. To talk to the local stack:

```bash theme={null}
HONCHO_BASE_URL=http://127.0.0.1:8000 honcho workspace list
honcho init --base-url http://127.0.0.1:8000   # persist local as the CLI default
```

```bash theme={null}
honcho start --setup basic
honcho start --setup advanced
LLM_OPENAI_API_KEY=sk-... honcho start   # skip the wizard if the key is already in the env
honcho status
honcho stop            # keep data
honcho stop --wipe     # also delete volumes
```

To **develop the server** (live reload, from-source image), see [Local Environment Setup](https://honcho.dev/docs/v3/contributing/self-hosting.md).

## Configuration

The CLI resolves config in this order: **flag → env var → config file → default**.

| Value | File key | Env var | Flag | Persisted? |
| - | - | - | - | - |
| API key | `apiKey` | `HONCHO_API_KEY` | — | Yes |
| API URL | `environmentUrl` | `HONCHO_BASE_URL` | — | Yes |
| Workspace | — | `HONCHO_WORKSPACE_ID` | `-w` / `--workspace` | No |
| Peer | — | `HONCHO_PEER_ID` | `-p` / `--peer` | No |
| Session | — | `HONCHO_SESSION_ID` | `-s` / `--session` | No |
| JSON output | — | `HONCHO_JSON` | `--json` | No |
| Update nag | — | `HONCHO_NO_UPDATE_CHECK` | — | No |
| Local stack | — | `HONCHO_PROFILE` | `--profile` | No |

### Persisted config

The CLI shares `~/.honcho/config.json` with sibling Honcho tools. It owns
`apiKey` and `environmentUrl` at the top level — everything else (`hosts`,
`sessions`, etc.) is written by other tools and left untouched on save.
On managed servers that advertise the device grant in OAuth metadata,
`honcho init` can log you in via the browser; tokens auto-refresh
and are stored under `oauth` without deleting a shared `apiKey`.

```json theme={null}
{
  "apiKey": "hch-v3-...",
  "environmentUrl": "https://api.honcho.dev",
  "hosts": { "claude_code": { "...": "..." } }
}
```

> [!NOTE]
>
> Per-command targeting (workspace / peer / session) is handled via `-w` / `-p` / `-s`
> flags or `HONCHO_*` env vars. **Not** persisted as CLI defaults. This is
> deliberate: every invocation is explicit about what it operates on.

### Runtime overrides

Workspace, peer, and session targeting are **per-command only** — pass flags or
`HONCHO_*` env vars on every invocation.

```bash theme={null}
# Per-command flags
honcho peer card -w prod -p user

# Or export once per shell
export HONCHO_WORKSPACE_ID=prod
export HONCHO_PEER_ID=user
honcho peer card

# One-off against a different server
HONCHO_BASE_URL=http://localhost:8000 honcho workspace list

# CI/CD — env vars only, no config file needed
export HONCHO_API_KEY=hch-v3-xxx
export HONCHO_BASE_URL=https://api.honcho.dev
honcho workspace list
```

## Output & exit codes

Every command adapts its output to the context:

* **TTY** — human-readable tables via Rich.
* **Piped or redirected** — JSON automatically (detected via `isatty`).
* **`--json` flag / `HONCHO_JSON=1`** — force JSON regardless of terminal.

Interactive sessions may print a one-line upgrade hint on stderr at most once a day when a newer `honcho-cli` is on PyPI (`uv tool upgrade honcho-cli`). JSON/piped output skips it; set `HONCHO_NO_UPDATE_CHECK=1` to disable it.

Collection commands emit JSON arrays; single-resource commands emit JSON objects. Errors are always structured:

```json theme={null}
{
  "error": {
    "code": "PEER_NOT_FOUND",
    "message": "Peer 'abc' not found in workspace 'my-ws'",
    "details": {"workspace_id": "my-ws", "peer_id": "abc"}
  }
}
```

| Exit code | Meaning |
| - | - |
| `0` | Success |
| `1` | Client error (bad input, resource not found) |
| `2` | Server error |
| `3` | Auth error (missing or invalid API key) |

CI pipelines and agent runtimes can branch on these without parsing stderr.

## Command reference

## honcho conclusion

List, search, create, and delete peer conclusions (Honcho's memory atoms).

> [accordion] create
>
> Create a conclusion.
>
> ```bash
> honcho conclusion create <content>
> ```
>
> **content** `string` *required*
>
> **--observer** `string`
>
> Observer peer ID.
>
> **--observed** `string`
>
> Observed peer ID.
>
> **--session** `string`
>
> Session context. Short alias: `-s`.

> [accordion] delete
>
> Delete a conclusion.
>
> ```bash
> honcho conclusion delete <conclusion_id>
> ```
>
> **conclusion\_id** `string` *required*
>
> **--observer** `string`
>
> Observer peer ID.
>
> **--observed** `string`
>
> Observed peer ID.
>
> **--yes** `boolean`
>
> Skip confirmation. Short alias: `-y`.

> [accordion] derived
>
> List the conclusions derived FROM a conclusion.
>
> Walks the reasoning tree upward (premise -> conclusion); `conclusion get`
> on a conclusion's source\_ids walks it downward. Worth checking before
> deleting or correcting a fact.
>
> ```bash
> honcho conclusion derived <conclusion_id>
> ```
>
> **conclusion\_id** `string` *required*
>
> **--limit** `number` (default: 10)
>
> Max results.

> [accordion] get
>
> Fetch conclusions by ID, from anywhere in the workspace.
>
> Pass a conclusion's source\_ids to see the premises it was derived from,
> and repeat to walk a reasoning chain down to the explicit facts it rests
> on. IDs that no longer exist are reported rather than failing the command.
>
> ```bash
> honcho conclusion get <conclusion_ids>
> ```
>
> **conclusion\_ids** `string` *required*

> [accordion] list
>
> List conclusions.
>
> ```bash
> honcho conclusion list
> ```
>
> **--observer** `string`
>
> Observer peer ID.
>
> **--observed** `string`
>
> Observed peer ID.
>
> **--limit** `number` (default: 10)
>
> Max results.
>
> **--level** `string`
>
> Only this reasoning level: explicit, deductive, inductive, contradiction.
>
> **--derived-from** `string`
>
> Only conclusions derived from this conclusion ID.
>
> **--cites** `string`
>
> Only explicit conclusions that cite this message ID as evidence.

> [accordion] search
>
> Semantic search over conclusions.
>
> ```bash
> honcho conclusion search <query>
> ```
>
> **query** `string` *required*
>
> **--observer** `string`
>
> Observer peer ID.
>
> **--observed** `string`
>
> Observed peer ID.
>
> **--top-k** `number` (default: 10)
>
> Max results.
>
> **--level** `string`
>
> Only this reasoning level: explicit, deductive, inductive, contradiction.

## honcho config

Inspect CLI configuration.

```bash theme={null}
honcho config
```

## honcho doctor

Verify config and connectivity. Scope with -w / -p to check workspace, peer, and queue health.

```bash theme={null}
honcho doctor
```

## honcho dream

List dreams and inspect what each one changed in a peer's representation.

> [accordion] inspect
>
> Show what one dream changed.
>
> Lists the conclusions it created, each with the conclusions it was derived
> from; the conclusions it removed, as they read when removed; and the peer
> card before and after. Each source shows where it stands now: current,
> removed (and by which dream), or unavailable once deleted or removed longer
> ago than history is kept.
>
> ```bash
> honcho dream inspect <run_id>
> ```
>
> **run\_id** `string` *required*

> [accordion] list
>
> List dreams in the workspace, newest first.
>
> Pass -p to see the dreams about one peer, and --observer to narrow to one
> observer's model of that peer. `honcho dream inspect \<id>` shows what a
> dream changed.
>
> ```bash
> honcho dream list
> ```
>
> **--observer** `string`
>
> Only dreams from this observer's perspective (with -p: one representation).
>
> **--limit** `number` (default: 20)
>
> Dreams per page.
>
> **--page** `number` (default: 1)
>
> Page number, newest dreams first.
>
> **--peer** `string`
>
> Only dreams about this peer (the observed peer). Short alias: `-p`.

## honcho help

Show help message.

```bash theme={null}
honcho help
```

## honcho ingest

Experimental: import source records into an auto workspace, review them, and derive. Off by default: set HONCHO\_EXPERIMENTAL=1.

> [accordion] decisions
>
> Experimental: Who decided who is who, and why: the decision log, newest first.
>
> Every link the organizer applied, every suggestion you accepted, dismissed
> or undid, every suggestion a refresh promoted to high or dropped (an applied
> link is dropped, and taken back, when its two accounts start talking to
> each other), and every `honcho ingest link` and `unlink`, with the evidence
> as it was when decided.
>
> ```bash
> honcho ingest decisions
> ```
>
> **--person** `string`
>
> Only decisions about this person: number from `ingest status`, peer ID, or display name. Short alias: `-p`.
>
> **--record** `string`
>
> Only decisions about the account that wrote this record (its record\_id from the import): why the record is on the person it is.
>
> **--limit** `number` (default: 20)
>
> Decisions to list, newest first.

> [accordion] derive
>
> Experimental: Derive the records imported with `--derive later`.
>
> Shows the estimate and asks before releasing anything; `--yes` skips the
> question, and is needed without a terminal. Releases only what the estimate
> counted: records arriving while you read it wait for the next derive. Any
> derive ends the workspace's dry run, for every source. Exclusions made before
> this apply; changes made after it only affect records released later.
>
> ```bash
> honcho ingest derive
> ```
>
> **--watch** `boolean`
>
> Follow the queue until derivation finishes.
>
> **--yes** `boolean`
>
> Don't ask for confirmation. Short alias: `-y`.
>
> **--source** `string`
>
> Derive only the sessions holding this source's records, whole.
>
> **--source-instance** `string`
>
> With --source: only this instance of it.

> [accordion] discard
>
> Experimental: Discard people whose new accounts were held for review.
>
> Their held records are dropped, and so is every later record from those
> accounts: nothing about them is written or derived.
>
> ```bash
> honcho ingest discard <refs>
> ```
>
> **refs** `string` *required*

> [accordion] estimate
>
> Experimental: The tokens deriving will use, per source.
>
> The first import: records waiting to be derived and their tokens. Going
> forward: tokens per month at the pace of the last 7 and 30 days, by the
> messages' own times, so you can see what keeping each source current costs
> as its traffic changes. Only what will be modeled is counted.
>
> ```bash
> honcho ingest estimate
> ```
>
> **--days** `number`
>
> A pace window in days (repeatable; default 7 and 30).
>
> **--source** `string`
>
> Only this source.
>
> **--source-instance** `string`
>
> With --source: only this instance of it.

> [accordion] from
>
> Experimental: import straight from an installed connector, such as `github`.
>
> The source's own options follow its name: `honcho ingest from github --help`
> shows them. Records are sent the way `ingest import` sends a file: deriving
> later, and holding back bot records no person interacted with, judged one
> container at a time. With `--follow`, a source that can follows its source
> live: it catches up from the position it saved, then sends new records,
> edits and deletes as they happen, deriving `auto` (later during the dry run,
> as they arrive after it), until stopped. `--derive`, `--bots`, `--follow`,
> `--bot-window`, `-w` and `--json` are this command's own; everything else
> goes to the source.
>
> ```bash
> honcho ingest from [<source>]
> ```
>
> **source** `string`
>
> **--derive** `string`
>
> later (default): store without deriving until `honcho ingest derive`; now: derive as records arrive, which ends the dry run; auto: later during the dry run, now after it (default: later; auto with --follow).
>
> **--bots** `string`
>
> Bot records to import. interacted (default): only those a person replied to or mentioned the bot about; all; none (a source whose bot records are its content sets its own).
>
> **--follow** `boolean`
>
> Catch up from the saved position, then follow the source live until stopped (Ctrl-C); for sources that can.
>
> **--bot-window** `number` (default: 60)
>
> With --follow: minutes a bot record waits for a person to interact.

> [accordion] import
>
> Experimental: Import source records, such as a connector's `records.jsonl`.
>
> Each record becomes a message; its container picks the session and its
> author and participants the peers. Records already imported come back as
> duplicates, so running the same import again is safe.
>
> Bot records no person interacted with are held back by default: nothing is
> derived about a bot, but its text is read as context around the people, so
> unanswered bot posts cost tokens. The file is read whole first, since a
> reply can come after what it answers. `--bots all` imports them too.
>
> `--check` validates every line against the ingest record format without a
> workspace or credentials, and sends nothing.
>
> ```bash
> honcho ingest import <file>
> ```
>
> **file** `string` *required*
>
> **--derive** `string` (default: later)
>
> later (default): store without deriving until `honcho ingest derive`; now: derive as records arrive, which ends the dry run; auto: later during the dry run, now after it.
>
> **--bots** `string` (default: interacted)
>
> Bot records to import. interacted (default): only those a person replied to or mentioned the bot about; all; none.
>
> **--check** `boolean`
>
> Validate every line and report what would be sent; send nothing.

> [accordion] link
>
> Experimental: Treat several imported accounts as one person.
>
> Every account of the other people maps to the first. During the dry run
> (before anything is derived) their stored records move to the first person
> at once. After it, nothing already imported moves, so an import that holds
> their records is reset first: `honcho ingest link 1 24 --reset`, then
> `honcho ingest import` again.
>
> ```bash
> honcho ingest link <refs>
> ```
>
> **refs** `string` *required*
>
> **--keep** `string`
>
> Keep this peer ID, taken literally (any peer, including one no import created); every person in REFS is linked into it.
>
> **--reset** `boolean`
>
> Reset the import first (deletes the imported sessions and waits); the people are found before the reset, so their numbers stay right.
>
> **--yes** `boolean`
>
> Don't ask before --reset. Short alias: `-y`.

> [accordion] release
>
> Experimental: Release people whose new accounts were held for review.
>
> After the dry run, records from an account the workspace hadn't seen wait,
> unwritten, until someone decides who it is (`honcho ingest status` counts
> them). Releasing writes them as that person's messages and derives them. To
> put a held account on someone already in the workspace, `honcho ingest
>     link` them instead.
>
> ```bash
> honcho ingest release <refs>
> ```
>
> **refs** `string` *required*

> [accordion] reset
>
> Experimental: Delete the imported sessions, to import again after a link or a fix.
>
> Deletes every session holding imported records, with their messages.
> People, their exclusions and links stay; session exclusions go with the
> sessions. Use it before anything is derived: the import runs again for free.
>
> ```bash
> honcho ingest reset
> ```
>
> **--yes** `boolean`
>
> Don't ask for confirmation. Short alias: `-y`.
>
> **--wait** `boolean` (default: true)
>
> Wait until the deletion has finished. Negate with `--no-wait`.

> [accordion] status
>
> Experimental: What the workspace's imports became: records, people and sessions.
>
> People and sessions are numbered, most records first; `honcho peer exclude
>     N` and `honcho session exclude N` take those numbers.
>
> ```bash
> honcho ingest status
> ```
>
> **--limit** `number` (default: 50)
>
> People and sessions to list, most records first.

> [accordion] suggestions
>
> Experimental: accounts that look like one person, bots and noisy sessions, to accept or dismiss.
>
> ```bash
> honcho ingest suggestions
> ```
>
> **--refresh** `boolean` (default: true)
>
> Refresh the suggestions first and wait for it (on by default). Negate with `--no-refresh`.
>
> **--only** `string`
>
> Only suggestions with this label: rules:high, rules:low, model:high, model:low.
>
> **--kind** `string`
>
> Only suggestions of this kind: same\_person, bot, noisy\_session.
>
> **--status** `string` (default: open)
>
> open (default), applied, accepted, dismissed or all.
>
> **--limit** `number` (default: 50)
>
> Suggestions to list, strongest first.

> [accordion] unlink
>
> Experimental: Take a linked account back out of a person.
>
> During the dry run its stored records go back at once. After it, as for a
> link, an import that holds its records is reset first:
> `honcho ingest unlink 1 alexdev --reset`, then import again.
>
> ```bash
> honcho ingest unlink <person> <account>
> ```
>
> **person** `string` *required*
>
> **account** `string` *required*
>
> **--reset** `boolean`
>
> Reset the import first (deletes the imported sessions and waits).
>
> **--yes** `boolean`
>
> Don't ask before --reset. Short alias: `-y`.

## honcho init

Set API key and server URL in \~/.honcho/config.json.

Press Enter to keep the current value or type a replacement.
Workspace / peer / session scoping is per-command via -w / -p / -s
or HONCHO\_\* env vars — never persisted.

```bash theme={null}
honcho init
```

**--api-key** `string`

API key (admin JWT).

**--base-url** `string`

Honcho API URL (e.g. [https://api.honcho.dev](https://api.honcho.dev), [http://localhost:8000](http://localhost:8000)).

## honcho install

Find the AI agents on this machine and add Honcho to them.

Claude Code, Hermes, OpenClaw and Pi get their Honcho plugin, and Codex the
Honcho MCP server and skill, each through the agent's own commands and the
API key in \~/.honcho/config.json. Other agents link to their setup guide.

```bash theme={null}
honcho install [<targets>]
```

**targets** `string`

**--list** `boolean`

Only show what was found; install nothing.

## honcho message

List, create, and get messages within a session.

> [accordion] create
>
> Create a message in a session.
>
> ```bash
> honcho message create <content>
> ```
>
> **content** `string` *required*
>
> **--peer** `string` *required*
>
> Peer ID of the message sender. Short alias: `-p`.
>
> **--metadata** `string`
>
> JSON metadata to associate with the message.
>
> **--session** `string`
>
> Session ID. Short alias: `-s`.

> [accordion] get
>
> Get a single message by ID.
>
> ```bash
> honcho message get <message_id>
> ```
>
> **message\_id** `string` *required*
>
> **--session** `string`
>
> Session ID. Short alias: `-s`.

> [accordion] list
>
> List messages in a session. Scoped to a peer with -p.
>
> ```bash
> honcho message list [<session_id>]
> ```
>
> **session\_id** `string`
>
> **--last** `number` (default: 20)
>
> Number of recent messages.
>
> **--reverse** `boolean`
>
> Show oldest first (default is newest first).
>
> **--brief** `boolean`
>
> Show only IDs, peer, token count, and created\_at (no content).
>
> **--peer** `string`
>
> Filter by peer ID. Short alias: `-p`.

## honcho peer

List, create, chat with, search, and manage peers and their representations.

> [accordion] card
>
> Get raw peer card content.
>
> ```bash
> honcho peer card [<peer_id>]
> ```
>
> **peer\_id** `string`
>
> **--target** `string`
>
> Target peer for relationship card.

> [accordion] chat
>
> Query the dialectic about a peer.
>
> ```bash
> honcho peer chat <query>
> ```
>
> **query** `string` *required*
>
> **--target** `string`
>
> Target peer for perspective.
>
> **--reasoning** `string`
>
> Reasoning level: minimal, low, medium, high, max. Short alias: `-r`.
>
> **--scope** `string`
>
> Recall only from this scope. Repeat or comma-separate for several (explicit conclusions only). Excludes -s and --sessions.
>
> **--sessions** `string`
>
> Recall only from these session IDs (repeat or comma-separate); explicit conclusions only. Excludes -s and --scope.
>
> **--evidence** `boolean`
>
> Also report what the answer was built from: the conclusions and messages read and the tools called.

> [accordion] create
>
> Create or get a peer.
>
> ```bash
> honcho peer create <peer_id>
> ```
>
> **peer\_id** `string` *required*
>
> **--observe-me** `boolean`
>
> Whether Honcho will form a representation of this peer. Negate with `--no-observe-me`.
>
> **--metadata** `string`
>
> JSON metadata to associate with the peer.

> [accordion] exclude
>
> Experimental: Derive nothing about an imported person (`observe_me` off).
>
> Use it between `honcho ingest import` and `honcho ingest derive`, for a bot
> the source didn't flag or someone who shouldn't be modeled. Their messages
> are still stored and read as others' context.
>
> ```bash
> honcho peer exclude <ref>
> ```
>
> **ref** `string` *required*

> [accordion] get-metadata
>
> Get metadata for a peer.
>
> ```bash
> honcho peer get-metadata [<peer_id>]
> ```
>
> **peer\_id** `string`

> [accordion] include
>
> Experimental: Model an imported person again (`observe_me` on).
>
> ```bash
> honcho peer include <ref>
> ```
>
> **ref** `string` *required*

> [accordion] inspect
>
> Inspect a peer: card, session count, recent conclusions.
>
> ```bash
> honcho peer inspect [<peer_id>]
> ```
>
> **peer\_id** `string`

> [accordion] list
>
> List all peers in the workspace.
>
> ```bash
> honcho peer list
> ```

> [accordion] representation
>
> Get the formatted representation for a peer.
>
> ```bash
> honcho peer representation [<peer_id>]
> ```
>
> **peer\_id** `string`
>
> **--target** `string`
>
> Target peer to get representation about.
>
> **--search-query** `string`
>
> Semantic search query to filter conclusions.
>
> **--max-conclusions** `number`
>
> Maximum number of conclusions to include.

> [accordion] search
>
> Search a peer's messages.
>
> ```bash
> honcho peer search <query>
> ```
>
> **query** `string` *required*
>
> **--limit** `number` (default: 10)
>
> Max results.

> [accordion] set-metadata
>
> Set metadata for a peer.
>
> ```bash
> honcho peer set-metadata <metadata>
> ```
>
> **metadata** `string` *required*
>
> **--peer** `string`
>
> Peer ID (uses default if omitted). Short alias: `-p`.

## honcho scope

List, create, inspect, and manage scopes — named session sets that bound recall.

> [accordion] add-sessions
>
> Add existing sessions to a scope. History is backfilled asynchronously — poll `honcho scope status`.
>
> ```bash
> honcho scope add-sessions <name> <session_ids>
> ```
>
> **name** `string` *required*
>
> **session\_ids** `string` *required*

> [accordion] create
>
> Create or get a scope, optionally adding sessions to it.
>
> ```bash
> honcho scope create <name>
> ```
>
> **name** `string` *required*
>
> **--sessions** `string`
>
> Sessions to add (repeat or comma-separate). History backfills asynchronously; see `honcho scope status`.
>
> **--metadata** `string`
>
> JSON metadata to associate with the scope.

> [accordion] inspect
>
> Inspect a scope: metadata, member sessions, and backfill state.
>
> ```bash
> honcho scope inspect <name>
> ```
>
> **name** `string` *required*

> [accordion] list
>
> List scopes in the workspace.
>
> ```bash
> honcho scope list
> ```

> [accordion] remove-session
>
> Remove a session from a scope. Its conclusions are reconciled out asynchronously.
>
> ```bash
> honcho scope remove-session <name> <session_id>
> ```
>
> **name** `string` *required*
>
> **session\_id** `string` *required*

> [accordion] sessions
>
> List the sessions that are members of a scope (longest-standing first).
>
> ```bash
> honcho scope sessions <name>
> ```
>
> **name** `string` *required*

> [accordion] status
>
> Per-session backfill state. Recall through the scope is complete once nothing is pending.
>
> ```bash
> honcho scope status <name>
> ```
>
> **name** `string` *required*

## honcho session

List, inspect, view, create, delete, and manage conversation sessions and their peers.

> [accordion] add-peers
>
> Add peers to a session.
>
> ```bash
> honcho session add-peers <session_id> <peer_ids>
> ```
>
> **session\_id** `string` *required*
>
> **peer\_ids** `string` *required*

> [accordion] context
>
> Get session context (what an agent would see).
>
> ```bash
> honcho session context [<session_id>]
> ```
>
> **session\_id** `string`
>
> **--tokens** `number`
>
> Token budget.
>
> **--summary** `boolean` (default: true)
>
> Include summary. Negate with `--no-summary`.

> [accordion] create
>
> Create or get a session.
>
> ```bash
> honcho session create <session_id>
> ```
>
> **session\_id** `string` *required*
>
> **--peers** `string`
>
> Comma-separated peer IDs to add to the session.
>
> **--metadata** `string`
>
> JSON metadata to associate with the session.

> [accordion] delete
>
> Delete a session and all its data. Destructive — requires --yes or interactive confirm.
>
> ```bash
> honcho session delete [<session_id>]
> ```
>
> **session\_id** `string`
>
> **--yes** `boolean`
>
> Skip confirmation. Short alias: `-y`.

> [accordion] exclude
>
> Experimental: Turn reasoning off for an imported session, such as a noisy channel.
>
> Use it between `honcho ingest import` and `honcho ingest derive`. Its
> messages are still stored and summarized; nothing is derived from them.
>
> ```bash
> honcho session exclude <ref>
> ```
>
> **ref** `string` *required*

> [accordion] get-metadata
>
> Get metadata for a session.
>
> ```bash
> honcho session get-metadata [<session_id>]
> ```
>
> **session\_id** `string`

> [accordion] include
>
> Experimental: Turn reasoning back on for an imported session.
>
> ```bash
> honcho session include <ref>
> ```
>
> **ref** `string` *required*

> [accordion] inspect
>
> Inspect a session: peers, message count, summaries, config.
>
> ```bash
> honcho session inspect [<session_id>]
> ```
>
> **session\_id** `string`

> [accordion] list
>
> List sessions in the workspace.
>
> ```bash
> honcho session list
> ```
>
> **--peer** `string`
>
> Filter by peer. Short alias: `-p`.

> [accordion] peers
>
> List peers in a session.
>
> ```bash
> honcho session peers [<session_id>]
> ```
>
> **session\_id** `string`

> [accordion] receipt
>
> Show a message write's receipt: what its background work covers and how
> each part ended. applied means stored, not necessarily searchable yet.
>
> ```bash
> honcho session receipt <receipt_id> [<session_id>]
> ```
>
> **receipt\_id** `string` *required*
>
> **session\_id** `string`
>
> **--wait** `number`
>
> Wait up to this many seconds for the work to end.

> [accordion] remove-peers
>
> Remove peers from a session.
>
> ```bash
> honcho session remove-peers <session_id> <peer_ids>
> ```
>
> **session\_id** `string` *required*
>
> **peer\_ids** `string` *required*

> [accordion] representation
>
> Get the representation of a peer within a session.
>
> ```bash
> honcho session representation <peer_id> [<session_id>]
> ```
>
> **peer\_id** `string` *required*
>
> **session\_id** `string`
>
> **--target** `string`
>
> Target peer (what peer\_id knows about target).
>
> **--search-query** `string`
>
> Semantic search query to filter conclusions.
>
> **--max-conclusions** `number`
>
> Maximum number of conclusions to include.

> [accordion] search
>
> Search messages in a session.
>
> ```bash
> honcho session search <query> [<session_id>]
> ```
>
> **query** `string` *required*
>
> **session\_id** `string`
>
> **--limit** `number` (default: 10)
>
> Max results.

> [accordion] set-metadata
>
> Set metadata for a session.
>
> ```bash
> honcho session set-metadata [<session_id>]
> ```
>
> **session\_id** `string`
>
> **--data** `string` *required*
>
> JSON metadata to set (e.g. '\{"key": "value"}'). Short alias: `-d`.

> [accordion] summaries
>
> Get session summaries (short + long).
>
> ```bash
> honcho session summaries [<session_id>]
> ```
>
> **session\_id** `string`

> [accordion] view
>
> View a session transcript as a chat log.
>
> Modes (pick one):
>
> * default / --last N: tail of the conversation (most recent N)
> * \--page N \[--size M]: page through the full transcript
> * \--all: every message
>
> Paging follows the requested order: --page 1 starts at the oldest message,
> or the newest with --reverse.
>
> Human mode prints a row-delimited table. JSON mode emits the message list
> (same shape as message list).
>
> ```bash
> honcho session view [<session_id>]
> ```
>
> **session\_id** `string`
>
> **--last** `number`
>
> Show only the N most recent messages (default when no --page/--all: 50).
>
> **--page** `number`
>
> 1-indexed page of the full transcript. Use for page 2+.
>
> **--size** `number`
>
> Messages per page; requires --page (1-100, default: 50).
>
> **--all** `boolean`
>
> Show the full transcript (every page).
>
> **--reverse** `boolean`
>
> Newest first (default is chronological: oldest at top).
>
> **--ids** `boolean`
>
> Include message IDs in the transcript.
>
> **--peer** `string`
>
> Filter by peer ID. Short alias: `-p`.

## honcho start

Start a local Honcho stack (API, deriver, Postgres, Redis).

Requires Docker. Uses cloud LLM providers. Does not change the CLI's
configured server URL — pass HONCHO\_BASE\_URL to talk to this stack.
`--setup basic` or `--setup advanced` runs an interactive config wizard.

```bash theme={null}
honcho start
```

**--profile** `string` (default: local)

Local stack profile name.

**--api-port** `string`

Host port for the API.

**--db-port** `string`

Host port for Postgres.

**--redis-port** `string`

Host port for Redis.

**--setup** `string`

Interactive config wizard: basic (provider/model) or advanced (embeddings, deriver, dialectic, dreams, flush).

**--image** `string`

Honcho image to pull and pin by digest (default: ghcr.io/plastic-labs/honcho:latest).

**--timeout** `string` (default: 180)

Seconds to wait for /health after compose up.

## honcho status

Show local stack endpoints and container health.

With no `--profile`, lists every stack under `~/.honcho/profiles/`.

```bash theme={null}
honcho status
```

**--profile** `string`

Limit to this profile. Omit to show every local stack.

## honcho stop

Stop the local stack started by `honcho start`. Keeps data unless --wipe.

```bash theme={null}
honcho stop
```

**--profile** `string` (default: local)

Local stack profile name.

**--wipe** `boolean`

Also delete volumes (Postgres data).

## honcho workspace

List, create, inspect, chat, delete, and search workspaces.

> [accordion] chat
>
> Query the dialectic across all peers in the workspace.
>
> ```bash
> honcho workspace chat <query>
> ```
>
> **query** `string` *required*
>
> **--reasoning** `string`
>
> Reasoning level: minimal, low, medium, high, max. Short alias: `-r`.
>
> **--scope** `string`
>
> Recall only from this scope. Repeat or comma-separate for several (explicit conclusions only). Excludes -s.
>
> **--evidence** `boolean`
>
> Also report what the answer was built from: the conclusions and messages read and the tools called.

> [accordion] create
>
> Create or get a workspace.
>
> ```bash
> honcho workspace create <workspace_id>
> ```
>
> **workspace\_id** `string` *required*
>
> **--metadata** `string`
>
> JSON metadata to associate with the workspace.
>
> **--auto** `boolean`
>
> Experimental (needs HONCHO\_EXPERIMENTAL=1): create it as an auto workspace, which `honcho ingest import` writes to. Only a new workspace can be made auto.

> [accordion] delete
>
> Delete a workspace. Use --dry-run first to see what will be deleted.
>
> Requires --yes to skip confirmation, or will prompt interactively.
> If sessions exist, requires --cascade to delete them first.
>
> ```bash
> honcho workspace delete <workspace_id>
> ```
>
> **workspace\_id** `string` *required*
>
> **--yes** `boolean`
>
> Skip confirmation prompt (for scripted/agent use). Short alias: `-y`.
>
> **--cascade** `boolean`
>
> Delete all sessions before deleting the workspace.
>
> **--dry-run** `boolean`
>
> Show what would be deleted without deleting.

> [accordion] inspect
>
> Inspect a workspace: peers, sessions, config.
>
> ```bash
> honcho workspace inspect [<workspace_id>]
> ```
>
> **workspace\_id** `string`

> [accordion] list
>
> List all accessible workspaces.
>
> ```bash
> honcho workspace list
> ```

> [accordion] queue-status
>
> Get queue processing status.
>
> ```bash
> honcho workspace queue-status
> ```
>
> **--observer** `string`
>
> Filter by observer peer.
>
> **--sender** `string`
>
> Filter by sender peer.

> [accordion] replay
>
> Replay a workspace's sessions into another workspace, on this or another instance.
>
> Copies workspace, peer and session settings, then re-sends every message in
> order with its original timestamp. The destination derives its own
> conclusions; conclusions and peer cards are not copied, so the ones written
> through the API are not recreated. Rerunning resumes: messages already in
> the destination are skipped.
>
> Each side uses the configured instance unless its URL is given. A side on
> another instance needs its own API key, read from HONCHO\_FROM\_API\_KEY /
> HONCHO\_TO\_API\_KEY; the configured credentials are never sent to it.
>
> ```bash
> honcho workspace replay
> ```
>
> **--from** `string` *required*
>
> Source workspace ID.
>
> **--to** `string`
>
> Destination workspace ID. Defaults to the --from ID, which needs a different destination instance.
>
> **--from-url** `string`
>
> Source Honcho URL, when it is not the configured instance. Its API key is read from HONCHO\_FROM\_API\_KEY.
>
> **--to-url** `string`
>
> Destination Honcho URL, when it is not the configured instance. Its API key is read from HONCHO\_TO\_API\_KEY.
>
> **--num-sessions** `string`
>
> Replay only the N sessions with the most recent message.
>
> **--dry-run** `boolean`
>
> Show what a replay would do with each session, without writing anything.

> [accordion] search
>
> Search messages across workspace.
>
> ```bash
> honcho workspace search <query>
> ```
>
> **query** `string` *required*
>
> **--limit** `number` (default: 10)
>
> Max results.

> [!NOTE]
>
> `honcho peer chat` covers peer chat only. [Workspace chat](https://honcho.dev/docs/v3/documentation/features/chat.md#workspace-chat) has no CLI command yet; use the API or SDKs.

## Workflows

### Inspect an unfamiliar workspace

When you pick up a workspace and need to orient — start broad, narrow to the peer and session you care about.

**1. Survey the workspace**

```bash theme={null}
honcho workspace inspect --json
honcho peer list --json
```

**2. Inspect a specific peer**

```bash theme={null}
honcho peer inspect <peer_id> --json
honcho peer card <peer_id> --json
```

**3. Review the peer's memory**

```bash theme={null}
honcho conclusion list --observer <peer_id> --json
honcho conclusion search "topic" --observer <peer_id> --json
```

**4. See what dreams changed**

```bash theme={null}
honcho dream list -p <peer_id>
honcho dream inspect <run_id>
```

Each dream lists the conclusions it created with what each was derived from, the conclusions it removed, and the peer card before and after.

**5. Debug a session**

```bash theme={null}
honcho session inspect <session_id> --json
honcho session view <session_id> --last 20
honcho session context <session_id> --json
honcho session summaries <session_id> --json
```

> [!TIP]
>
> `honcho session context` shows exactly what an agent would receive at inference time — check it before `honcho peer chat` if a response surprises you. `honcho session view` shows the raw transcript that context was built from; it prints content verbatim, so tag-delimited and multi-line messages appear exactly as stored.

### A peer isn't learning

If new messages aren't producing new conclusions, work down the diagnostic ladder.

```bash theme={null}
# Is observation enabled for this peer?
honcho peer inspect <peer_id> --json | jq '.configuration'

# Is the deriver actually processing?
honcho workspace queue-status --json

# Do any conclusions exist at all? Any for the expected topic?
honcho conclusion list --observer <peer_id> --json
honcho conclusion search "expected topic" --observer <peer_id> --json
```

### Session context looks wrong

When an agent's responses don't reflect what you expect it to know.

```bash theme={null}
honcho session context <session_id> --json
honcho session summaries <session_id> --json
honcho session view <session_id> --last 50
```

### Dialectic returns bad answers

When `honcho peer chat`, `honcho workspace chat`, or the dialectic API is hallucinating or missing context.

```bash theme={null}
# What does the peer card actually say?
honcho peer card <peer_id> --json

# Any conclusions for this topic?
honcho conclusion search "topic" --observer <peer_id> --json

# Reproduce the query against the CLI
honcho peer chat <peer_id> "what do you know about X?" --json

# Confine recall to a named scope
honcho peer chat <peer_id> "what happened here?" --scope my-project --json

# Cross-peer question — not tied to one peer
honcho workspace chat "what themes show up across peers?" --json
honcho workspace chat "what happened in this project?" --scope my-project --json
```

### Copy a workspace to another workspace or instance

`honcho workspace replay` copies settings and membership, then re-sends every
message in order with its original timestamp. The destination runs its own
reasoning over those messages, so its conclusions, summaries and peer cards are
derived fresh and can differ from the source. Conclusions and peer cards are
not copied. Use it to copy a workspace inside one instance, or to move one
between instances, for example from managed Honcho to a self-hosted instance.

```bash theme={null}
# Preview: what happens to each session, and how many messages are sent
honcho workspace replay --from my-app --to my-app-copy --dry-run

# Same instance, new workspace
honcho workspace replay --from my-app --to my-app-copy

# From managed Honcho (the configured instance) to a self-hosted one
honcho workspace replay --from my-app --to-url http://localhost:8000

# The other direction: read from a self-hosted instance
honcho workspace replay --from my-app --from-url http://localhost:8000

# Only the 20 sessions with the most recent message
honcho workspace replay --from my-app --to my-app-copy --num-sessions 20
```

Each side uses the configured instance unless `--from-url` / `--to-url` names
another one, so with the CLI set up for managed Honcho (`https://api.honcho.dev`)
only the self-hosted side needs a URL. `--to` defaults to the `--from` ID, so the
copy keeps its name on the other instance.

A side on another instance authenticates only with its own key, and your
configured credentials are never sent to it. A self-hosted instance with
authentication off needs no key. If authentication is on, pass that instance's
key:

```bash theme={null}
export HONCHO_TO_API_KEY=<key for the self-hosted instance>
honcho workspace replay --from my-app --to-url https://honcho.internal.example.com
```

Use `HONCHO_FROM_API_KEY` when the other instance is the source. The keys are
read from the environment only. There is no flag for them, because command-line
arguments are visible in process listings. A key typed in an `export` line is
still saved in your shell history, so load it from a secrets manager or a file
where you can.

A workspace-scoped key is enough for the source. Such a key cannot list
workspaces, so it cannot tell an empty workspace from a missing one: if the
source has no sessions and no peers, the command stops with `NOTHING_TO_REPLAY`
and creates nothing.

Things to know:

* **Dry-run first.** `--dry-run` reads both sides and writes nothing, not even the destination workspace. For each session it says whether a replay will create it, resume it, find it up to date, or skip it because the destination already has different messages under that session ID (a conflict).
* **It costs reasoning on the destination.** Every replayed message is derived again. Derivation runs in the background after the command exits; the summary prints the `honcho workspace queue-status` command that shows its progress.
* **It resumes.** Rerun the same command after an interruption; messages already in the destination are skipped. A session in conflict is left untouched, listed under `failed` with the reason `conflict`, and the command exits non-zero. Other failures have the reason `error` and are retried by a rerun.
* **Output.** In a terminal you get a short report. With `--json`, or when stdout is not a terminal, you get one JSON object with the same facts. Progress lines go to stderr in both modes. A dry run and a replay report different fields:
  * **Both:** `source`, `destination`, `sessions_in_source`, `workspace_settings_copied`, `not_copied` and `sessions`.
  * **Dry run only:** `dry_run`, `sessions_to_replay`, `actions` (how many sessions are `create`, `resume`, `up_to_date` or `conflict`), `messages_in_sessions`, `messages_to_send`, `peers_to_copy` and `peers_in_destination`. `sessions` has one entry per selected session, with its `action`, `messages_in_destination` and `messages_to_send`.
  * **Replay only:** `sessions_replayed`, `sessions_failed`, `actions` (how many sessions were `created`, `resumed` or `up_to_date`), `messages_created`, `messages_skipped`, `peers_created`, `peers_existing`, `failed`, `elapsed_seconds` and `check_derivation`. `sessions` lists only the sessions that were replayed, each with its `action`, `messages_created` and `messages_skipped`. A session that was not replayed is in `failed` instead, with its `session_id`, `reason` and `error`, so read both lists. `check_derivation` is the queue command, or `null` when the replay sent no messages, as on a rerun that finds everything up to date.
* **Memory written through the API is not copied.** Conclusions and peer cards are never copied; the destination derives its own from the messages. Conclusions you created through the conclusions API and peer cards you set yourself have no source message, so the destination cannot derive them again. Both reports say how many conclusions the source holds (`not_copied.conclusions_in_source` in JSON). Honcho does not mark which conclusions were written through the API, so that number counts all of them. Copy the ones you wrote yourself after the replay.
* **Settings are copied as they are now.** Messages sent under older observer settings or custom instructions are derived under the current ones. Per-message configuration is not stored by Honcho, so it is not replayed.
* **Session membership is copied as it is now, not as it changed over time.** Honcho's API does not return when a peer joined or left a session, so the destination session has the source's current members from its first message. A peer that joined late and observes others also observes the messages sent before it joined. The destination then derives conclusions the source never had, and they add to the reasoning cost. A peer that has left a session does not observe it in the destination, so the conclusions it formed there about other peers are not derived again.
* **Existing peers and sessions with the same ID take the source's metadata and configuration.** Workspace-level settings are copied only when the destination has no sessions yet.
* **IDs change.** Messages get new IDs, and sessions and peers get the replay time as their `created_at`.

## Scripting & automation

Pipe commands into `jq` for inline transforms, or set `HONCHO_*` env vars for a CI/CD environment with no config file:

```bash theme={null}
# Pipe to jq
honcho peer list --json | jq '.[].id'
honcho workspace inspect --json | jq '.peers'

# Machine-parseable health check — exit code for CI, details for logs
honcho doctor --json

# CI/CD — env vars only, no ~/.honcho/config.json
export HONCHO_API_KEY=hch-v3-xxx
export HONCHO_BASE_URL=https://api.honcho.dev
honcho workspace list
```

Non-interactive onboarding:

```bash theme={null}
# Pre-seed via flags / env vars; init still prompts for anything missing
HONCHO_API_KEY=hch-v3-xxx honcho init --base-url https://api.honcho.dev
```


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
