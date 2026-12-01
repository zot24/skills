> Source: https://wiki.servarr.com/lidarr/plugins



## <a href="#what-are-plugins" class="toc-anchor">¶</a> What are plugins

Lidarr plugins extend Lidarr with new indexers, download clients, import lists, and other features, such as support for peer-to-peer networks and streaming services. Community developers write and support them.

Plugins require Lidarr 3.1.6.5079 or later, the first stable (`master`) release with plugin support. You don't need to switch branches. To install, update, or remove a plugin, see <a href="/lidarr/plugins-install" class="is-internal-link is-valid-page">Install and Manage Lidarr Plugins</a>.

# <a href="#plugins" class="toc-anchor">¶</a> Plugins

> Both plugins and this documentation are community-driven. No official recommendations exist. Each developer supports their own plugin.

## <a href="#jtstotharduniquesingles" class="toc-anchor">¶</a> jtstothard/UniqueSingles

<a href="https://github.com/jtstothard/lidarr-plugin-uniquesingles" class="is-external-link">UniqueSingles by jtstothard</a>

Removes duplicate singles when the same track already exists on a monitored album or EP. Matches by MusicBrainz recording ID, title + duration, or title alone.

### <a href="#prerequisites" class="toc-anchor">¶</a> Prerequisites

- Lidarr 3.1.6.5079 or later

### <a href="#post-install-configuration" class="toc-anchor">¶</a> Post-Install Configuration

1.  Go to **Settings → Connect** and select the **+** button
2.  Choose **Unique Singles** from the list
3.  Configure settings and select **Save**

#### <a href="#settings" class="toc-anchor">¶</a> Settings

- **Duration tolerance (ms):** how close track lengths need to be for a match (default 3000ms)
- **Release types to compare:** which release types to check against singles (default: Album, EP)
- **Title-only match action:** what happens when titles match but durations don't. Options: flag for review (default), skip, or autoclean
- **Eagerly unmonitor redundant singles:** unmonitors a single that has no files once every track on it already exists in your library, so Lidarr doesn't grab it (default on). It never deletes anything.
- **Exact FLAC analysis (report only):** compares downloaded FLAC singles with album tracks and reports exact duplicates without changing anything (default off). Requires FFmpeg inside the Lidarr container or install, set in **Local FFmpeg executable**.
- **Exact FLAC cleanup:** removes duplicate singles that exact FLAC analysis fully verified (default off). Turning it on also turns on the analysis.
- **Scan interval (minutes):** how often to sweep the full library (default 1440 = 24 hours, minimum 60)

The same settings also appear on the **UniqueSingles Scan** entry under **Settings → Metadata**, which controls the scheduled scan. The scan interval is only read from that entry.

> The scheduled scan appears under **Settings → Metadata** rather than Tasks. It's cosmetic and works fine.

## <a href="#jtstothardlidarr-plugin-bandcamp" class="toc-anchor">¶</a> jtstothard/lidarr-plugin-bandcamp

<a href="https://github.com/jtstothard/lidarr-plugin-bandcamp" class="is-external-link">Bandcamp by jtstothard</a>

Bandcamp indexer and download client for Lidarr. Searches your Bandcamp collection for albums you have bought and downloads them. Only works with music you own. Lidarr has no public catalog search.

Signs in with the `identity` cookie from your browser. The download client can also sign in with your Bandcamp email and password, but Bandcamp sometimes asks for a CAPTCHA, which the plugin can't solve, so the cookie is more reliable.

### <a href="#prerequisites-1" class="toc-anchor">¶</a> Prerequisites

- Lidarr 3.1.6.5079 or later
- A Bandcamp account with purchased music
- The `identity` cookie exported from your browser

### <a href="#post-install-configuration-1" class="toc-anchor">¶</a> Post-Install Configuration

Set up the download client first. The indexer can then reuse its sign-in.

#### <a href="#download-client" class="toc-anchor">¶</a> Download Client

