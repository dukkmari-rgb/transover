# Transover — tap-to-translate overlay for Android

Transover puts a small draggable bubble over whatever app you are using. Tap it and it
captures the screen, reads the text on it, translates it on-device, and draws the
translation right back over the original lines. It works in any app, including X, where
you would otherwise copy a post, leave the app, and paste it into a translator.

## Download

Latest release: <https://github.com/dukkmari-rgb/transover/releases/tag/v1.0.0>

- **APK:** <https://github.com/dukkmari-rgb/transover/releases/download/v1.0.0/transover-1.0.0-release.apk> — 30,862,246 bytes, SHA-256 `06ec9c3387171e92ea7423c0bcf94b0db85e5a17a90755ffa050b8e8e4a0f26f`
- **Source + keystore:** <https://github.com/dukkmari-rgb/transover/releases/download/v1.0.0/transover-1.0.0-source.zip> — 98,571 bytes

## Controls

- **Tap the bubble** — read the screen once and overlay the translation.
- **Double-tap** — live mode: re-reads the screen every 0.5–1.5 s.
- **Long-press** — change the target language, or open the text panel with the OCR'd
  text and a "Copy all" button.
- **Drag the bubble** — move it anywhere; drag it onto the ✕ target to hide it.

## Install

1. Copy `transover-1.0.0-release.apk` to your phone and open it.
2. Allow "install unknown apps" for the app you open the file from (file manager or browser).
3. In Transover, enable **draw over other apps** (the overlay permission).
4. Pick your target language, tap **Start**, and accept Android's screen-capture dialog.
   Android asks for that consent once per run; Transover tells you when it needs it.

Requires Android 8.0 (API 26) or newer. ABIs: arm64-v8a and armeabi-v7a.
Package `app.transover.overlay`, version 1.0.0.

## How it works

- Screen capture via `MediaProjection`, OCR via on-device ML Kit text recognition
  (Latin + Chinese, Japanese, Korean, Devanagari), language detection via ML Kit
  language-id, and translation via on-device ML Kit translate.
- Nothing is uploaded to a server. The internet is used only the first time a given
  language model has to be downloaded to the device.
- Screens that are marked secure (`FLAG_SECURE`, e.g. some banking/DRM apps) can't be
  captured; Transover reports that instead of showing a fake result.

## Honest caveat

The APK is **verified as a correctly built and signed artifact** (signature, manifest,
SDK level and ABIs all check out), but the capture → OCR → overlay loop was **not run on
a real device** — the build environment has no emulator or KVM. Treat v1.0.0 as a first
installable build to test on hardware, not as a battle-tested release.

## Release integrity

`transover-1.0.0-release.apk` — SHA-256:

```
06ec9c3387171e92ea7423c0bcf94b0db85e5a17a90755ffa050b8e8e4a0f26f
```

The `transover-1.0.0-source.zip` asset contains the project source, this README, and the
release keystore (`keystore/transover-release.jks` + `keystore/keystore.properties`).
**Keep that keystore safe** — it is the only key that can sign an update that installs
in place over this build.

Original work by Mari Dukk (`dukkmari-rgb`). No third-party source code, assets, or
branding are bundled; the app builds only on published Android/Google ML Kit libraries.
