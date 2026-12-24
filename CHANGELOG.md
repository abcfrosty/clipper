# Changelog

Clipper updates itself. Every time it starts it installs the latest release from this repo. While it's running it checks every 20 minutes and offers the update in the panel.

## 1.2.0

- Draw on screenshots: press **Draw** (or D) after selecting an area, pick one of 8 marker colors and circle whatever you want. Undo with the button or Ctrl+Z. The drawing is part of the picture when you copy or save it.

## 1.1.1

- Screenshots now play the same sound as your clips. You can turn it off in Settings → App → Screenshot sound.

## 1.1.0

- New: screenshots. Press **PrtSc**, the screen freezes, drag over the area you want, then copy it (Enter) or save it (Ctrl+S). Pick the name, folder and PNG or JPG right there.
- Screenshots of fullscreen games use the game's live picture, not the old desktop picture many screenshot tools return.
- A popup and a sound tell you when a screenshot is copied or saved. Change the sound in Settings → App.
- Change the key in Settings → Hotkeys, and the folder and format in Settings → Saving. You can also use the tray menu or `Clipper.exe --screenshot`.

## 1.0.9

- Fixed frozen clips in fullscreen games. The screen recording could get stuck on one picture and stay that way.
- Fullscreen games are now recorded straight from the game. Everything else still records your whole screen.
- Clipper keeps checking that the recording moves when your screen does, and repairs it within seconds if it doesn't.
- If a game blocks recording completely, the clip popup now says so.
- Fixed Clipper sometimes getting stuck while starting. Recording now starts even if its window is slow to load.

## 1.0.7

- Fixed: clips could come out black when a game was in exclusive fullscreen (1.0.6). Clipper still records your whole screen with Desktop Duplication (desktop, windows, borderless games), and now has a Game Capture layer underneath it that automatically fills in whenever an exclusive-fullscreen game is in front. Neither method touches your mouse cursor, so the cursor fix from 1.0.6 stays.

## 1.0.6

- Fixed: the mouse cursor disappearing in fullscreen games (Minecraft / Lunar Client and others) while Clipper was running. Clipper now records your screen with Desktop Duplication instead of Windows Graphics Capture, which interfered with games' cursors. It still records your whole screen - desktop and games alike - and falls back automatically on PCs where Desktop Duplication can't work.

## 1.0.5

- Updates never restart Clipper in the middle of a game any more. Clipper still updates itself when it starts; while it's running it checks every 20 minutes, and when a new version is out the panel shows **"Clipper X is ready - Restart now"**. One click updates and restarts in a few seconds.

## 1.0.4

- Fixed: Clipper could interfere with fullscreen games (e.g. the cursor disappearing in Minecraft / Lunar Client). The hidden panel was kept as an invisible "always on top" window, which games treat as covering them. It is now fully hidden when closed.
- When a fullscreen game is on your capture screen, the clip popup and the panel now appear on another screen, labelled with the screen the clip came from (e.g. "On Screen 1"). With only one screen, the popup is skipped during fullscreen so the game is never interrupted (the clip sound still plays).

## 1.0.3

- If a clip ever fails because OBS didn't write the file, Clipper now restarts the capture engine automatically so the next clip works.

## 1.0.2

- Fixed: the Identify screen numbers now disappear after a few seconds instead of staying up.

## 1.0.1

- Tray icon tooltip now shows the Clipper version.

## 1.0.0

First public release.

- Always-on instant replay of your whole monitor, using OBS Studio as a hidden engine.
- On-demand screen recording (**Alt+F6** to start/stop) with the same settings as clips.
- Hotkeys: **Alt+F8** saves a clip, **Alt+F6** records, **Alt+F7** opens the panel. All can be changed.
- Identify button: shows each screen's number and which one is being recorded.
- Panel opens instantly (kept ready in the background), over borderless games without minimizing them, and gives focus back to the game when closed.
- Over fullscreen games the panel opens without taking focus, so the game doesn't minimize.
- Live mic level meter (Settings → Audio) with too quiet / good / too loud guidance.
- Settings split into tabs: Video, Audio, Saving, Hotkeys, App.
- Clip lengths: 15s, 30s, 1m, 2m, 5m.
- Multiple audio tracks: full mix, separate desktop and mic, plus up to 3 app tracks.
- Mic is locked to your actual device and never follows Windows default changes. If another app switches or mutes it, it's restored automatically.
- Optional mic level lock and mic noise suppression.
- AV1 / HEVC / H.264 on the GPU with automatic fallback, and 5 quality steps.
- Custom save folder and naming scheme with tokens and subfolders.
- Popup on the captured monitor with a thumbnail, auto-hides, and has Copy / Play / Folder buttons.
- Panel with recent clips: inline player, trim, copy to clipboard, rename, delete to Recycle Bin.
- Accent themes (Blue, No color, Violet, Emerald, Crimson, Amber, Custom) and clip sounds (None, Click, Pop, Blip, Chime, Shutter).
- Auto clean-up by folder size or age.
- Starts with Windows, guardian process that relaunches it if it ever dies, self-installs to `%LOCALAPPDATA%\Programs\Clipper`, auto-updates from GitHub releases.
- `Clipper.exe --clip`, `--record`, `--panel` and `--identify` for scripts and Stream Deck.