- Navigate to `/settings/downloadclients` and select the **+** button under Download Clients. Bandcamp appears at the bottom under the Other section.
- Give it a unique **Name**, for example `Bandcamp personal`. The indexer refers to it by this name.
- Paste your `identity` cookie value into **Session Cookie (optional)**. Optionally, add your Bandcamp **Email** and **Password** as well.
- Set **Download Path** to somewhere Lidarr can write (for example, `/downloads/bandcamp`).
- Select **Test**, then **Save**.

If Bandcamp emails you a code for a new device, enter it in **Verification Code** and save. The plugin uses it once.

#### <a href="#indexer" class="toc-anchor">¶</a> Indexer

- Navigate to `/settings/indexers` and select the **+** button under Indexers. Bandcamp appears at the bottom under the Other section.
- Set **Shared Authentication** to the exact name of your Bandcamp download client. Searches then use that client's sign-in, so you only renew the cookie in one place. To keep the indexer separate instead, leave the field empty and paste an `identity` cookie into **Session Cookies**.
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

- **Auth errors:** Cookie expired. Re-export it from your browser and paste it into the download client that the indexer's **Shared Authentication** points to.
- **No search results:** Check that you bought the album on Bandcamp and that the Bandcamp protocol is enabled in your Delay Profile.
- **Plugin missing:** Make sure Lidarr is 3.1.6.5079 or later, then restart.

## <a href="#allquiet-hublidarrpluginslskd" class="toc-anchor">¶</a> allquiet-hub/Lidarr.Plugin.Slskd

<a href="https://github.com/allquiet-hub/Lidarr.Plugin.Slskd" class="is-external-link">Slskd (Soulseek) by Allquiet</a>

### <a href="#prerequisites-2" class="toc-anchor">¶</a> Prerequisites

This plugin enables Lidarr to search Soulseek using Slskd. You need:

- Lidarr 3.1.6.5079 or later
- slskd 0.26.0 or later, logged in to Soulseek. Both the indexer and the download client refuse to start on older versions.
- An slskd API key with the `readwrite` role. To create one, follow <a href="https://github.com/slskd/slskd/blob/master/docs/config.md#authentication" class="is-external-link">slskd's authentication docs</a>.

> On slskd 0.26.2, use an API key with the `administrator` role. With a `readwrite` key on that version, searches and grabs work, but Lidarr never sees a download finish. 0.26.1 doesn't have this problem, and slskd has reverted the change for its next release.

### <a href="#post-install-configuration-2" class="toc-anchor">¶</a> Post-Install Configuration

#### <a href="#download-client-1" class="toc-anchor">¶</a> Download Client

- Navigate to `/settings/downloadclients`, and select the + button under Download clients. Slskd will appear at the bottom under the Other section.
- Enter the **Host** and **Port** slskd listens on, for example `192.168.1.10` and `5030`. Turn on **Use SSL** only if slskd serves HTTPS, and set **Url Base** only if slskd sits behind a reverse proxy on a sub-path.
- Enter the **API Key**.
- Select **Test**. It fails if slskd is too old or not logged in to Soulseek. When the test passes, select **Save**.

#### <a href="#indexer-1" class="toc-anchor">¶</a> Indexer

To search, you must also add Slskd as an Indexer.

- Navigate to `/settings/indexers`, and select the + button under Indexers. Slskd will appear at the bottom under the Other section.
- Enter the **URL** of the same slskd instance, for example `http://localhost:5030/`, and the same **API Key**.
- Leave **Ignored Users** empty unless you want to skip specific Soulseek users. The plugin skips your own account automatically.
- If Lidarr reaches slskd through an internal address, such as a Docker service name, set **External URL** to the address your browser uses. Interactive search links use it.
- Select **Test**, then **Save**.

The indexer also has filters for slow or busy peers and for incomplete releases. See the <a href="https://github.com/allquiet-hub/Lidarr.Plugin.Slskd#2-indexer" class="is-external-link">plugin README</a> for every option.

