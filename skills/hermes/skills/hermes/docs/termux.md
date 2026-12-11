> Source: https://hermes-agent.nousresearch.com/docs/getting-started/termux/



# <a href="#hermes-on-android-with-termux" data-card="">Hermes on Android with Termux</a><span class="sr-only">Copy Anchor Link</span>


Termux is currently broken


The Termux package does not work reliably right now. A fix is in progress and will ship soon. Until then, the steps below may fail or install a package that does not run. No stable Termux release has been published yet, so the steps use the `canary` channel; the `stable` URLs return 404.


The Termux package runs Hermes on **aarch64 (arm64-v8a)** Android devices. APT packages are published under `https://hermes-assets.nousresearch.com/releases/termux/<channel>`. Only the `canary` channel is published right now:


| Channel | APT suite | Contents |
|----|----|----|
| `canary` | `hermes-canary` | Prerelease builds from canary tags; versions carry `~canary.<timestamp>` |


The steps below use `canary`. The `stable` channel (`hermes-stable` suite with tagged `vMAJOR.MINOR.PATCH` releases) is not published yet. Both channels are signed with the same key.

The package includes Python, Node.js, npm, uv, ripgrep, ffmpeg, and their runtime libraries. The first `hermes dashboard` downloads pnpm and installs the web UI's JavaScript dependencies. CI builds the native Python wheels and the TUI before it creates the package. The device does not compile core dependencies or assemble its base Python environment during installation. The package uses Python 3.14 with the bionic interpreter pin; it does not require the same patch version as desktop CPython. The wheel closure is core plus `acp`, not all desktop extras.

## <a href="#install" data-card="">Install</a><span class="sr-only">Copy Anchor Link</span>

Use the standard <a href="https://termux.dev/" target="_blank" rel="noreferrer noopener">Termux</a> application. The package requires its standard prefix, `/data/data/com.termux/files/usr`. Other architectures and renamed Termux application packages are not supported. The wheels target Android API 24 (`android_24_arm64_v8a`). Do not use the desktop/server `install.sh` or a glibc Linux archive on this target.

1.  Install the tools for repository setup:

    <figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
    <div class="empty:hidden absolute top-3 right-2 z-2 backdrop-blur-lg rounded-lg text-fd-muted-foreground">
    <span class="sr-only">Copy Text</span>
    </div>
    <div class="text-[0.8125rem] py-3.5 overflow-auto max-h-[600px] fd-scroll-container focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-fd-ring" role="region" tabindex="0" style="--padding-right:calc(var(--spacing) * 8)">
    <pre class="min-w-full w-max *:flex *:flex-col"><code>pkg install curl gnupg</code></pre>
    </div>
    </figure>

2.  Download the public key:

    <figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
    <div class="empty:hidden absolute top-3 right-2 z-2 backdrop-blur-lg rounded-lg text-fd-muted-foreground">
    <span class="sr-only">Copy Text</span>
    </div>
    <div class="text-[0.8125rem] py-3.5 overflow-auto max-h-[600px] fd-scroll-container focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-fd-ring" role="region" tabindex="0" style="--padding-right:calc(var(--spacing) * 8)">
    <pre class="min-w-full w-max *:flex *:flex-col"><code>mkdir -p &quot;$PREFIX/etc/apt/keyrings&quot;
    curl -fsSL \
      https://hermes-assets.nousresearch.com/releases/termux/canary/key.asc \
      -o &quot;$PREFIX/etc/apt/keyrings/hermes-agent.asc&quot;</code></pre>
    </div>
    </figure>

