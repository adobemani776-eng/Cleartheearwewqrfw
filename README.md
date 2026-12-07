# Clear the Ear — Android starter

A dark, compact, ash-black and graphite Android music player prototype built with Kotlin, Jetpack Compose and AndroidX Media3.

## Included in this build
- Apple Music-inspired compact home screen with animated transitions and a softly animated listening hero.
- Local audio import and playback through Android's document picker and Media3 ExoPlayer.
- Direct HTTP(S) audio URL playback for compatible, unprotected audio files/streams.
- Direct audio-file downloads through Android DownloadManager to `Music/ClearTheEar`.
- Playback progress mini-player and a persistent listening tracker (listened time and play-session count).
- Saved quality preference (`Data saver`, `High quality`, `Best available`) and enhancement preset selection.
- Mornye registry URL setting entry point.

## Important limitations
- Quality choices are preferences only. The actual codec, bitrate, lossless/hi-res support and output path depend on the source and Android device/audio route. This prototype does not guarantee bit-perfect or exclusive USB-DAC output.
- Enhancement presets are saved UI preferences; a DSP/equalizer engine is not yet connected.
- Direct URL downloads are supported. Spotify, Apple Music, TIDAL, Qobuz and other protected services need their official authorization/playback APIs and cannot be downloaded by bypassing DRM.
- A Mornye registry URL alone does not execute `.sflx` extensions. A compatible extension runtime and provider adapters must be integrated before those providers can stream or import playlists.
- The tracker currently stores total listening time and play-session count locally; it is not a cloud sync or detailed per-track analytics service.

## Build a debug APK
Open this project in Android Studio with Android SDK 35 and JDK 17, then run:

```bash
gradle assembleDebug
```

Or push the project to a GitHub repository on the `main` branch and run the included GitHub Actions workflow. It uploads `app-debug.apk` as the `clear-the-ear-debug-apk` artifact.
