[Resona](README.md) / Changelog

# Changelog

This page groups changes by public release. For installers and checksums, see [GitHub Releases](https://github.com/7ueyuki/Resona/releases).

## [0.5.4 Prototype](https://github.com/7ueyuki/Resona/releases/tag/v0.5.4)

### New since 0.4.13

- Open synced lyrics in the main player with **L**. Matching LRC files load automatically. Click a line to seek and see translations on the active line.
- Adjust album lighting, motion, audio response and texture. The Direct3D 11 renderer follows Windows animation settings and sleeps when the scene is static.
- Adjust headphone crossfeed with an on/off switch and a strength control. Early reflections remain available.
- The main window replaces the old mini-player and full-screen modes. HRTF virtual speakers are no longer included.

### Playback fixes

- Fixed an integer PCM and FLAC seek that could land one sample early.
- Fixed premature release of peak protection on short transients and clipping in crossfeed before volume adjustment.
- Added stricter checks for exclusive PCM formats. Leaving direct output restores the previous shared or exclusive preference.
- Updated device names without disrupting unrelated settings. Losing the active endpoint pauses playback and disarms direct output.

### Library and interface fixes

- Improved recovery from backup indexes and kept original files distinct from older managed copies during migration.
- Removed repeated path references from the queue and history. Removing the current track now follows the selected queue and stops automatic playback if it runs out.
- Fixed stale artwork and lyrics after removing the last track. Improved small-window audio details, localized settings tabs, EQ editing and visualization cleanup.
- Updated the installer runtime checks and the handling of unrelated language settings.

## [0.4.13 Prototype](https://github.com/7ueyuki/Resona/releases/tag/v0.4.13)

- Added ten languages to the installer and player. Language changes take effect during playback.
- Added integer FLAC decoding for direct output on compatible devices.
- Switched new imports to in-place references and added relinking for moved files.

## [0.4.10 Prototype](https://github.com/7ueyuki/Resona/releases/tag/v0.4.10)

- Improved FLAC duration detection, seeking and format validation.
- Added configuration backups, session restoration and recovery of playlists and edits on undo.
- Improved tray and taskbar integration. Added privacy information, licensing, user guidance and third-party notices.
- This version copied imported music into its own storage. Read the [upgrade guide](docs/install.md#upgrade-from-an-earlier-version) before removing older data.