3.  Verify its primary fingerprint:

    <figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
    <div class="empty:hidden absolute top-3 right-2 z-2 backdrop-blur-lg rounded-lg text-fd-muted-foreground">
    <span class="sr-only">Copy Text</span>
    </div>
    <div class="text-[0.8125rem] py-3.5 overflow-auto max-h-[600px] fd-scroll-container focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-fd-ring" role="region" tabindex="0" style="--padding-right:calc(var(--spacing) * 8)">
    <pre class="min-w-full w-max *:flex *:flex-col"><code>gpg --show-keys --with-fingerprint &quot;$PREFIX/etc/apt/keyrings/hermes-agent.asc&quot;</code></pre>
    </div>
    </figure>

    The repository key fingerprint is:

    <figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
    <div class="empty:hidden absolute top-3 right-2 z-2 backdrop-blur-lg rounded-lg text-fd-muted-foreground">
    <span class="sr-only">Copy Text</span>
    </div>
    <div class="text-[0.8125rem] py-3.5 overflow-auto max-h-[600px] fd-scroll-container focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-fd-ring" role="region" tabindex="0" style="--padding-right:calc(var(--spacing) * 8)">
    <pre class="min-w-full w-max *:flex *:flex-col"><code>C572 B5FD D1A2 9CCF A9A9 12B6 840B 0848 E139 156D</code></pre>
    </div>
    </figure>

    If the fingerprint differs, stop. Do not disable signature verification.

4.  Add the repository:

    <figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
    <div class="empty:hidden absolute top-3 right-2 z-2 backdrop-blur-lg rounded-lg text-fd-muted-foreground">
    <span class="sr-only">Copy Text</span>
    </div>
    <div class="text-[0.8125rem] py-3.5 overflow-auto max-h-[600px] fd-scroll-container focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-fd-ring" role="region" tabindex="0" style="--padding-right:calc(var(--spacing) * 8)">
    <pre class="min-w-full w-max *:flex *:flex-col"><code>printf &#39;%s\n&#39; \
      &quot;deb [signed-by=$PREFIX/etc/apt/keyrings/hermes-agent.asc] https://hermes-assets.nousresearch.com/releases/termux/canary hermes-canary main&quot; \
      &gt; &quot;$PREFIX/etc/apt/sources.list.d/hermes-agent.list&quot;</code></pre>
    </div>
    </figure>

5.  Install Hermes:

    <figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
    <div class="empty:hidden absolute top-3 right-2 z-2 backdrop-blur-lg rounded-lg text-fd-muted-foreground">
    <span class="sr-only">Copy Text</span>
    </div>
    <div class="text-[0.8125rem] py-3.5 overflow-auto max-h-[600px] fd-scroll-container focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-fd-ring" role="region" tabindex="0" style="--padding-right:calc(var(--spacing) * 8)">
    <pre class="min-w-full w-max *:flex *:flex-col"><code>pkg update
    pkg install hermes-agent</code></pre>
    </div>
    </figure>

6.  Configure a provider, then start the TUI:

    <figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
    <div class="empty:hidden absolute top-3 right-2 z-2 backdrop-blur-lg rounded-lg text-fd-muted-foreground">
    <span class="sr-only">Copy Text</span>
    </div>
    <div class="text-[0.8125rem] py-3.5 overflow-auto max-h-[600px] fd-scroll-container focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-inset focus-visible:ring-fd-ring" role="region" tabindex="0" style="--padding-right:calc(var(--spacing) * 8)">
    <pre class="min-w-full w-max *:flex *:flex-col"><code>hermes setup
    hermes --tui</code></pre>
    </div>
    </figure>

The `hermes`, `hermes-agent`, and `hermes-acp` commands use the packaged runtimes. They do not require Termux's `python` or `nodejs` packages.

## <a href="#files-and-updates" data-card="">Files and updates</a><span class="sr-only">Copy Anchor Link</span>


| Contents | Location |
|----|----|
| Package files | `$PREFIX/lib/hermes-agent/` |
| Command symlinks | `$PREFIX/bin/hermes`, `$PREFIX/bin/hermes-agent`, `$PREFIX/bin/hermes-acp` |
| Configuration and user data | `~/.hermes/`, or the selected `HERMES_HOME` |


Update through APT:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>pkg update
pkg upgrade hermes-agent</code></pre>
</figure>

