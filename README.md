## Added

- **Multi-source lyric engine**: NetEase Cloud Music (lv=-1 also returns UGC / version-specific lyrics; lv=1 silently returned nothing for some tracks), QQ Music (QRC word-timed decryption via a form POST), Kugou and LRCLIB, with a host-side GET/POST proxy (`lyricfetch:`) for APIs without CORS.
- **Strict identity matching** (TaskbarLyrics LyricMatcher port): 0-100 scoring, version-conflict rejection (live/remix/acoustic/现场/演唱会...), Jaro-Winkler fuzzy fallback with an 80-point admission cap, cross-script cap 94, segmented variant search.
- **SongId direct lookup** from SMTC genres: when a song id is present it is used EXCLUSIVELY, so a 吉他版 (guitar version) never picks up the original's lyrics (first lines 23s vs 0.77s apart).
- **Native settings panel** (`CosmoSettingsZufy.dll`) and **desktop icon opacity** (`CosmoIconAlpha.dll`), copied to the output by csproj.
- **SCM autostart service** `CosmoPlayerStart` (WTSQueryUserToken wait-for-login), with a registry Run + /high fallback and clear error feedback.
- **Explorer-restart recovery**: `RecoverDesktopAsync` rebuilds the WebView2 host and re-injects icon opacity (the 1.4.x path just closes on an Explorer restart).
- **16 extra settings keys** over upstream: 13 lyric options + 3 corner-gear options (full list below).
- **Custom 128x128 `icon.ico`** replaces the 1.4.1 program icon.
- **The settings panel can be dragged by holding down on its title bar.**
- **The "hide when nothing is playing" control now lives in the bottom-right gear menu**, and the gear's size and position are adjustable from the settings menu.
-<img width="604" height="801" alt="image" src="https://github.com/user-attachments/assets/4f55cba0-2b13-4ccf-a9c0-838d4e5601da" />

## How the wallpaper and icon layers work (and what we took from Wallpaper Engine)

No Wallpaper Engine source code is used (WE is closed-source); `DesktopLayer.cs` and the icon-layer
helpers are written from scratch, and `CosmoIconAlpha.dll` is a component of this project. What we
reproduce is WE's public behaviour, as noted in the source comments:

