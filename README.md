# Fisch External

A Windows desktop GUI for Fisch screen-based fishing automation.

## Included
- External screen capture and normal mouse/keyboard input; no Roblox memory reading, DLL injection, process modification, or game-file changes.
- Automatic casting and live reel-bar/fish-marker tracking.
- Optional automatic recasting and configurable hotkey.
- Rod catalogue with search, filters, stats, and source metadata.
- Session timer and completed fishing-cycle counter.
- Optional Discord webhook notification after a completed reel cycle.
- Live status display and configurable cast point/timing.
- Windows executable build via `build.bat` or GitHub Actions.

## Important limitations
- The cycle counter counts completed reel interactions, not verified fish identities or inventory changes.
- Fisch server events, weather, inventory, and coin totals are not read from private game state. The app does not claim to know them unless you provide an authorized data source.
- Screen detection depends on game layout, resolution, display scaling, and future Fisch UI changes.
- The macro must keep Roblox in the foreground. It does not attempt to bypass AFK controls or anti-cheat systems.
- Third-party automation may carry account or game-rule risk. Check current Roblox and Fisch rules before use.

## Run from source
1. Install Python 3.11 or newer on Windows.
2. Run `python -m pip install -r requirements.txt`.
3. Run `python main.py`.

## Build
Run `build.bat`, or use the GitHub Actions workflow to build a Windows executable.

## First-time setup
1. Open Fisch and keep Roblox visible.
2. Set a fixed cast point over water in Settings.
3. Configure your rod and timing options.
4. Optionally add a Discord webhook URL for completed-cycle notifications.
5. Start from the GUI or press the configured hotkey (F12 by default).

The project is independent and is not affiliated with Roblox or Fisch.
