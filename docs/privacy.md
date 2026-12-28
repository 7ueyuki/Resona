[Resona](../README.md) / Privacy

# Privacy and local data

Resona 0.5.4 works without an account. The player has no author-operated analytics, advertising, online music catalog, automatic updater or automatic crash reporting.

## What stays on your PC

Open `%LOCALAPPDATA%\Resona` in File Explorer to find the current user's data.

| File or folder | Contents |
| --- | --- |
| `library.json` | File paths, track metadata, durations, formats and library edits |
| `session.json` | Track, position, queue, search text, volume, output device ID and window state |
| `studio.json` and `appearance.json` | Language, appearance, device profiles, shortcuts, play history, playlists, favorites and artwork references |
| `Covers` | Copies of custom artwork |
| `Music` | Audio copies that older versions may have created |
| `Diagnostics` | Timestamps, code locations, exception types and error codes. Opening diagnostics also records the output format and spatial processing status. |

The installer keeps its language in `Language.ini` in the installation folder. Switching the player language works offline.

Settings writes can create temporary files, a previous copy ending in `.bak` and a damaged copy ending in `.invalid`. The diagnostic log rotates after roughly 2 MiB and keeps one previous log. Older logs can contain local paths. Files use your Windows account's permissions without additional application-level encryption.

## What other services may see

- Windows media controls expose track, artist and album information to applications or devices that can access the media session.
- Opening audio or lyrics on a network drive or in cloud storage can contact the storage provider.
- If required, the installer asks before downloading the Visual C++ runtime from Microsoft. Windows, drivers and Microsoft components follow their own settings and policies. See the [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement).
- GitHub issues are public. GitHub and email providers receive information you submit through them. The author uses feedback to investigate problems and reply. For questions about previously submitted information, [contact the author](mailto:7ueyuki@gmail.com).

## Remove local data

Removing a library entry leaves the original audio in place. Backups, logs and history can still contain references. Uninstalling preserves the data folder.

To clear local data, first verify that you have separate backups of your audio, including any files in `Music`. Exit and uninstall Resona, then review and remove the data folder manually. Earlier versions may also have used `%LOCALAPPDATA%\Chengyin`. Check exported settings, cloud backups and Windows history separately.

[Backup and recovery](../SUPPORT.md#recover-a-library) · [Private reporting](../SECURITY.md)
