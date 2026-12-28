[Resona](../README.md) / Audio

# Choose an audio path

Select a device in the bottom bar. During playback, click the track's format line to compare the file, processing steps and output. The device is idle when playback is paused.

| Mode | Use it when | What happens |
| --- | --- | --- |
| Shared WASAPI | You want to hear other apps too | Windows mixes audio using the device's shared format. |
| Exclusive WASAPI | You want Resona to control one device while playing | Resona negotiates a supported format and can resample. Volume and effects remain available. Pausing releases the device. |
| Direct output | You want the original integer samples sent to a compatible device | Resona requests exclusive access and bypasses processing. If the format cannot be preserved, playback stops. |

**Settings → Output → Exclusive WASAPI** controls ordinary exclusive access. A 24-bit label beside the artwork describes the file. Check the output section during playback to see the format submitted to WASAPI.

## Set up direct output

> [!WARNING]
> Turn down your DAC, amplifier or headphones first. Direct output bypasses Resona's volume, mute, EQ, ReplayGain, peak protection, spatial effects, resampling and real-time audio monitoring. Use the hardware volume control.

1. Select the intended output device.
2. Open **Settings → Audio → Direct output · Bit-perfect** and confirm.
3. Play a compatible file. Check the signal path while audio is playing. A waiting status means that the device has yet to accept the format.
4. To use software volume or EQ again, disable direct output. Resona restores your earlier shared or exclusive preference.

Direct output supports **16-, 24- and 32-bit integer PCM WAV** and **mono or stereo FLAC** at those depths. The FLAC stream must declare its total sample count. Resona decodes FLAC to integer PCM using libFLAC. A wider output container can carry the samples with zero padding in the low bits.

The endpoint must accept the original sample rate, channel count and sufficient integer precision. A driver that accepts only a lower rate or fewer valid bits will cause direct playback to stop. The signal path reports the format handed to Windows. Processing inside the driver or DAC is outside Resona's view.

Direct output is specific to the current device and session. Changing or losing the device disarms it. After a restart, enable it again if needed. When opening new files externally in direct mode, check the hardware volume and start playback manually.

## Adjust sound

Use shared or ordinary exclusive mode for processing.

- **EQ** · Select a device, then open **Settings → Audio**. Lower the preamp before boosting bands. The available filters are peak, low shelf, high shelf, high pass and low pass. Resona saves EQ per device and can exchange JSON profiles or import supported Equalizer APO text filters.
- **ReplayGain** · Track mode reads track gain tags. Album mode prefers album gain and falls back to track gain. Files without applicable tags keep their original gain.
- **Peak protection** · Helps limit high peaks after processing. Leave headroom for later format conversion.
- **Headphones** · In **Settings → Output**, try a small amount of crossfeed on stereo audio, then add early reflections if desired. Compare at similar listening levels.

## Gapless playback

Enable **Gapless playback for matching formats** in **Settings → Audio** and turn off shuffle. The next track must be ready with a matching decoded format and compatible gain. This feature preserves silence already present in a recording.

[Fix output problems](../SUPPORT.md) · [Player guide](player.md)
