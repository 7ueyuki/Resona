# Resona v0.4.13 user guide

[简体中文](USER-GUIDE.md)

## First use

Select a language during installation. Open **Settings → General → Language** to change it during playback or follow Windows. English is the fallback. The supported languages are English, 简体中文, 繁體中文, 日本語, 한국어, Deutsch, Français, Español, Português (Brasil) and Русский.

## Library

Choose **Add files** or **Add folder**, or drag files into the window. Resona plays files from their original locations. Keep the drive connected. Use the track menu to relink a moved file, manage favorites, edit library metadata or change covers. Removing an entry leaves the file on disk. You can undo removal during the same session.

Before upgrading, exit from the tray and back up both your music and `%LOCALAPPDATA%\Resona`. Old managed entries switch to available original paths where possible. The upgrade keeps the old copies. Check the path in Audio details before cleaning up old files.

## Playback

Select a track and drag the timeline to seek. Click the format row to inspect the signal path. Shared mode allows other apps to use the output. Exclusive mode reserves the device during playback.

**Lower the volume on your amplifier or DAC first.** Direct output bypasses software volume, mute and audio effects. Enable **Settings → Audio → Direct output · Bit-perfect** for compatible 16, 24 or 32-bit mono or stereo FLAC and integer PCM WAV. A wider integer container may be zero-padded. If the driver cannot accept the original sample rate and precision, playback stops. Disable direct output to use EQ, ReplayGain or spatial effects.

## Controls

Use F11 for immersive view and the top bar for the mini player. General settings include the tray icon and global shortcuts. Right-click the tray icon to quit. See [Support](SUPPORT.en.md) for recovery steps.
