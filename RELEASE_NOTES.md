## Clip editor crash fix, and a safer Windows install

The headline fix: closing the clip editor could make OBS Auto Recorder quietly disappear a second or two later, with nothing in the log, so it stopped recording your games until you noticed and relaunched it. That's fixed. This release also locks down the Windows install folder, which moves where Windows keeps your settings and log.

### Fixed
- **The app no longer dies after you close the clip editor.** Closing the editor didn't fully shut down its video player, which left a background part of VLC running and reporting into code that had already been cleaned up. Fixed at the root, and reproduced and verified against real VLC. The editor also no longer leaks a few background threads every time you open a video.
- **The app no longer stops watching for games after a Windows hiccup.** A rare "Not enough memory resources" error while listing running programs used to stop game detection for good. Now it just tries again on the next check.
- **OBS refusing to start recording now recovers on its own.** OBS can get stuck rejecting every "start recording" request. When that happens the app now restarts OBS, as it already did when OBS stopped responding.
- **Precise trims far into a long recording keep all their audio tracks.** Cutting a clip deep into a long session with Track Routing, mono or sync fixes turned on could drop audio tracks or fail the export. Those trims are now also much faster (a cut an hour in went from ~100s to ~8s).
- **Clicking a Start/End marker on the clip editor's timeline no longer moves it.** A tiny hand movement during the click used to fling the marker across a zoomed-out timeline.
- **The clip editor no longer hangs if you press Play while a video is still loading.**

### New
- **"Markers only" filter in the clip editor:** narrows Recent Recordings to sessions with at least one saved marker.

### Windows: where your settings and log live now
For installs in `C:\Program Files`, settings, the log and other runtime files now live in **`%APPDATA%\OBSAutoRecorder`**. Earlier versions let every account on the PC change files in the install folder, so any local user could swap out the app or point it at a different program. The install folder is now admin-only again, and **Launch now** at the end of the installer no longer starts the app with admin rights.

When you update, your existing settings are copied over automatically the first time the app starts. Nothing to do. **Tray → Open Log File** opens the new log location. Portable copies outside Program Files keep their files next to the app, as before.

If the app ever does crash, it now also writes a crash report, `autostart_script_crash.log`, next to its log.

### Also in this release
- Security hardening on every OS: keyboard hooks never log keystrokes, and the config file (which holds your OBS WebSocket password) is readable only by your account.
- macOS: one-line install script and checksum-verified downloads. macOS builds in this release are ad hoc signed, so you may need to re-grant permissions after updating.

Covered by the full automated test suite (1,060+ tests). The clip editor fix was reproduced and verified against real VLC: the old shutdown crashed 3 out of 3 times, the new one survived repeated open/load/close cycles on a real 870 MB multi-track recording. The Windows upgrade was verified on a real install that had the old folder permissions: write access removed, settings carried over intact, and "Launch now" not elevated.