- **Wallpaper layer.** `FindWindow("Progman")` -> `SendMessageTimeout(progman, 0x052C, 0x0D, 0x01, ...)`
  asks Explorer for a dedicated empty `WorkerW` ("same message and parameters Wallpaper Engine
  sends"). Progman answers before the window is mapped, so we poll 25 x 30 ms for a visible
  DefView-free WorkerW with a non-empty client rect (both the Windows 11 tree and the older
  Explorer tree are handled). The window becomes `WS_CHILD | WS_VISIBLE`,
  `WS_EX_TOOLWINDOW | WS_EX_NOACTIVATE`, is `SetParent`-ed into that WorkerW, and is sized to the
  whole virtual screen.

      Progman
       +- SHELLDLL_DefView  (WS_EX_LAYERED, icon alpha lives here)
       |    +- SysListView32
       +- WorkerW           (empty, spawned by 0x052C)  <-- our window lives here

- **Icon layer.** Alpha is applied to the *sibling* `SHELLDLL_DefView` (`SetIconAlpha` in
  `CosmoIconAlpha.dll`). DefView composites its whole subtree, so icons fade while the WorkerW
  branch - not in that subtree - keeps rendering at full strength. Parenting into DefView would
  fade wallpaper and icons together; that is the bug we came from. No process injection into
  Explorer is used.

- **Stateless re-apply ("same as WE's per-tick refresh")**&#8203;. `TickIconAlpha` runs on a 500 ms pump:
  a new DefView after an Explorer restart picks the layered style back up with no extra plumbing.
  `ApplyIconOpacityWhenReadyAsync` waits for `SysListView32` to exist at startup / after recovery.

- **Explorer restart recovery.** WE treats the render surface as disposable; we do the same:
  `DesktopLayer.Reset()` clears the host, `RecoverDesktopAsync()` rebuilds the WebView2 host and
  `ReinjectIconOpacityAsync()` re-applies the alpha. `Fit()` deliberately does not re-parent,
  because a dead WorkerW also means a dead WebView2 controller.


## Changed

- **Cover art**: the SMTC thumbnail is now authoritative; online cover lookup was removed because it could overwrite the correct art with another track's.
- **`effectiveDuration`** falls back: timeline -> lyric end -> catalog duration.
- **`character.js`** carries both the 1.4.0 `textureGrad` fix and the 1.4.3 left-edge fade; `character.webp` is the re-rendered asset.
- **Desktop attach, display selection and per-display pause rules** use the span lineage — functionally equivalent to 1.4.0, plus recovery. EN/ES/ZH tray menu retained.
- **Second settings entry**: the tray menu's "Settings..." opens the native Zufy panel; `OpenDebugSettings()` falls back to the web panel if the DLL is missing. Both panels coexist.
- **csproj** points at `..\icon.ico`; upstream `src/app.ico` remains but is unreferenced. `<Version>` is still **1.3.0** (span lineage) — please bump to 1.4.4+ when merging.

## Fixed

- Infinite loop in the Jaro matcher (out-of-bounds guard).
- Lyric-clearing / hover deadlock.
- The 1.4.0 "lyrics cleared -> script error" case (`nextText()` has `if (!lines) return ''`).
- Character no longer forces a dark background (the 2 `app.js` lines from 1.4.0 are removed here too).

## Removed

- `SelfUpdate.cs` and the update-check UI: no release lookups (by request). See *For maintainers* below if you want it back.
- `updatecheck` / `updatemode` settings, the "Update to x" button and the gear red-dot triggers (both CSS rules are kept).
- Water-cooler support (`CosmoWaterBlock.dll`): specific to one cooler model.
- `project.json` (already absent in this lineage).

---

## Settings panel (full feature list)

Compared with upstream's `settings.js` we have 16 extra keys (13 lyric + 3 corner-gear); the only key upstream has and we do not is `updatemode`. The web panel has 7 tabs, 4 with subpages; it can be dragged by its title bar.

- **Background** (Style / Colors / Effects / Image): 6 animated styles (silk, aurora, bloom, waves, nebula, gradient), motion intensity + speed, pattern size + angle, mouse interaction; 10 palettes (album, midnight, sunset, ocean, forest, neon, mono, rose, sand, ice, custom hue), hue, light/dark mood, idle theme, fixed accent + accent color; brightness, saturation, contrast, vignette, film grain, floating particles (amount/speed), render quality; custom background image via a native file dialog (`bgimage`) with dim + blur.
- **Character**: show character, wind, nod to the beat, beat light, blinking, headphone equalizer.
- **Player**: size, X/Y, card/compact shape, vinyl disc, progress bar, glass blur/opacity, hide when idle / when paused.
- **Analyzer**: spectrum on card, 4 styles (bars/mirror/wave/dots), analyzer panel, panel layout, audio reactivity, auto gain.
- **Lyrics** (Style / Colors / Font): karaoke word-timing, multi-line display + line count, line gap, X/Y position, timing offset, **bilingual/translation line**, custom sung/unsung colors and hues, font family, size, weight, stroke. The 13 keys `lyricsmore`, `lyricslines`, `lyricsgap`, `lyricsx`, `lyricsbilingual`, `lyricscustom`, `lyricssung`, `lyricunsung`, `lyrichuesung`, `lyrichueunsung`, `lyricsfont`, `lyricsweight`, `lyricsstroke` do not exist upstream.
- **Clock**: show, 24-hour, date, size, X/Y, font, glass box.
- **General**: language (auto/en/ko/zh), online track info, HD cover, FPS limit, UI scale, **corner gear size/X/Y**, project links. The idle-hiding control is reached from the bottom-right gear.
- **Host commands used by the panel**: `bgimage` (file dialog), `span:` (which displays the wallpaper covers), `hit:` (click-through control rects), `lyricfetch:` (GET/POST lyric API proxy), `pickimage`.
- **Native Zufy panel**: desktop icon opacity, autostart toggle (Run key + /high, or SCM service), per-display x 3-scenario playback rules (full-screen browsers/video, full-screen games, maximized windows -> Keep running / Pause / Pause all / Stop all), install/uninstall the autostart service, and Exit.
- <img width="503" height="667" alt="image" src="https://github.com/user-attachments/assets/8eece625-4adb-4b28-8f42-9b3d6f3d3238" />
## The corner gear (bottom-right)

`#gearBtn` opens the tabbed web settings panel. `cornergearsize` (50-200%, default 200) and `cornergearx` / `cornergeary` (0-100%) control its size and position under General; bridge.js registers it as a clickable control. In 1.4.2's *Notify* mode a new release adds a red dot (`.gear-btn.has-update::after`) and an "Update to x" header button (`.st-update`). We kept both CSS rules but removed every JS trigger, so the gear never shows a dot; restoring the update machinery below brings both back with no CSS work.


- <img width="436" height="258" alt="image" src="https://github.com/user-attachments/assets/dc26cec9-0655-42a1-ad04-01b0b181381f" />

## Alignment with the latest release (1.4.3)

| Upstream change | State in this branch |
| --- | --- |
| 1.4.0 lyric-clear script error | Already safe (`nextText()` guard) |
| 1.4.0 vertical-line root cause (`textureGrad`) | Included |
| 1.4.3 left-edge fade + re-rendered `character.webp` | Included |
| 1.4.0 character no longer forces a dark background | Included |
| 1.4.1 program icon | Replaced by custom `icon.ico`; `src/app.ico` unreferenced |
| 1.4.0 desktop-under-icons / display selection / pause rules | Equivalent via span lineage + Explorer recovery |
| 1.4.2 automatic updates | Removed on purpose |
| `project.json` deletion | Not present |
| csproj `Version` | Still 1.3.0, bump to 1.4.4+ |
| README | Untouched (fork carries 1.4.3 README) |

## For maintainers: keeping automatic updates (1.4.2)

- Restore `src/SelfUpdate.cs` from `main`.
- `src/Program.cs`: add `SelfUpdate.OnStart(args);` after `Application.SetCompatibleTextRenderingDefault(false);` and `SelfUpdate.StartSuccessor();` after `Application.Run(form);`; restore the `cmd == "update"` (`StartUpdate`) and `openrelease` handlers. Our Program.cs is span lineage, so those two calls are absent.
- `web/js/settings.js`: restore `DEF.updatecheck`, the `updatecheck` row in `TABS[6].subs[1].rows`, the three `L.*.k.updatecheck` labels, `cosmoCheckUpdate()` (releases/latest fetch, 6-hour throttle, hourly `setInterval`, startup call, `newer()` compare), the `st-update` button posting `openrelease`, and `gearBtn.classList.add('has-update')`. For the 3-way Automatic / Notify / Off switch also restore `updatemode` from main's settings.js.
- `web/js/bridge.js`: call `window.cosmoCheckUpdate()` in the `m.t === 'version'` branch again (currently only `window.__cosmoVersion` is stored). The host still sends `{"t":"version","v":ProductVersion}`.
- CSS needs no change (`.gear-btn.has-update`, `.st-update` remain).
- **Version**: set `<Version>` to 1.4.4 / 1.5.0, otherwise the app treats 1.4.3 as newer and reinstalls it at every start.

## Verification

- `dotnet build -c Release`: 0 errors / 0 warnings; the two native DLLs are copied by csproj.
- This branch is based on `abd30a9` (PR #1 span lineage) plus our changes.



