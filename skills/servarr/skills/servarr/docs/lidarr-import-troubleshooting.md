> Source: https://wiki.servarr.com/lidarr/import-troubleshooting



The download finished, but Lidarr won't import it. This page covers the match-quality rules Lidarr applies to imports, why Lidarr can still reject an otherwise-valid file, when you need to intervene manually, and how to use manual import to force an outcome when the matcher can't.

If you haven't imported anything yet and are setting up a fresh library, start with <a href="/lidarr/importing-existing-library" class="is-internal-link is-valid-page">Importing an Existing Library</a> instead. This page is for diagnosing imports that don't autocomplete, not for first-time setup.

## <a href="#supported-file-types" class="toc-anchor">¶</a> Supported file types

Lidarr only processes files with these extensions: `.mp2`, `.mp3`, `.m4a`, `.m4b`, `.m4p`, `.ogg`, `.oga`, `.opus`, `.wma`, `.wav`, `.wv`, `.flac`, `.ape`, `.aif`, `.aiff`, `.aifc`. Lidarr ignores any other extension entirely. It won't attempt to import, rename, or track it. If Lidarr isn't picking up your files at all, confirm they have a supported extension before troubleshooting further.

## <a href="#why-lidarr-rejects-an-import" class="toc-anchor">¶</a> Why Lidarr rejects an import

Every file Lidarr considers importing runs through a decision pipeline. For an import to succeed, the file must *pass every specification*. A single rejection reason anywhere in the pipeline stops the import. The pipeline is strict by design: incorrect imports are hard to undo, so Lidarr errs on the side of refusing rather than guessing.

The most common rejection category is **match quality**: Lidarr couldn't find a release that resembles the file well enough.

### <a href="#the-match-quality-thresholds" class="toc-anchor">¶</a> The match-quality thresholds

Lidarr computes a normalised *distance* score between what it sees on disk (file tags, filenames, duration, track count) and each candidate release in its metadata. Lower distance = closer match. Lidarr converts the score to a similarity percentage for user-facing messages.

For a **new download**, Lidarr requires:

- **Album score:** at least 80% similarity (distance ≤ 0.20).
- **Worst track within the album:** at least 60% similarity (distance ≤ 0.40).

If the album scores 85% but one track inside it only matches at 50%, Lidarr rejects the whole import. That one poor track is enough to fail the album.

For **importing existing library files** (when you point Lidarr at a root folder you already had on disk), the rules are more lenient:

- **Album score:** still 80%, but Lidarr excludes `missing_tracks` and `unmatched_tracks` from the score. This is why an existing library can import successfully even if some files are missing or there are extras.

Standalone track imports outside the album context use a **60% similarity** threshold (distance ≤ 0.40).

