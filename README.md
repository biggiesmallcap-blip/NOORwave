# NOORwave: music videos, back on TV

<p align="center">
  <img width="1280" height="640" alt="NOORwave" src="docs/assets/banner.svg" />
</p>

<p align="center">
  <strong>Miss the way music used to find you?</strong>
</p>

NOORwave turns your TIDAL library into music TV. Pick an artist and it plays one music video after another, each one picked from the last, on numbered channels with a TV guide. Around that sits a full desktop music player: instant local search, gapless hi-fi playback, automix and a phone remote. Free for Windows, macOS and Linux. You need a TIDAL account.

<p align="center">
  <a href="https://noorwave.app"><strong>noorwave.app</strong></a> &middot;
  <a href="https://noorwave.app/#download"><strong>Download</strong></a> &middot;
  <a href="#connect-lastfm-seriously">Last.fm setup</a> &middot;
  <a href="#the-phone-remote-set-up">Phone remote</a> &middot;
  <a href="https://noorwave.app/#help">Report a bug</a>
</p>

<p align="center">
  <img alt="NOORwave On Air: channels playing now, picked for you this morning, with the channel list underneath" src="docs/assets/shots/onair-home.webp" width="960" />
</p>

## Why this exists

Music videos are still the best way to get into an artist, but these days they sit behind a search bar. Music TV used to just play: one video ran into the next, and you ended up somewhere you never would have searched for.

NOORwave brings that back, built from your own taste. It mirrors your TIDAL library into a SQLite database on your machine, finds the music videos, live takes and concerts for the artists you love, and programs them into channels. Your library and listening history stay on your disk; TIDAL supplies the audio and video.

## What's inside

### On Air: a night of music TV, every night

Channels built from what you love, from **Your Channel** to Jazz, House and Hard Rock, each playing on a daily clock. The guide shows what's on now and next. Flick through, tune in, or leave it running. Pick how far it roams with **Familiar**, **Mixed** or **Adventurous**, watch in up to 1080p with a soft dip between videos, and send it to the big screen with **Play on TV** (Chromecast and DLNA smart TVs).

<p align="center">
  <img alt="The On Air TV guide: twenty channels and what's on each" src="docs/assets/shots/onair-guide.webp" width="900" />
</p>

### The Atlas: every artist on one map

Your artists cluster into scenes like New R&B, Trip-Hop and Reggae and Dancehall, and every scene is a channel. Hover a cluster to see who's in it, switch between **Picture** and **You**, or take a journey from one corner of the map to another.

<p align="center">
  <img alt="The Atlas: hundreds of artists drawn as star clusters, each cluster a scene with its own channel" src="docs/assets/shots/atlas.webp" width="900" />
</p>

### Today: your own paper, every morning

A front page about your music. New albums from artists you play, the story behind them, and how they fit into your library. Flick back through old issues any time.

<p align="center">
  <img alt="Today: a daily front page about a new album from an artist in your library" src="docs/assets/shots/today.webp" width="900" />
</p>

### Analytics: your month, drawn out

A listening report for the last 7 days, the week, month, year or all time. How many new names you found and how many stuck, a ridgeline of when you actually listen across the day, your peak hour, sessions and longest sitting.

<p align="center">
  <img alt="The listening report: new artists this month and a ridgeline of every day's listening" src="docs/assets/shots/report.webp" width="900" />
</p>

### Home: picks up where you left off

Jump back in to what you were playing, your daily mixes, and tracks and artists recommended from your Last.fm history, with synced lyrics running down the side of the player.

<p align="center">
  <img alt="NOORwave home: Jump back in, Music Mixes, Last.fm recommended tracks and artists, with lyrics in the side player" src="docs/assets/shots/home.webp" width="900" />
</p>

### Sound Space: seed, branch, build

Start from whatever is playing and watch it branch out into songs that sit near it. Slide between Familiar and Adventurous, colour the map by energy, reason, confidence, source or genre, then queue the lot or play it straight away.

<p align="center">
  <img alt="Sound Space: a map of similar songs branching out from the track that is playing, with the results list on the right" src="docs/assets/shots/sound-space.webp" width="900" />
</p>

### Speed is the feature

Your whole TIDAL library is mirrored into SQLite on your disk. Search runs locally, so results land as you type: no spinner, no round trip, no rate limit. Artist pages, album pages, filters and shuffle all read from the same local copy, and incremental sync keeps it fresh in seconds.

