# OSC Receiver

A desktop app for receiving and monitoring [OSC](https://opensoundcontrol.stanford.edu) (Open Sound Control) messages over UDP, for macOS and Windows.

![OSC Receiver on macOS](screenshot-mac.png)

## Features

- **Monitor list**: one row per OSC address showing the latest value, previous value, message count, last update time and sender.
- **Monitor tree**: the same data grouped by address path (`/mixer/ch1/fader` sits under `mixer` › `ch1`), with collapsible branches.
- **Log**: every message as it arrives, with auto-scroll.
- **Trail graph** for numeric values, so you can see faders, pan/tilt and colour values move.
- **Row flash** when a value changes, with an option to flash on every message.
- Decodes OSC 1.0/1.1 messages and nested bundles, including ints, floats, strings, blobs, timetags, booleans and MIDI.
- Filter by address, value or sender; separate senders; pause; copy rows; dark, light or system theme.
- Checks for updates once a day (or from **Check for Updates** at the bottom of the window).
- Choose the UDP port (default 9000). The app shows this computer's IP address so you know where to send.

## Updates

The app checks for a new version once a day, or when you click **Check for Updates** at the bottom of the window. A new version appears as a strip at the top; nothing interrupts you.

![Update strip in the Mac app](update-strip-mac.png)

_An example: the version number shown here isn't a real release._

## Downloads

See the [Releases](../../releases) page.

- **macOS** 14 or later. The app isn't notarised, so the first time, right-click it and choose Open.
- **Windows** 10 or later (64-bit). Single exe, nothing to install.
