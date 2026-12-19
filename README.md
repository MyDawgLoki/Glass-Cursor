<h1 align="center">Glass Cursor</h1>

<p align="center">
  A Windows mouse-pointer replacement that turns the pointer into a round magnifying lens,
  with a crosshair mode and a hold-right-click zoom, all driven from the system tray and your own keybinds.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-7c5cff">
  <img alt=".NET" src="https://img.shields.io/badge/.NET-8-512bd4">
  <img alt="UI" src="https://img.shields.io/badge/UI-Windows%20Forms-0a66c2">
</p>

---

## What it is

Glass Cursor replaces the Windows mouse pointer with a small round magnifying lens, called the **Cursor**. The Cursor can follow your mouse (**Free Roam**) or stay in the centre of the screen as a crosshair (**Static Center**).

It also has a **Right Click To Zoom** feature: hold the right mouse button to open a zoom window. The zoom window can either follow your mouse cursor (**Follow Mouse Cursor**) or stay fixed at the centre of the screen (**Static Center**), for example to help aim a sniper scope.

Every mode has its own keybind, and you can pick the colours of the lens's outer ring and centre dot. Glass Cursor lives in the system tray and restores the normal Windows pointer whenever it exits, crashes, or is closed.

## How it works

- **The lens is the Windows magnifier.** Each lens is a round Windows Magnification API window with a glass rim drawn on a per-pixel-alpha window above it. Both are click-through, and both are excluded from the magnifier's own capture, so the lens never magnifies itself.
- **The pointer is hidden, not replaced.** While the Cursor is on in Free Roam (and while a zoom window is showing), Glass Cursor swaps the system cursors for blank ones and puts the real ones back afterwards. On start-up it always restores the real pointer first, in case an earlier copy crashed or was killed.
- **One copy at a time.** A named mutex stops a second copy from starting. `GlassCursor.exe --restore` brings the normal pointer back and tells a running copy to take its lens down.
- **Settings are a plain JSON file.** `settings.json` sits next to `GlassCursor.exe`. Changes in the settings window apply and save straight away. There are no accounts, no network use and no registry writes.

## Features

### Cursor
- **Free Roam:** the Cursor follows your mouse like a normal pointer (default keybind `Ctrl + Alt + F`).
- **Static Center:** the Cursor stays in the centre of the screen as a weapon crosshair. The normal Windows pointer stays visible, so you can always find your mouse (`Ctrl + Alt + C`).
- **Cursor On/Off:** turns the Cursor on or off in whichever mode you last picked (`Ctrl + Alt + X`).
- **Centre on the active window instead of the screen:** for games played in a window, Static Center (and the static zoom) use the centre of the active window instead of the screen.
- Cursor size from 20 to 200 px (default 44 px) and magnification from 1.5x to 8x (default 2.0x).
- Optional hiding of the Windows pointer while the lens is on in Free Roam.

### Right Click To Zoom
- **Follow Mouse Cursor:** the zoom window is centred on your mouse cursor and follows it, with a small dot marking where clicks land (`Ctrl + Alt + V`).
- **Static Center:** the zoom window stays fixed at the centre of the screen, where a game's crosshair is (`Ctrl + Alt + S`).
- **Right Click To Zoom On/Off:** turns the feature on or off in whichever mode you last picked (`Ctrl + Alt + Z`).
- **Hold right-click for:** how long the right button must be held before the zoom appears, from instant to 2 seconds (default 0.30 s).
- Separate zoom window size (100 to 1220 px) and magnification (1.5x to 8x) for each mode.
- **Crisp pixels** (on by default) turns off Windows' pixel smoothing so each magnified pixel is a sharp block, and **Clarity boost (contrast)** raises contrast in the static zoom window from off to +60%.
- The right-click still reaches the app or game underneath, so aiming down sights works as normal.