### Genre Galaxy

Your library, drawn as gravity. Fourteen families, nearly two hundred genres, sized by how much of it you own and how much of it you actually play. Fly in, click a cluster, and start a session from it. Four lenses on the same map: **Map** for structure, **Heat** for what you have been playing, **Vibe** for mood, and **Rediscover** for the corners you have not touched in months. Toggle between your library's genres and TIDAL's, with auto drift on or off.

Genre runs through the rest of the player too: genre shuffle, genre-aware automix, genre video stations, and tags from MusicBrainz and Last.fm normalised into one taxonomy.

### Gapless is the baseline, not a checkbox

A `NearEnd` event fires 15 seconds before a track ends so the next one is already decoded and buffered when the current one runs out. On every transition the output stream is rebuilt to match the source sample rate, so a 96 kHz record plays at 96 kHz instead of being quietly resampled to whatever the device was last set to. On Windows, NOORwave drives WASAPI in exclusive mode directly, which means the OS mixer is out of the path entirely. Crossfade, DASH segment seek, media keys, and tray transport are all in the core player rather than bolted on.

### Transitions that are planned, not hoped for

The DJ cockpit reads the outgoing and incoming tracks as audio profiles and plans the cues, duration and gain changes ahead of time. Blends, cuts, bass swaps and energy changes use the available beat, phrase and harmonic evidence. **Conservative**, **Balanced** and **Adventurous** preferences guide the choices; uncertain analysis falls back to a safe crossfade.

DJ and Automix show the outgoing track, transition and incoming track together, with animation driven by confirmed playback. **Why this transition?**, **Fine Tune** and **Diagnostics** expose the reasoning and controls. Harmonic and BPM matching use Camelot key detection, tempo and energy analysis. Compatible keys get favoured, clashes get penalised, and unanalyzed tracks keep neutral scores. Seeking through a mix follows the incoming track's original audio and position, including while paused.

### Automix that learns *your* library

Automix keeps a running runway of tracks ahead of you and tells you why each one is there. It prefers learned neighbours from an embedding model trained on your own listening history, penalises hub tracks so the same twenty songs do not leak into every genre, and falls back to a session taste profile when the model has nothing to say. Clear the queue by hand and it backs off for a minute instead of immediately refilling what you just deleted. Four shuffle modes sit on a separate axis: plain, weighted by favourites and recency, genre-bucketed, and harmonically stabilised.

### Make it yours

<p align="center">
  <img alt="The full-screen player: big album art with synced lyrics scrolling over it" src="docs/assets/shots/now-playing.webp" width="900" />
</p>

- **Go full screen** with big art and synced lyrics that scroll with the song.
- **Dock the player** on the right, the left, or as a bar along the bottom. On narrow windows it folds into a mobile layout.
- **25+ colour schemes** (Iris, Clay, Ember, Abyss, Neon, Obsidian, and more), each in light, dark, or following your system.
- **50+ animated backgrounds**: aurora ribbons, liquid chrome, spiral galaxies, stained glass, synthwave, live spectrum analysers. They pulse to the music, bend toward your cursor, and can take their colours from the album art.


### The phone in your pocket is the remote

There is a full PWA at `/remote`, served by the same process on the same port. No companion app, no second service, no cloud round trip. **Settings -> Remote -> Phone remote** owns the whole setup: enable trusted-LAN access, scan a one-use QR code (or enter its temporary six-digit code), and manage each paired phone by name. Local discovery provides a stable `.local` address when the network supports it, with a direct Wi-Fi address as the fallback. Once connected you get transport, the live queue, search, artist and album browsing, action sheets, and a sleep timer. Add it to your home screen and it behaves like a native remote.

### A library that behaves like a local collection

Incremental TIDAL sync, instant local search, artist and album pages, playlists, duplicate detection, and metadata enrichment from MusicBrainz, Last.fm, and Discogs. Anything you want on disk, you can have on disk: right-click a track, album, or playlist and save it as bit-perfect FLAC or 320 kbps MP3, tagged, into an `Artist/Album/NN - Title` tree you pick once.

TIDAL catalogue replacements preserve track identity, original library dates and explicit favorite choices through sync. Playlist search also finds user-made Spotify playlists, with fallback sources for searching, opening and saving when the metadata proxy is unavailable.

<p align="center">
  <img alt="NOORwave library: your top artists, recently added, and suggested and random picks from your collection" src="docs/assets/shots/library.webp" width="900" />