#### <a href="#delay-profile-1" class="toc-anchor">¶</a> Delay Profile

- Navigate to `settings/profiles` and scroll down to Delay Profiles.
- Select the wrench icon on each profile you use. Most installations only have a Default profile.
- Enable the Slskd protocol, then select **Save**.

If you already had delay profiles when you installed the plugin, it adds Slskd to them turned off. Until you enable it, Lidarr refuses automatic grabs with `SlskdDownloadProtocol is not enabled for this artist`.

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
- **Web Clients**:
  - Downloads from third-party web music services such as Lucida and DABmusic. Tubifarry doesn't control these services, and their availability varies.

### <a href="#toolbox-additions" class="toc-anchor">¶</a> Toolbox Additions

- **Soundtrack Importer**: Fetches soundtracks from Sonarr/Radarr via *Arr-Soundtracks* import list
- **Queue Cleaner**: Automatically manages failed imports (blocklist/rename/retry)
- **Codec Tinker**: Converts audio formats using FFmpeg rules (for example, `wav→flac`, `AAC→MP3`)
- **Lyrics Fetcher**: Adds time-synced lyrics (.lrc files or embedded metadata)
- **Search Sniper**: Automates batch searching of large wanted lists
- **Similar Artists**: Search with a `~` prefix, for example `~Radiohead`, to get artists similar to the one you typed, using <a href="http://Last.fm" class="is-external-link">Last.fm</a> data
- **Custom Metadata Sources and MetaMix**: Adds metadata from Discogs, Deezer, and <a href="http://Last.fm" class="is-external-link">Last.fm</a> alongside MusicBrainz (experimental)

> Lidarr supports only MusicBrainz metadata. The Lidarr team doesn't answer support requests about artists or albums that come from other metadata sources. See <a href="/lidarr/concepts#dependence-on-musicbrainz" class="is-internal-link is-valid-page">Dependence on MusicBrainz</a>.

### <a href="#versions-and-branches" class="toc-anchor">¶</a> Versions and Branches

- New Tubifarry releases often require a newer Lidarr than `master`. On Lidarr 3.1.6, installing from the plain repository URL gets v2.1.1, the newest release that supports it. v2.3.1 requires Lidarr 3.2.0 or later.
- Certain features are only available on specific Tubifarry branches.
- To install these:
  1.  First ensure you have the stable version installed.
  2.  Then switch to your desired branch using its URL.
- *Example:* Find the development version at:  
  `https://github.com/TypNull/Tubifarry/tree/develop`

> See the <a href="https://github.com/TypNull/Tubifarry" class="is-external-link">Tubifarry README</a> for advanced configuration, troubleshooting, and feature deep-dives.

## <a href="#trevtv" class="toc-anchor">¶</a> TrevTV

TrevTV develops specialized Lidarr plugins for direct music platform integration.

> TrevTV's plugins haven't had a release in some time: Deezer and Qobuz since November 2025, Tidal since January 2026. They still install on current Lidarr. Their READMEs tell you to use the `pr-plugins` Docker image, which you no longer need.

### <a href="#deezer" class="toc-anchor">¶</a> Deezer

<a href="https://github.com/TrevTV/Lidarr.Plugin.Deezer" class="is-external-link">Deezer by TrevTV</a> is a Lidarr plugin that provides direct Deezer integration:

- **Indexer & Download Client**: Searches and downloads from Deezer without intermediaries like Deemix
- **Flexible Auth**: Automatic ARL selection or manual entry

