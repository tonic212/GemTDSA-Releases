# GemTD Standalone Edition

GemTD Standalone Edition is a gem-crafting tower defense game. Draft gems, arrange towers to shape the enemy route, and combine gems into stronger defenses. Use tower abilities and hero skills to protect your castle through waves of creeps and bosses.

## Downloads

- [Browse official releases and download installers](https://github.com/tonic212/GemTDSA-Releases/releases)
- [Stable Windows x64 installer](https://github.com/tonic212/GemTDSA-Releases/releases/latest/download/GemTDSA-Setup-x64.exe) becomes available with the first stable release. For beta builds, open the corresponding pre-release and choose `GemTDSA-Setup-x64.exe` under **Assets**.
- Android downloads appear under **Assets** when an Android build is available for that release.

## Install on Windows

1. Download `GemTDSA-Setup-x64.exe` from the release you want.
2. Run Setup and choose an installation folder. Leave the desktop shortcut option unchecked if you only want the Start Menu shortcut.
3. Open **GemTD Standalone Edition** from the Start Menu.

To upgrade, close the game and run the new installer. Setup reuses the previous installation folder by default. Player saves and settings live in the Windows user profile. Use **Settings → Apps → Installed apps** to uninstall the game.

Each published release includes a `SHA256SUMS.txt` file. To check a Windows download in PowerShell, run `Get-FileHash .\GemTDSA-Setup-x64.exe -Algorithm SHA256` and compare the hash with the release checksum.

## Windows system requirements

- Windows 10 or 11, 64-bit, on an x64 PC with SSE4.2
- Graphics driver with OpenGL 3.3 support
- 4 GB RAM and 1 GB of free disk space recommended, including room for Setup

Memory and disk recommendations allow for the game and installer. Graphics requirements follow the [Godot Compatibility renderer requirements](https://docs.godotengine.org/en/stable/about/system_requirements.html#for-exported-projects).

## Support

[Report an issue](https://github.com/tonic212/GemTDSA-Releases/issues/new) with your game version, operating system, and steps to reproduce it. Please leave account details and other private information out of reports.
