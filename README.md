# NoPop Arrow Escape (Android)

A **NoPop** game — *No ads. No popups. Just play.*

An original arrow-path puzzle: a board full of tangled arrows, and only
one rule — an arrow can escape only when its path to the edge is clear.
Tap them free in the right order across **30 levels** in three themes
(Meadow, Sunset, Midnight).

## The NoPop promise

- **Free and ad-free** — no ads, ever
- **No popups** during play — level/hearts sit in a small corner HUD
- **No accounts, no timers, no energy** — just play
- **Fully offline** — the whole game is one self-contained HTML file

## How to play

- **Tap an arrow** and it slides out the way its head points — but only
  if every cell it would sweep through is clear of other arrows
- If it's blocked, it bumps and you lose one of your **3 hearts**;
  lose all three and the level is failed (retry straight away, no timers)
- Free **every arrow** to finish the level
- Stuck? The **💡 Hint** button highlights an arrow that can escape
  right now (using a hint caps that level at ★★)
- Stars: ★★★ no mistakes and no hint · ★★ one mistake · ★ finish
- Progress, stars and the mute setting are saved on the device
- Every level is generated from a fixed seed by reverse construction
  (arrows placed in reverse removal order), so each of the 30 levels is
  identical on every play and always solvable

## Build

No Gradle needed — just JDK 17 and Android SDK build-tools 34 + platform 34:

```bash
export JAVA_HOME=/path/to/jdk-17
export ANDROID_SDK_ROOT=/path/to/android-sdk
./build-apk.sh
```

This produces `build/ArrowEscape-v1.0.apk`, signed with a local debug
keystore (git-ignored; set `KEYSTORE` to use an existing one).
Debug-signed builds are for sideloading/testing, not Play Store release.

- Package: `com.minhas.arrowescape`
- Label: **NoPop Arrow Escape** · version 1.0 (code 1)
- minSdk 24 · targetSdk 34 · portrait, fullscreen, keep-screen-on

## Project layout

```
arrow-escape-android/
├── README.md · .gitignore · build-apk.sh
└── app/src/main/
    ├── AndroidManifest.xml
    ├── assets/index.html        # the whole game (offline, no external assets)
    ├── java/com/minhas/arrowescape/MainActivity.java   # fullscreen WebView wrapper
    └── res/mipmap-*/ic_launcher.png
```

APKs are best attached to GitHub Releases rather than committed to the repo.