> These aren't configuration values. They're constants in the Lidarr source code. See [Where this lives in the source](#where-this-lives-in-the-source) below.

### <a href="#what-goes-into-the-distance-score" class="toc-anchor">¶</a> What goes into the distance score

The distance score is a weighted combination of how well each field matches. Lidarr adapts the weights from <a href="https://beets.readthedocs.io/" class="is-external-link">beets' default configuration</a>, with MusicBrainz IDs as the strongest signals:

| Signal | Weight | Notes |
|----|----|----|
| `recording_id` | 10.0 | MusicBrainz Recording MBID. If present and correct, imports almost always succeed. |
| `album_id` | 5.0 | MusicBrainz Release MBID. |
| `artist` | 3.0 | Artist name (Levenshtein distance after normalisation). |
| `album` | 3.0 | Album/release title (same). |
| `track_title` | 3.0 | Per-track title. |
| `track_artist` | 2.0 | Per-track artist (matters for compilations). |
| `track_length` | 2.0 | Duration in seconds. |
| `tracks` | 2.0 | Track-count agreement. |
| `source` | 2.0 | Source medium (digital / CD / vinyl / etc). |
| `media_count`, `media_format`, `year`, `track_index` | 1.0 each |  |
| `unmatched_tracks` | 0.9 | Penalty for files that don't map to any MB track. |
| `missing_tracks` | 0.6 | Penalty for MB tracks with no corresponding file. |
| `country`, `label`, `catalog_number`, `album_disambiguation` | 0.5 each | Tiebreakers, not primary signals. |

The practical takeaway: **MusicBrainz Recording IDs and Release IDs are the dominant signals**. Files tagged with correct MBIDs (by MusicBrainz Picard, for example) almost always import. Files without MBIDs rely on artist/album/title matching and are far more sensitive to tag quality.

## <a href="#the-fingerprinting-fallback" class="toc-anchor">¶</a> The fingerprinting fallback

If the best candidate release is still worse than threshold, Lidarr can attempt to identify the files by acoustic fingerprint instead of tags. This is the fallback path that sometimes rescues imports where the tags are wrong or missing.

Fingerprinting kicks in when any of the following is true:

- Album distance is worse than 0.15 (below ~85% match).
- Extra local files exist that don't map to MB tracks.
- MB tracks exist with no corresponding file.
- The worst track's distance is worse than 0.40 (below 60% match).

Whether Lidarr allows fingerprinting depends on the **Allow Fingerprinting** setting under Settings → Media Management:

- `Never`: Lidarr never fingerprints.
- `For new imports only`: fingerprint new downloads only (default on most installs).
- `Always`: fingerprint even on library imports.

Fingerprinting is slower than tag-based matching and hits an external service. If downloads consistently land in a state where fingerprinting runs but doesn't rescue them, the files likely don't exist in MusicBrainz at all. No fingerprint match is possible for a release that isn't in the database.

## <a href="#when-to-intervene-manually" class="toc-anchor">¶</a> When to intervene manually

The automatic matcher can't handle some situations, no matter how you tune the settings. For these cases, manual import is the expected path, not a workaround.

### <a href="#the-release-isnt-in-musicbrainz" class="toc-anchor">¶</a> The release isn't in MusicBrainz

Lidarr only imports against releases that exist at MusicBrainz (via the metadata server). If the specific pressing or edition you have isn't in MusicBrainz, the matcher has nothing to match *to*. Two options:

- Use **manual import** and point Lidarr at an existing release in the same release group (a different pressing). Lidarr attaches the files to that release. The metadata shown in Lidarr will match the attached release, not what's on disk.
- Add the missing release to MusicBrainz (see <a href="/lidarr/metadata-troubleshooting#updating-musicbrainz" class="is-internal-link is-valid-page">Metadata Troubleshooting → Updating MusicBrainz</a>) and re-import once it propagates.

### <a href="#the-release-exists-but-is-missing-tracks" class="toc-anchor">¶</a> The release exists but is missing tracks

Some MB releases have incomplete track lists. If your files have 12 tracks and the MB release only lists 10, `unmatched_tracks` applies a significant penalty (weight 0.9) and the import can fail even with otherwise-good metadata. The fix is either to complete the MB release or to manually import.

### <a href="#untagged-or-badly-tagged-files" class="toc-anchor">¶</a> Untagged or badly tagged files

Without tags, Lidarr matches on the filename and duration only. This works for well-named files (`01 - Artist - Album - Track.flac`) but breaks on generic filenames (`track01.mp3`). Run a tagger such as <a href="https://picard.musicbrainz.org/" class="is-external-link">MusicBrainz Picard</a>, the reference tool, before asking Lidarr to import.

### <a href="#plugin-added-content-types" class="toc-anchor">¶</a> Plugin-added content types

Lidarr 3.1.6.5079 and later support third-party plugins for indexers and download clients, such as streaming services and peer-to-peer networks. See <a href="/lidarr/plugins-install" class="is-internal-link is-valid-page">Install and Manage Lidarr Plugins</a> for the install steps and <a href="/lidarr/plugins" class="is-internal-link is-valid-page">Plugins</a> for the list of available plugins.

Content pulled through plugins sometimes doesn't fit Lidarr's core import model cleanly. Single tracks, partial releases, streaming-service rips, and per-track purchases are common plugin outputs that the core matcher wasn't designed to handle. The tag data may be correct for the source but incomplete against a MusicBrainz release group, and the automatic matcher won't resolve it. Manual import is the expected path for these cases until the plugin-specific import flows mature. It isn't a workaround. It's the intended workflow.

## <a href="#import-list-items-how-a-list-entry-becomes-an-album" class="toc-anchor">¶</a> Import list items: How a list entry becomes an album

Import lists (Spotify, <a href="http://Last.fm" class="is-external-link">Last.fm</a>, Trakt, etc.) feed entries into Lidarr that Lidarr must resolve to a MusicBrainz release group before it can add anything. The resolution depends on whether the list provides an MBID:

- **If the list item has a MusicBrainz album (release group) ID**, Lidarr does a direct lookup by that ID. No ambiguity: the ID selects exactly one release group.
- **If the list item is only a title string** (common with Spotify and <a href="http://Last.fm" class="is-external-link">Last.fm</a>, which don't expose MBIDs), Lidarr asks the Servarr metadata server to search for an album matching that title and artist, and takes **whichever result the server returns first**. The client does no re-ranking. The metadata server decides the ordering.

This matters because MusicBrainz distinguishes singles from albums at the release-group level. A track called *Blinding Lights* exists on both the "Blinding Lights" single release group and the *After Hours* album release group. When the server ranks the single above the album, the list entry resolves to the single. Ranking factors include track-count match, exact title match, locale, and other server criteria.

Practical consequences:

- A track you expect to see under its album may get added under the single's release group instead.
- Lidarr isn't designed to manage a library of single-track release groups; a library that has drifted into lots of singles is hard to reason about later.
- If you want a specific album to be the canonical entry, add it directly from the artist's discography in Lidarr rather than relying on a list's title-based resolution. The discography view shows release groups unambiguously.

No user-facing setting biases the metadata server's ordering. It's an upstream decision.

## <a href="#using-manual-import" class="toc-anchor">¶</a> Using manual import

Manual import is the override path when the automatic matcher can't resolve a file. Two entry points:

- **Activity → Queue →** the download appears there with a reason. From the row, choose **Manual Import**.
- **Wanted → Missing → Manual Import** and point it at the folder on disk.

The manual-import dialog lets you pick:

- The artist (if the matcher got the artist wrong).
- The album (if the matcher picked the wrong release group).
- The specific release within the release group (pressing, format, region).
- Per-track mappings when the dialog can't automatically align tracks.

Manual import **bypasses the specification pipeline entirely**. When you click Import, Lidarr doesn't re-run match-quality, free-space, not currently unpacking, upgrade-or-not, or any other specification. Lidarr treats the decisions as approved by your choices. The rejections shown inside the manual-import dialog are informational, to help you decide what to import. They aren't blockers once you commit.

The only checks still enforced at manual-import time are at the filesystem and database level:

- The target artist's folder must sit under a configured root folder. If Lidarr can't find the destination path inside any root folder, Lidarr rejects the file with *Destination artist folder X isn't in a Root Folder*.
- The track must not already exist in the import batch (per-run dedup).
- The destination path must not already exist on disk (otherwise: *Failed to import track, Destination already exists*).
- Filesystem permissions must allow the move or copy.
- The artist and album must exist in the DB or be addable from MusicBrainz. If Lidarr can't resolve or add the MBID the dialog selected, the import fails with *Failed to add missing album* / *Failed to add missing artist*.

If manual import fails, the reason will be one of the above: a filesystem or DB failure, not a match-quality rejection.

## <a href="#unmapped-files" class="toc-anchor">¶</a> Unmapped files

**Library \> Unmapped Files** lists audio files that Lidarr knows about but that no track in your library points to. The files sit inside a root folder, so Lidarr records them, but they don't count toward any album.

Files end up here for one of two reasons: a library scan couldn't match them, or a metadata change removed the track they belonged to.

### <a href="#files-a-library-scan-couldnt-match" class="toc-anchor">¶</a> Files a library scan couldn't match

When Lidarr scans your root folders, it runs every file it doesn't already track through the import pipeline. A file that fails gets added to the database without a track, which puts it on the Unmapped Files list. Common reasons:

- **The album match is too weak.** Library scans use the 80% album threshold described in [The match-quality thresholds](#the-match-quality-thresholds). Untagged files, generic filenames, and releases that aren't in MusicBrainz are the usual culprits.
- **Bonus or extra tracks.** Lidarr accepts an existing album even when it has extra files, but only files that map to a track on the album's active release get linked. If you have a deluxe edition on disk and the album's active release is the standard edition, the bonus tracks stay unmapped. Switch the active release on the album page, or tag the files with the correct Release MBID.
- **More than one copy of the same album.** Lidarr tracks one release per album. If a scan finds two versions of the same album, it keeps the one with the most tracks and rejects the other with *Multiple versions of an album not supported*.
- **The artist or album isn't in your library.** Files for an artist you haven't added, or for an album your metadata profile filters out, have nothing to match against.

### <a href="#files-that-lost-their-track-after-a-metadata-change" class="toc-anchor">¶</a> Files that lost their track after a metadata change

Lidarr links files to tracks, and tracks belong to a specific release. When the release or tracks change, links can break:

- **You changed an album's release.** Picking a different release on the album page unlinks every file on that album and triggers a rescan. Files that don't fit the new release, such as tracks that only exist on the old edition, become unmapped.
- **You deleted an album but kept the files.** Lidarr removes the album and its tracks but leaves the files on disk, so they show up here.
- **MusicBrainz removed or restructured the tracks.** When a refresh shows that a track no longer exists on the release, Lidarr deletes the track, and any file attached to it becomes unmapped. Albums themselves aren't removed while they still have files. See <a href="/lidarr/metadata-troubleshooting" class="is-internal-link is-valid-page">Metadata Troubleshooting</a> for how changes reach Lidarr.
- **MusicBrainz editors merged a duplicate you also downloaded.** This one takes a few steps to play out:
  1.  Someone adds an album to MusicBrainz under a new release group instead of the existing one.
  2.  Lidarr treats it as a new album. If the artist monitors new items, Lidarr downloads it, even though you already have the original.
  3.  Editors notice the duplicate and merge it into the correct release group.
  4.  Lidarr follows the merge on the next refresh and moves your files to the surviving album. Each track can hold only one file, so where both copies covered the same track, Lidarr keeps the file already attached to the surviving track. The other copy loses its link and becomes unmapped.

### <a href="#clearing-unmapped-files" class="toc-anchor">¶</a> Clearing unmapped files

From the Unmapped Files page you have three options:

- **Manual import** a file from its row to choose the artist, album, and release yourself. See [Using manual import](#using-manual-import).
- **Add Missing** rescans your root folders and retries matching for files Lidarr hasn't linked yet. Use it after you fix tags, add an artist, or wait for a MusicBrainz edit to reach Lidarr.
- **Delete** a file from its row, or select files and use **Delete Selected**. This deletes the files from disk, or moves them to the recycle bin if you set one under Settings \> Media Management. Use it for duplicates you don't want, such as the extra copy left behind by a MusicBrainz merge.

## <a href="#controlling-which-pressing-gets-matched" class="toc-anchor">¶</a> Controlling which pressing gets matched

Lidarr's automatic import matcher picks the MusicBrainz release (pressing) that scores closest to the files on disk. It doesn't prefer one pressing over another based on format (CD / Digital Media / Vinyl). The `media_format` signal has a low weight in the distance model and only penalises releases whose format is `Unknown` in MusicBrainz. If you want Lidarr to match a specific pressing rather than whichever one scored closest, you have three options.

**Option 1: Tag with the correct MusicBrainz Release MBID.** The `album_id` distance signal (weight 5.0) is the second-strongest signal in the model after Recording IDs. If your files carry the `MusicBrainz Album Id` tag set to the Release MBID for the pressing you want, the automatic matcher will select it. Use <a href="https://picard.musicbrainz.org/" class="is-external-link">MusicBrainz Picard</a>, <a href="https://beets.io/" class="is-external-link">beets</a>, or <a href="https://harmony.pulsewidth.org.uk/" class="is-external-link">Harmony</a> to write the tag before the import runs. Make sure you use the **Release MBID**, not the Release Group MBID. Those are different IDs.

**Option 2: Use manual import and pick the pressing.** The manual-import dialog lets you select the specific release within a release group. Once you choose a pressing and click Import, that pressing becomes the attached release for those files. No tags need changing. See [Using manual import](#using-manual-import) above for the two entry points.

**Option 3: Switch the active release on the album page.** Each album in Lidarr has a currently active release. You can change it by going to the album page, clicking **Edit**, and selecting a different release from the dropdown. After saving, a new import triggered from Activity → Queue or a manual import will match against that release.

> None of these options work retroactively on files Lidarr has already imported and is tracking. For already-imported files, use manual import to re-import with a different pressing selection, which overwrites the attached release in the database. If another set of files for the same album is already in the library, see [Files that appear neither on the album nor in Unmapped Files](#files-hidden-on-an-unselected-release) first.

### <a href="#files-that-appear-neither-on-the-album-nor-in-unmapped-files" class="toc-anchor">¶</a> Files that appear neither on the album nor in Unmapped Files

An album folder holds audio files, but they don't appear on the album page or in **Library \> Unmapped Files**. Lidarr still tracks them, but against a release that isn't the album's active release.

An album page only shows files linked to the active release. **Unmapped Files** only lists files with no track link at all. A file linked to a track on any other release falls between the two and doesn't appear anywhere in the UI.

**How it happens.** An import that doesn't replace existing files switches the active release but leaves the files from the previous release linked to it. Two imports do this:

- A manual import of a second copy of an album, with **Replace existing files** unchecked, matched to a different release.
- A disk scan that finds a second folder for the same album, for example an `(2020) Album Title` folder next to `(2020) ALBUM TITLE` on a case-sensitive file system.

Download imports replace the active release's existing files, so they don't cause this. Changing the release with **Edit** on the album page doesn't either: it unlinks all of the album's files and rescans, so leftover files land in **Unmapped Files**. The import behavior is reported as <a href="https://github.com/Lidarr/Lidarr/issues/6169" class="is-external-link">Lidarr#6169</a>.

**Check for it.** The album page shows fewer files than the album folders hold on disk, or the disk shows two folders for one album and only one appears in Lidarr.

**Fix it.**

1.  Go to the album page, select **Edit**, choose a different release, and save.
2.  Select **Edit** again and choose the release you want to keep. Each save unlinks the album's files and rescans the artist folder.
3.  Open **Library \> Unmapped Files**. The files that didn't match the active release appear there. Confirm which folder they're in before you delete anything, because the rescan decides which copy stays matched.
4.  Delete the copy you don't want. Deleting from **Unmapped Files** uses the Recycle Bin if one is set.

Not every hidden set is a duplicate. MusicBrainz often groups different editions in one release group, such as a clean version, a reissue, an instrumental album, or a re-recording. Lidarr shows these as releases of one album, so they can end up hidden the same way. Lidarr tracks one release per album, so if you want to keep both, move the edition you don't want Lidarr to manage outside its root folders.

For background on why format preference isn't automatic and the open feature request on this, see <a href="/lidarr/faq#can-lidarr-prefer-a-specific-pressing-or-format-during-import" class="is-internal-link is-valid-page">FAQ → Can Lidarr prefer a specific pressing or format during import?</a>.

## <a href="#where-this-lives-in-the-source" class="toc-anchor">¶</a> Where this lives in the source

For advanced readers who want to verify the rules or trace a specific rejection, the relevant code lives under <a href="https://github.com/Lidarr/Lidarr/tree/develop/src/NzbDrone.Core/MediaFiles/TrackImport" class="is-external-link"><code>src/NzbDrone.Core/MediaFiles/TrackImport/</code></a> in the Lidarr source tree:

- **Thresholds:**
  - <a href="https://github.com/Lidarr/Lidarr/blob/develop/src/NzbDrone.Core/MediaFiles/TrackImport/Specifications/CloseAlbumMatchSpecification.cs" class="is-external-link"><code>Specifications/CloseAlbumMatchSpecification.cs</code></a>: album-level and worst-track thresholds (0.20 and 0.40).
  - <a href="https://github.com/Lidarr/Lidarr/blob/develop/src/NzbDrone.Core/MediaFiles/TrackImport/Specifications/CloseTrackMatchSpecification.cs" class="is-external-link"><code>Specifications/CloseTrackMatchSpecification.cs</code></a>: standalone track threshold (0.40).
- **Scoring model:**
  - <a href="https://github.com/Lidarr/Lidarr/blob/develop/src/NzbDrone.Core/MediaFiles/TrackImport/Identification/Distance.cs" class="is-external-link"><code>Identification/Distance.cs</code></a>: weighted field contributions; comment at the top notes that Lidarr adapts the weights from beets' defaults.
- **Identification flow and fingerprinting:**
  - <a href="https://github.com/Lidarr/Lidarr/blob/develop/src/NzbDrone.Core/MediaFiles/TrackImport/Identification/IdentificationService.cs" class="is-external-link"><code>Identification/IdentificationService.cs</code></a>: `Identify()` implements the four-step flow (group → candidates → best match → fingerprint if worse than threshold); `ShouldFingerprint()` documents when fingerprinting triggers.
- **Other specifications that can also reject an automatic import** (these don't run for manual import):
  - `AlreadyImportedSpecification.cs`, `AlbumUpgradeSpecification.cs`, `FreeSpaceSpecification.cs`, `MoreTracksSpecification.cs`, `NoMissingOrUnmatchedTracksSpecification.cs`, `NotUnpackingSpecification.cs`, `ReleaseWantedSpecification.cs`, `SameTracksImportSpecification.cs`, `UpgradeSpecification.cs`.
- **Manual-import flow:**
  - <a href="https://github.com/Lidarr/Lidarr/blob/develop/src/NzbDrone.Core/MediaFiles/TrackImport/Manual/ManualImportService.cs" class="is-external-link"><code>Manual/ManualImportService.cs</code></a>: `Execute()` builds `LocalTrack` objects from user choices and creates approved `ImportDecision`s directly, bypassing the specification pipeline. The only pre-import rejection is the root-folder check.
  - <a href="https://github.com/Lidarr/Lidarr/blob/develop/src/NzbDrone.Core/MediaFiles/TrackImport/ImportApprovedTracks.cs" class="is-external-link"><code>ImportApprovedTracks.cs</code></a>: the post-approval path. Handles the remaining checks (dedup, filesystem, artist/album add) for both automatic and manual imports.
- **Import-list resolution:**
  - <a href="https://github.com/Lidarr/Lidarr/blob/develop/src/NzbDrone.Core/ImportLists/ImportListSyncService.cs" class="is-external-link"><code>src/NzbDrone.Core/ImportLists/ImportListSyncService.cs</code></a>: `MapAlbumReport()` takes `.FirstOrDefault()` from the metadata-server search for title-only list entries. Direct MBID lookups go through `SkyHookProxy.SearchForNewAlbum` with a `lidarr:<mbid>` query.
- **Tests:** fixtures under <a href="https://github.com/Lidarr/Lidarr/tree/develop/src/NzbDrone.Core.Test/MediaFiles/TrackImport" class="is-external-link"><code>src/NzbDrone.Core.Test/MediaFiles/TrackImport/</code></a>: `IdentificationServiceFixture.cs`, `AlbumDistanceFixture.cs`, `TrackDistanceFixture.cs`, and `ImportDecisionMakerFixture.cs` are the most useful starting points for understanding how specific cases score.

## <a href="#see-also" class="toc-anchor">¶</a> See also

- <a href="/lidarr/importing-existing-library" class="is-internal-link is-valid-page">Importing an Existing Library</a>: the fresh-install import walkthrough
- <a href="/lidarr/metadata-troubleshooting" class="is-internal-link is-valid-page">Metadata Troubleshooting</a>: for problems where the release is missing or wrong at MusicBrainz
- <a href="/lidarr/faq" class="is-internal-link is-valid-page">FAQ</a>: shorter answers that didn't fit this page
- <a href="https://picard.musicbrainz.org/" class="is-external-link">MusicBrainz Picard</a>: tag files with MBIDs before importing for a dramatically higher success rate