### Look
- Colour wheels for the **outer ring colour** and the **centre dot colour**, each with a brightness slider, a hex readout and a Reset button.
- **Center dot size** from 1 to 21 px. 3 px is the small plus shape, and larger sizes are a round dot.

### Keybinds
- Each of the six toggles has its own keybind. A keybind needs Ctrl, Alt or Shift with another key, or can be F1 to F24 on its own. Backspace clears a keybind and Esc cancels.
- While a keybind box is listening, all of Glass Cursor's hotkeys are paused.
- A combination can only do one thing: giving it to a toggle takes it off any other toggle. If another app already uses it, **In use by another app** is shown next to the box.

### Tray menu
Right-click the tray icon for: **Cursor on**, **Free Roam**, **Static Center**, **Lens size**, **Zoom**, **Hide the Windows pointer while the lens is on**, **Right Click To Zoom on**, **Settings...**, **Shortcuts...** and **Exit**. Left-click the tray icon to turn the Cursor on or off. The tray tooltip shows the current mode, magnification and size.

## Shortcuts

| Hotkey | What it does |
|---|---|
| `Ctrl + Alt + F` | Free Roam on/off (changeable) |
| `Ctrl + Alt + C` | Static Center on/off (changeable) |
| `Ctrl + Alt + X` | Cursor on/off (changeable) |
| `Ctrl + Alt + V` | Follow Mouse Cursor zoom on/off (changeable) |
| `Ctrl + Alt + S` | Static Center zoom on/off (changeable) |
| `Ctrl + Alt + Z` | Right Click To Zoom on/off (changeable) |
| `Ctrl + Alt + R` | Turns the Cursor off and brings the normal pointer back (fixed) |
| `Ctrl + Alt + =` / `Ctrl + Alt + -` | Zoom the Cursor in / out, in 0.2x steps (numpad + / - work too, fixed) |
| `Ctrl + Alt + ]` / `Ctrl + Alt + [` | Bigger / smaller lens (fixed) |
| `Ctrl + Alt` + mouse wheel | Adjusts the Cursor magnification |
| Mouse wheel while zooming | Adjusts the zoom window's magnification |
| Hold right mouse button | Shows the zoom window while Right Click To Zoom is on |

## Requirements

- Windows 10 or Windows 11 (x64).
- To build from source: the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0). The published build is self-contained, so it needs no separate .NET install.

## Build from source

```powershell
git clone https://github.com/MyDawgLoki/Glass-Cursor.git
cd Glass-Cursor
dotnet build -c Release
```

For a single self-contained executable:

```powershell
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o publish
```

The result is `publish\GlassCursor.exe`. Start it to run Glass Cursor in the system tray.

## How to use

1. Start `GlassCursor.exe`. Look for its icon in the system tray, near the clock (click the **^** arrow if it is hidden).
2. Right-click the tray icon and choose **Settings...** to pick modes, keybinds, sizes, magnification and colours.
3. If the pointer ever stays invisible, press `Ctrl + Alt + R` or run `GlassCursor.exe --restore`.
4. Use borderless or windowed mode in games: the Cursor and zoom window can't appear over exclusive fullscreen.

## Project layout

| Path | Contents |
| --- | --- |
| `Program.cs` | The whole app: settings, tray app, lens windows, pointer hiding, hotkeys, settings window, colour wheels and the built-in self-test |
| `GlassCursor.csproj` | .NET 8 Windows Forms project (WinExe, PerMonitorV2 DPI) |

## Notes

- `GlassCursor.exe --selftest [log path]` creates the three lens windows, checks magnified frames, compares smoothed and crisp zoom, and writes a log plus pictures of the lens and the settings window next to the log path.
- Settings are stored in `settings.json` next to the executable. Delete that file to go back to the defaults.

## Contributing

Glass Cursor is open source, and you are welcome to fork it and create your own branches. Only the maintainer can commit to this repository directly. If you want a change included, open a pull request from your fork; nothing is merged without the maintainer's approval.