`hermes update` refuses to modify an APT-owned installation. It prints the package-manager command instead. Canary versions contain `~canary.<timestamp>` and sort before the corresponding stable version. Each suite only lists its own channel's packages; to move between channels (once stable is published), edit the channel path and suite in `hermes-agent.list`, then `pkg update && pkg upgrade hermes-agent`.

## <a href="#gateway" data-card="">Gateway</a><span class="sr-only">Copy Anchor Link</span>

This APT installation does not use systemd, launchd, or Windows Scheduled Tasks. Run the gateway in a Termux session:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>hermes gateway run</code></pre>
</figure>

For a background process:

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>mkdir -p &quot;${HERMES_HOME:-$HOME/.hermes}/logs&quot;
nohup hermes gateway run &gt;&gt; &quot;${HERMES_HOME:-$HOME/.hermes}/logs/gateway.log&quot; 2&gt;&amp;1 &amp;</code></pre>
</figure>


Android process limits


Android can suspend or terminate background Termux processes. Battery optimization exemptions and `termux-wake-lock` can help, but do not guarantee persistent operation.


## <a href="#limits" data-card="">Limits</a><span class="sr-only">Copy Anchor Link</span>

The package does not include the `nemo-relay` exporter. Its vendored build toolchain does not support this target.

The package does not include Electron, a bundled Chromium, or desktop computer-use tools. The browser tool launches a system `chromium` when one is on `PATH` (`pkg install chromium`, where your repository provides it); without one, browsing is unavailable and the browser tool says so. A local Docker daemon is not part of the Termux environment. Remote services have their own requirements and connectivity limits.

Phone-native Termux:API microphone and clipboard adapters are not provided by this package path. The prebuilt CLI/TUI is not proof of local voice or wake-word support. Optional integrations and third-party plugins can require dependencies that do not support Android.

Python 3.14 on this target reports `sys.platform == "android"`. A dependency or skill gated only to `linux` is not automatically available on Android.

## <a href="#uninstall" data-card="">Uninstall</a><span class="sr-only">Copy Anchor Link</span>

<figure class="my-4 bg-fd-card rounded-xl shiki relative border not-prose overflow-hidden text-sm shiki-themes github-light github-dark" dir="ltr" style="--shiki-light:#24292e;--shiki-dark:#e1e4e8;--shiki-light-bg:#fff;--shiki-dark-bg:#24292e" tabindex="-1">
<pre class="min-w-full w-max *:flex *:flex-col"><code>pkg uninstall hermes-agent</code></pre>
</figure>

APT removes the package and its command symlinks. It preserves your configuration, sessions, skills, and memories.

## <a href="#troubleshooting" data-card="">Troubleshooting</a><span class="sr-only">Copy Anchor Link</span>

- **Package not found:** verify the repository entry, then run `pkg update`.
- **Signature error:** verify the public key fingerprint. Do not use an unsigned repository or bypass the error.
- **Missing command:** verify that `$PREFIX/bin` is on `PATH`, or reinstall the package.
- **Missing library or TUI bundle:** report `hermes --version` and the complete error. The core package must not require a local rebuild.
- **Gateway stops with the screen off:** review Android's battery and background-process limits.

For general diagnostics, run `hermes doctor`.


<a href="https://github.com/NousResearch/hermes-agent/edit/main/apps/docs/content/en/getting-started/termux.md" class="text-sm text-fd-muted-foreground hover:text-fd-foreground" target="_blank" rel="noreferrer noopener">Edit this page on GitHub</a>


<a href="/docs/getting-started/platform-support" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full"></a>


Platform Support


Previous Page

<a href="/docs/getting-started/nix-setup" class="flex flex-col gap-2 rounded-lg border p-4 text-sm transition-colors hover:bg-fd-accent/80 hover:text-fd-accent-foreground @max-lg:col-span-full text-end"></a>


Nix & NixOS Setup


Next Page


