# Resona

A local music player for Windows. Play music from your own folders, follow synced lyrics, and see exactly what audio format Resona sends to your device.

**[Download Resona 0.5.4 for Windows x64 (.exe, 57.3 MiB)](https://github.com/7ueyuki/Resona/releases/download/v0.5.4/Resona-0.5.4-Setup-x64.exe)**

[Verify the download](docs/install.md#verify-the-download) · [Release notes](https://github.com/7ueyuki/Resona/releases/tag/v0.5.4) · [All versions](https://github.com/7ueyuki/Resona/releases)

Windows 10 version 2004 or later · WinUI 3 · Unsigned prototype

![Resona 0.5.4 showing album artwork, track details, playback controls and the selected output](assets/Player.png)

## Start listening

Open **Library** and add a folder, or drag audio files into the window. Resona plays them in place. Removing a track from the library leaves the original file on disk.

- **Lyrics** · Put a matching `.lrc` file beside a track and press **L**. Click a line to jump to it.
- **Output** · Use WASAPI shared mode alongside other apps, or choose exclusive mode for a dedicated device. Click the track format to inspect the signal path.
- **Sound** · Save EQ settings per device, apply ReplayGain, or adjust crossfeed and early reflections for headphones.

> [!WARNING]
> Lower the volume on your DAC or amplifier before enabling **Direct output**. It bypasses software volume, mute and peak protection.

## Documentation

| I want to… | Open |
| --- | --- |
| Install, verify the EXE or upgrade from an older version | [Installation and upgrades](docs/install.md) |
| Organize music, follow lyrics or use keyboard shortcuts | [Player guide](docs/player.md) |
| Choose an output mode or set up bit-perfect FLAC | [Audio guide](docs/audio.md) |
| Fix playback or recover a library | [Troubleshooting](SUPPORT.md) |
| See what changed | [Changelog](CHANGELOG.md) |

Resona is a closed-source prototype by **7ueyuki**. This repository hosts documentation and Windows releases. The installer and player support ten languages.

[Feedback](CONTRIBUTING.md) · [Report a security issue](SECURITY.md) · [Privacy](docs/privacy.md) · [License](LICENSE.txt) · [Third-party notices](docs/third-party.md)
