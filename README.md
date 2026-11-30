# OBS Linux Capture Card

An OBS Studio source for Linux that brings V4L2 video and USB audio from a capture card into a single source.

- 🎥 Capture video and audio together, with automatic audio matching by USB identity.
- 🎛️ Activate or deactivate both from the source toolbar or Properties.
- 🔄 Reopen capture automatically after a USB reconnect or when video frames stall.

**Source toolbar**

[![OBS source toolbar for Capture card, with a Deactivate button next to Filters](docs/screenshots/source-toolbar.png)](docs/screenshots/source-toolbar.png)

**Source Properties**

[![OBS capture card Properties showing video and audio selection, format settings, capture status, and recovery controls](docs/screenshots/source-properties.png)](docs/screenshots/source-properties.png)

## How to install

The installer targets Flatpak OBS Studio (`com.obsproject.Studio`) on Linux. Install `just`, OBS, and the Freedesktop SDK used by your OBS installation. If the SDK is missing, the build prints the command to install it.

From the project directory, run:

```sh
just install
```

This builds against your installed OBS, runs the tests, and installs the plugin for your user. Restart OBS after installation. To remove the plugin, run `just uninstall` and restart OBS again.

## How to use it

1. Release the card in any existing OBS sources to avoid device conflicts and duplicate audio.
2. In **Sources**, click **+** and add **Linux Capture Card (Audio + Video)**.
3. Select your card under **Video device (stable path)**. Leave **Audio device** on **Automatic** to match the card by USB identity. If no unique match is found, select the audio input manually. Choose **No audio** for video-only capture.
4. Select the source and click **Deactivate** to release the card. Click **Activate** to resume capture. If the toolbar button is missing, use **Properties**. Hiding the source keeps the card open.

## Troubleshooting

If video freezes after an HDMI signal change, open **Properties** and click **Restart capture** while the source is active. **Refresh devices and status** updates the device list and shows whether OBS has seen a new video frame timestamp in the past two seconds.

The plugin detects a stall after five seconds without a new frame timestamp and retries a stalled device at most once every ten seconds. It also reopens the saved device when it returns after a USB disconnect. A manually deactivated source stays off.

If capture still fails, collect diagnostics on the host before unplugging the card. Use the `/dev/v4l/by-id/` path shown in **Properties** in place of the example:

```sh
just diagnose /dev/v4l/by-id/usb-YOUR-CARD-video-index0 > capture-diagnostics.txt
```

The report collects USB and power-management information, device ownership, kernel events, and capture-related OBS logs. You can run it during capture. Review device identifiers and local paths before sharing the report.

For repeatable HDMI failures, try the same input or power change with OBS's **Video Capture Device (V4L2)** source. Keep USB connected, use the same format, resolution, and frame rate, and give each source exclusive access to the card during its test. Note the trigger and collect diagnostics right after a failure. If both sources fail, the card, USB connection, or driver may be involved. A V4L2 `ENODEV` error can occur even when the device path still exists, and a USB reconnect may restore capture.

## Development

Run `just build` to build the plugin and run the frame-health, lifecycle, and toolbar tests. After building, release the card in OBS and run the hardware smoke test:

```sh
just smoke /dev/v4l/by-id/usb-YOUR-CARD-video-index0
```

## Related projects

For other small OBS Studio plugins, including Live Reminder, see [OBS Linux Utils](https://github.com/acheronfail/obs-linux-utils).

## Licence

[AGPL-3.0-only](LICENSE).
