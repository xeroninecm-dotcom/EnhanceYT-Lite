# EnhanceYT Lite TV profile — Rockchip RK3128

This source customization targets the supplied TV diagnostic profile: RK3128 / quad-core Cortex-A7 / Mali-400 MP / 1 GB RAM / Android 7.1.2 (SDK 25) / ARMv7.

## Intended behavior

- TV Auto quality is capped at 720p. The existing Settings quality selector remains available; explicitly choosing 1080p raises the cap to 1080p.
- H.264 is preferred on weak/small TV hardware. The player keeps multiple available H.264 representations on weak TVs so adaptive selection can step down when bandwidth falls.
- Weak-device ExoPlayer buffering is reduced to a 15-second minimum / 60-second maximum, 1-second initial playback threshold, 3.5-second rebuffer threshold, short back-buffer, and a 48 MiB target (bounded by one-third of the app heap).
- Weak-device adaptive bitrate is not forced to the highest representation.
- The TV home screen uses a compact static header on weak devices, avoids the extra hero backdrop image, uses less focus scaling, and fetches smaller feed pages.
- Weak-device image disk cache is reduced to 48 MiB; Shorts stream preloading is skipped on weak devices.

## Build and test

1. Build the normal Android APK from this project using the repository's existing GitHub Actions workflow or a machine with the required Gradle/Android SDK dependencies.
2. Keep the current EnhanceYT installation and data until the new build is tested. For an in-place update, sign with the same release key.
3. Test on the RK3128 box: cold start, remote navigation, search, Home shelves, H.264 480p/720p, seek, resume after Wi-Fi interruption, audio sync, subtitles, and manual 1080p selection.
4. Test 1080p as an opt-in only: this device may not decode every 1080p stream smoothly. If it stutters, return to 720p.

## Important limitations

- This is a source-level tuning profile, not a guarantee of zero buffering. Wi-Fi quality, YouTube CDN conditions, source bitrate, and the TV's actual hardware decoder remain external constraints.
- The Android 7.1.2 device compatibility is not yet confirmed by a successful build or on-device test. The project uses modern AndroidX/Media3 dependencies; minSdk 25 alone does not prove every dependency/runtime path works on Android 7.1.
- A build could not be run in the current environment because the Gradle 8.13 distribution was not cached and network access to services.gradle.org was unavailable.
