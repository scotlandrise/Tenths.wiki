# FAQ

**The Grab window says the game is not running.**
Check that the right game is selected at the top of the Grab window, then start it and go on track: telemetry is available only while driving.

**Project Motor Racing: the Grab window keeps waiting for data.**
Enable the UDP telemetry in the game options, with the same port as Tenths (default `7576`). If the game sends to `localhost` or to this PC's address instead of the multicast group, set `"PmrMulticast": false` in `grab.json` (with Tenths closed). See [[Settings Files]].

**Compare is greyed out.**
Choose one lap in *Reference* and one in *Mine* first.

**The Zones list is empty.**
It fills after **Compare**.

**Where are my settings?**
In `%LOCALAPPDATA%\EvoTelemetry`. See [[Settings Files]].

**The window opens off-screen.**
It shouldn't: if the saved position is not on any monitor, the window is centered. Otherwise delete the `Window` section in `graphs.json`.

**The satellite background doesn't appear.**
Only georeferenced tracks have it (currently Road Atlanta), the **Aerial** option must be on, and the first time an internet connection is needed to download the image.

**Where do I report a bug?**
In [Issues](../issues), with the `.json.gz` file of the laps if possible.
