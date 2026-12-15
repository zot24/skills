> Source: https://wiki.servarr.com/lidarr/plugins



## <a href="#lidarr-plugins-branch" class="toc-anchor">¶</a> Lidarr Plugins Branch

## <a href="#what-are-plugins" class="toc-anchor">¶</a> What are plugins

Lidarr plugins allow users to extend the capability of Lidarr to include new indexers and download clients, including peer-to-peer networks and common streaming services.

Plug-in capabilities are now part of the main branch of Lidarr, but only in the `nightly` branch. Hotio and Linuxserver both update their images.

> You can't go back to a mainline Lidarr branch (master/develop) without restoring a database backup from before the `plugins` or `nightly` branch. Errors will be relating to the protocol such as `Error parsing column 10 (Protocol=TorrentDownloadProtocol - String)` or being unable to enable torrent/usenet in a Delay Profile

### <a href="#how-to-install-plugins" class="toc-anchor">¶</a> How To Install Plugins

### <a href="#native-installs-windows-mac-and-linux" class="toc-anchor">¶</a> Native Installs -Windows, Mac, and Linux

- Navigate to `/settings/general`
- Show Advanced if not already enabled
- Scroll down to Updates. Type in `nightly`
- Save changes.
- Update Lidarr

### <a href="#docker" class="toc-anchor">¶</a> Docker

Update your Docker Compose file to use the following image, pull, and recreate your Lidarr container.

#### <a href="#hotio" class="toc-anchor">¶</a> Hotio

``` prismjs
image: ghcr.io/hotio/lidarr:nightly
```

#### <a href="#linuxserverio" class="toc-anchor">¶</a> <a href="http://LinuxServer.io" class="is-external-link">LinuxServer.io</a>

``` prismjs
image: lscr.io/linuxserver/lidarr:nightly
```

### <a href="#manually-installing" class="toc-anchor">¶</a> Manually Installing

- See the <a href="/lidarr/installation/" class="is-internal-link is-valid-page">Installation Docs</a> and simply change the branch in the url noted in the install docs from `master` to `nightly`, otherwise following the docs as-is.

### <a href="#post-install" class="toc-anchor">¶</a> Post Install

- Once you have changed branches, navigate to `/system/plugins`. You will have the option to enter the URL of the GitHub repository containing the plugin. Enter the URL and select Install. You can observe the progress in the lower left corner. Installation takes a few seconds depending on your setup.
- If `/system/plugins` doesn't appear in the menu, ensure you are running the `nightly` or `develop` build of Lidarr. The Plugins menu item is only present in these branches.

## <a href="#next-steps" class="toc-anchor">¶</a> Next Steps

- Install the plugin to Lidarr using the new Plugin Lidarr Page and the plugin's documentation.
- Restart Lidarr to complete plugin installation

> Plugin updates don't occur automatically

# <a href="#plugins" class="toc-anchor">¶</a> Plugins

> Both plugins and this documentation are community-driven. No official recommendations exist. Each developer supports their own plugin.

## <a href="#jtstotharduniquesingles" class="toc-anchor">¶</a> jtstothard/UniqueSingles

<a href="https://github.com/jtstothard/lidarr-plugin-uniquesingles" class="is-external-link">UniqueSingles by jtstothard</a>

Removes duplicate singles when the same track already exists on a monitored album or EP. Matches by MusicBrainz recording ID, title + duration, or title alone.

### <a href="#prerequisites" class="toc-anchor">¶</a> Prerequisites

