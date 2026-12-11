> Source: https://hermes-agent.nousresearch.com/docs/user-guide/features/voice-mode/



# <a href="#voice-mode" data-card="">Voice Mode</a><span class="sr-only">Copy Anchor Link</span>

Hermes Agent supports full voice interaction across CLI and messaging platforms. Talk to the agent using your microphone, hear spoken replies, and have live voice conversations in Discord voice channels.

If you want a practical setup walkthrough with recommended configurations and real usage patterns, see [Use Voice Mode with Hermes](/docs/guides/use-voice-mode-with-hermes).

For hands-free session start — saying "hey hermes" (or any phrase) to open a fresh voice session on the CLI, TUI, or desktop app — see [Wake Word](/docs/user-guide/features/wake-word).

## <a href="#prerequisites" data-card="">Prerequisites</a><span class="sr-only">Copy Anchor Link</span>

Before using voice features, make sure you have:

1.  **Hermes Agent installed** — via the install script (see [Installation](/docs/getting-started/installation))
2.  **An LLM provider configured** — run `hermes model` or set your preferred provider credentials in `~/.hermes/.env`
3.  **A working base setup** — run `hermes` to verify the agent responds to text before enabling voice


The `~/.hermes/` directory and default `config.yaml` are created automatically the first time you run `hermes`. You only need to create `~/.hermes/.env` manually for API keys.


Nous Portal covers both


A paid [Nous Portal](/docs/user-guide/features/tool-gateway) subscription supplies the LLM (step 2) **and** OpenAI TTS via the Tool Gateway — no separate OpenAI key needed. On a fresh install, `hermes setup --portal` wires both up at once.


## <a href="#overview" data-card="">Overview</a><span class="sr-only">Copy Anchor Link</span>


| Feature | Platform | Description |
|----|----|----|
| **Interactive Voice** | CLI | Press Ctrl+B to record, agent auto-detects silence and responds |
| **Auto Voice Reply** | Telegram, Discord | Agent sends spoken audio alongside text responses |
| **Voice Channel** | Discord | Bot joins VC, listens to users speaking, speaks replies back |


## <a href="#requirements" data-card="">Requirements</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#python-packages" data-card="">Python Packages</a><span class="sr-only">Copy Anchor Link</span>

Use `hermes tools` to configure voice providers. Missing built-in feature requirements go through PM, subject to `security.allow_lazy_installs` and the target's dependency support. Restart Hermes if the selected dependency environment changes.

