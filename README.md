<p align="center"><img src="docs/hero.jpg" alt="A smoked black Miyoo Mini Plus on a stand showing MiniFin's home screen, on a dark wooden table in a hotel room in the evening, with an 8 mm projector, an old video camera, and a white and a clear purple one lying beside it" width="100%"></p>

https://github.com/user-attachments/assets/ae28e887-a4ea-4f75-b5ad-278b55b7cb97

[![CI](https://github.com/zakijss/MiniFin/actions/workflows/ci.yml/badge.svg)](https://github.com/zakijss/MiniFin/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/zakijss/MiniFin)](https://github.com/zakijss/MiniFin/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

# MiniFin

An unofficial [Jellyfin](https://jellyfin.org) client for movies and shows on a Miyoo Mini Plus, with hardware video decoding. Music stays in [MiniTape](https://github.com/zakijss/MiniTape). Part of [MiniDeck](https://github.com/zakijss/MiniDeck).

<p align="center"><img src="docs/home.png" alt="MiniFin's home screen: Continue Watching, Next Up, and Recently Added showing the Matrix films" width="32%"> <img src="docs/library.png" alt="A Movies library of 14 films as a poster grid, with Akira selected and its year, length and rating below" width="32%"> <img src="docs/movie.png" alt="Excalibur's page: poster, facts, a note that it last played with minifin-player in hardware, and Play, Subtitles and Download rows" width="32%"></p>

- Finds your server on the Wi-Fi or your tailnet without typing, and signs in with Quick Connect: approve a six-digit code in Jellyfin on your phone. Only the sign-in token is kept, sealed with the device key; the password is never stored.
- Home has rails for Continue Watching, Next Up, Recently Added and your libraries. Libraries open as a poster grid that only fetches the posters near the selection, so a library of 20,000 opens as fast as one of 20.
- The server transcodes to what the device decodes smoothly: H.264 up to 640x480 at 30 frames a second, with AAC stereo, at 0.6, 1.2 (the default) or 2 Mbit/s (about 320, 590 or 950 MB an hour).
- Continue Watching stays in step with the server, and the next episode starts after a 10-second countdown with the audio and subtitle languages you picked.
- **Download** on a video's page keeps it on the card to watch offline, and a season downloads in one go; an interrupted download goes on where it stopped. When the server can't be reached MiniFin opens to the downloads, and positions from offline viewing go to the server the next time it answers.

## Install

Open [MiniMart](https://github.com/zakijss/MiniMart) and pick **Apps > MiniFin**: it checks the download and keeps your settings on updates. Or unzip `minifin-VERSION.zip` from [Releases](https://github.com/zakijss/MiniFin/releases/latest) onto the root of the SD card and restart. Every MiniDeck app comes in one zip too: [minideck-all.zip](https://github.com/zakijss/MiniDeck/releases/latest/download/minideck-all.zip).

Needs a Miyoo Mini Plus on Onion OS 4.4, with Wi-Fi, and a Jellyfin server, 10.9 or later (Jellyfin 12 included), that is allowed to transcode video. Other devices and firmwares aren't supported. Servers on your private network (Tailscale, Headscale, WireGuard or NetBird) work through [MiniScale](https://github.com/zakijss/MiniScale).

## Using it

The first start looks for servers (Jellyfin's discovery broadcast on the Wi-Fi, and port 8096, or HTTPS on 443, 8920 and 8084, on each tailnet device) and signs in; you can also pick a tailnet device or type the address. A user name and password work too.

- **A** opens, **B** goes back, **START** on Home opens Settings and **MENU** quits.
- On Home, **Y** reloads the rails and **X** searches. Search shows 60 results at first and loads more as you scroll to the end.
- In a library, **L2**/**R2** jump to the previous or next letter, **Y** changes the order and **X** hides what you've watched.
- On a video's page, **Left**/**Right** change the audio and subtitle tracks, **Y** shows the whole overview and **X** marks it watched or unwatched on the server (which clears where you were in it). **Y** does the same on a season's episodes, and **X** there downloads one.
- On a show's page, **X** on a season downloads every episode you haven't watched, as many as the card has room for. On Downloads, **START** deletes the ones you've watched.
- During the next-episode countdown, **A** plays it at once and **B** stops. After episodes that played on, **B** goes straight back to where you started.

Videos play in minifin-player, MiniFin's own player, which uses the device's hardware decoder and can seek within a stream (the server starts a new transcode at that point). If it can't start, MiniFin uses Onion's ffplay and says so; the video's page shows which player played it last, in hardware or software. Picture-based subtitles (PGS, VobSub), and every subtitle under ffplay, are drawn into the picture by the server.

<details>
<summary><b>Player controls</b></summary>

| minifin-player | |
|---|---|
| A | pause |
| Left / Right | skip 10 seconds |
| L1 / R1 | skip a minute |
| Up / Down | volume |
| Y | subtitles on or off |
| X / SELECT | audio track / subtitle track |
| L2 / R2 | previous / next episode (press twice) |
| START | keep the overlay up |
| B | stop |

In ffplay, **A** pauses and **B** or **MENU** stops.

</details>

**Settings** has the streaming quality (downloads added after a change use the new one), the subtitle default, where downloads go (the app folder or `Videos/MiniFin` on the card), the player, clearing the cached posters, and **Appearance** for every MiniDeck app.

## Privacy

Usage data is off unless you turn it on: MiniFin asks once on first run, and **Settings > Usage data** changes it later. When on, it sends a random install ID (shared by the MiniDeck apps on the card), the app's name and version, the device model and Onion version, and which screens you open and for how long. It never sends your server, your login, or what you browse and watch. The server takes your country from the request and does not store your IP address. The data passes through Cloudflare on its way to the developer's server.

## Building

```sh
make check                     # gofmt, vet, tests, scripts
make lint                      # staticcheck
make screens                   # every screen as a PNG, against a fake server
make package VERSION=1.0.0     # dist/: the release zip, app.json, SHA256SUMS
make deploy HOST=root@miyoo    # build and copy to a device over SSH
```

Go runs in Docker unless you pass `GO=go` (Go 1.27). The tests run against a fake Jellyfin that answers with the JSON of Jellyfin's API; nothing needs a real server. minifin-player is C and lives in `player/` (see its README); `make package` puts `player/build/minifin-player` into the zip when it has been built. The interface, themes and networking come from the [MiniDeck library](https://github.com/zakijss/MiniDeck); see its [development notes](https://github.com/zakijss/MiniDeck/blob/main/docs/DEVELOPMENT.md).

## License

The app is [MIT](LICENSE). minifin-player, the video player in `player/`, is a separate program under the [GPL, version 2 or later](player/LICENSE), because it links Onion's GPL build of FFmpeg; its source is in this repository, and the release zip carries both licences. Third-party components are listed in [NOTICE](NOTICE) and [player/NOTICE](player/NOTICE). MiniFin is not made by or affiliated with the Jellyfin project or Miyoo.
