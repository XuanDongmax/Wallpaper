This PR brings the complete span-branch feature set (lineage of PR #1 / abd30a9) together with a rewritten lyric engine on top of 1.4.3.

## Lyrics engine
- Ported TaskbarLyrics' LyricMatcher 1:1: 0-100 scoring, version-conflict rejection (live/remix/acoustic/现场/演唱会...), Jaro-Winkler fuzzy fallback with an 80-point admission cap, cross-script cap 94, segmented variant search.
- Sources: NetEase Cloud Music (lv=-1 also returns UGC/version-specific lyrics; lv=1 silently returned nothing for some tracks), QQ Music (QRC word-timed decryption through a form POST), Kugou, LRCLIB.
- SongId direct lookup from SMTC genres: when an id is present it is used EXCLUSIVELY, so a 吉他版 (guitar version) never picks up the original version's lyrics. Their first lines are 23s vs 0.77s apart, so mixing them desynchronises the whole song.
- Fixed an infinite loop in the Jaro matcher (out-of-bounds guard) and the lyric-clear/hover deadlock.
- Cover art: the SMTC thumbnail is authoritative; online cover search was removed because it could overwrite the correct art with another track's.
- effectiveDuration fallback: timeline -> lyric end -> catalog duration.

## Native / desktop features
- Native settings panel (CosmoSettingsZufy.dll) and desktop icon opacity (CosmoIconAlpha.dll), copied to the output by csproj.
- SCM autostart service CosmoPlayerStart (WTSQueryUserToken wait-for-login) with a registry Run + /high fallback and clear error feedback.
- Span-based desktop attach with Explorer-restart recovery: RecoverDesktopAsync rebuilds the WebView2 host and re-injects icon opacity (the 1.4.x path just closes on an Explorer restart).
- Multi-display selection, per-display pause rules, EN/ES/ZH tray menu.

## Removed
- SelfUpdate.cs and the update-check UI: no release lookups (by request).
- Water-cooler support (CosmoWaterBlock.dll): specific to one cooler model.

## Verification
`dotnet build -c Release`: 0 errors / 0 warnings, with the two native DLLs copied by csproj.

Note: this branch is based on abd30a9 (span lineage) plus our changes; the 1.4.1 icon and the 1.4.0/1.4.3 character edge fixes are included in the web assets. If you would rather keep automatic updates, just drop the SelfUpdate.cs deletion.

---

## Notes for the maintainer

### 1. Keeping automatic updates (1.4.2)

This branch removes the update machinery on purpose. To keep it when merging:

- Restore `src/SelfUpdate.cs` from `main`.
- `src/Program.cs`: add `SelfUpdate.OnStart(args);` right after `Application.SetCompatibleTextRenderingDefault(false);` and `SelfUpdate.StartSuccessor();` after `Application.Run(form);`; restore the `cmd == "update"` (`StartUpdate`) and `openrelease` handlers in `WebMessageReceived`. Our Program.cs is from the span lineage, so those two calls are not present at all.
- `web/js/settings.js`: restore `DEF.updatecheck`, the `updatecheck` row in `TABS[6].subs[1].rows`, the three `L.*.k.updatecheck` labels, `cosmoCheckUpdate()` (fetch `api.github.com/repos/cosmolabs-kr/Wallpaper/releases/latest`, 6-hour throttle, hourly `setInterval`, startup call, `newer()` version compare) and the `st-update` header button that posts `openrelease`; restore `gearBtn.classList.add('has-update')`. If you also want the 3-way Automatic / Notify / Off switch, restore `updatemode` from main's settings.js (that is the one setting key upstream has and we do not).
- `web/js/bridge.js`: in the `m.t === 'version'` branch, call `window.cosmoCheckUpdate()` again — it currently only stores `window.__cosmoVersion`. The host still sends `{"t":"version","v":ProductVersion}` from Program.cs.
- CSS needs no change: `.gear-btn.has-update` and `.st-update` are still in settings.css.
- **Version number**: our csproj still says `<Version>1.3.0</Version>` (span lineage). SelfUpdate compares `ProductVersion` with the GitHub tag, so set it to 1.4.4 / 1.5.0 when merging, otherwise the app will treat 1.4.3 as newer and reinstall it at every start.

### 2. Alignment with the latest release (1.4.3)

| Upstream change | State in this branch |
| --- | --- |
| 1.4.0 lyric-clear script error | Already safe — `nextText()` has `if (!lines) return ''` |
| 1.4.0 vertical-line root cause (`textureGrad`) | Included in `character.js` |
| 1.4.3 left-edge 2.5% fade + re-rendered `character.webp` | Included |
| 1.4.0 character no longer forces a dark background | Included (2 lines removed from `app.js`) |
| 1.4.1 program icon | Replaced by the contributor's custom `icon.ico` (128x128); upstream `src/app.ico` remains but is unreferenced (csproj uses `..\icon.ico`) |
| 1.4.0 desktop-under-icons, display selection, per-display pause rules | Functionally equivalent via the span lineage, plus Explorer-restart recovery |
| 1.4.2 automatic updates | Removed on purpose (see section 1) |
| `project.json` deletion | Not present |
| csproj `Version` | Still 1.3.0 — please bump to 1.4.4+ |
| README | Untouched (the fork carries the 1.4.3 README) |

### 3. The corner gear (bottom-right settings button)

`#gearBtn` is the small gear in the bottom-right corner; it opens the tabbed **web settings panel**. Its size and position are controlled by `cornergearsize` (50–200%, default 200) and `cornergearx` / `cornergeary` (0–100%) under General → Common, and bridge.js registers it as a clickable control. In 1.4.2's *Notify* mode a new release adds a red dot (`.gear-btn.has-update::after`) plus an "Update to x" button in the settings header (`.st-update`). We kept both CSS rules but removed every JS trigger (`cosmoCheckUpdate` is now a no-op, the button and `updatecheck` row are gone), so the gear never shows a dot. Restoring section 1 brings both back with no CSS work.

There is a **second settings entry**: the tray menu's "Settings..." opens the native Zufy panel. `OpenDebugSettings()` tries `OpenZufySettings()` first and falls back to the web panel if `CosmoSettingsZufy.dll` is missing, so both panels coexist. The native panel holds desktop icon opacity, autostart / high priority, per-display x per-scenario playback rules, SCM service install/uninstall and Exit.

### 4. Settings panel additions (complete list)

Compared with upstream's settings.js we have 16 extra keys: 13 lyric options and 3 corner-gear options; the only key upstream has and we do not is `updatemode`. The web panel has 7 tabs, 4 of them with subpages:

- **Background** (Style / Colors / Effects / Image): 6 animated styles (silk, aurora, bloom, waves, nebula, gradient), motion intensity + speed, pattern size + angle, mouse interaction; 10 palettes (album, midnight, sunset, ocean, forest, neon, mono, rose, sand, ice, custom hue), hue, light/dark mood, idle theme, fixed accent + accent color; brightness, saturation, contrast, vignette, film grain, floating particles (amount/speed), render quality; custom background image picked through a native file dialog (`bgimage`) with dim + blur.
- **Character**: show character, wind, nod to the beat, beat light, blinking, headphone equalizer.
- **Player**: size, X/Y, card/compact shape, vinyl disc, progress bar, glass blur/opacity, hide when idle / when paused.
- **Analyzer**: spectrum on card, 4 spectrum styles (bars/mirror/wave/dots), analyzer panel, panel layout, audio reactivity, auto gain.
- **Lyrics** (extended here — Style / Colors / Font): karaoke word-timing, multi-line display + line count, line gap, X/Y position, timing offset, **bilingual/translation line**, custom sung/unsung colors and their hues, font family, size, weight, stroke. These 13 keys (`lyricsmore`, `lyricslines`, `lyricsgap`, `lyricsx`, `lyricsbilingual`, `lyricscustom`, `lyricssung`, `lyricunsung`, `lyrichuesung`, `lyrichueunsung`, `lyricsfont`, `lyricsweight`, `lyricsstroke`) do not exist upstream.
- <img width="604" height="801" alt="image" src="https://github.com/user-attachments/assets/4f55cba0-2b13-4ccf-a9c0-838d4e5601da" />
- **Clock**: show, 24-hour, date, size, X/Y, font, glass box.
- **General**: language (auto/en/ko/zh), online track info, HD cover, FPS limit, UI scale, **corner gear size/X/Y**, project links.
- **Host commands used by the panel**: `bgimage` (file dialog), `span:` (which displays the wallpaper covers), `hit:` (click-through control rects), `lyricfetch:` (GET/POST proxy for the three lyric APIs), `pickimage`.
- **Native Zufy panel**: desktop icon opacity, autostart toggle (Run key + /high, or the SCM service), per-display x 3-scenario playback rules (full-screen browsers/video, full-screen games, maximized windows → Keep running / Pause / Pause all / Stop all), install/uninstall the autostart service, and Exit.
- The wallpaper settings interface can be dragged by holding down on its title bar.
- The interface-hiding setting (for when nothing is playing) has been moved to the bottom-right corner of the screen; the size and position of the gear icon can be adjusted within the settings menu.
<img width="436" height="258" alt="image" src="https://github.com/user-attachments/assets/dc26cec9-0655-42a1-ad04-01b0b181381f" />
<img width="503" height="667" alt="image" src="https://github.com/user-attachments/assets/8eece625-4adb-4b28-8f42-9b3d6f3d3238" />

