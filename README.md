# Industrialist

A top-down factory building game inspired by the Roblox Industrialist wiki. Mine, pipe, power and sell your way from a rusty coal extractor to a solar farm. Single-file HTML canvas game, no engine.

Community: https://discord.gg/gcqKTUpdKn

## Play

| Target | File | How |
| --- | --- | --- |
| Windows / any desktop browser | `pc/index.html` | Double-click it, or install the `.exe` from Releases |
| Android | `mobile/index.html` | Install `Industrialist.apk` from Releases |
| Phone browser | `mobile/index.html` | Open it in a browser, landscape works best |

Saves live in the browser or app local storage. Use Export / Import in the save menu to back up or move a world.

## PC controls

| Action | Key |
| --- | --- |
| Move camera | `W` `A` `S` `D`, or hold right mouse and drag |
| Zoom | `E` / `R` in, `Q` / `F` out, mouse wheel |
| Start placing a selected build item | `T` |
| Place | left click, or `T` |
| Rotate while placing | `Q` / `E` |
| Lay a line of pipes | hold left click and drag |
| Cancel | `Esc` |

`Q` and `E` zoom normally and rotate only while you are placing something. `R` and `F` always zoom.

## Mobile controls

Joystick to move, +/- buttons to zoom, tap the hammer to build, drag the ghost into place and press the tick. The rotate button turns the piece.

## Build the apps

GitHub Actions builds both on a pushed tag or from the Actions tab (Run workflow):

- `.github/workflows/windows.yml` builds an installer and a portable `.exe` with Electron.
- `.github/workflows/android.yml` builds a debug APK with Capacitor.

```sh
git tag v1.0.0 && git push origin v1.0.0
```

The files are attached to the GitHub release for that tag, and to the workflow run as artifacts.

Locally, with Node 20+:

```sh
npm install
npm start          # run the PC build in Electron
npm run dist:win   # Windows installer, run this on Windows
```

Android needs JDK 17 and the Android SDK: `npm run android:prepare`, then `npx cap open android`.

The APK is a debug build, which installs fine but is not a Play Store build. For that, add a signing keystore and run `assembleRelease`.

## Icons

`icons/icon-16.png` to `icons/icon-512.png` are the general sizes. `build/icon.ico` and `build/icon.png` are used by the Windows build, and `assets/icon-only.png` (1024, full bleed) is turned into the Android launcher icons by the workflow. For the browser tab add `<link rel="icon" href="../icons/icon-32.png">` to the HTML files.

## Layout

```
pc/index.html      keyboard and mouse build
mobile/index.html  touch build
electron/main.js   desktop window
icons/ build/ assets/  app icons
capacitor.config.json
.github/workflows/ windows.yml, android.yml
```

Both HTML files are the same game with different controls. The title font is loaded from Google Fonts and falls back to a system font when offline.
