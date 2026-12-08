# Changelog

All notable changes to Caffeine Scramble will be documented in this file.

## [2.0.1] - 2026-12-08

### Smoother
- The scrolling backdrop and vignette moved off the game canvas onto GPU-composited layers, so the canvas no longer repaints the full screen every frame
- HUD is redrawn only when a value changes; font strings are cached, so frames allocate nothing
- No layout reads on pointer moves; the mug follows the cursor or finger a little more tightly
- Overlays dropped their backdrop blur, which was costly behind the animated title screen

### Funnier
- About 75 game-over quips instead of 10, picked by how you went out (skull, fire or bug), your score, and whether you set a new best, with no repeats among the last ten

## [2.0.0] - 2026-12-08

A rebuild of the game and of the Android app around it.

### Gameplay
- Combo multiplier: every five catches in a row adds ×1, up to ×5. Dropping a coffee or taking a hit resets it
- 🧯 Hotfix power-up (from level 2) clears every bug and fire on screen
- One strike back for every 1,000 points
- Skulls start at level 3; the game levels up every ten catches, and later levels drop items two at a time
- Fairer hitboxes: generous on catches, strict on hazards, with a swept check so fast items can't slip through

### Feel
- Start screen, pause screen and game-over screen with run stats
- Best score saved on the device
- Synthesized sound effects, vibration, particles, score popups, level banners, and a screen shake that respects reduced-motion settings
- Relative drag controls, so your thumb never covers the mug; keyboard controls on desktop
- Sprites rendered at device resolution, so they stay sharp on high-DPI screens
- The logical height follows the screen's shape, so tall phones fill edge to edge

### Fixes
- Frame time is clamped, so switching apps no longer teleports falling items
- The game pauses when the app or tab loses focus
- Removed the right-click and devtools blocking (it's open source)

### Android
- Replaced Apache Cordova with a plain Gradle app: one Activity and a WebView, with no third-party dependencies
- New app ID `io.github.the_caffeinated_coder.caffeinescramble`, so this installs as a new app next to 1.x
- No internet permission; the only permission is vibration
- Adaptive and themed launcher icon
- Back pauses the game, and the game pauses when you leave the app
- Fastlane metadata for F-Droid, and GitHub Actions builds every push and publishes tagged releases

## [1.0.0] - 2025-11-13

### Initial Release

#### Features
- Classic arcade gameplay - catch falling items
- Coffee bean collection for points
- Donut bonus items (50 points)
- Three strike system with bad items:
  - Bugs (❌) - 1 strike each
  - Fires (🔥) - 1 strike each
  - Skulls (💀) - Instant game over
- Progressive difficulty - speeds up with each level
- Web dev themed flavor text
- Touch and keyboard controls
- Portrait mode optimized
- No ads, no tracking, no permissions (except vibrate)
- Completely offline gameplay

#### Technical
- Built with Apache Cordova
- HTML5 Canvas graphics
- Vanilla JavaScript (no frameworks)
- Android 7.0+ (API 24+)
- Target SDK: Android 14 (API 35)
- Package: com.refinedwebsolutions.caffeinescramble

#### License
- MIT License
- 100% open source
- F-Droid ready

---

## Future Plans

### v1.1.0 (Planned)
- High score persistence
- Sound effects toggle
- Vibration toggle in settings
- Color themes (dark/light mode)

### v1.2.0 (Planned)
- Power-ups (shield, 2x score)
- More item types
- Achievement system
- Different difficulty modes

### v2.0.0 (Future)
- Online leaderboards (optional)
- Daily challenges
- Multiple game modes