A bundled app includes its supported engine dependencies. Docker includes a curated subset and disables on-demand installs. Do not use pip to modify a signed payload or the system Python. For a manual development environment, select the required extras in the [development setup](/docs/developer-guide/contributing#development-setup).


| Extra | Packages | Required For |
|----|----|----|
| `voice` | `sounddevice`, `numpy`, and Faster-Whisper where supported | CLI audio and optional local STT |
| `messaging` | `discord.py[voice]`, `python-telegram-bot`, `aiohttp` | Discord & Telegram bots |
| `tts-premium` | `elevenlabs` | ElevenLabs TTS provider |


Local Faster-Whisper is excluded on native Windows ARM64 and Intel macOS. Use a cloud or command-based STT provider on those targets. `audio-io` contains the microphone/playback dependencies without local STT. The `all` extra does not mean every voice or wake engine.

NeuTTS is a separate optional runtime and downloads models on first use. Do not install its dependencies into a signed app or system Python.


`discord.py[voice]` installs **PyNaCl** (for voice encryption) and **opus bindings** automatically. This is required for Discord voice channel support.


### <a href="#system-dependencies" data-card="">System Dependencies</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># macOS
brew install portaudio ffmpeg opus
brew install espeak-ng   # for NeuTTS

# Ubuntu/Debian
sudo apt install portaudio19-dev ffmpeg libopus0
sudo apt install espeak-ng   # for NeuTTS</code></pre>
</figure>


| Dependency | Purpose | Required For |
|----|----|----|
| **PortAudio** | Microphone input and audio playback | CLI voice mode |
| **ffmpeg** | Audio format conversion (MP3 → Opus, PCM → WAV) | All platforms |
| **Opus** | Discord voice codec | Discord voice channels |
| **espeak-ng** | Phonemizer backend | Local NeuTTS provider |


### <a href="#api-keys" data-card="">API Keys</a><span class="sr-only">Copy Anchor Link</span>

Add to `~/.hermes/.env`:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Speech-to-Text — local provider needs NO key at all
# PM prepares local Faster-Whisper on supported targets; no STT API key is needed.
GROQ_API_KEY=your-key                 # Groq Whisper — fast, free tier (cloud)
VOICE_TOOLS_OPENAI_KEY=your-key       # OpenAI Whisper — paid (cloud)

# Text-to-Speech (optional — Edge TTS and NeuTTS work without any key)
ELEVENLABS_API_KEY=***           # ElevenLabs — premium quality
# VOICE_TOOLS_OPENAI_KEY above also enables OpenAI TTS</code></pre>
</figure>


If `faster-whisper` is installed, voice mode works with **zero API keys** for STT. The model (~150 MB for `base`) downloads automatically on first use.


The first download normally comes from `huggingface.co`. If that host is unavailable on your network, export an accessible mirror in the shell or service that starts Hermes:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>HF_ENDPOINT=https://your-hugging-face-mirror.example
HF_HUB_DISABLE_XET=1</code></pre>
</figure>

Disabling Xet avoids authentication failures from Xet's separate CAS hosts when a mirror is in use. After the model is cached, Hermes loads that snapshot without an online revision check.

------------------------------------------------------------------------

## <a href="#cli-voice-mode" data-card="">CLI Voice Mode</a><span class="sr-only">Copy Anchor Link</span>

Voice mode is available in both the **classic CLI** (`hermes chat`) and the **TUI** (`hermes --tui`). Behavior is identical across both — same slash commands, same VAD silence detection, same streaming TTS, same hallucination filter. The TUI additionally forwards crash-forensic logs to `~/.hermes/logs/` so push-to-talk failures on exotic audio backends can be reported with a full stack trace rather than disappearing silently.

### <a href="#quick-start" data-card="">Quick Start</a><span class="sr-only">Copy Anchor Link</span>

Start the CLI and enable voice mode:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes                # Start the interactive CLI</code></pre>
</figure>

Then use these commands inside the CLI:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/voice          Toggle voice mode on/off
/voice on       Enable voice mode
/voice off      Disable voice mode
/voice tts      Toggle TTS output
/voice status   Show current state</code></pre>
</figure>

### <a href="#how-it-works" data-card="">How It Works</a><span class="sr-only">Copy Anchor Link</span>

1.  Start the CLI with `hermes` and enable voice mode with `/voice on`
2.  **Press Ctrl+B** — a beep plays (880Hz), recording starts
3.  **Speak** — a live audio level bar shows your input: `● [▁▂▃▅▇▇▅▂] ❯`
4.  **Stop speaking** — after 3 seconds of silence, recording auto-stops
5.  **Two beeps** play (660Hz) confirming the recording ended
6.  Audio is transcribed via Whisper and sent to the agent
7.  If TTS is enabled, the agent's reply is spoken aloud
8.  Recording **automatically restarts** — speak again without pressing any key

This loop continues until you press **Ctrl+B** during recording (exits continuous mode) or 3 consecutive recordings detect no speech.


The record key is configurable via `voice.record_key` in `~/.hermes/config.yaml` (default: `ctrl+b`).


### <a href="#silence-detection" data-card="">Silence Detection</a><span class="sr-only">Copy Anchor Link</span>

Two-stage algorithm detects when you've finished speaking:

1.  **Speech confirmation** — waits for audio above the RMS threshold (200) for at least 0.3s, tolerating brief dips between syllables
2.  **End detection** — once speech is confirmed, triggers after 3.0 seconds of continuous silence

If no speech is detected at all for 15 seconds, recording stops automatically.

Both `silence_threshold` and `silence_duration` are configurable in `config.yaml`. You can also disable the record start/stop beeps with `voice.beep_enabled: false`.

### <a href="#ending-a-voice-chat-by-voice" data-card="">Ending a voice chat by voice</a><span class="sr-only">Copy Anchor Link</span>

Say **"stop"** — and nothing else — to end the voice conversation hands-free. The match is deliberately strict: the whole utterance (case-insensitive, surrounding punctuation ignored) must equal a configured phrase, so "stop doing that and try X instead" still reaches the agent normally. Customize the phrase list with `voice.stop_phrases` in `config.yaml` (e.g. `["stop", "goodbye hermes"]`), or set it to `[]` to disable. Phrases can be in any language (e.g. `["отбой", "стоп"]` with `stt.language: ru`). The desktop app honours the same list; while `voice.stop_phrases` is left at its default it also accepts a few English extras ("goodbye", "never mind", "cancel", …), and a customised list replaces them. A voice chat also ends on its own after three consecutive silent cycles (no speech detected).

**Typing** a bare stop phrase while a voice chat is active works the same way on every surface (CLI, TUI, desktop): the message ends the voice chat instead of being sent to the agent. Outside a voice chat, typed "stop" is an ordinary message.

### <a href="#live-transcription-streaming-stt" data-card="">Live transcription (streaming STT)</a><span class="sr-only">Copy Anchor Link</span>

Set `stt.streaming: true` to transcribe while you speak instead of after you stop. Partial text appears as you talk (in the classic CLI and TUI input placeholder, and in the Desktop dictation pill), and the transcript is ready when you stop speaking instead of after a full upload.

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>stt:
  provider: openai        # or xai, elevenlabs
  streaming: true
  openai:
    streaming_model: gpt-live-transcribe   # the default; the one OpenAI model that streams text mid-utterance</code></pre>
</figure>


| Provider | Live endpoint | Notes |
|----|----|----|
| `openai` | Realtime transcription session | Needs your own `OPENAI_API_KEY`; the Nous-managed audio gateway serves file transcription only |
| `xai` | `wss://api.x.ai/v1/stt` | Needs `XAI_API_KEY` (the Grok OAuth login is not used for live STT) |
| `elevenlabs` | Scribe v2 realtime | `ELEVENLABS_API_KEY` |
| plugin | `TranscriptionProvider.streaming_capable` | Plugins opt in with `open_stream_session()` |


Live transcription covers CLI and TUI voice mode and Desktop dictation. Local whisper, Groq, Mistral and DeepInfra keep using the file path. If a live session can't open, or fails mid-recording, Hermes transcribes the recording as usual, so turning this on never loses a take.

### <a href="#streaming-tts" data-card="">Streaming TTS</a><span class="sr-only">Copy Anchor Link</span>

When TTS is enabled, the agent speaks its reply **sentence-by-sentence** as it generates text — you don't wait for the full response. This works with **every TTS provider**:

1.  Buffers text deltas into complete sentences (min 20 chars)
2.  Strips markdown formatting, emoji, and `<think>` blocks
3.  Plays audio per sentence in real-time — providers with a chunked PCM API (ElevenLabs, OpenAI) stream raw audio for the lowest time-to-first-word; every other provider (including the default Edge) synthesizes and plays each sentence as it completes

The same pipeline runs in the classic CLI, the TUI, and the desktop app. In a desktop voice conversation the reply text is fed **live** into a per-reply speech WebSocket as the model generates it, so speech overlaps generation — one socket and one audio clock per reply, no per-sentence connection gaps.

### <a href="#desktop-remote-client-direct-voice-lowest-hop-path" data-card="">Desktop remote: client-direct voice (lowest-hop path)</a><span class="sr-only">Copy Anchor Link</span>

When Hermes Desktop is connected to a **remote machine**, audio does not need to be relayed through the machine at all. At voice-session start the desktop fetches the active agent's resolved STT/TTS settings (provider, model, language/voice, and credential) from the machine over the authenticated REST channel (`GET /api/audio/voice-config`) and then calls the providers **directly**:

- **Dictation / voice input:** the mic recording goes straight from your desktop to the agent's STT provider; only the resulting *text* is sent to the machine as the prompt.
- **Spoken replies:** the reply text is already streaming to the desktop over the chat socket, so the desktop synthesizes it locally with the agent's TTS provider and plays it — the connection to the machine never carries audio.

There is nothing to configure on the client: the agent you're talking to is the single source of truth for providers and keys, exactly as if the machine had done the work itself. Keys are held in the desktop's memory for the session only — never written to disk on the client.

Providers that can only run on the machine (local whisper, `edge` TTS, command providers, plugins) automatically fall back to the relay path (`/api/audio/transcribe` and the speech WebSocket), as does any older backend without the endpoint. The Webapp (the desktop UI in a browser) always relays: a browser tab cannot call a provider that does not allow cross-origin requests (such as Nous-managed audio), and its keys stay on the host. To force the relay for every provider, set:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>voice:
  client_direct: false</code></pre>
</figure>

Client-direct wire support: OpenAI (incl. Nous-managed audio), Groq, Mistral, and DeepInfra via the OpenAI-compatible shapes, xAI Grok STT, and ElevenLabs STT + TTS. xAI configured through OAuth stays on the relay (the OAuth bearer refreshes server-side).

### <a href="#desktop-gpt-live-voice-chat-mode-full-duplex-delegates-to-hermes" data-card="">Desktop: GPT-Live voice chat mode (full duplex, delegates to Hermes)</a><span class="sr-only">Copy Anchor Link</span>

The chained loop above is one of two voice chat modes in the desktop app. The other replaces the whole STT → turn → TTS chain with **one full-duplex voice model**, OpenAI's `gpt-live-1`: it listens while it speaks, handles interruptions, backchannels and background noise itself, and has **no tools of its own**. Whenever you ask for real work it *delegates* to Hermes, which answers as usual — with whatever model and provider the session has selected, the full toolset, memory and approvals — and the voice paraphrases the answer aloud.

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>voice:
  voice_chat_mode: gpt-live     # chained (default) | gpt-live
  gpt_live:
    voice: marin                # marin, cedar, quartz, ripple, vesper, willow, stone, gleam, meridian, …
    instructions: &quot;&quot;            # optional extra persona sentences (tone, pace, language)</code></pre>
</figure>

Requirements: an OpenAI API key (`OPENAI_API_KEY`, `VOICE_TOOLS_OPENAI_KEY`, or `voice.gpt_live.api_key`). The voice layer is billed by OpenAI at **\$0.05 per minute of session time** (idle time counts); the Hermes turn is billed on its own provider as always. The mode is also in Settings → Voice → *Voice Chat Mode*.

How it works: pressing the voice button opens a WebRTC session from the desktop to GPT-Live; the desktop only ever receives a session id and an SDP answer — the key stays on the machine, which performs the session creation (`POST /api/audio/voice-live/session`). Each `session.delegation.created` becomes a normal turn on the open chat (the bubble shows what you said; the recent spoken exchange rides the model input as a per-turn note, never the system prompt, so the reply is speakable prose). Tool activity is fed to the voice as quiet context ("Hermes is working: terminal") so it can tell you what is happening if you ask; the final answer is streamed back sentence by sentence. Saying the stop phrase ends the conversation. If `gpt-live` is selected but no key resolves, the button falls back to the chained mode with a notice.

Not supported in this mode: the Nous-managed audio proxy (direct key only), the CLI/TUI (`/voice` keeps the chained loop), and the `tts` tool (it keeps using `tts.provider`).

### <a href="#voice-chat-model" data-card="">Voice chat model</a><span class="sr-only">Copy Anchor Link</span>

Spoken turns can run on a different (usually faster) model than the one you type to. Set the `voice_chat` auxiliary slot, in Settings → Models → Auxiliary models on Desktop, in `hermes model` → Auxiliary models, or in config.yaml:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>auxiliary:
  voice_chat:
    provider: openrouter          # &quot;auto&quot; = the session&#39;s model (default)
    model: google/gemini-3-flash-preview   # empty with a provider = that provider&#39;s fast model
    reasoning_effort: &quot;&quot;          # default: inherit the live session&#39;s thinking</code></pre>
</figure>

An unset or empty voice effort inherits the live session's thinking, even when a separate voice model is selected. Set `low` or `none` only to opt into a different effort: changing thinking settings can split Anthropic's message cache between voice and typed turns. An explicitly disabled route that cannot switch reasoning off gets its lowest accepted level instead, and a route that rejects the disable at runtime is remembered for the next voice turn. Existing saved `none` values remain explicit; remove the value or set `""` to inherit.

It applies to every chained voice turn: CLI and TUI voice mode, the Desktop voice conversation, and voice notes on messaging platforms. The voice turn has the full toolset; only the model answering it changes. The next typed message goes back to the session's model, and so do memory and skill reviews after the turn. Usage is recorded under the `voice_chat` task, so the session keeps the model you picked as its own.

The voice model never forces a compaction: when the conversation is already larger than its context window, that turn runs on the session's model and a one-time notice says so. GPT-Live voice chat ignores this slot, because there the voice layer already is the fast model and delegates real work to the session's model.

### <a href="#barge-in" data-card="">Barge-in</a><span class="sr-only">Copy Anchor Link</span>

You can interrupt the agent at ANY point in its turn — the microphone stays live from the moment you finish speaking until the reply has fully played (full duplex):

- **Interject while it's thinking** — in continuous voice mode, speaking during LLM generation (before any audio plays) interrupts the in-flight turn and your interjection becomes the next message, the same as typing over a running turn.
- **Talk over it** — speaking while the agent's reply plays cuts playback the moment you start talking and submits what you said. The detector calibrates its noise floor against the *quiet room* at turn start (never against the playback itself), so speaker bleed can't deafen it and normal speech reliably trips it.
- **Type or press the record key** — sending a new message or hitting the push-to-talk key stops playback instantly on every surface.
- **Say "stop"** — the stop phrase works in both phases: mid-generation it interrupts the turn AND ends the voice chat; mid-playback it cuts the speech and ends the chat.

Tuning (config.yaml): `voice.barge_in: false` disables it; `voice.barge_in_threshold_multiplier` (default `3.0`) scales the speech trigger over the quiet-room floor — lower is more sensitive; the desktop app also scales its playback-phase trigger by it, so a quiet Bluetooth headset that can't interrupt a reply can use e.g. `1.5`; `voice.barge_in_grace_seconds` (default `0.5`) suppresses trips right after playback starts. Set `HERMES_VOICE_DEBUG=1` to stream per-block VAD diagnostics (calibrated floor, RMS, trip decisions) to stderr for live tuning.

The agent **knows** it was interrupted: the next message carries a short note telling the model its spoken reply was cut off, so it can react naturally ("rude!") or pick up where it left off instead of being oblivious.

### <a href="#hallucination-filter" data-card="">Hallucination Filter</a><span class="sr-only">Copy Anchor Link</span>

Whisper sometimes generates phantom text from silence or background noise ("Thank you for watching", "Subscribe", etc.). The agent filters these out using a set of 26 known hallucination phrases across multiple languages, plus a regex pattern that catches repetitive variations.

------------------------------------------------------------------------

## <a href="#gateway-voice-reply-telegram--discord" data-card="">Gateway Voice Reply (Telegram &amp; Discord)</a><span class="sr-only">Copy Anchor Link</span>

If you haven't set up your messaging bots yet, see the platform-specific guides:

- [Telegram Setup Guide](/docs/user-guide/messaging/telegram)
- [Discord Setup Guide](/docs/user-guide/messaging/discord)

Start the gateway to connect to your messaging platforms:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes gateway        # Start the gateway (connects to configured platforms)
hermes gateway setup  # Interactive setup wizard for first-time configuration</code></pre>
</figure>

### <a href="#discord-channels-vs-dms" data-card="">Discord: Channels vs DMs</a><span class="sr-only">Copy Anchor Link</span>

The bot supports two interaction modes on Discord:


| Mode | How to Talk | Mention Required | Setup |
|----|----|----|----|
| **Direct Message (DM)** | Open the bot's profile → "Message" | No | Works immediately |
| **Server Channel** | Type in a text channel where the bot is present | Yes (`@botname`) | Bot must be invited to the server |


**DM (recommended for personal use):** Just open a DM with the bot and type — no @mention needed. Voice replies and all commands work the same as in channels.

**Server channels:** The bot only responds when you @mention it (e.g. `@hermesbyt4 hello`). Make sure you select the **bot user** from the mention popup, not the role with the same name.


To disable the mention requirement in server channels, add to `~/.hermes/.env`:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>DISCORD_REQUIRE_MENTION=false</code></pre>
</figure>

Or set specific channels as free-response (no mention needed):

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>DISCORD_FREE_RESPONSE_CHANNELS=123456789,987654321</code></pre>
</figure>


### <a href="#commands" data-card="">Commands</a><span class="sr-only">Copy Anchor Link</span>

These work in both Telegram and Discord (DMs and text channels):

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/voice          Toggle voice mode on/off
/voice on       Voice replies only when you send a voice message
/voice tts      Voice replies for ALL messages
/voice off      Disable voice replies
/voice status   Show current setting</code></pre>
</figure>

### <a href="#modes" data-card="">Modes</a><span class="sr-only">Copy Anchor Link</span>


| Mode         | Command      | Behavior                                        |
|--------------|--------------|-------------------------------------------------|
| `off`        | `/voice off` | Text only (default)                             |
| `voice_only` | `/voice on`  | Speaks reply only when you send a voice message |
| `all`        | `/voice tts` | Speaks reply to every message                   |


Voice mode setting is persisted across gateway restarts.

### <a href="#platform-delivery" data-card="">Platform Delivery</a><span class="sr-only">Copy Anchor Link</span>


| Platform | Format | Notes |
|----|----|----|
| **Telegram** | Voice bubble (Opus/OGG) | Plays inline in chat. ffmpeg converts MP3 → Opus if needed |
| **Discord** | Native voice bubble (Opus/OGG) | Plays inline like a user voice message. Falls back to file attachment if voice bubble API fails |


------------------------------------------------------------------------

## <a href="#discord-voice-channels" data-card="">Discord Voice Channels</a><span class="sr-only">Copy Anchor Link</span>

The most immersive voice feature: the bot joins a Discord voice channel, listens to users speaking, transcribes their speech, processes through the agent, and speaks the reply back in the voice channel.

### <a href="#setup" data-card="">Setup</a><span class="sr-only">Copy Anchor Link</span>

#### <a href="#1-discord-bot-permissions" data-card="">1. Discord Bot Permissions</a><span class="sr-only">Copy Anchor Link</span>

If you already have a Discord bot set up for text (see [Discord Setup Guide](/docs/user-guide/messaging/discord)), you need to add voice permissions.

Go to the <a href="https://discord.com/developers/applications" target="_blank" rel="noreferrer noopener">Discord Developer Portal</a> → your application → **Installation** → **Default Install Settings** → **Guild Install**:

**Add these permissions to the existing text permissions:**


| Permission             | Purpose                          | Required    |
|------------------------|----------------------------------|-------------|
| **Connect**            | Join voice channels              | Yes         |
| **Speak**              | Play TTS audio in voice channels | Yes         |
| **Use Voice Activity** | Detect when users are speaking   | Recommended |


**Updated Permissions Integer:**


| Level | Integer | What's Included |
|----|----|----|
| Text only | `309237763136` | View Channels, Send Messages, Read History, Embeds, Attachments, Threads, Reactions, Create Public Threads |
| Text + Voice | `309240908864` | All above + Connect, Speak |


**Re-invite the bot** with the updated permissions URL:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>https://discord.com/oauth2/authorize?client_id=YOUR_APP_ID&amp;scope=bot+applications.commands&amp;permissions=309240908864</code></pre>
</figure>

Replace `YOUR_APP_ID` with your Application ID from the Developer Portal.


Re-inviting the bot to a server it's already in will update its permissions without removing it. You won't lose any data or configuration.


#### <a href="#2-privileged-gateway-intents" data-card="">2. Privileged Gateway Intents</a><span class="sr-only">Copy Anchor Link</span>

In the <a href="https://discord.com/developers/applications" target="_blank" rel="noreferrer noopener">Developer Portal</a> → your application → **Bot** → **Privileged Gateway Intents**, enable all three:


| Intent | Purpose |
|----|----|
| **Presence Intent** | Detect user online/offline status |
| **Server Members Intent** | Resolve usernames in `DISCORD_ALLOWED_USERS` to numeric IDs (conditional) |
| **Message Content Intent** | Read text message content in channels |


**Message Content Intent** is required. **Server Members Intent** is only needed if your `DISCORD_ALLOWED_USERS` list uses usernames — if you use numeric user IDs, you can leave it OFF. Voice-channel SSRC → user_id mapping comes from Discord's SPEAKING opcode on the voice websocket and does **not** require the Server Members Intent.

#### <a href="#3-opus-codec" data-card="">3. Opus Codec</a><span class="sr-only">Copy Anchor Link</span>

The Opus codec library must be installed on the machine running the gateway:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># macOS (Homebrew)
brew install opus

# Ubuntu/Debian
sudo apt install libopus0</code></pre>
</figure>

The bot auto-loads the codec from:

- **macOS:** `/opt/homebrew/lib/libopus.dylib`
- **Linux:** `libopus.so.0`

#### <a href="#4-environment-variables" data-card="">4. Environment Variables</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># ~/.hermes/.env

# Discord bot (already configured for text)
DISCORD_BOT_TOKEN=your-bot-token
DISCORD_ALLOWED_USERS=your-user-id

# PM prepares local Faster-Whisper on supported targets; no STT API key is needed.
# GROQ_API_KEY=your-key            # Alternative: cloud-based, fast, free tier

# TTS — optional. Edge TTS and NeuTTS need no key.
# ELEVENLABS_API_KEY=***      # Premium quality
# VOICE_TOOLS_OPENAI_KEY=***  # OpenAI TTS / Whisper</code></pre>
</figure>

### <a href="#start-the-gateway" data-card="">Start the Gateway</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes gateway        # Start with existing configuration</code></pre>
</figure>

The bot should come online in Discord within a few seconds.

### <a href="#commands-1" data-card="">Commands</a><span class="sr-only">Copy Anchor Link</span>

Use these in the Discord text channel where the bot is present:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/voice join      Bot joins your current voice channel
/voice channel   Alias for /voice join
/voice leave     Bot disconnects from voice channel
/voice status    Show voice mode and connected channel</code></pre>
</figure>


You must be in a voice channel before running `/voice join`. The bot joins the same VC you're in.


### <a href="#how-it-works-1" data-card="">How It Works</a><span class="sr-only">Copy Anchor Link</span>

When the bot joins a voice channel, it:

1.  **Listens** to each user's audio stream independently
2.  **Detects silence** — 1.5s of silence after at least 0.5s of speech triggers processing
3.  **Transcribes** the audio via Whisper STT (local, Groq, or OpenAI)
4.  **Processes** through the full agent pipeline (session, tools, memory)
5.  **Speaks** the reply back in the voice channel via TTS

### <a href="#text-channel-integration" data-card="">Text Channel Integration</a><span class="sr-only">Copy Anchor Link</span>

When the bot is in a voice channel:

- Transcripts appear in the text channel: `[Voice] @user: what you said`
- Agent responses are sent as text in the channel AND spoken in the VC
- The text channel is the one where `/voice join` was issued
- Running `/voice join` from another text channel moves the binding there; speech captured before the move, whether still being transcribed or not yet finished, is dropped, not posted to the new channel

### <a href="#echo-prevention" data-card="">Echo Prevention</a><span class="sr-only">Copy Anchor Link</span>

The bot automatically pauses its audio listener while playing TTS replies, preventing it from hearing and re-processing its own output.

### <a href="#access-control" data-card="">Access Control</a><span class="sr-only">Copy Anchor Link</span>

Only users allowed by `DISCORD_ALLOWED_USERS` or `DISCORD_ALLOWED_ROLES` can interact via voice; a role is checked for the speaker each time they talk. Other users' audio is silently ignored.

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># ~/.hermes/.env
DISCORD_ALLOWED_USERS=284102345871466496</code></pre>
</figure>

------------------------------------------------------------------------

## <a href="#configuration-reference" data-card="">Configuration Reference</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#configyaml" data-card="">config.yaml</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Voice recording (CLI)
voice:
  record_key: &quot;ctrl+b&quot;            # Key to start/stop recording
  max_recording_seconds: 120       # Maximum recording length
  auto_tts: false                  # Enable automatic spoken replies in gateway chats
  auto_tts_mode: &quot;all&quot;             # &quot;all&quot; (legacy default) | &quot;voice_only&quot;
  beep_enabled: true               # Play record start/stop beeps
  silence_threshold: 200           # RMS level (0-32767) below which counts as silence
  silence_duration: 3.0            # Seconds of silence before auto-stop
  stop_phrases: [&quot;stop&quot;]           # Saying exactly one of these ends the voice chat; [] disables

# Speech-to-Text
stt:
  enabled: true                     # set to false to skip auto-transcription —
                                    # the gateway still caches the audio file and
                                    # passes its path to the agent as part of the
                                    # inbound message, useful for custom pipelines
                                    # (diarization, alignment, archival, etc.).
                                    # When enabled, the agent gets the quoted
                                    # transcript followed by a
                                    # &quot;[User sent audio: &lt;path&gt;]&quot; line, so the
                                    # recording stays reachable after STT succeeds
  provider: &quot;local&quot;                  # &quot;local&quot; (free) | &quot;groq&quot; | &quot;openai&quot; | &quot;mistral&quot; | &quot;xai&quot; | &quot;elevenlabs&quot; | &quot;deepinfra&quot;
  language: &quot;en&quot;                     # global hint for every provider; set &quot;&quot; to auto-detect
  local:
    model: &quot;base&quot;                    # tiny, base, small, medium, large-v3, turbo
    language: &quot;&quot;                     # optional ISO-639-1 hint; blank = stt.language, then HERMES_LOCAL_STT_LANGUAGE, then auto-detect
  groq:
    language: &quot;&quot;                     # optional ISO-639-1 hint; blank = stt.language, then HERMES_LOCAL_STT_LANGUAGE, then auto-detect
  # model: &quot;whisper-1&quot;              # Legacy: used when provider is not set

# Text-to-Speech
tts:
  provider: &quot;edge&quot;                 # &quot;edge&quot; (free) | &quot;elevenlabs&quot; | &quot;openai&quot; | &quot;neutts&quot; | &quot;minimax&quot; | &quot;mistral&quot; | &quot;gemini&quot; | &quot;xai&quot; | &quot;kittentts&quot; | &quot;piper&quot;
  edge:
    voice: &quot;en-US-AriaNeural&quot;      # 322 voices, 74 languages
  elevenlabs:
    voice_id: &quot;pNInz6obpgDQGcFmaJgB&quot;    # Adam
    model_id: &quot;eleven_multilingual_v2&quot;   # or eleven_v3, eleven_flash_v2_5, ... (Desktop Settings → Voice accepts any model id)
  openai:
    model: &quot;gpt-4o-mini-tts&quot;
    voice: &quot;alloy&quot;                 # alloy, echo, fable, onyx, nova, shimmer
    base_url: &quot;https://api.openai.com/v1&quot;  # optional: override for self-hosted or OpenAI-compatible endpoints
    # The `text_to_speech` tool accepts an optional per-call `instructions`
    # argument (tone, emotion, pacing, accent, whispering) that is forwarded
    # to `gpt-4o-mini-tts` and to OpenAI-compatible voice-design servers
    # (e.g. Qwen3-TTS-VoiceDesign via oMLX). See OpenAI&#39;s voice-design guide:
    # https://platform.openai.com/docs/guides/text-to-speech
  neutts:
    ref_audio: &#39;&#39;
    ref_text: &#39;&#39;
    model: neuphonic/neutts-air-q4-gguf
    device: cpu</code></pre>
</figure>

Blank provider language settings inherit the global `stt.language` value (default `"en"`) before consulting the environment. See [STT language resolution](/docs/user-guide/configuration#speech-to-text-stt) for the auto-detection conditions and command-backend limits.

### <a href="#environment-variables" data-card="">Environment Variables</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Speech-to-Text providers (local needs no key)
# PM prepares local Faster-Whisper on supported targets; no STT API key is needed.
GROQ_API_KEY=...                    # Groq Whisper (fast, free tier)
VOICE_TOOLS_OPENAI_KEY=...         # OpenAI Whisper (paid)

# STT advanced overrides (optional)
STT_GROQ_MODEL=whisper-large-v3-turbo    # Override default Groq STT model
STT_OPENAI_MODEL=whisper-1               # Override default OpenAI STT model
GROQ_BASE_URL=https://api.groq.com/openai/v1     # Custom Groq endpoint
STT_OPENAI_BASE_URL=https://api.openai.com/v1    # Custom OpenAI STT endpoint

# Text-to-Speech providers (Edge TTS and NeuTTS need no key)
ELEVENLABS_API_KEY=***             # ElevenLabs (premium quality)
# VOICE_TOOLS_OPENAI_KEY above also enables OpenAI TTS

# Discord voice channel
DISCORD_BOT_TOKEN=...
DISCORD_ALLOWED_USERS=...</code></pre>
</figure>

### <a href="#stt-provider-comparison" data-card="">STT Provider Comparison</a><span class="sr-only">Copy Anchor Link</span>


| Provider | Model | Speed | Quality | Cost | API Key |
|----|----|----|----|----|----|
| **Local** | `base` | Fast (depends on CPU/GPU) | Good | Free | No |
| **Local** | `small` | Medium | Better | Free | No |
| **Local** | `large-v3` | Slow | Best | Free | No |
| **Groq** | `whisper-large-v3-turbo` | Very fast (~0.5s) | Good | Free tier | Yes |
| **Groq** | `whisper-large-v3` | Fast (~1s) | Better | Free tier | Yes |
| **OpenAI** | `whisper-1` | Fast (~1s) | Good | Paid | Yes |
| **OpenAI** | `gpt-4o-transcribe` | Medium (~2s) | Best | Paid | Yes |
| **OpenAI** | `gpt-transcribe` | Fast | Best | Paid (\$0.0045/min) | Yes |
| **Mistral** | `voxtral-mini-latest` | Fast | Good | Paid | Yes |
| **xAI** | `grok-voice-transcribe-2.0` | Fast | Best | Paid (\$0.10/hr batch) | Yes |


Provider priority (automatic fallback): **local** \> **groq** \> **openai**

### <a href="#long-recordings-and-upload-limits" data-card="">Long recordings and upload limits</a><span class="sr-only">Copy Anchor Link</span>

Cloud providers cap a single request: OpenAI and Groq accept 25 MB, Mistral 500 MB (60 minutes), xAI 500 MB and ElevenLabs just under 5 GB. Some OpenAI models also have a practical length limit per request: about 7.5 minutes for `gpt-4o-transcribe` and `gpt-4o-mini-transcribe` (their 2,000-token output ceiling) and 10 minutes for `whisper-1` (so each request finishes inside the default 60 s timeout). When a voice note, audio attachment or voice-mode recording is over the active provider's limit, Hermes first re-encodes it to compact 16 kHz mono AAC, which fits most recordings into one request. If it is still too large, Hermes splits it at pauses, transcribes the pieces in order and joins the text. Local providers have no upload limit and are never split. ffmpeg is required for both steps.

### <a href="#tts-provider-comparison" data-card="">TTS Provider Comparison</a><span class="sr-only">Copy Anchor Link</span>


| Provider       | Quality   | Cost | Latency            | Key Required |
|----------------|-----------|------|--------------------|--------------|
| **Edge TTS**   | Good      | Free | ~1s                | No           |
| **ElevenLabs** | Excellent | Paid | ~2s                | Yes          |
| **OpenAI TTS** | Good      | Paid | ~1.5s              | Yes          |
| **NeuTTS**     | Good      | Free | Depends on CPU/GPU | No           |


NeuTTS uses the `tts.neutts` config block above.

For `openai`, the `text_to_speech` tool accepts an optional `instructions` argument that unlocks `gpt-4o-mini-tts`'s voice-design capability (tone, emotion, pacing, accent, whispering). The same field also routes to OpenAI-compatible voice-design servers mounted via `tts.openai.base_url` (e.g. Qwen3-TTS-VoiceDesign via oMLX).

------------------------------------------------------------------------

## <a href="#troubleshooting" data-card="">Troubleshooting</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#no-audio-device-found-cli" data-card="">"No audio device found" (CLI)</a><span class="sr-only">Copy Anchor Link</span>

PortAudio is not installed:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>brew install portaudio    # macOS
sudo apt install portaudio19-dev  # Ubuntu</code></pre>
</figure>

If you are running Hermes inside Docker on a Linux desktop, the container also needs access to your host audio socket. See the [Docker audio bridge](/docs/user-guide/docker#optional-linux-desktop-audio-bridge) notes for a PulseAudio/PipeWire-compatible setup.

### <a href="#bot-doesnt-respond-in-discord-server-channels" data-card="">Bot doesn't respond in Discord server channels</a><span class="sr-only">Copy Anchor Link</span>

The bot requires an @mention by default in server channels. Make sure you:

1.  Type `@` and select the **bot user** (with the \#discriminator), not the **role** with the same name
2.  Or use DMs instead — no mention needed
3.  Or set `DISCORD_REQUIRE_MENTION=false` in `~/.hermes/.env`

### <a href="#bot-joins-vc-but-doesnt-hear-me" data-card="">Bot joins VC but doesn't hear me</a><span class="sr-only">Copy Anchor Link</span>

- Check your Discord user ID is in `DISCORD_ALLOWED_USERS`
- Make sure you're not muted in Discord
- The bot needs a SPEAKING event from Discord before it can map your audio — start speaking within a few seconds of joining

### <a href="#bot-hears-me-but-doesnt-respond" data-card="">Bot hears me but doesn't respond</a><span class="sr-only">Copy Anchor Link</span>

- Verify STT is available: install `faster-whisper` (no key needed) or set `GROQ_API_KEY` / `VOICE_TOOLS_OPENAI_KEY`
- Check the LLM model is configured and accessible
- Review gateway logs: `tail -f ~/.hermes/logs/gateway.log`

### <a href="#bot-responds-in-text-but-not-in-voice-channel" data-card="">Bot responds in text but not in voice channel</a><span class="sr-only">Copy Anchor Link</span>

- TTS provider may be failing — check API key and quota
- Edge TTS (free, no key) is the default fallback
- Check logs for TTS errors

### <a href="#whisper-returns-garbage-text" data-card="">Whisper returns garbage text</a><span class="sr-only">Copy Anchor Link</span>

The hallucination filter catches most cases automatically. If you're still getting phantom transcripts:

- Use a quieter environment
- Adjust `silence_threshold` in config (higher = less sensitive)
- Try a different STT model


<a href="https://github.com/NousResearch/hermes-agent/edit/main/apps/docs/content/en/user-guide/features/voice-mode.md" class="text-sm text-fd-muted-foreground hover:text-fd-foreground" target="_blank" rel="noreferrer noopener">Edit this page on GitHub</a>


<a href="/docs/user-guide/features/batch-processing" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full"></a>


Batch Processing


Previous Page

<a href="/docs/user-guide/features/wake-word" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full text-end"></a>


Wake Word


Next Page