> TrevTV's Deezer plugin hasn't had a release since 10.1.0.18 in November 2025. For a maintained fork, see [matrix-runout/Lidarr.Plugin.Deezer](#matrix-runoutlidarrplugindeezer).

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

## <a href="#matrix-runoutlidarrplugindeezer" class="toc-anchor">¶</a> matrix-runout/Lidarr.Plugin.Deezer

<a href="https://github.com/matrix-runout/Lidarr.Plugin.Deezer" class="is-external-link">Deezer by matrix-runout</a> is a maintained fork of TrevTV's Deezer plugin. It adds a Deezer indexer and download client that talk to Deezer directly, without Deemix.

The fork focuses on protecting your Deezer account and reducing failed downloads:

- **ARL protection**: Lidarr masks the ARL in its interface and API. A **Saved ARL** field shows only the last four characters.
- **Request pacing**: The plugin paces track downloads and search lookups, stops an album as soon as Deezer rejects the ARL, and doesn't retry a dead session without limit.
- **Fewer failed grabs**: Search results offer FLAC or MP3 320 only when every track on the album is available at that quality.
- **MusicBrainz tagging**: Downloaded files carry the release, artist, and recording IDs that Lidarr matched, which helps imports.

> Deezer restricts download tools. Pacing lowers the risk, but Deezer can still limit or ban your account.

### <a href="#prerequisites-3" class="toc-anchor">¶</a> Prerequisites

- Lidarr 3.1.6.5079 or later
- A Deezer account and its ARL cookie. FLAC downloads require a paid Deezer plan that includes lossless audio.

### <a href="#switching-from-trevtvs-deezer-plugin" class="toc-anchor">¶</a> Switching from TrevTV's Deezer Plugin

Lidarr can only load one Deezer plugin. With two installed, Lidarr logs `Sequence contains more than one matching element`, and this plugin reports a health check error on **System** \> **Status**.

1.  Back up Lidarr from **System** \> **Backup** \> **Backup Now**.
2.  In **System** \> **Plugins**, uninstall TrevTV's Deezer plugin, then restart Lidarr.
3.  Install this plugin, then restart Lidarr again.

Lidarr keeps your Deezer indexer and download client settings in its database, so you don't need to add them again.

### <a href="#post-install-configuration-3" class="toc-anchor">¶</a> Post-Install Configuration

#### <a href="#indexer-2" class="toc-anchor">¶</a> Indexer

- Navigate to `/settings/indexers` and select the **+** button under Indexers. Deezer appears at the bottom under the Other section.
- Paste your ARL into **ARL** and select **Save**. Saving takes a moment while the plugin contacts Deezer.
- After saving, Lidarr masks the ARL. Compare the last four characters in **Saved ARL** when you replace it.

#### <a href="#download-client-2" class="toc-anchor">¶</a> Download Client

- Navigate to `/settings/downloadclients` and select the **+** button under Download Clients. Deezer appears at the bottom under the Other section.
- Set the download path to an existing folder that Lidarr can write to, then select **Save**. Saving tests the folder and fails if it's missing or read-only.
- To keep `.lrc` lyrics files, go to **Settings** \> **Media Management**, enable **Import Extra Files**, and add `lrc` to the list.

#### <a href="#delay-profile-2" class="toc-anchor">¶</a> Delay Profile

- Navigate to `settings/profiles` and scroll down to Delay Profiles.
- Select the wrench icon on each profile you want to use Deezer with.
- Enable the Deezer protocol, then select **Save**.

> Enable **Rename Tracks** in **Settings** \> **Media Management** so each album imports into its own folder instead of the artist folder.

### <a href="#troubleshooting-1" class="toc-anchor">¶</a> Troubleshooting

Deezer download problems appear in three places:

- **Activity** \> **Queue**: the status of each download. Hover over the status icon to read the message.
- **System** \> **Status**: health messages from the plugin.
- **System** \> **Logs**: the error for each track.

Lidarr handles a failed Deezer download like any other failed download. It blocklists the release and, when **Redownload Failed** is on in **Settings** \> **Download Clients**, searches for the album again.

#### <a href="#saving-the-download-client" class="toc-anchor">¶</a> Saving the Download Client

- **Folder does not exist:** The download path has a typo, or its drive or Docker volume isn't mounted. Create the folder, or correct the path. In Docker, use the path as Lidarr sees it inside the container.
- **Unable to write to folder:** The account Lidarr runs as can't write to the folder. Fix the folder permissions. In Docker, check the `PUID` and `PGID` values.

#### <a href="#failed-downloads" class="toc-anchor">¶</a> Failed Downloads

- **N of M tracks failed to download:** Deezer refused a track, or the connection failed. The log has the error for each track. An error ending in `ended after X of Y bytes` means the connection closed partway through the track. The plugin deletes incomplete files, so searching again is safe.
- **Downloaded but failed the audio check:** The track downloaded, but the plugin found a problem with the file and deleted it. The log names the reason:
  - **Not FLAC or MP3 audio:** The file didn't decrypt correctly.
  - **Could not be read:** The plugin couldn't read the audio in the file.
  - **Deezer returned an MP3 for a FLAC grab:** Deezer had no FLAC for the track. To accept a lower quality in this case, enable **Fall Back to Lower Quality** in the download client.
  - **Deezer likely served a 30-second preview:** Deezer serves a preview when it won't stream the full track to your account or region.
  - **The track is incomplete:** The file is much shorter than the length Deezer lists.
- **All N tracks downloaded, but the download folder has X of the N track files:** A file disappeared from the download folder before the download finished. Check for another program or script that moves or deletes files in that folder.

#### <a href="#queue-warnings" class="toc-anchor">¶</a> Queue Warnings

- **Deezer rejected the ARL:** The ARL expired or Deezer invalidated it. Copy a new ARL from your browser into the Deezer indexer, remove the item from the queue, and search again. Lidarr doesn't blocklist the release, because the release isn't at fault.

#### <a href="#system-status-messages" class="toc-anchor">¶</a> System Status Messages

- **Deezer download came back partly below the grabbed quality:** Appears only when **Fall Back to Lower Quality** is on. It lists albums where some tracks came in below the grabbed quality, such as MP3 320 tracks in a FLAC grab. Lidarr imports each file at its real quality and can upgrade the album later if your quality profile allows it. The message clears once every imported file meets the grabbed quality, after 14 days, or when Lidarr restarts.
- **Deezer edition isn't in MusicBrainz:** No MusicBrainz release of the album has as many tracks as Deezer's edition. Lidarr may not match the files on import. Use the Harmony link in the message to add the edition to MusicBrainz, then refresh the artist in Lidarr.
- **Deezer no longer accepts the ARL:** The ARL expired or Deezer invalidated it. Copy a new ARL from your browser into each Deezer indexer the message names.
- **The Deezer account for the ARL has no streaming subscription:** Deezer accepts the ARL, but the account can't stream, so downloads fail. Use an ARL from an account with a paid plan.
- **Couldn't reach Deezer to check the ARL:** Lidarr couldn't connect to Deezer. Check the network connection, proxy, or VPN that Lidarr uses. The log has the error.
- **The Deezer plugin is installed N times:** Stop Lidarr, delete every plugin folder the message lists except one, then start Lidarr. See also [Switching from TrevTV's Deezer Plugin](#switching-from-trevtvs-deezer-plugin).

See the <a href="https://github.com/matrix-runout/Lidarr.Plugin.Deezer" class="is-external-link">plugin README</a> for the changelog and release notes.

## <a href="#ta264deemix" class="toc-anchor">¶</a> ta264/deemix

<a href="https://github.com/ta264/Lidarr.Plugin.Deemix" class="is-external-link">Deemix plugin by ta264</a>

This plugin enables Lidarr to search Deezer using Deemix. You must have Lidarr 3.1.6.5079 or later, a working Deemix container, and an ARL from Deezer to use this plugin. To get FLAC files, your ARL must be for a hi-fi account type on Deezer.

<a href="https://github.com/bambanah/deemix" class="is-external-link">Deemix</a>

> Current Lidarr installs v1.3.0.65 from June 2026. The plugin's newer releases are built for Lidarr 4, which isn't released yet, so Lidarr skips them. All of the plugin's releases are marked as pre-releases, and the repository has no README.