- Lidarr nightly branch (plugins aren't supported on stable)

### <a href="#post-install-configuration" class="toc-anchor">¶</a> Post-Install Configuration

1.  Go to **Settings → Connect** and select the **+** button
2.  Choose **Unique Singles** from the list
3.  Configure settings and select **Save**

#### <a href="#settings" class="toc-anchor">¶</a> Settings

- **Duration tolerance (ms):** how close track lengths need to be for a match (default 3000ms)
- **Release types to compare:** which release types to check against singles (default: Album, EP)
- **Title-only match action:** what happens when titles match but durations don't. Options: flag for review (default), skip, or autoclean
- **Scan interval (minutes):** how often to sweep the full library (default 1440 = 24 hours)

> The scheduled scan appears under **Settings → Metadata** rather than Tasks. It's cosmetic and works fine.

## <a href="#jtstothardlidarr-plugin-bandcamp" class="toc-anchor">¶</a> jtstothard/lidarr-plugin-bandcamp

<a href="https://github.com/jtstothard/lidarr-plugin-bandcamp" class="is-external-link">Bandcamp by jtstothard</a>

Bandcamp indexer and download client for Lidarr nightly. Searches your Bandcamp collection for albums you have bought and downloads them. Only works with music you own. Lidarr has no public catalog search.

Requires cookie-based auth using the `identity` cookie from your browser.

### <a href="#prerequisites-1" class="toc-anchor">¶</a> Prerequisites

- Lidarr nightly branch
- A Bandcamp account with purchased music
- The `identity` cookie exported from your browser

### <a href="#post-install-configuration-1" class="toc-anchor">¶</a> Post-Install Configuration

#### <a href="#indexer" class="toc-anchor">¶</a> Indexer

- Navigate to `/settings/indexers` and select the **+** button under Indexers. Bandcamp appears at the bottom under the Other section.
- Paste your `identity` cookie value into **Session Cookies**.
- Select **Test**, then **Save**.

#### <a href="#download-client" class="toc-anchor">¶</a> Download Client

- Navigate to `/settings/downloadclients` and select the **+** button under Download Clients. Bandcamp appears at the bottom under the Other section.
- Paste your `identity` cookie value into **Session Cookies**.
- Set **Download Path** to somewhere Lidarr can write (for example, `/downloads/bandcamp`).
- Select **Test**, then **Save**.

#### <a href="#delay-profile" class="toc-anchor">¶</a> Delay Profile

- Navigate to `settings/profiles` and scroll down to Delay Profiles.
- Select the wrench icon on the profile you want to use Bandcamp with.
- Select the Bandcamp protocol, then **Save**.

### <a href="#exporting-the-cookie" class="toc-anchor">¶</a> Exporting the Cookie

**Chrome:** Open DevTools (`F12`) → Application tab → Cookies → `https://bandcamp.com` → copy the `identity` value.

**Firefox:** Open Developer Tools (`F12`) → Storage tab → Cookies → `https://bandcamp.com` → copy the `identity` value.

The cookie expires over time. When downloads fail with auth errors, export a fresh one from your browser.

### <a href="#troubleshooting" class="toc-anchor">¶</a> Troubleshooting

- **Auth errors:** Cookie expired. Re-export it from your browser.
- **No search results:** Check that you bought the album on Bandcamp and that the Bandcamp protocol is enabled in your Delay Profile.
- **Plugin missing:** Make sure Lidarr is on the nightly branch and restart.

## <a href="#allquiet-hublidarrpluginslskd" class="toc-anchor">¶</a> allquiet-hub/Lidarr.Plugin.Slskd

<a href="https://github.com/allquiet-hub/Lidarr.Plugin.Slskd" class="is-external-link">Slskd (Soulseek) by Allquiet</a>

### <a href="#prerequisites-2" class="toc-anchor">¶</a> Prerequisites

This plugin enables Lidarr to search Soulseek using Slskd. You must have a working Lidarr installation from the plugins branch and a working Slskd installation to use this plugin.

To generate the Api Key necessary for the communication to the Slskd app follow the steps <a href="https://github.com/slskd/slskd/blob/master/docs/config.md#authentication" class="is-external-link">here on the developer's repository</a>

### <a href="#post-install-configuration-2" class="toc-anchor">¶</a> Post-Install Configuration

#### <a href="#download-client-1" class="toc-anchor">¶</a> Download Client

Once you install the plugin, you can add Slskd as a download client.

- Navigate to `/settings/downloadclients`, and select the + button under Download clients. Slskd will appear at the bottom under the Other section.
- Enter the correct hostname.
- Enter the API key
- Select the Test button.
- If the Test returns a green checkmark, select Save.

### <a href="#indexer-1" class="toc-anchor">¶</a> Indexer

To search, you must also add Slskd as an Indexer.

- Navigate to `/settings/indexers`, and select the + button under Indexers. Slskd will appear at the bottom under the Other section.
- Enter the correct URL.
- Enter the API key.
- Enter a '0' (Key) and your Soulseek username (Value) for 'Ignored Users'.
- Select the Test button.
  - The Indexer test will send a test search to slskd for "Silent Partner Chances."
- If the Test returns a green checkmark, select Save.

### <a href="#delay-profile-1" class="toc-anchor">¶</a> Delay Profile

- Navigate to `settings/profiles` and scroll down to Delay Profiles
- Select the wrench icon on the right side of the profile you wish to use slskd with. Most installations will only have a Default profile.
- Select the Slskd protocol, and select Save.

### <a href="#verification" class="toc-anchor">¶</a> Verification

Slskd is now available for both automatic and interactive searches. During Lidarr search operations you can view the slskd `/searches` as they occur and monitor `/downloads`.

## <a href="#typnulltubifarry" class="toc-anchor">¶</a> TypNull/Tubifarry

<a href="https://github.com/TypNull/Tubifarry" class="is-external-link">Tubifarry by TypNull</a> is a *multi-feature* plugin that extends Lidarr's capabilities with these key functions:

### <a href="#core-features" class="toc-anchor">¶</a> Core Features

- **YouTube Music Downloader**:
  - Downloads music from YouTube (requires cookies/trusted sessions for reliability)
  - Optional FFmpeg audio extraction (recommended for compatibility)
- **Soulseek Integration**:
  - Slskd support as both indexer and download client

### <a href="#toolbox-additions" class="toc-anchor">¶</a> Toolbox Additions

- **Soundtrack Importer**: Fetches soundtracks from Sonarr/Radarr via *Arr-Soundtracks* import list
- **Queue Cleaner**: Automatically manages failed imports (blocklist/rename/retry)
- **Codec Tinker**: Converts audio formats using FFmpeg rules (for example, `wav→flac`, `AAC→MP3`)
- **Lyrics Fetcher**: Adds time-synced lyrics (.lrc files or embedded metadata)
- **Search Sniper**: Automates batch searching of large wanted lists
- **MetaMix**: Aggregates metadata from different sources (experimental)

### <a href="#branches" class="toc-anchor">¶</a> Branches

- Certain features are only available on specific branches.
- To install these:
  1.  First ensure you have the stable version installed.
  2.  Then switch to your desired branch using its URL.
- *Example:* Find the development version at:  
  `https://github.com/TypNull/Tubifarry/tree/develop`

> See the <a href="https://github.com/TypNull/Tubifarry" class="is-external-link">Tubifarry README</a> for advanced configuration, troubleshooting, and feature deep-dives.

## <a href="#trevtv" class="toc-anchor">¶</a> TrevTV

TrevTV develops specialized Lidarr plugins for direct music platform integration.

### <a href="#deezer" class="toc-anchor">¶</a> Deezer

<a href="https://github.com/TrevTV/Lidarr.Plugin.Deezer" class="is-external-link">Deezer by TrevTV</a> is a Lidarr plugin that provides direct Deezer integration:

- **Indexer & Download Client**: Searches and downloads from Deezer without intermediaries like Deemix
- **Flexible Auth**: Automatic ARL selection or manual entry

### <a href="#tidal" class="toc-anchor">¶</a> Tidal

<a href="https://github.com/TrevTV/Lidarr.Plugin.Tidal" class="is-external-link">Tidal by TrevTV</a> is a Lidarr plugin for Tidal integration:

- **OAuth2 Authentication**: Secure token-based login flow
- **FFmpeg Conversion**: Optional audio processing
- *Note: Shows only estimated file sizes*

### <a href="#qobuz" class="toc-anchor">¶</a> Qobuz

<a href="https://github.com/TrevTV/Lidarr.Plugin.Qobuz" class="is-external-link">Qobuz by TrevTV</a> is a Lidarr plugin for Qobuz integration:

- **Dual Authentication**: Email/MD5 password or user token login
- **Hi-Res Handling**: Automatically falls back to 96kHz when needed

### <a href="#configuration-essentials" class="toc-anchor">¶</a> Configuration Essentials

1.  **Delay Profiles**: All plugins require Delay Profile activation
2.  **Lyrics Support**:
    - Enable `.lrc` file support in:
      - Each plugin's download client settings
      - Lidarr's Media Management → "Import Extra Files" (add `lrc`)
3.  **Docker Requirements**:
    - FFmpeg required for Tidal conversions
    - Qobuz authentication may require custom app IDs

## <a href="#ta264deemix" class="toc-anchor">¶</a> ta264/deemix

<a href="https://github.com/ta264/Lidarr.Plugin.Deemix" class="is-external-link">Deemix plugin by ta264</a>

This plugin enables Lidarr to search Deezer using Deemix. You must have a working Lidarr installation from the plugins branch, a working Deemix container, and an ARL from Deezer to use this plugin. To get FLAC files, your ARL must be for a hi-fi account type on Deezer.

<a href="https://github.com/bambanah/deemix" class="is-external-link">Deemix</a>

## <a href="#lucapolesellidarrpluginslskd" class="toc-anchor">¶</a> lucapolesel/Lidarr.Plugin.Slskd

<a href="https://github.com/lucapolesel/Lidarr.Plugin.Slskd" class="is-external-link">Slskd (Soulseek) by lucapolesel</a>


