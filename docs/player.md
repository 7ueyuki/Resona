[Resona](../README.md) / Player

# Player guide

## Add and organize music

Choose **Library** to add files or a folder. You can also drag files into Resona or select it from **Open with** in File Explorer. Resona recognizes WAV, FLAC, MP3, M4A, WMA and AAC. Decoding depends on the file and available Windows codecs.

| Task | How to do it |
| --- | --- |
| Play a selection | Filter the library, then select a track. Open **Queue** to see the playback order. |
| Edit a track | Use **…** beside the track to edit details, choose artwork, mark a favorite or add it to a playlist. Edits stay in the library. |
| Find duplicates | Open the duplicates view. Resona compares file contents. Leaving the view cancels an unfinished scan. |
| Reconnect a moved file | Choose **… → Locate audio file…** and select the file in its new location. |
| Remove an entry | Remove the track from **Library**. The file stays on disk. Undo is available during the same session. |

Resona saves the queue, playback position, device, volume and window state on normal exit. Opening the app by itself restores a paused session. Opening files from Explorer can start playback automatically.

## Follow synced lyrics

Save the audio and a timestamped LRC file in the same folder with matching names, such as `Afterlight.flac` and `Afterlight.lrc`.

![Synced lyrics with the current line highlighted beside the album cover](../assets/Lyrics.png)

Press **L** on the player page or select the lyrics icon next to Repeat. Click a line to seek to its timestamp. Press **Esc** to return.

If two lines share a timestamp, the second appears as a translation while that line is active. Resona honors the LRC file's offset tag. Close and reopen lyrics after editing the file.

## Customize the player

- **Settings → General** lets you change the language during playback, enable global shortcuts and choose whether the app stays in the tray. Select **System default** to follow Windows. Unsupported languages fall back to English.
- **Settings → Appearance** controls light and dark modes, accent color, materials, visualizations and album lighting. Choose **None** to hide the visualization. Set the lighting speed to zero to stop automatic movement. Audio response can still move the light during playback.
- **Settings → Output** selects exclusive access and headphone effects. **Settings → Audio** contains direct output, gapless playback and device EQ. See the [audio guide](audio.md).

## Keyboard controls

| Shortcut | Action | Scope |
| --- | --- | --- |
| **L** | Toggle synced lyrics | Player |
| **Esc** | Return from lyrics | Lyrics |
| **Ctrl + Alt + Left** | Previous track | Global shortcuts enabled |
| **Ctrl + Alt + Space** | Play or pause | Global shortcuts enabled |
| **Ctrl + Alt + Right** | Next track | Global shortcuts enabled |

Windows media keys and taskbar controls also work. With tray mode enabled, closing the window can leave the player running. Click the tray icon to restore the window or right-click it to exit.
