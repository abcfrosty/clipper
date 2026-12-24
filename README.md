<p align="center"><img src="assets/icon.png" width="88" alt=""></p>

<h1 align="center">Clipper</h1>

Always-on instant replay and screen recorder for Windows. Press a key, and the last moments of your screen and audio are saved as a clip, or start a full recording whenever you want. Works on top of any game or app.

**[Download Clipper.exe (latest)](https://github.com/abcfrosty/clipper/releases/latest/download/Clipper.exe)**

This repo only hosts the releases. Clipper checks it every time it starts and installs updates by itself. While running it checks every 20 minutes and offers the update in the panel.

---

## Install

1. Download `Clipper.exe` from the link above and run it.
2. Clipper installs itself to `%LOCALAPPDATA%\Programs\Clipper`, starts with Windows, and keeps itself running.
3. Done. It records in the background from then on.

**Needs [OBS Studio](https://obsproject.com/)** (free). Clipper uses it as a hidden capture engine. If OBS isn't installed, Clipper shows an **Install OBS** button.

Windows may show a SmartScreen warning the first time because the exe isn't code-signed. Click **More info → Run anyway**.

## Hotkeys

| Action | Default | |
|---|---|---|
| Save clip | **Alt + F8** | Saves the last N seconds (default 30s) |
| Start / stop recording | **Alt + F6** | Records until you press it again, with the same quality and audio settings |
| Screenshot | **PrtSc** | Freezes the screen. Drag over an area, then copy or save it |
| Open / close the panel | **Alt + F7** | The panel pops up in the bottom-right corner |

All of them can be changed in **Settings → Hotkeys**. Click the box and press your new combo. If another app already owns a combo, Clipper tells you right there.

You can also trigger Clipper from scripts, Stream Deck, or macros:

```
Clipper.exe --clip       save a clip
Clipper.exe --record     start / stop recording
Clipper.exe --screenshot take a screenshot
Clipper.exe --panel      open / close the panel
Clipper.exe --identify   show each screen's number
```

## How it works

- Clipper runs OBS Studio hidden, with its own `Clipper` profile and scene, and keeps OBS's replay buffer running at all times.
- When you press the hotkey, the buffer is saved, renamed with your naming scheme, and moved into your clips folder. A small popup then shows on the monitor being recorded, with a thumbnail so you can see exactly what was captured.
- A watchdog checks the engine every few seconds. If OBS crashes, gets closed, or someone changes its settings, Clipper restores everything automatically.
- If Clipper itself is ever closed or crashes, a tiny guardian process relaunches it within seconds. **Quit** in the tray or panel turns it off until your next sign-in.
- Recording runs alongside the replay buffer, so you can still save clips while recording. Settings changes made during a recording apply once it stops, so a recording is never cut short. Quitting saves the recording first.

> Clipper takes over OBS. If you also use OBS for streaming, Clipper waits while you're live and takes over again once you stop.

## Features

**Capture**
- Records your whole monitor (primary by default, or pick one). If the chosen monitor is unplugged, it falls back to the primary instead of failing.
- **Identify** shows a big number on every screen and highlights the one being recorded, so you always pick the right monitor.
- 30 / 60 / 120 / 144 fps, native resolution or downscaled to 1440p / 1080p / 720p.
- Clip length: 15s, 30s, 1m, 2m, or 5m, with one click in the panel.

**Recording**
- Start/stop on demand with the hotkey, the panel's Record button, or the tray. A live timer shows in the panel.
- Same encoder, quality, audio tracks, folder and naming as clips.

**Screenshots**
- Freezes all your screens, then lets you drag, move and resize the area.
- **Enter** copies, **Ctrl + S** saves, **Esc** goes back. Enter with nothing selected takes the whole screen.
- **Draw** (or **D**) turns on a marker with 8 colors for circling things. **Ctrl + Z** undoes.
- Pick the name, folder and PNG or JPG when saving. The folder and format are remembered.
- In fullscreen games it uses the game's live picture.

**Audio: multiple tracks**
- Track 1 is always the full mix (desktop audio + mic).
- Optional separate tracks for desktop audio and mic, for editing later.
- Up to 3 app tracks: give Discord, Spotify, or a game its own track.
- **Mic check:** a live level meter in Settings → Audio tells you if you're too quiet, good, or too loud.
- **Your mic never changes.** Clipper locks to your actual microphone, not "whatever Windows' default is right now". If another app switches or mutes it, Clipper puts it back within seconds.
- **Lock mic level** (optional): stops Discord auto-gain, games, etc. from changing your mic volume.
- Optional noise suppression on the mic.

**Small files, good quality**
- Uses your GPU encoder (NVIDIA or AMD), with automatic fallback to the CPU if needed.
- AV1 (smallest), HEVC, or H.264 (plays everywhere).
- Constant-quality encoding. Quiet scenes cost almost nothing, and only real motion uses space: a 1-minute desktop clip is about 2 MB.
- 5 quality steps, from Smallest to Best.

**Saving**
- Choose any folder.
- Naming scheme with tokens. Use `/` to make subfolders:
  `{app}` `{date}` `{time}` `{year}` `{month}` `{day}` `{hour}` `{min}` `{sec}` `{monitor}` `{len}` `{n}`
  Default: `{app}/{app} {date} {time}` → `Valorant/Valorant 2026-12-19 21-04-11.mp4`
- `{app}` is the game or app you were in (Minecraft, Valorant, Chrome, …).
- MP4 or MKV.
- Optional auto clean-up: keep the folder under a size limit and/or delete clips older than N days. Clips go to the Recycle Bin, never deleted outright.

**Panel**
- Opens instantly in the bottom-right corner over whatever you're doing, with no taskbar button and no window animation. Closing it hands focus back to your game.
- Settings are split into tabs: Video, Audio, Saving, Hotkeys, App.
- Your recent clips with thumbnails: play inline, trim, copy (then paste straight into Discord), show in folder, rename, delete.
- Accent colors: Blue, No color, Violet, Emerald, Crimson, Amber, or any custom color. The UI always stays black.
- Clip sound: None, Click, Pop, Blip, Chime, or Shutter. Screenshots use the same sound, or none.
- Popup on or off, and how long it stays.

## Troubleshooting

| Problem | Fix |
|---|---|
| "OBS Studio is not installed" | Click **Install OBS** in the panel, or get it from obsproject.com. |
| Hotkey does nothing | Another app may own it. Settings → Hotkeys shows a warning if so. Pick another combo. |
| Using the panel over a fullscreen game | When a fullscreen game is in front, the panel opens on top **without taking focus**, so the game doesn't minimize. Press **Esc** in the game to free your mouse, then click the panel as normal. Typing in a text box (rename, file naming) has to take focus, which some exclusive-fullscreen games react to by minimizing. For the smoothest experience use **Borderless fullscreen** (Minecraft clients: *Borderless Fullscreen* option): the panel opens over the game, your mouse is freed, and closing it puts you straight back in. |
| Popup doesn't show over a game | Some games in *exclusive* fullscreen draw over everything. Use borderless fullscreen. Clips are still saved either way, and you'll hear the clip sound if one is on. |
| Clip is black | Rare with multiple GPUs. Settings → Engine → **Restart**. |
| Trim button is greyed out | Trimming uses ffmpeg. Install it (for example `winget install ffmpeg`) and reopen the panel. |
| Something seems stuck | Tray icon → **Restart capture engine**. Logs: `%LOCALAPPDATA%\Clipper\clipper.log` |

## Uninstall

Settings → Engine → **Uninstall**. This removes autostart, the keep-alive task, and the app. Your clips are kept.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
