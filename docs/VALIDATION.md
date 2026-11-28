# Beta validation

The initial public beta targets the installed Omarchy 4.0.6-1 API, Hyprland 0.56.2 and Quickshell 0.3.2. This is a tested target, not a claim of compatibility with every Omarchy version.

## Standard theme

Validation utilities and CI are maintained in the separate [Catch the Rainbow tools repository](https://github.com/agriby-chaniago/omarchy-catch-the-rainbow-tools). From that checkout, `python3 tools/check_theme.py /path/to/omarchy-catch-the-rainbow-theme` validates the light palette, shell fragment syntax, code-free distribution boundary, 16:9 preview and published wallpaper hash.

From the tools checkout, `python3 tools/test_native_install.py` runs the actual `omarchy theme install` command against the public repository URL, with a new temporary home, separate state/config/cache directories and headless mode. It checks native generation of terminal/editor/compositor configuration, all shell override values, the published WebP wallpaper, and that no custom plugins or hooks are installed. It does not change the active desktop.

The preview shows a real isolated Hyprland compositor running the native Omarchy shell, Kitty and VS Code with example content. It uses the standard repository theme and its own clean editor profile. The current wallpaper preserves the selected artwork's dimensions and composition in WebP encoding. No personal application windows, notifications or cursor are included.

## Optional full bundle

The full bundle's installation and restore code is tested against temporary account directories. The six scenarios cover complete installation/restoration, failure rollback, later user-edit conflicts, damaged-backup refusal, provider scoping/JSONC preservation, and conversion from an existing standard Git checkout followed by restoration.

Its runtime payload passes manifest, SVG, Xcursor, Hyprcursor and terminal-palette checks. All 61 Xcursor shapes were rebuilt from the included editable source and compared byte-for-byte with the shipped files.

The previous personal bundle was exercised on the author's active desktop. The public beta adds the standard-checkout conversion path; that path is tested with isolated file journals and native theme staging. A full public-bundle install/restore on a second physical machine has not been performed.

## Limits

No reboot, interactive lock/unlock, OS upgrade, or cross-version plugin update is part of this beta's validation. Screenshots use an isolated session and example terminal/editor content. Theme colors and native installation are verified separately from any claims about hardware brightness, battery use or performance.

## Recorded results

The [historical native URL install report](native-install.json) records the initial beta commit tested on Omarchy 4.0.6-1, all 93 shell override values, generated configs and the original wallpaper hash check. The [full-bundle archive report](full-bundle-verification.json) records the published archive checksum, extracted CLI install/restore result, and the byte-identical cursor rebuild.

Current standard-theme validation reports are maintained in the [tools repository](https://github.com/agriby-chaniago/omarchy-catch-the-rainbow-tools/tree/main/reports). A headless native-install result verifies installation and config generation on its recorded Omarchy version; it does not establish full interactive desktop or optional-bundle compatibility on that version.
