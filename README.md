# ☕ Caffeine Scramble

An offline arcade game for Android and the browser. Prod is on fire and you're running on fumes: slide your mug under the falling coffee and dodge everything else.

<p>
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/1.png" width="240" alt="Title screen">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/2.png" width="240" alt="Gameplay">
  <img src="fastlane/metadata/android/en-US/images/phoneScreenshots/3.png" width="240" alt="Game over">
</p>

## How it plays

| | | |
|---|---|---|
| ☕ | Coffee | +10. Five in a row raises the combo, up to ×5 |
| 🍩 | Donut | +50 |
| 🧯 | Hotfix | Clears every bug and fire on screen |
| 🐛 | Bug | One strike |
| 🔥 | Prod fire | One strike |
| 💀 | Fatal error | Game over |

Three strikes and you're out. Every 1,000 points gives one back. Dropping a coffee resets your streak, and the game speeds up every ten catches.

**Controls:** drag anywhere to move (it's relative, so your thumb never covers the mug). On a keyboard: ← → or A D to move, P or Esc to pause. On Android, Back pauses.

## Play it

- **Android:** grab the APK from [Releases](https://github.com/the-caffeinated-coder/caffeine-scramble/releases). An F-Droid listing is in progress.
- **Browser:** play it at **https://the-caffeinated-coder.github.io/caffeine-scramble/**, or open `app/src/main/assets/index.html` locally. It's one self-contained file with no build step and no network requests.

## Build

```bash
./gradlew assembleDebug        # app/build/outputs/apk/debug/app-debug.apk
```

Needs JDK 17 and the Android SDK (platform 35). The app has **no dependencies**: one `Activity` hosts a `WebView` that loads the bundled game. CI builds every push, and a `v*` tag publishes a release (see `.github/workflows/build.yml`).

## Under the hood

- Vanilla JavaScript and Canvas 2D in a single HTML file
- Object pools for items, particles and popups, so play doesn't trigger garbage collection
- Sprites pre-rendered at device resolution, so they stay sharp on high-DPI screens
- Frame-time clamped, so a backgrounded tab can't teleport the game
- Sound synthesized with Web Audio, so there are no asset files

## Privacy

There's no internet permission, no analytics, no ads and no accounts. The only thing stored is your best score and your sound and vibration settings, kept on the device.

## License

[MIT](LICENSE) © 2025-2026 Charles Kase
