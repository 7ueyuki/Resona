[Resona](README.md) / Support

# Troubleshooting and recovery

## Playback

| Symptom | First checks |
| --- | --- |
| Silence or a busy device | Lower hardware volume, disable direct output and test shared mode. Check the device in the bottom bar. Close any other app holding exclusive access. |
| Output bit depth or rate differs from the file | Click the format line during playback. Compare the source and output, then check the [mode requirements](docs/audio.md). Windows and driver settings can affect the result. |
| Direct output refuses a file | Confirm integer PCM WAV or a supported FLAC with a declared sample count. Check the device's supported rates and bit depths. For other files, switch to shared or ordinary exclusive mode. |
| Music stops after a device change | Reconnect or select an output. Check hardware volume before resuming. If needed, confirm direct output again. |
| A gap between tracks | Turn off shuffle and check format and gain matching. See [gapless playback](docs/audio.md#gapless-playback). |
| A track is missing | Reconnect its drive or cloud folder, or use **… → Locate audio file…** to relink it. |

## Lyrics and appearance

**Lyrics are missing.** Match the file names exactly, including spaces. Keep the `.lrc` beside the audio file, include timestamps and reopen lyrics with **L**. Save the file as UTF-8 if characters look wrong.

**The light is static.** Check lighting and movement speed under **Settings → Appearance**. Windows animation settings and high contrast can limit motion. Audio response requires an active signal and is bypassed in direct mode.

**The background looks different.** Check Windows transparency settings and the selected material. Resona can use a simpler rendering path when GPU effects are unavailable.

## Recover a library

If Resona cannot safely read the index, **stop importing or editing tracks**.

1. Exit Resona, including the tray icon. Make a separate copy of the entire `%LOCALAPPDATA%\Resona` folder, including any `.bak`, `.invalid` and `Music` entries.
2. Check that your original music is accessible and backed up. Library settings alone cannot restore audio.
3. Resona checks the current index and its backup before looking for a legacy index. If recovery still fails, keep the current copy intact and restore a known-good, complete backup under the same Windows user and paths while the app is closed.
4. Reopen Resona and check playlists, edits and playback. Relink any moved tracks. If you lack a known-good backup, keep the data folder for recovery and contact the author before replacing files.

See [what Resona stores](docs/privacy.md) and [upgrade instructions](docs/install.md#upgrade-from-an-earlier-version).

## Get help

[Report a reproducible issue](https://github.com/7ueyuki/Resona/issues/new/choose) with the app version, Windows build and a short set of steps. Remove personal information from screenshots and error messages. For sensitive matters, use the [private reporting channel](SECURITY.md).
