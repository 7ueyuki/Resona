[Resona](../README.md) / Installation

# Install or upgrade Resona

Resona 0.5.4 runs on x64 editions of Windows 10 version 2004 (build 19041) and later, including Windows 11. The installer is unsigned and installs for the current Windows user.

**[Download the Windows x64 installer](https://github.com/7ueyuki/Resona/releases/download/v0.5.4/Resona-0.5.4-Setup-x64.exe)** · [SHA256SUMS.txt](https://github.com/7ueyuki/Resona/releases/download/v0.5.4/SHA256SUMS.txt)

On the [release page](https://github.com/7ueyuki/Resona/releases/tag/v0.5.4), expand **Assets** and select the file ending in `.exe`. GitHub's automatic source archives contain the documentation repository.

## Verify the download

Open PowerShell in the download folder and run

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Resona-0.5.4-Setup-x64.exe
```

The full SHA-256 for the published installer is

```text
3777847ca9293b083c6a7662044e3531cf1f33e9fe1cb27a9934be2063f1b6a8
```

Uppercase and lowercase letters are equivalent. If any character differs, stop and download a fresh copy from the release page. A matching hash checks the download against this copy. It does not provide a publisher signature.

## First installation

1. Run the verified installer and choose a language. Review the license and installation directory.
2. If the Microsoft Visual C++ x64 runtime is missing or outdated, the interactive installer asks before downloading it from Microsoft. Windows may request administrator approval for the runtime.
3. Start Resona and add a file or folder in **Library**. A fresh installation starts with an empty library.
4. Select an output at the bottom of the window. Start with shared mode and a low volume.

## Upgrade from an earlier version

1. Exit Resona completely, including the tray icon.
2. Copy the entire `%LOCALAPPDATA%\Resona` folder to a separate backup location. Back up the original audio files separately.
3. Run the verified installer and select the existing application directory.
4. Open the library and check a few tracks, playlists and device settings before removing any backup.

**Coming from 0.4.10 or earlier?** Those versions could copy music into the application's data folder. Resona links to an available original when it can do so without merging tracks. It keeps older copies on disk. If a track still points to a copy, use **… → Locate audio file…** to select the original. Keep the copy until you have verified playback and your backup.

## Uninstall

Use **Settings → Apps** in Windows. Uninstalling preserves your library index, settings and any older music copies. See [local data and removal](privacy.md) before clearing them.

[Player guide](player.md) · [Troubleshooting and recovery](../SUPPORT.md)
