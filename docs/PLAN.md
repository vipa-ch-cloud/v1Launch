# v1Launch plan

Rules for every session
- Take the first unchecked item. Finish and push it before starting the next.
- An item is done only if `./gradlew assembleLawnWithQuickstepGithubDebug` succeeds. Never tick it otherwise.
- Small commits straight to `main`. Update this file and add a line to the log below in the same push.
- Reuse what Lawnchair already has (check its settings first). UI: Jetpack Compose, Material You.
- Strings in English and Russian (`values-ru`). No proprietary assets from Nothing or any other vendor.
- On-device behaviour cannot be tested in the cloud: list what needs a manual check in the log.
- Do not add `.github/workflows` (the push token lacks the `workflow` scope).

Items
- [x] 0. Baseline: `tools/cloud-setup.sh`, then the debug build passes.
- [x] 1. Transparent icons: option to drop the adaptive icon background (foreground layer only), no tinting.
- [ ] 1b. Import from the previous launcher: on first run offer to copy the home screen layout (apps, folders, hotseat; widgets where binding is allowed) from the default launcher. With root read its launcher.db (`su`), without root use its settings provider if permitted. Map into our DB, never touch the source launcher.
- [ ] 1c. App drawer smart categories (Nothing style): auto-sorted category folders built on Lawnchair's flowerpot categories; drag an app from one category to another; user-made, renamed, reordered and deleted categories; per-app manual override that survives reinstall.
- [ ] 2. Any theme colour: free HSV/hex seed picker feeding the Material colour scheme (not only presets).
- [ ] 3. Icon stretching: resize/stretch a single home screen icon by drag handles (width and height, multiple cells).
- [ ] 4. Widget builder: user-made widgets (text, clock, date, battery, image, shape layers; tap actions), rendered in-process on the workspace, import/export as JSON.
- [ ] 5. Built-in live wallpapers: WallpaperService with video and AGSL shader sources plus a picker.
- [ ] 6. Quick Settings tiles (TileService) for launcher actions.
- [ ] 7. KernelSU module in `module/`: install as priv-app, privapp-permissions, recents provider overlay (QuickSwitch approach), with safe uninstall that restores the stock launcher.
- [ ] 8. LSPosed module for widgets inside the notification shade (SystemUI hook, Android 16). Must fail safe: never crash SystemUI.
- [ ] 9. Nothing-inspired optional theme using only open fonts and own drawables.
- [ ] 10. Extras: gestures, hidden/locked apps, layout backup/restore, per-folder styling.

Log
- 2026-12-09: item 0 done, base debug build passes locally (JDK 25, ~2 min warm). On-device check pending.
- 2026-12-09: item 1 implemented (pref `pref_transparentIcons`, switch in Settings > General > Icons, en/ru strings, onboarding branding -> v1Launch). Build passes. NOT ticked: on-device check pending (Wi-Fi adb went offline). Check: enable switch, adaptive icons show foreground only, themed icons off while on. Also needed @Stable on BasePreferenceManager.StringPref: debug build crashed on launch with NoSuchFieldError $stable (Kotlin 2.4.21 compose plugin), unverified fix.
- 2026-12-09: item 1 verified on device (home, hotseat, drawer). Fixed black discs (shader bitmap drawColor(BLACK) + shadow), blank-foreground fallback (Chrome), removed announcement/debug cards from settings.
