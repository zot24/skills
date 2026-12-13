> Source: https://hermes-agent.nousresearch.com/docs/guides/use-voice-mode-with-hermes/



# <a href="#use-voice-mode-with-hermes" data-card="">Use Voice Mode with Hermes</a><span class="sr-only">Copy Anchor Link</span>

Python dependency commands on this page use a [PM-prepared source checkout](/docs/reference/package-management#developer-workflow). After a dependency change, reactivate the checkout and restart Hermes.

This guide is the practical companion to the [Voice Mode feature reference](/docs/user-guide/features/voice-mode).

If the feature page explains what voice mode can do, this guide shows how to actually use it well.


[Nous Portal](/docs/integrations/nous-portal) bundles both the LLM and TTS through one OAuth — voice mode works end-to-end with no extra credentials.


## <a href="#what-voice-mode-is-good-for" data-card="">What voice mode is good for</a><span class="sr-only">Copy Anchor Link</span>

Voice mode is especially useful when:

- you want a hands-free CLI workflow
- you want spoken responses in Telegram or Discord
- you want Hermes sitting in a Discord voice channel for live conversation
- you want quick idea capture, debugging, or back-and-forth while walking around instead of typing

## <a href="#choose-your-voice-mode-setup" data-card="">Choose your voice mode setup</a><span class="sr-only">Copy Anchor Link</span>

There are really three different voice experiences in Hermes.


| Mode | Best for | Platform |
|----|----|----|
| Interactive microphone loop | Personal hands-free use while coding or researching | CLI |
| Voice replies in chat | Spoken responses alongside normal messaging | Telegram, Discord |
| Live voice channel bot | Group or personal live conversation in a VC | Discord voice channels |


A good path is:

1.  get text working first
2.  enable voice replies second
3.  move to Discord voice channels last if you want the full experience

## <a href="#step-1-make-sure-normal-hermes-works-first" data-card="">Step 1: make sure normal Hermes works first</a><span class="sr-only">Copy Anchor Link</span>

Before touching voice mode, verify that:

- Hermes starts
- your provider is configured
- the agent can answer text prompts normally

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes</code></pre>
</figure>

Ask something simple:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>What tools do you have available?</code></pre>
</figure>

If that is not solid yet, fix text mode first.

## <a href="#step-2-install-the-right-extras" data-card="">Step 2: install the right extras</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#cli-microphone--playback" data-card="">CLI microphone + playback</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>cd ~/.hermes/hermes-agent &amp;&amp; python -c &quot;import pm; pm.sync_venv([&#39;voice&#39;], explicit=True)&quot;</code></pre>
</figure>

### <a href="#messaging-platforms" data-card="">Messaging platforms</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>cd ~/.hermes/hermes-agent &amp;&amp; python -c &quot;import pm; pm.sync_venv([&#39;messaging&#39;], explicit=True)&quot;</code></pre>
</figure>

### <a href="#premium-elevenlabs-tts" data-card="">Premium ElevenLabs TTS</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>cd ~/.hermes/hermes-agent &amp;&amp; python -c &quot;import pm; pm.sync_venv([&#39;tts-premium&#39;], explicit=True)&quot;</code></pre>
</figure>

### <a href="#local-neutts-optional" data-card="">Local NeuTTS (optional)</a><span class="sr-only">Copy Anchor Link</span>

The declared `neutts` dependency requires Python below 3.14. The Hermes runtime requires Python 3.14, so requesting this extra does not install NeuTTS there. Choose a compatible provider. A separately managed NeuTTS command provider needs its own supported Python environment.

### <a href="#combined-voice-and-messaging-setup" data-card="">Combined voice and messaging setup</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>python -c &quot;import pm; pm.sync_venv([&#39;voice&#39;, &#39;messaging&#39;, &#39;tts-premium&#39;, &#39;edge-tts&#39;], explicit=True)&quot;</code></pre>
</figure>

The `all` extra is not every optional feature. It does not include these voice and messaging extras.

## <a href="#step-3-install-system-dependencies" data-card="">Step 3: install system dependencies</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#macos" data-card="">macOS</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>brew install portaudio ffmpeg opus
brew install espeak-ng</code></pre>
</figure>

### <a href="#ubuntu--debian" data-card="">Ubuntu / Debian</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>sudo apt install portaudio19-dev ffmpeg libopus0
sudo apt install espeak-ng</code></pre>
</figure>

Why these matter:

- `portaudio` → microphone input / playback for CLI voice mode
- `ffmpeg` → audio conversion for TTS and messaging delivery
- `opus` → Discord voice codec support
- `espeak-ng` → phonemizer backend for NeuTTS

## <a href="#step-4-choose-stt-and-tts-providers" data-card="">Step 4: choose STT and TTS providers</a><span class="sr-only">Copy Anchor Link</span>

Hermes supports both local and cloud speech stacks.

### <a href="#easiest--cheapest-setup" data-card="">Easiest / cheapest setup</a><span class="sr-only">Copy Anchor Link</span>

Use local STT and free Edge TTS:

- STT provider: `local`
- TTS provider: `edge`

This is usually the best place to start.

### <a href="#environment-file-example" data-card="">Environment file example</a><span class="sr-only">Copy Anchor Link</span>

Add to `~/.hermes/.env`:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code># Cloud STT options (local needs no key)
GROQ_API_KEY=***
VOICE_TOOLS_OPENAI_KEY=***

# Premium TTS (optional)
ELEVENLABS_API_KEY=***</code></pre>
</figure>

### <a href="#provider-recommendations" data-card="">Provider recommendations</a><span class="sr-only">Copy Anchor Link</span>

#### <a href="#speech-to-text" data-card="">Speech-to-text</a><span class="sr-only">Copy Anchor Link</span>

- `local` → best default for privacy and zero-cost use
- `groq` → very fast cloud transcription
- `openai` → good paid fallback

#### <a href="#text-to-speech" data-card="">Text-to-speech</a><span class="sr-only">Copy Anchor Link</span>

- `edge` → free and good enough for most users
- `neutts` → free local/on-device TTS
- `elevenlabs` → best quality
- `openai` → good middle ground
- `mistral` → multilingual, native Opus

### <a href="#if-you-use-hermes-setup" data-card="">If you use <code>hermes setup</code></a><span class="sr-only">Copy Anchor Link</span>

Setup requests declared Python extras through PM. It cannot override their Python-version or platform markers:

The declared `neutts` dependency requires Python below 3.14. The Hermes runtime requires Python 3.14, so requesting this extra does not install NeuTTS there. Choose a compatible provider. A separately managed NeuTTS command provider needs its own supported Python environment.

Select another provider if a dependency cannot run on your platform.

## <a href="#step-5-recommended-config" data-card="">Step 5: recommended config</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>voice:
  record_key: &quot;ctrl+b&quot;
  submit_mode: &quot;direct&quot;  # TUI: direct | draft
  max_recording_seconds: 120
  auto_tts: false
  auto_tts_mode: &quot;all&quot;  # all (legacy default) | voice_only
  concise_responses: true
  beep_enabled: true
  silence_threshold: 200
  silence_duration: 3.0

stt:
  provider: &quot;local&quot;
  local:
    model: &quot;base&quot;

tts:
  provider: &quot;edge&quot;
  edge:
    voice: &quot;en-US-AriaNeural&quot;</code></pre>
</figure>

This is a good conservative default for most people.

In the TUI, `voice.submit_mode` controls what happens after transcription:

- `direct` (default) submits the transcript immediately.
- `draft` puts the transcript in the composer so you can edit or cancel it before pressing Enter.

For editable voice drafts, set:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>voice:
  submit_mode: &quot;draft&quot;</code></pre>
</figure>

If you want local TTS instead, switch the `tts` block to:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>tts:
  provider: &quot;neutts&quot;
  neutts:
    ref_audio: &#39;&#39;
    ref_text: &#39;&#39;
    model: neuphonic/neutts-air-q4-gguf
    device: cpu</code></pre>
</figure>

## <a href="#use-case-1-cli-voice-mode" data-card="">Use case 1: CLI voice mode</a><span class="sr-only">Copy Anchor Link</span>

## <a href="#turn-it-on" data-card="">Turn it on</a><span class="sr-only">Copy Anchor Link</span>

Start Hermes:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes</code></pre>
</figure>

Inside the CLI:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/voice on</code></pre>
</figure>

### <a href="#recording-flow" data-card="">Recording flow</a><span class="sr-only">Copy Anchor Link</span>

Default key:

- `Ctrl+B`

Workflow:

1.  press `Ctrl+B`
2.  speak
3.  wait for silence detection to stop recording automatically
4.  Hermes transcribes and responds
5.  if TTS is on, it speaks the answer
6.  the loop can automatically restart for continuous use

### <a href="#useful-commands" data-card="">Useful commands</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/voice
/voice on
/voice off
/voice tts
/voice status</code></pre>
</figure>

### <a href="#good-cli-workflows" data-card="">Good CLI workflows</a><span class="sr-only">Copy Anchor Link</span>

#### <a href="#walk-up-debugging" data-card="">Walk-up debugging</a><span class="sr-only">Copy Anchor Link</span>

Say:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>I keep getting a docker permission error. Help me debug it.</code></pre>
</figure>

Then continue hands-free:

- "Read the last error again"
- "Explain the root cause in simpler terms"
- "Now give me the exact fix"

#### <a href="#research--brainstorming" data-card="">Research / brainstorming</a><span class="sr-only">Copy Anchor Link</span>

Great for:

- walking around while thinking
- dictating half-formed ideas
- asking Hermes to structure your thoughts in real time

#### <a href="#accessibility--low-typing-sessions" data-card="">Accessibility / low-typing sessions</a><span class="sr-only">Copy Anchor Link</span>

If typing is inconvenient, voice mode is one of the fastest ways to stay in the full Hermes loop.

## <a href="#tuning-cli-behavior" data-card="">Tuning CLI behavior</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#silence-threshold" data-card="">Silence threshold</a><span class="sr-only">Copy Anchor Link</span>

If Hermes starts/stops too aggressively, tune:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>voice:
  silence_threshold: 250</code></pre>
</figure>

Higher threshold = less sensitive.

### <a href="#silence-duration" data-card="">Silence duration</a><span class="sr-only">Copy Anchor Link</span>

If you pause a lot between sentences, increase:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>voice:
  silence_duration: 4.0</code></pre>
</figure>

### <a href="#record-key" data-card="">Record key</a><span class="sr-only">Copy Anchor Link</span>

If `Ctrl+B` conflicts with your terminal or tmux habits:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>voice:
  record_key: &quot;ctrl+space&quot;</code></pre>
</figure>

## <a href="#use-case-2-voice-replies-in-telegram-or-discord" data-card="">Use case 2: voice replies in Telegram or Discord</a><span class="sr-only">Copy Anchor Link</span>

This mode is simpler than full voice channels.

Hermes stays a normal chat bot, but can speak replies.

### <a href="#start-the-gateway" data-card="">Start the gateway</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes gateway</code></pre>
</figure>

### <a href="#turn-on-voice-replies" data-card="">Turn on voice replies</a><span class="sr-only">Copy Anchor Link</span>

Inside Telegram or Discord:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/voice on</code></pre>
</figure>

or

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/voice tts</code></pre>
</figure>

### <a href="#modes" data-card="">Modes</a><span class="sr-only">Copy Anchor Link</span>


| Mode         | Meaning                             |
|--------------|-------------------------------------|
| `off`        | text only                           |
| `voice_only` | speak only when the user sent voice |
| `all`        | speak every reply                   |


### <a href="#when-to-use-which-mode" data-card="">When to use which mode</a><span class="sr-only">Copy Anchor Link</span>

- `/voice on` if you want spoken replies only for voice-originating messages
- `/voice tts` if you want a full spoken assistant all the time

### <a href="#good-messaging-workflows" data-card="">Good messaging workflows</a><span class="sr-only">Copy Anchor Link</span>

#### <a href="#telegram-assistant-on-your-phone" data-card="">Telegram assistant on your phone</a><span class="sr-only">Copy Anchor Link</span>

Use when:

- you are away from your machine
- you want to send voice notes and get quick spoken replies
- you want Hermes to function like a portable research or ops assistant

#### <a href="#discord-dms-with-spoken-output" data-card="">Discord DMs with spoken output</a><span class="sr-only">Copy Anchor Link</span>

Useful when you want private interaction without server-channel mention behavior.

## <a href="#use-case-3-discord-voice-channels" data-card="">Use case 3: Discord voice channels</a><span class="sr-only">Copy Anchor Link</span>

This is the most advanced mode.

Hermes joins a Discord VC, listens to user speech, transcribes it, runs the normal agent pipeline, and speaks replies back into the channel.

## <a href="#required-discord-permissions" data-card="">Required Discord permissions</a><span class="sr-only">Copy Anchor Link</span>

In addition to the normal text-bot setup, make sure the bot has:

- Connect
- Speak
- preferably Use Voice Activity

Also enable privileged intents in the Developer Portal:

- Presence Intent
- Server Members Intent
- Message Content Intent

## <a href="#join-and-leave" data-card="">Join and leave</a><span class="sr-only">Copy Anchor Link</span>

In a Discord text channel where the bot is present:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>/voice join
/voice leave
/voice status</code></pre>
</figure>

### <a href="#what-happens-when-joined" data-card="">What happens when joined</a><span class="sr-only">Copy Anchor Link</span>

- users speak in the VC
- Hermes detects speech boundaries
- transcripts are posted in the associated text channel
- Hermes responds in text and audio
- the text channel is the one where `/voice join` was issued

### <a href="#best-practices-for-discord-vc-use" data-card="">Best practices for Discord VC use</a><span class="sr-only">Copy Anchor Link</span>

- keep `DISCORD_ALLOWED_USERS` tight
- use a dedicated bot/testing channel at first
- verify STT and TTS work in ordinary text-chat voice mode before trying VC mode

## <a href="#voice-quality-recommendations" data-card="">Voice quality recommendations</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#best-quality-setup" data-card="">Best quality setup</a><span class="sr-only">Copy Anchor Link</span>

- STT: local `large-v3` or Groq `whisper-large-v3`
- TTS: ElevenLabs

### <a href="#best-speed--convenience-setup" data-card="">Best speed / convenience setup</a><span class="sr-only">Copy Anchor Link</span>

- STT: local `base` or Groq
- TTS: Edge

### <a href="#best-zero-cost-setup" data-card="">Best zero-cost setup</a><span class="sr-only">Copy Anchor Link</span>

- STT: local
- TTS: Edge

## <a href="#common-failure-modes" data-card="">Common failure modes</a><span class="sr-only">Copy Anchor Link</span>

### <a href="#no-audio-device-found" data-card="">"No audio device found"</a><span class="sr-only">Copy Anchor Link</span>

Install `portaudio`.

### <a href="#bot-joins-but-hears-nothing" data-card="">"Bot joins but hears nothing"</a><span class="sr-only">Copy Anchor Link</span>

Check:

- your Discord user ID is in `DISCORD_ALLOWED_USERS`
- you are not muted
- privileged intents are enabled
- the bot has Connect/Speak permissions

### <a href="#it-transcribes-but-does-not-speak" data-card="">"It transcribes but does not speak"</a><span class="sr-only">Copy Anchor Link</span>

Check:

- TTS provider config
- API key / quota for ElevenLabs or OpenAI
- `ffmpeg` install for Edge conversion paths

### <a href="#whisper-outputs-garbage" data-card="">"Whisper outputs garbage"</a><span class="sr-only">Copy Anchor Link</span>

Try:

- quieter environment
- higher `silence_threshold`
- different STT provider/model
- shorter, clearer utterances

### <a href="#it-works-in-dms-but-not-in-server-channels" data-card="">"It works in DMs but not in server channels"</a><span class="sr-only">Copy Anchor Link</span>

That is often mention policy.

By default, the bot needs an `@mention` in Discord server text channels unless configured otherwise.

## <a href="#suggested-first-week-setup" data-card="">Suggested first-week setup</a><span class="sr-only">Copy Anchor Link</span>

If you want the shortest path to success:

1.  get text Hermes working
2.  run `hermes setup tts` to enable voice support
3.  use CLI voice mode with local STT + Edge TTS
4.  then enable `/voice on` in Telegram or Discord
5.  only after that, try Discord VC mode

That progression keeps the debugging surface small.

## <a href="#where-to-read-next" data-card="">Where to read next</a><span class="sr-only">Copy Anchor Link</span>

- [Voice Mode feature reference](/docs/user-guide/features/voice-mode)
- [Messaging Gateway](/docs/user-guide/messaging)
- [Discord setup](/docs/user-guide/messaging/discord)
- [Telegram setup](/docs/user-guide/messaging/telegram)
- [Configuration](/docs/user-guide/configuration)


<a href="https://github.com/NousResearch/hermes-agent/edit/main/apps/docs/content/en/guides/use-voice-mode-with-hermes.md" class="text-sm text-fd-muted-foreground hover:text-fd-foreground" target="_blank" rel="noreferrer noopener">Edit this page on GitHub</a>


<a href="/docs/guides/use-soul-with-hermes" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full"></a>


Use SOUL.md with Hermes


Previous Page

<a href="/docs/guides/automate-with-cron" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full text-end"></a>


Automate Anything with Cron


Next Page


