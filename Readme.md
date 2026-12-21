# Musi-Floss

An unofficial, open-source Android music player built with Kotlin, Jetpack Compose, Material 3, and Media3/ExoPlayer, forked from [popeye0013/Meoify](https://github.com/popeye0013/Meoify).

## Features

- Personalized home feed, search, and YouTube Music / Spotify playlist import
- Background playback via Media3 / ExoPlayer with 10- or 31-band parametric EQ, crossfade, and volume leveling
- Offline downloads, tracked playlists, synced lyrics (LRCLIB), and `.json` backup/restore
- Patched `NewPipeExtractor v0.27.1` bundled in `app/libs/` for Android 8–12 compatibility
- Automated APK builds via GitHub Actions

## Build From Source

Requires **JDK 17**, **Android SDK 36**, and **Gradle**:

```bash
git clone [https://github.com/reehalrohit/Musi-Floss.git](https://github.com/reehalrohit/Musi-Floss.git)
cd Musi-Floss
gradle assembleDebug
