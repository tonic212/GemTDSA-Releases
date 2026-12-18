# GemTD Standalone Edition

GemTD Standalone Edition is a gem-crafting tower defense game. Draft gems, arrange towers to shape the enemy route, and combine gems into stronger defenses. Use tower abilities and hero skills to protect your castle through waves of creeps and bosses.

## Downloads

### Current beta · 0.8.7.5 Beta 1

- [Windows x64 installer](https://github.com/tonic212/GemTDSA-Releases/releases/download/v0.8.7.5-beta.1/GemTDSA-Setup-x64.exe)
- [Android ARM64 APK](https://github.com/tonic212/GemTDSA-Releases/releases/download/v0.8.7.5-beta.1/GemTDSA-Android-arm64.apk)
- [SHA-256 checksums](https://github.com/tonic212/GemTDSA-Releases/releases/download/v0.8.7.5-beta.1/SHA256SUMS.txt)
- [Release notes](https://github.com/tonic212/GemTDSA-Releases/releases/tag/v0.8.7.5-beta.1)

[Browse all releases](https://github.com/tonic212/GemTDSA-Releases/releases). The [stable Windows installer](https://github.com/tonic212/GemTDSA-Releases/releases/latest/download/GemTDSA-Setup-x64.exe) link becomes active with the first stable release.

## Install on Windows

1. Download `GemTDSA-Setup-x64.exe` from the release you want.
2. Run Setup and choose an installation folder. Leave the desktop shortcut option unchecked if you only want the Start Menu shortcut.
3. Open **GemTD Standalone Edition** from the Start Menu.

To upgrade, close the game and run the new installer. Setup reuses the previous installation folder by default. Player saves and settings live in the Windows user profile. Use **Settings → Apps → Installed apps** to uninstall the game.

Each published release includes a `SHA256SUMS.txt` file. To check a Windows download in PowerShell, run `Get-FileHash .\GemTDSA-Setup-x64.exe -Algorithm SHA256` and compare the hash with the release checksum.

## Install on Android

Download the ARM64 APK on a device running Android 7.0 or newer. Open it and follow Android’s installation prompts. If prompted, allow the app you used to open the APK to install apps. This installer uses the preview app ID and signing certificate, so it can install over the earlier preview.

## Windows system requirements

- Windows 10 or 11, 64-bit, on an x64 PC with SSE4.2
- Graphics driver with OpenGL 3.3 support
- 4 GB RAM and 1 GB of free disk space recommended, including room for Setup

Memory and disk recommendations allow for the game and installer. Graphics requirements follow the [Godot Compatibility renderer requirements](https://docs.godotengine.org/en/stable/about/system_requirements.html#for-exported-projects).

## Support

[Report an issue](https://github.com/tonic212/GemTDSA-Releases/issues/new) with your game version, operating system, and steps to reproduce it. Please leave account details and other private information out of reports.