</p>

## Connect Last.fm. Seriously.

**This is the single highest-value thing you can do after signing into TIDAL.** NOORwave works without it, but a meaningful slice of what makes it interesting is dark until you connect it.

With a Last.fm API key in place you get:

- **Genre tags across your whole library.** This is what fills in Genre Galaxy, the genre shuffle mode, and genre-aware automix. Without it, large parts of the map are empty.
- **Similar-track radio.** Last.fm similarity is the producer behind the radio queue. Song radio and artist radio get much better reach.
- **Trending and charts data.**
- **Scrobbling** to your Last.fm profile, once you add the shared secret as well.

It also compounds: the more your library is tagged and the more listening history accumulates, the better the learned similarity model gets, which is what automix and discovery lean on.

How to set it up:

1. Create an API account at [last.fm/api/account/create](https://www.last.fm/api/account/create). It takes about a minute and is free.
2. In NOORwave, go to **Settings -> Services -> Last.fm** and paste the API key. Add the shared secret too if you want scrobbling.
3. Run the enrichment pass from the same panel. It is resumable and shows progress. Leave it running while you listen.

No Last.fm key ships with the app, so this step is on you. It is worth the minute.


## Download

Get the latest version from [noorwave.app](https://noorwave.app/#download). It picks the right file for your computer and lists each file's SHA-256 fingerprint and VirusTotal scan.

| Platform | Download | Notes |
|---|---|---|
| Windows | [Installer (.exe)](https://releases.noorwave.app/latest/NOORwave-windows-x64-setup.exe) | Recommended. Updates itself. |
| Windows | [Portable (.zip)](https://releases.noorwave.app/latest/NOORwave-windows-x64.zip) | Unzip anywhere and run. |
| macOS | [Apple silicon (.tar.gz)](https://releases.noorwave.app/latest/NOORwave-macos-arm64.tar.gz) | M1 and newer. Not Apple-signed yet, see [noorwave.app](https://noorwave.app/#help). |
| Linux x64 | [.deb](https://releases.noorwave.app/latest/NOORwave-linux-x64.deb) &middot; [AppImage](https://releases.noorwave.app/latest/NOORwave-linux-x64.AppImage) | Ubuntu, Debian and friends; AppImage for other distros. |

These links always serve the newest version. Release notes are on the [releases page](../../releases).

**Already installed?** The Windows installer updates itself from noorwave.app. Very old installs (v1.0.9 and before) update to v1.1.0 first, then straight on to the latest. Portable, Mac and Linux copies tell you when a new version is out.

Windows builds are not CA-signed yet, so SmartScreen can warn on first launch: click **More info**, then **Run anyway**. Updates are signed and verified by the app before they install.

## The Phone Remote, Set Up

In the installed desktop app:

1. Open **Settings -> Remote -> Phone remote** and enable **Allow phone remote**. Use this only on a trusted local network.
2. Optional: enable **Start NOORwave in the tray when I sign in** so the remote is available without opening the main window first.
3. Select **Pair phone**, then scan it with the phone's camera. If NOORwave is already installed on the phone's home screen, enter the temporary six-digit code instead. The QR and code expire after two minutes and work once.
4. Open the paired remote and optionally add it to the phone's home screen. The device receives its own persistent credential; the permanent master PIN is not embedded in the QR.

If the friendly `.local` address does not open, choose the direct Wi-Fi address under **Use a different connection address**, refresh the QR, and pair that origin separately. Windows may show a firewall prompt the first time LAN access is enabled; allow NOORwave on private networks. Phone Remote is same-LAN only: no cloud relay, port forwarding, or internet discovery.

## Bugs and ideas

Bug reports are genuinely useful. Send one through the [help desk on noorwave.app](https://noorwave.app/#help) or open an [issue](../../issues), with a screenshot and the version string from the sidebar.

## Disclaimer

NOORwave uses TIDAL's unofficial API through PKCE OAuth2. It is not affiliated with, endorsed by, or associated with TIDAL Music AS or MQA Ltd. Credentials are stored locally, encrypted, in SQLite. Intended for personal use only.

## License

Copyright 2026 biggiesmallcap-blip. All rights reserved.

NOORwave's source code is not public. The app is free to download and use for personal, non-commercial listening.

Source code previously published here (up to and including v1.1.0) was released under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0), and earlier releases under MIT. Those copies remain under their original terms. Later versions are not covered by either license.
