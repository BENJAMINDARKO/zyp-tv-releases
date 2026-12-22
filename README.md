# ZYP TV

ZYP TV is a home screen for Android TV and Google TV. It puts movies, series, live TV, sports, music and your apps in one place, and it's built for the TV remote.

It's a personal project, shared with a few friends. This page holds the app and its updates. The source code is private.

**[Download the latest version](https://github.com/BENJAMINDARKO/zyp-tv-releases/releases/latest)**

## What it does

- **Board:** the first screen, with your HDMI inputs, your apps and Continue Watching. It also shows the time, the weather and picks that change through the day.
- **Discover:** trending films and series, a Top 10, and rows for K-Drama, anime and African titles, including free Nollywood and Ghanaian films.
- **Search:** find films, series and live channels by name, or browse by genre.
- **Live TV:** channels from your own IPTV account (Xtream login), with a guide, genres and favourites. Free TV has about 480 free channels and needs no account.
- **Sports:** today's games, and the channels showing them.
- **Music:** your playlists, lyrics, music videos and surround sound. Auto DJ keeps the queue going, and Smart DJ mixes one song into the next.
- **Library:** the films, series and channels you've saved.
- **Apps:** every app on the TV, opened from the same menu.

### While you watch

- Pick another stream, change subtitles and audio, or zoom the picture.
- The next episode can start by itself, and Continue Watching remembers where you stopped.
- Press Up from the seekbar to hide the controls.
- Set a sleep timer for 15 to 90 minutes, or for the end of the video.

### For the whole family

- Adult, Teen and Kids profiles each have their own history and suggestions.
- A 4-digit PIN protects locked channels and adult content, and stops children switching to an older profile.

### Around the TV

- Type with your phone: scan the code beside a ZYP TV text box. The phone must be on the same Wi-Fi.
- Choose from several screensavers, including four for music: Lyrics, Record, Cover wall and Waves.
- Choose a light, dark or high contrast theme, and larger text if you need it.
- TVs with little memory get a lighter setup automatically.

## What you need

- A TV or box with Android TV or Google TV, on Android 7.0 or newer
- An ARM processor, which nearly all of these TVs have
- An internet connection
- An IPTV account, only if you want its channels

## Install

1. On the TV, open the [latest release](https://github.com/BENJAMINDARKO/zyp-tv-releases/releases/latest) and download `zyp-tv.apk`, or copy the file over from a computer or USB stick.
2. Open the file. If the TV asks, allow that app to install unknown apps.
3. Open ZYP TV and follow the setup. It helps you make ZYP TV your home screen, add profiles and connect your IPTV account. You can change all of it later in Settings.

If you have a computer with `adb`, you can install it over the network instead. Turn on network debugging on the TV first, then run:

```bash
adb connect <TV address>:5555
adb install -r zyp-tv.apk
```

If you make ZYP TV replace Google TV's home, use **Undo** in Settings › Home screen setup before you uninstall it.

## Updates

ZYP TV looks for a new version while it's on screen and offers to install it. It never interrupts something you're watching. To check yourself, go to **Settings › About › Check for updates**.

Each release has two files:

- `zyp-tv.apk` is the signed app.
- `update.json` tells installed copies about the update. It includes a SHA-256 checksum, which ZYP TV checks before installing.

The changes in each version are on the [releases page](https://github.com/BENJAMINDARKO/zyp-tv-releases/releases).

## Good to know

- ZYP TV doesn't host any films, shows, channels or music. They come from other services on the internet, so some may stop working or not be available where you live.
- ZYP TV isn't connected with Google, or with any TV maker, channel or streaming service.

## Credits

Playback uses [AndroidX Media3](https://github.com/androidx/media) (Apache 2.0) and [FFmpeg](https://ffmpeg.org) (LGPL 2.1). The licences are in the app, under **Settings › About › Open-source licences**.

Film and series details and artwork come from [TMDB](https://www.themoviedb.org). This product uses the TMDB API but is not endorsed or certified by TMDB.
