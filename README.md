<p align="center">
  <img src="docs/icon.svg" width="128" alt="Now Playing icon">
</p>

<h1 align="center">Now Playing</h1>

A Wear OS companion that puts whatever music is playing on your phone onto your watch,
with album art, controls, the queue and your library.

Works with any music app that shows media controls (Symfonium, Spotify, YouTube Music and
others). Built and tested on a Galaxy Watch7 paired with a Samsung phone.

<p align="center">
  <img src="docs/screenshots/player.png" width="220" alt="Player">
  <img src="docs/screenshots/seek.png" width="220" alt="Seeking with the bezel">
  <img src="docs/screenshots/queue.png" width="220" alt="Up next queue">
</p>
<p align="center"><sub>Player · Seeking with the bezel · Up next. Screenshots use demo songs.</sub></p>

## Colours that follow the album art

The accent colour of the play button, skip buttons, progress ring and "Next" line is picked
from each song's cover, so the player changes with every track.

<p align="center">
  <img src="docs/screenshots/colour1.png" width="180" alt="Cyan accent">
  <img src="docs/screenshots/colour2.png" width="180" alt="Coral accent">
  <img src="docs/screenshots/colour3.png" width="180" alt="Green accent">
  <img src="docs/screenshots/colour4.png" width="180" alt="Pink accent">
</p>

## Features

**On the watch**
- Player with album art, a song-coloured accent, a progress ring and up-next caption
- Play/pause, next, previous, shuffle and repeat (shown only when the app supports them)
- Favourite heart that syncs with the music app's own like/favourite
- Seeking: tap the time, then turn the bezel (5 s per click)
- Bezel controls phone volume the rest of the time
- Queue page with covers; tap a song to jump to it
- Library browsing for apps that share their library (e.g. Symfonium)
- Can open itself when music starts (off by default: turn on "Open automatically" in Settings)
- Tile, watch-face feeds (including a "now playing" line) and a small watch-face icon while music plays

**On the phone**
- Follows whichever music app is playing and mirrors it to the watch
- Needs notification access (to read media sessions); nothing leaves your devices

## Watch face: Encore

**[Encore](https://github.com/desolationno1/Encore)** is a matching watch face. While music plays
it shows the song from Now Playing, with little bouncing bars, in place of tomorrow's forecast;
tap the song to open the player. It also has a big clock, animated weather, steps and a choice
of 15 colours.

<p align="center">
  <img src="docs/screenshots/encore.png" width="220" alt="Encore watch face showing a song">
</p>
<p align="center"><sub>Encore with demo data</sub></p>

## Download

Get the latest version from the **[Releases](../../releases/latest)** page. There are two files:

1. **Phone:** download `NowPlaying-phone-vX.apk` on your phone, open it, allow "install unknown
   apps" if asked, then open Now Playing and give it notification access.
2. **Watch:** Wear OS can't install APKs by tapping them, so the watch app needs
   [ADB](https://developer.android.com/tools/adb) with Wi-Fi debugging turned on, or a phone app
   that does it for you (e.g. Wear Installer or Bugjaeger). With ADB:
   `adb install NowPlaying-watch-vX.apk`.

Only download Now Playing from this page. Copies from anywhere else may have been tampered with.

Found a bug or have an idea? Open an [issue](../../issues).

## Known limits

- Spotify doesn't share its queue or library with other apps, so those pages are hidden for it.
- Wear OS doesn't let watch apps open themselves from the background; auto-open is triggered
  from the phone instead.

## Built with AI

This app was designed and built with the help of AI: [Claude](https://claude.com/claude-code)
wrote most of the code, tested it on a real watch and phone, and made the icon, working from
my ideas, feedback and testing.
