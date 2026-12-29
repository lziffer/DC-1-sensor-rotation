# DC-1-sensor-rotation
Follow android system rotation in KOReader Android on the DC-1

Experimental KOReader 2026.07.2 plugin for Daylight DC-1, solOS 1.3.3 beta.

1. Fully exit KOReader.
2. Move followrotation.koplugin out of koreader/plugins. Remove/disable any
   earlier rotation patches in koreader/patches. Do not run them together.
3. Copy the dc1rotation.koplugin directory into koreader/plugins.
4. Launch holding the device upright in portrait. Test file browser rotation,
   then EPUB rotation, then cold start in landscape.
5. For removal: exit KOReader and move dc1rotation.koplugin out of plugins.

Like KOReader manual orientation, this tells the Android launcher to request
a fixed orientation. It does not enable Android FULL_USER/FULL_SENSOR.
This experimental plugin uses an Android NDK accelerometer queue and hooks
the Android input path to inject the normal SetRotationMode event.
It is intended for a naturally portrait device. If the two landscape modes
are reversed, exit KOReader, change SWAP_LANDSCAPE to true in main.lua and
restart. It does not honor Android's global rotation lock, and automatic
two-column profiles are not implemented here.
The code has been tested on the actual Daylight DC-1.
For errors, search crash.log for "DC1 rotation".
