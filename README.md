# DI.FM for Kodi — v1.0.2

Unofficial community DI.FM / AudioAddict music add-on for Kodi.

## V1 scope

The V1 deliberately provides a simple linear-radio experience using Kodi's
native player:

- AudioAddict account login with cached/reused sessions
- current DI.FM channel list and style filters
- Popular and New views
- favourites synchronised with the AudioAddict account
- Premium stream quality selection
- multiple stream-server fallback
- dynamic title, artist and track-cover updates
- channel artwork exposed as Kodi fanart
- English and French localisation
- no custom player UI

The channel directory is fetched from AudioAddict when its Kodi view is opened;
the add-on does not maintain a local channel catalogue cache.

## Architecture

`default.py`
: Kodi plugin entry point. Builds directories and resolves a selected station
  to a linear Premium stream.

`service.py`
: Lightweight background service. While a DI.FM stream is playing, it polls
  Now Playing metadata and updates Kodi's actual playing `ListItem`, allowing
  title/artist/cover changes to propagate to Estuary, the Kodi web interface
  and remote controls such as Kore.

`resources/lib/client.py`
: AudioAddict network client. Handles authentication/session renewal, channel
  metadata, favourites and Premium PLS stream resolution.

`resources/lib/helpers.py`
: Image URL normalisation and Kodi `ListItem` helpers.

`resources/lib/state.py`
: Atomic playback-state storage inside the add-on profile, with portable Windows/Unix
  file locks and compatibility handling for legacy directory-based locks.

## Authentication and session handling

The user's AudioAddict email/password remain Kodi settings. A successful
AudioAddict session is cached in the add-on profile and reused across restarts.
If the server rejects that session with HTTP 401/403, the add-on deletes the
cached session and performs one fresh login automatically.

## Premium quality mapping

- Medium → `premium_medium` → AAC-HE 64 kb/s
- High → `premium` → AAC 128 kb/s
- Ultra → `premium_high` → MP3 320 kb/s

Changing this setting affects the next time a stream is opened. V1 does not
interrupt/restart an already playing stream when the quality setting changes.

## Reliability and security in 1.0.2

- Portable cross-process playback-state locking on Windows and Unix-like systems.
- Playback instance identifiers prevent stale track metadata from previous playbacks.
- Authentication requests do not automatically follow redirects that could disclose credentials.
- Playlist and stream destinations receive additional URL validation.
- Temporary track detail failures are retried with controlled timing.
- Favourite channel identifiers are normalized consistently.

## V2 candidates

- per-track progress using a track-by-track playback engine
- apply a quality change without manually stopping/restarting playback
- optional interactive DI.FM functions (Like / Dislike / Next) only if there
  is enough user value to justify the additional Kodi UI complexity
- sleep timer
- improved behaviour/recovery after a temporary network loss

## Publication status

This add-on is published as an unofficial Kodi community add-on.

- Kodi Omega compatibility: validated with `kodi-addon-checker`
- GitHub repository: https://github.com/edouardduliege/kodi-addon-difm
- Maintainer: Édouard Duliège
- Initial Kodi repository submission: PR #4826 (Omega branch)
- DI.FM has confirmed that the DI.FM name may be used in text for this unofficial add-on, but requested that the official DI.FM logo not be used

This is an unofficial community add-on. It is not affiliated with, endorsed by, or supported by DI.FM or AudioAddict.

The add-on relies on AudioAddict endpoints that are not supported as a public API and may therefore change without notice.

## Changelog

### 1.0.2

Maintenance release harmonizing the AudioAddict add-on family.

- Portable Windows/Unix state locking and atomic updates.
- Hardened authenticated requests and playlist URL handling.
- Improved playback-state isolation and metadata retry behaviour.
- Normalized favorite IDs and improved diagnostics.
- Preserved compatibility handling for legacy DI.FM lock directories.

### 1.0.1

Maintenance and robustness update.

- Improves stream-server fallback when HEAD requests are inconclusive.
- Replaces the custom stale-lock mechanism with Linux `flock()`.
- Writes the AudioAddict session cache atomically with restrictive permissions.
- Requires configured credentials before opening the add-on root.
- Starts playback without waiting for optional initial Now Playing metadata.
- Restricts the supported platform to Linux.
- Includes `LICENSE.txt` inside the add-on package.
- Corrects PO header newline formatting.

## 1.0.0 initial public release

- First public release submitted to the official Kodi repository.
- Adds robust session invalidation when account credentials change.
- Prevents stale metadata updates from overwriting a newly started stream.
- Makes playback-state writes atomic and coordinates shared state updates.
- Makes optional session/state cache writes non-blocking for playback.
- Includes the packaged GPL-3.0 license file.

## 0.6.3 stability and maintenance update

* Reduces unnecessary AudioAddict API calls during Now Playing updates.
* Reuses the current session directly and only re-authenticates after HTTP 401/403.
* Fetches detailed track metadata only when the current track changes.
* Improves favourites error handling so API failures are no longer treated as an empty favourites list.
* Refreshes the Kodi directory after adding or removing a favourite.
* Improves user-facing error handling while keeping technical details in the Kodi log.
* Opens add-on settings and exits cleanly when account credentials are missing.
* Uses the add-on version dynamically in the HTTP User-Agent.
* Removes unused interactive/V2 localisation strings and redundant player code.
* Adds additional logging for previously silent file/state errors.

## 0.6.2 settings schema fix

Kodi's v2 add-on settings format requires empty editable string fields to use
a self-closing `<default/>` and `<constraints><allowempty>true</allowempty></constraints>`.
This restores the visible DI.FM/AudioAddict e-mail field and masked
password field while preserving the existing setting IDs.

## 0.6.1 settings fix

- Restores the DI.FM/AudioAddict account e-mail field in Kodi settings.
- The configured e-mail remains visible so the active account can be identified.
- The password remains masked.
- Existing stored values are preserved by keeping the same setting IDs (`email`, `password`).
