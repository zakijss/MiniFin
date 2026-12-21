# Changelog

All notable changes are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Usage data, off unless you turn it on: asked once on first run, with a row in Settings to change it. When on, it sends a random install ID, the app's name and version, the device model and Onion version, and which screens you open and for how long. The data passes through Cloudflare; the server keeps the country and not your address. The README's Privacy section says the same.
- An About screen (Settings) with the release, device, Onion version and free memory.
- Search goes past the first 60 results; more load as you scroll to the end.

### Fixed

- Downloads added after changing Streaming quality use the new quality.
- B after episodes played on goes back once, to where you started.
- A Stopped report the server refuses keeps the resume point to send later.
- One Signed out notice when several requests fail together, and late answers keep the new sign-in.

## [1.4.0] - 2026-12-07

### Added

- Settings > Picture: Fill makes the picture fill the screen and cuts off its edges, so a 4:3 show stored in a 16:9 file (or a film with bars of its own) has no black frame round it. Fit, the default, shows the whole picture. It needs minifin-player; ffplay always fits. ([#1](https://github.com/zakijss/MiniFin/issues/1))

### Fixed

- Signing out when the card couldn't be written left the sign-in on the card while the app looked signed out. It now says it couldn't sign out.
- An SSL error from a device whose clock is behind now says so and how to set it (MiniDeck 1.3.3).

## [1.3.0] - 2026-11-28

### Added

- X on a season's row of a show's page downloads the episodes you haven't watched, oldest first, as many as the card has room for.
- START on Downloads deletes the downloads you've watched, after asking.

### Changed

- The Downloads footer names what the buttons do to the selected download: Play for a finished one, Pause, Resume or Retry for the others, and nothing but Back when the list is empty.
- A video's page shows Y About only when it has an overview, the overview shows Scroll only when it doesn't fit, and a season's episodes show X Download only online.
- MiniDeck 1.3.2, with Mozilla's root certificates as of 23 November 2026.

### Fixed

- Scrolling far through a big library could leave posters as empty boxes that never loaded: memory was freed in the middle of a page, and the rest of that page was never fetched again. Whole pages are freed now.
- Positions from offline viewing were dropped when the server had signed MiniFin out or failed on its side. They are kept until the server takes them; only one for a video the server no longer has is dropped.

## [1.2.0] - 2026-11-19

### Added

- The next episode plays with the audio and subtitles you picked for the one before, in the same language, when it has them.

### Fixed

- MiniFin stopped mid-video (a power-off, or MiniTop) no longer loses the place: it waits until the server has it, or it is saved for later, before closing.
- The video player is never forced to quit (SIGKILL), which can freeze the screen until a restart. It is asked to quit; if it is still running five seconds later, MiniFin stops waiting, leaves it running and says so.

## [1.1.1] - 2026-11-12

### Changed

- Reaches the WireGuard and NetBird networks MiniScale 1.2 can join, through its proxy (MiniDeck 1.1.0).

## [1.1.0] - 2026-11-12

### Added

- Mark a video watched or unwatched: X on its page, Y on a season's episodes. It clears the resume point, as Jellyfin's own apps do, and the open pages update.

### Changed

- Home shows Y Refresh in the footer; Y already reloaded the rails.
- Go 1.27.4 and updated dependencies.

## [1.0.4] - 2026-11-08

### Changed

- Empty libraries and seasons say that videos added in Jellyfin show up there.
- A download with a missing part says to delete it and download it again.
- "Can't play" says to restart MiniFin when the local relay won't open.
- Grey and red small text is easier to read (MiniDeck 1.0.3).

## [1.0.3] - 2026-11-07

### Fixed

- A video from a slow server no longer stops with "the video decoder stopped working" after a few seconds. When the server can't keep up, the hardware decoder can stop handing out pictures while it still has some; minifin-player now restarts it at the next keyframe, as a seek does, so the picture freezes for about 5 s and goes on. It gives up only when three restarts in a row bring nothing. Why the decoder stalls on such a stream is not yet known.

## [1.0.2] - 2026-11-07

### Fixed

- minifin-player no longer crashes as a video starts. Onion's audio library (libpadsp) jumps to a null pointer when its first call opens /dev/dsp, which is always the case when it is loaded with dlopen() rather than preloaded; the player now opens /dev/null through it first. Before this, every video fell back to ffplay, or went back to its page when the crash came after playback had started.
- A long audio or subtitle track name on a video's page is cut with an ellipsis instead of running over the row's label and out of the menu (MiniDeck 1.0.2).

### Changed

- minifin-player writes the crash address to its log on a crash.
- The README screenshots are from a real device and server.

## [1.0.1] - 2026-11-03

### Fixed

- A poster whose header claims an enormous size is refused on the device too. The size check multiplied in 32 bits there and could wrap to a small number, letting a bad server's picture use up the memory.

## [1.0.0] - 2026-11-03

### Added

- The first version. Finding servers on the Wi-Fi (Jellyfin's discovery broadcast) and on the tailnet, sign-in with Quick Connect or a password, and the token sealed with the device key.
- Home with Continue Watching, Next Up, Recently Added and the libraries; poster grids that fetch only the pages near the selection, with sort, a filter for unwatched videos and letter jumps; seasons and episodes; search; a page for each video with its audio and subtitle tracks.
- Playback in minifin-player (GPL-2.0-or-later, in `player/`, shipped in the zip) through a relay on the device, with Onion's ffplay when minifin-player is missing or can't start. The server transcodes to H.264 at up to 640x480 and AAC stereo, at 0.6, 1.2 or 2 Mbit/s. Seeking in minifin-player starts a new transcode at that point and stops the old one on the server. Start, progress, seeks and stop are reported to the server.
- Buttons in minifin-player: pause, skips of 10 s and a minute, volume, subtitles on and off, the audio track (X) and subtitle track (SELECT) without leaving the video, and the next or previous episode (R2 / L2, pressed twice).
- The next episode plays after a 10-second countdown when one ends, online or from the downloads.
- Downloads for offline viewing, with a free-space check, going on from the last keyframe after an interruption, and an offline view of them when the server can't be reached.
- Settings for the server and account, streaming quality, the subtitle default, the downloads folder, the player and Appearance.

[Unreleased]: https://github.com/zakijss/MiniFin/compare/v1.4.0...HEAD
[1.4.0]: https://github.com/zakijss/MiniFin/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/zakijss/MiniFin/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/zakijss/MiniFin/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/zakijss/MiniFin/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/zakijss/MiniFin/compare/v1.0.4...v1.1.0
[1.0.4]: https://github.com/zakijss/MiniFin/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/zakijss/MiniFin/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/zakijss/MiniFin/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/zakijss/MiniFin/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/zakijss/MiniFin/releases/tag/v1.0.0
