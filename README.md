# DC-1 Sensor Rotation for KOReader

A lightweight [KOReader](https://github.com/koreader/koreader) plugin that adds accelerometer-based automatic screen rotation on Android.

Developed for the Daylight DC-1, the plugin allows KOReader to follow the physical orientation of the device without relying on Android's system-managed auto-rotation. Instead, it uses KOReader's native rotation mechanism so that the application can handle screen resizing and document layout normally.

## Features

- Automatic four-way rotation: portrait, landscape, reverse portrait, and reverse landscape.
- Works in both the file browser and the reading interface.
- Filters unstable, diagonal, and near-flat positions to reduce accidental rotation.
- Re-evaluates orientation when switching between the file browser and a book.
- Uses Android's native accelerometer event queue and suspends sensor monitoring when KOReader is paused.
- Requires no APK modifications, application rebuilds, or core file replacements.

## Compatibility

Tested on:

- Daylight DC-1
- solOS 1.3.3 beta
- KOReader 2026.07.2

The plugin is designed for Android devices with an accelerometer and a native portrait orientation. It may also work on other Android devices, but other hardware and KOReader versions have not been tested. Non-Android platforms are not supported.

## Installation

1. Download or clone this repository.
2. Completely exit KOReader.
3. Remove or disable any other automatic rotation plugins or rotation patches to avoid conflicts.
4. Copy the entire `dc1rotation.koplugin` folder into your KOReader `plugins` directory.

   The resulting directory structure should look like this:

   ```text
   koreader/
   └── plugins/
       └── dc1rotation.koplugin/
           ├── _meta.lua
           └── main.lua
   ```

5. Restart KOReader while holding the device upright in portrait orientation.

Automatic rotation is enabled when the plugin loads. No additional configuration is required.

## Automatic Column Switching

This plugin works independently of the companion DC-1 Auto Columns plugin (`dc1columns.koplugin`). When both are installed, KOReader automatically switches between single-column portrait and two-column landscape reading layouts as the device rotates.

The column switching plugin is optional.

## How It Works

Unlike approaches that force Android's system-wide sensor rotation mode, this plugin reads accelerometer data directly through the Android NDK using LuaJIT's foreign function interface.

The plugin registers a sensor event queue with KOReader's existing Android event loop, requests accelerometer samples at approximately 5 Hz, and requires three consecutive stable orientation readings before requesting rotation. It then dispatches KOReader's native `SetRotationMode` event, allowing the existing screen rotation and layout handlers to perform the transition.

This approach preserves KOReader's normal rendering path and is intended to avoid the clipping and misaligned content that can result from forcing Android to rotate the application window directly.

## Limitations and Troubleshooting

- The plugin does not currently honor Android's system-wide rotation lock.
- KOReader's manual rotation controls remain available, but subsequent sensor-driven orientation changes may override a manual selection.
- If the two landscape orientations are reversed on your device, exit KOReader, open `main.lua`, and change the following setting:

  ```lua
  local SWAP_LANDSCAPE = true
  ```

  Save the file and restart KOReader.

- If rotation is not working, confirm that the plugin is enabled, that no other rotation patches are active, and that your device has an accelerometer. Relevant diagnostic messages can be found in KOReader's logs by searching for `DC1 rotation`.

## Uninstallation

Exit KOReader, remove the `dc1rotation.koplugin` folder, and restart KOReader. This restores KOReader's normal rotation behavior. The companion Auto Columns plugin can remain installed and will continue to respond to manual rotation.

## Feedback

Bug reports and compatibility reports are welcome. Please include your device model, operating system, KOReader version, and a description of the behavior. Relevant log messages are especially helpful when reporting rotation or initialization issues.
