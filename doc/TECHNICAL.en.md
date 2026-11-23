# DisplaySwitch Technical Notes

**English** · [简体中文](TECHNICAL.md)

One line on the stack: **Tauri 2 (Rust backend) + Vue 3 (Options API) + Vite frontend, with the actual switching delegated to the bundled [displayplacer](https://github.com/jakehilborn/displayplacer)**. Tauri over Electron means a small binary and the system WebView; and rather than driving CoreGraphics by hand, we read the state, assign roles, and generate a spec for a CLI that already does this well.

Everything user-facing lives in the [README](../README.en.md). This file is only about how it works and why it works that way.

## Architecture and the tray window

- **Window**: label `main`, 600×520 logical points, `decorations:false` + `transparent:true` + `alwaysOnTop` + `skipTaskbar` + `visible:false` (`src-tauri/tauri.conf.json`). With a single display attached the width narrows to 380 (`SINGLE_PANEL_WIDTH`) — the width is chosen at tray-click time from `LAST_DISPLAY_COUNT`, which every `get_state` refreshes, so plugging displays in or out does not require restarting the app to get the right width.
- **Look**: `window-vibrancy`'s `apply_vibrancy(NSVisualEffectMaterial::HudWindow)` — combined with the rounded cards, that is the macOS HUD frosted-glass material.
- **No Dock presence**: `LSUIElement = true` in `src-tauri/Info.plist` makes LaunchServices register the process as a background agent at check-in, so there is no Dock icon and no ⌘Tab entry — just the menu bar glyph. The `set_activation_policy(Accessory)` call in `setup` stays as the fallback for the bare `cargo run` binary, which never reads an Info.plist (in that mode the Dock icon still flashes once at startup — normal).
- **Hides on blur**: `WindowEvent::Focused(false)` → `hide_panel_window()`. Clicking anywhere outside the panel, or switching apps, dismisses it; the × in the header calls the `hide_panel` command for the same effect. The one exception is quick switch, where `PANEL_LOCK` holds it open — see "External launch: quick switch".
- **⌘Q quits**: `mounted` attaches a `keydown` listener on `window` (`onKeydown` in `App.vue`); ⌘Q calls `preventDefault` and then `quit_app`. The worry about quitting the wrong app does not apply: the panel hides the moment it loses focus, so while it is on screen the keyboard focus is necessarily DS's, and the key path runs through DS's responder chain — the “Quit XX ⌘Q” in the menu bar belongs to an inactive app and never sees the keystroke (quick switch is the exception, since `PANEL_LOCK` keeps the panel on screen after the displays move — but then the keystroke goes to whatever app is frontmost, exactly as macOS users expect). The optics can still make people hesitate, but a permanent line of text costs space, so the hint is transient, the way browsers do it: `keydown` / `keyup` maintain `cmdHeld`, and pressing ⌘ alone floats a dark centered pill — `quitHint`, “Press ⌘Q to quit” — which disappears on release. `window`'s `blur` backs it up, because switching apps while ⌘ is held never delivers the `keyup`. The pill is `pointer-events: none`, so it never blocks a click and never survives into the next panel appearance.
- **⌘1–⌘9 pick a setup**: the number is the pill's position in `presets` — the same order you drag into shape — and the tenth pill onward gets neither a number nor a binding. Neither the settings view nor an open rename/save field takes these keys. Keyboard and mouse call the same `applyPreset` with an element from the same `presets` array — no branching — but `onKeydown` starts by rejecting `e.repeat`: macOS key auto-repeat turns a held ⌘1 into dozens of keydowns, i.e. dozens of `apply_config` calls, and the displays re-mode repeatedly and flicker far worse than one mouse click (the mouse has no such path, so the difference you felt came from the repeat, not from the method). Holding ⌘ floats a small dark `⌘n` box directly above each pill (`.pill-kbd`) — absolutely positioned at `bottom: calc(100% + 6px)`, so it takes no part in layout: the row does not re-flow when ⌘ goes down, and the pills do not have to carry a permanently reserved suffix. The first box would land right on the “Setups” label, so that label is `visibility: hidden` while ⌘ is held — not `v-if`, so nothing moves and the label returns to the exact same spot. Those boxes live in the same band above the pills as the hover tooltip, so the tooltip is suppressed while ⌘ is held (`tip && !cmdHeld`), and releasing ⌘ re-runs `clampTip` once — the `$nextTick` that clamps the bubble to the bar never fired while it was hidden, so without the extra pass the tooltip can hang over the edge of the bar. The tooltip stays on a single line and only gains a dimmer “ · ⌘n” suffix (`.tip-kbd`, `white-space: nowrap`, so a wrapping description cannot orphan the number onto a second line); the boxes exist only while ⌘ is held and the tooltip is hidden then, so the two never state the same number twice on screen.
- **One switch at a time**: the `switching` flag is shared by `pushDraft` and `applyPreset` — resolution, role and setup changes all funnel through those two — so from `apply_config` to the trailing `load()` any further click or keystroke is dropped, and `finally` releases it (`load()` swallows its own errors into `error`, so it can never throw and leave the lock stuck). Without it two reconfigurations overlap, the flicker lasts longer, and the second `load()` overwrites the readings of the first. The keyboard side already rejects `e.repeat`; this is the second net, so holding ⌘1, double-clicking a pill, or pressing again mid-switch all cost exactly one apply.
- **Global shortcut**: `tauri-plugin-global-shortcut` (Rust side only — no JS plugin, no capability entry, same pattern as autostart). While the settings view is recording, the frontend attaches a capture-phase `keydown` on `window` so it runs before App's own ⌘Q / ⌘1–9 handlers, with `preventDefault` + `stopPropagation`, and hands the combination string (e.g. `Command+Shift+D`, modifier names spelled `Command`/`Control`/`Alt`/`Shift` to match keyboard-types' parser) to `set_hotkey`. The backend validates with `parse::<Shortcut>()` first, then `unregister_all()` and registers the new key; if registration fails (another app already owns it) it re-registers the old key and returns an error, so nothing is written to disk. In `settings.json` an empty `hotkey` string reads as `None`, and `setup` re-registers whatever is stored at launch — delete the file by hand or lose the combination to another app and the next start simply registers nothing, with the UI honestly showing "Not set". When the shortcut fires, the tray icon's `rect()` is used as an anchor and the same `toggle_panel_at` path runs: visible panel hides, otherwise it opens glued to the tray; only when the tray rect is unavailable (Linux or an error) does it fall back to centering on the main display. Recording accepts letters, digits and F1–F12 as the main key; modifier-only presses are not submitted and just wait for the next key; a combination without ⌘/⌃/⌥ (a bare key or ⇧ alone) is refused and the description line flips to "Needs ⌘ / ⌃ / ⌥"; a lone Esc cancels.
- **Tray**: `TrayIconBuilder::with_id("main-tray")` with `icon_as_template(true)`. Left click toggles the panel, right click opens the native menu (Show Panel / Settings… / Quit). A native menu does not re-render with the webview, so changing language rebuilds it in place via `tray_by_id("main-tray").set_menu(Some(tray_menu(app)))`.
- **Hide-on-blur is delayed 300ms**: clicking the tray first makes the panel lose focus, and the old instant hide removed the window before the tray's mouse-up arrived — `toggle_panel_at` then saw a hidden window and popped it back out, so the second click could never close it. `Focused(false)` now calls `schedule_blur_hide`: it raises a `BLUR_HIDE_PENDING` flag and starts a 300ms timer, and only hides on expiry if nobody took the flag; the tray click and the hotkey toggle both `swap` it first, and winning the swap means "the second click closes it" — hide immediately, don't re-show. A `hide()` of our own already left the window invisible, so its follow-up blur event does not schedule a second timer, and the whole branch is skipped while `PANEL_LOCK` is held (quick-switch countdown).
- **Positioning**: the click coordinates reported by the tray are physical pixels, so they are divided by `window.scale_factor()` before positioning; window size itself is expressed in logical points. Mixing the two is what makes Retina 2x placement go wrong.
- **Hotplug**: `CGDisplayRegisterReconfigurationCallback` registered in `setup`. Lid close/open and plug/unplug fire the callback several times in a row, so an incrementing sequence number gives an 800ms debounce and only one `emit("displays-changed")`; the frontend `listen`s to it and calls `load()`, which also runs whenever the panel regains focus.
- **System Displays entry**: a faint glyph at the right end of the "Displays" section header (`App.vue`, `.sys-btn`, `opacity:0.3`, rising to 0.7 once the pointer is on that row and only reaching full strength with the accent colour on hover; a tooltip, no label). The tooltip is a hand-drawn `.sys-tip` rather than the native `title` (the native one follows the cursor and appears on its own schedule), and it has to sit *below* the glyph: the panel body is an `overflow-y:auto` scroll container and this header row is flush with its top edge, so a bubble above would just be clipped away. The entry itself calls the `open_display_settings` command. DisplaySwitch only promises not to scramble the arrangement (see "Applying a configuration"); fine-tuning by dragging, color profiles and the like still live in the system pane, so this entry is an escape hatch rather than a feature. The deep link's pane id changed in macOS 13 (13+ uses `com.apple.Displays-Settings.extension`, 12 and earlier only understand `com.apple.preference.displays`), and `open` returns 0 even for an id that does not exist — it just lands on the settings home page — so there is nothing to fall back on from an exit code. The major version is read from `ProductVersion` in `SystemVersion.plist` instead (plain-text XML, read directly rather than forking `sw_vers`). After the click the frontend calls `closePanel()` itself instead of waiting for the 300ms delayed hide, which would otherwise look like the panel froze for a beat.

## Tauri command reference

`src/api.js` is the only exit point; in the browser the same functions hit the mock (see "Two frontend paths").

| Command | Arguments | Returns | Purpose |
|---|---|---|---|
| `get_state` | — | `AppState` | Current displays, roles, mirror groups, available modes; also refreshes `LAST_DISPLAY_COUNT` |
| `apply_config` | `config` | — | Turns the role draft into displayplacer specs and runs it |
| `save_preset` | `name`, `config` | — | Stores a whole configuration |
| `list_presets` | — | `PresetEntry[]` | Lists every setup, including ones whose displays are unplugged |
| `delete_preset` | `name` | — | Deletes one |
| `get_settings` | — | `AppSettings` | Favorites, pin toggle, language preference, setup order, presets-first toggle, global shortcut |
| `toggle_favorite` | `displayId`, `res` | `AppSettings` | Stars/unstars one mode on one display |
| `set_pin_favorites` | `pin` | `AppSettings` | Whether favorites float to the top |
| `set_lang` | `lang` | `AppSettings` | Persists the preference and rebuilds the tray menu |
| `hide_panel` | — | — | Hides the panel |
| `quit_app` | — | — | Quits (`app.exit(0)`) |
| `get_autostart` | — | `bool` | Reads the real LaunchAgent registration state |
| `set_autostart` | `enabled` | `bool` | Enables/disables login item, returns final state |
| `open_url` | `url` | — | Only pages of our own repositories (releases / home / issues) — see "Checking for updates" |
| `open_display_settings` | — | — | Opens the system Displays settings; the pane id is picked by OS version — see "Architecture and the tray window" |
| `set_preset_order` | `order` | `AppSettings` | Overwrites the setup order after a drag; an empty array means "never dragged, use the on-disk order" |
| `set_preset_first` | `on` | `AppSettings` | Saved-presets-first toggle |
| `quick_switch_launched` | — | `bool` | Consumes the launch-argument flag when the frontend mounts (read once, then cleared); when true the backend also sizes the panel by display count and opens it centered |
| `set_panel_lock` | `locked` | — | Blocks/allows the hide-on-blur behaviour, used during the quick-switch countdown |
| `set_hotkey` | `shortcut` | `AppSettings` | Records or clears the global shortcut: parse and register before persisting, and on failure (combination already taken) re-register the old key and return an error without writing |

The seven settings commands (`get_settings` / `toggle_favorite` / `set_pin_favorites` / `set_lang` / `set_preset_order` / `set_preset_first` / `set_hotkey`) **always return the full, current settings object**; the frontend never guesses. That removes a whole class of "the UI thinks it changed but the disk did not".

App-defined commands need no capability entry — `src-tauri/capabilities/default.json` only carries `core:default`. Plugin commands do, which is why autostart is wrapped in two of our own commands instead.

## Display identity, model name and physical size

- **Identity**: presets and applied configs key on the Serial screen id (`sXXXX`). It survives replugging and port changes; CGDirectDisplayID changes on every re-enumeration and must never be used as a persistent key.
- **One probe**: `src-tauri/src/sysinfo.rs` collects model names and physical sizes in one pass and caches them per ctx-id combination, so counting displays does not spawn `system_profiler` repeatedly.
- **Model name**: `_name` from `system_profiler SPDisplaysDataType -json`, matched to the Contextual id (= CGDirectDisplayID) through `_spdisplays_displayID`.
- **Physical size**: IOKit `IOMobileFramebufferShim` → `DisplayAttributes` → `MaxHorizontal/VerticalImageSize`, converted to diagonal inches, matched to displayplacer's serial via the SerialNumber in the same structure.
- **Why not `CGDisplayScreenSize`**: in a mirrored state it returns the size of the whole mirror group, so a 27″ and a 14″ panel would both report the same number. It is only used as a fallback for the built-in display when EDID is unavailable and that display is not mirroring.

## Reading state: parsing displayplacer output

`src-tauri/src/state.rs` parses the text output of `displayplacer list`; the unit-test fixture is real machine output.

- **Main display**: read from the `- main display` marker on the `Origin` line.
- **Mirror groups**: displayplacer appends one suggested command that reproduces the current state, and mirrored displays collapse into a single `id:main+slave1+slave2` token. Splitting on that token recovers multiple groups, which is far more reliable than comparing resolutions display by display.
- The parser only reads. Every write path regenerates the whole spec; nothing patches state incrementally.

## Applying a configuration: building the spec

`build_specs()` translates the frontend role draft into displayplacer arguments:

- Mirror groups become one `id:target+slave1+slave2 res:... scaling:on`, taking the target display's resolution.
- **Positions are reused from the `origin` the caller passes in** (`preserved_layout()`), translated only onto the "main display = `(0,0)`" anchor. displayplacer treats the display at origin `(0,0)` as the main one, so "who is main" has to be expressed in coordinates; when the main display changes, everything else shifts by the same amount and the relative layout is untouched. Before this, the unconditional auto-layout below wiped out whatever vertical offsets the user had dragged in System Settings.
- Two cases fall back to auto-layout (`auto_layout()`): any display arrives without an `origin`, or the translated rectangles overlap (the typical one is un-mirroring — both panels historically sit at `(0,0)`, so preserving them would be illegal). The fallback is all-or-nothing: half preserved, half reflowed is harder to explain than fully reflowed. Overlap uses the `res` width and height, swapping them when `degree` is 90/270.
- Auto-layout: main at `(0,0)`, remaining groups left to right by width so nothing overlaps.
- Standalone displays carry `hz` / `color_depth`; **mirror groups omit them**, because two mirrored panels do not necessarily agree on refresh rate and including it makes the whole command fail.

**Presets do not store coordinates**: arrangement belongs to the physical desk, not to a scene, so `draftToConfig` only carries `origin` on the apply path and drops it before saving. `ApplyDisplay.origin` is an `Option` with `#[serde(default, skip_serializing_if = "Option::is_none")]`, so older preset files parse unchanged and the files we write keep exactly the same shape. When a preset is applied, the frontend fills live coordinates via `withLiveOrigins()` (matched by serial id; a preset only shows up in the bar when all its displays are plugged in, so there is always something to fill).

The frontend enforces the role rules before submitting (main is unique and transfers automatically on demotion, a mirror target can only be the main or an extended display, a mirrored display follows its target's resolution), so the backend always receives a legal combination.

## Filtering resolution modes

We imitate System Settings so the list never offers a mode that would look wrong: keep only modes whose aspect ratio matches the panel's native one (±2%) and that are either HiDPI (`scaling:on`) or the native resolution; prefer the HiDPI variant when both exist; sort by width descending.

## Storage

- **Setups**: `~/Library/Application Support/com.displayswitch.app/presets/<name>.json`, in the v2 role format. A v1 file (`mode` + `primary`) is converted on read, so existing setups do not vanish.
- **Settings**: `~/Library/Application Support/com.displayswitch.app/settings.json` (`src-tauri/src/settings.rs`):

```json
{
  "favorites": { "s1001": ["1512x982"] },
  "pinFavorites": true,
  "lang": "auto",
  "presetOrder": ["Setup A", "Setup B"],
  "presetFirst": false,
  "hotkey": "Command+Shift+D"
}
```

A missing `pinFavorites` reads as `true`, a missing `presetFirst` as `false`, a missing `lang` as `"auto"`, and an empty `hotkey` string as `None`, so old files keep working without a migration step. An empty `presetOrder` means "never dragged — show in the order the files were read"; `hotkey` is only persisted once registration succeeds. Favorites are recorded per display (serial id + resolution) and the pinned group keeps the original order inside it.

## Internationalization

No vue-i18n. `src/i18n.js` is one zh/en table plus a `reactive({ pref, lang })`:

- `pref` is the three-state preference the user picked (`auto` / `zh` / `en`) and drives which segment is highlighted; `lang` is the effective language (`auto` resolves through `navigator.language`, i.e. the macOS setting). `setLangPref()` updates both and writes `<html lang>`.
- `main.js` exposes `t()` as the global `$t`. Because templates read `i18n.lang`, switching language is a single re-render — no provide/inject, no mixin.
- Anything with a variable uses a `{name}` placeholder and a full-sentence translation (word order differs; concatenation is not on the table). `shortName()` strips the generic suffix per language (Built-in Display → Built-in), while model names such as U2790B stay untouched.
- Generic display names (Built-in Display) and the Native badge are produced in `api.js normalizeState`, so **changing language must re-run `load()`** for names to update; `load()` therefore reads `getSettings` before `getState`.

On the Rust side there is only `src-tauri/src/lang.rs`: an `AtomicBool` caching the effective language plus `tr(zh, en)` / `tr_fill(zh, en, args)`. Threading a lang parameter through every function would be noise. `resolve()` expands `"auto"` (or a missing key in an old settings file) using the first entry of `defaults read -globalDomain AppleLanguages`; `settings::effective_lang()` is the on-disk entry point. `set_lang` runs **persist → `set_active` with the effective value → rebuild tray menu**; inverting the first two would treat `"auto"` as a literal language.

Every backend error string that can reach the user is bilingual. Note that `format!("...{x}")` inline captured interpolation cannot be used for runtime strings (the bilingual template is a variable), so those go through `tr_fill`'s `{x}` + `.replace()`.

## Checking for updates

`src/update.js`, comparison done entirely in the frontend. **No Tauri updater plugin**, no automatic detection, no background polling — it only touches the network when the user clicks "Check for updates" in About.

- Each source is queried once via `releases/latest`: GitHub `WitsonX/DisplaySwitch`, Gitee `Witson/DisplaySwitch` (public, no token, both send CORS headers). A Chinese UI tries Gitee first, an English UI tries GitHub first, and an unreachable source falls through to the other. Each request has an 8s timeout (`AbortController`).
- The tag is validated against a version-only regex, then compared with `version` from `package.json` (a `v` prefix and suffixes like `-beta` do not participate). Both 404 → "No releases yet"; both erroring → "Check failed". Every outcome except "new version" (checking / up to date / none / failed) stays inside that one row — no popup.
- **The release URL is assembled from our own constants plus the tag; the API's `html_url` is never used.** Since the tag already passed the whitelist regex, the resulting URL can only be a release page of our own repositories.
- Opening it goes through the Rust `open_url` command (`Command::new("open")`), which tightens the check once more: only `https://github.com/WitsonX/DisplaySwitch/` and `https://gitee.com/Witson/DisplaySwitch/` prefixes are allowed, anything else returns a bilingual error. `is_release_page()` has a unit test covering prefix confusion and an http downgrade.
- **A newer version pops a dialog**: when `checkForUpdate` returns `available`, `SettingsPanel.vue` overlays a scrim dialog (`.upd-mask`) — title "New version v…", one body line naming the installed version, the latest one, which source it came from (Gitee / GitHub) and that the app never installs anything itself, and a footer with two buttons: "Later" and "View release". Only the latter emits `open-url`: opening a browser always waits for the user. Dismissing via the scrim, the × in the corner or Esc leaves the state untouched, so the Updates row still reads "New version v…" with its own "View release" button and can open the page afterwards. The scrim is `position: fixed`, not absolute — `.settings` scrolls by itself, and an absolute layer would drift out of view.
- Once a newer version is found the button turns into "View release" and no longer re-checks. To check again, close and reopen the panel — `v-if` destroys the settings view and the state returns to "Not checked".
- The very bottom of About is one centered meta row: two "label + links" groups side by side with a thin rule between them (Homepage GitHub · Gitee mirror | Feedback GitHub · Gitee mirror). The links carry only the host name; the "mainland mirror" explanation moved into a separate sentence underneath, and that sentence renders only in the Chinese UI because it tells English readers nothing. The groups stay on one line when they fit and wrap group-wise when they do not (the window is 380px wide in single-display mode), so the row count is deliberately not hard-coded. This row is independent of the Updates row — the update state machine (not checked / checking / up to date / new version) still lives there. The links go through the same `open_url`: their addresses are built in `REPO_LINKS` in `src/update.js`, sharing the owner/repo constants with the update check, so moving accounts is a one-line change. The two homepage links must keep their trailing slash: the whitelist prefixes end in one, so a bare repository name does not match and gets rejected.

## Autostart

`tauri-plugin-autostart` (`MacosLauncher::LaunchAgent`, `auto-launch` underneath) is registered as a plugin and wrapped by our own `get_autostart` / `set_autostart` commands, so the frontend never imports `@tauri-apps/plugin-autostart` and no extra capability is needed. The switch is **off by default**; enabling it writes `~/Library/LaunchAgents/DisplaySwitch.plist`.

`is_enabled` simply checks whether the plist exists, so settings.json does not store a second copy of the state — two sources of truth drift, and if the user deletes the plist by hand the switch has to say "off". It is re-read every time the settings view opens.

> During development, do not flip this switch: `npm run tauri dev` runs a debug build, so the login item would register `target/debug/` and keep launching the debug binary at boot.

## External launch: quick switch

A command-line entry for launchers and sticky notes such as MarkLock — start it with the flag and you get "switch, then be gone":

```bash
open -a DisplaySwitch --args -quick-switch   # short alias: -qs
```

- **Only two tokens count**: `QUICK_SWITCH_ARGS = ["-quick-switch", "-qs"]` (`src-tauri/src/lib.rs:33`). Before the builder exists, `run()` scans `std::env::args_os()` and sets the `QUICK_SWITCH` `AtomicBool` if any argument matches. The identifier is deliberately ASCII: a Chinese flag would have to survive AppleScript, clipboard and launcher encodings for no benefit.
- **Consumed once**: the frontend calls `quick_switch_launched` on mount, and `QUICK_SWITCH.swap(false)` reads and clears it in one step. When it returns true the backend runs `show_quick_switch` — width by display count (380 for one, 600 for several), centered on the primary monitor (tray popups have a tray coordinate to anchor to, this path has none, so center is the easiest place to find it), then `show` + `set_focus`. Only that one cold start enters quick switch; every later wake-up is a normal panel.
- **Launching with the flag while it already lives in the menu bar is just a wake-up**: `tauri-plugin-single-instance` hands the argv to the first instance and lets the second process `exit(0)`; the callback only calls `show_panel` when the flag is present, so no quick-switch mode and no countdown. On macOS the plugin detects the running instance through `/tmp/com_displayswitch_app_si.sock` (dots of the bundle id replaced with underscores), which is why the bare dev binary and the copy in `/Applications` recognize each other — whichever starts second quits immediately.
- **The countdown starts the moment the panel appears**: `enterQuickSwitch` calls `startCountdown(5)` (`QUICK_LAUNCH_SECONDS`) right away, so five seconds without any action runs `quit_app` — no need to pick a setup first. A successful apply resets the countdown to three seconds (`QUICK_APPLY_SECONDS`) to leave time to read the toast; `startCountdown(seconds)` therefore always clears the old timer and restarts instead of returning early while one is running. A failed apply calls `stopCountdown()` and only reports the error — the user still has to read it and retry, so the app must not quit on them.
- **The panel may not escape during the countdown**: reconfiguring displays makes the panel lose focus for a moment, and plain hide-on-blur would take the countdown and the cancel buttons away with it. So `set_panel_lock(true)` is called before applying, and released by `stopCountdown()` (countdown finished, "Stay Open" pressed, apply failed, or panel closed). The initial five seconds are not locked: no display has been touched yet, so a real blur still hides the panel, and the countdown quits the app when it runs out.
- **Two buttons: quit or stay**: the footer only renders for `quickSwitch && view === 'main'`. While counting it is two buttons — "Stay Open" merely runs `stopCountdown()`: it clears the countdown and releases the lock, leaving the panel on screen so the user can keep looking and picking; once the panel loses focus it hides into the menu bar through the normal hide-on-blur, and `onWindowBlur` also drops `quickSwitch` so the next wake-up from the menu bar is a plain panel instead of a session that quits after the next apply. "Quit in {n}s" runs `quit_app` directly and carries the number on the button that actually quits — and without a countdown the footer is a single line of hint text (applying still restarts the 3s countdown). The toast sits 58px up so it never covers the countdown.

## Icons

- **The menu bar icon** is a monochrome template glyph (`src-tauri/icons/tray-template.png`, 36×36 = 18pt @2x) with `icon_as_template(true)`, handed to `NSImage.isTemplate` so it renders white on a dark menu bar and dark on a light one. Using the colour app icon directly got it downscaled to 18pt and turned into a smudge on a dark menu bar. The shape is "two displays stacked diagonally, with a stand bar on the front one" — without that stand bar it is indistinguishable from the system's duplicate-screen icon.
- **The app icon** uses the same glyph (white shape on graphite). The "Displays" header icon is an inline SVG of the same geometry (18 viewBox + a mask for the seam), and the 48pt icon in About reads `src/assets/app-icon.png`.
- All three come from one path description in `tools/gen_icons.swift`: run `swift tools/gen_icons.swift tools/out` from the repository root to produce the glyph, the 1024 source, `src/assets/app-icon.png` and light/dark previews; then `npx tauri icon tools/out/app-icon-1024.png` regenerates the icns/ico and every size.
- `src/assets/app-icon.png` is **centre-cropped from the 1024 canvas**, keeping only the rounded square: with its transparent margin intact, the image reads as a white frame when placed on a white card. The 11px `border-radius` in `.a-icon` matches the shape's own corner radius after cropping (185.5/824×48 ≈ 10.8px), so the shadow follows the corner and nothing shows through.
- `tauri icon` leaves `tray-template.png` alone, but remember to copy a freshly generated glyph into `src-tauri/icons/` yourself.

## Naming and bundle identifiers

Chinese name 快切屏, English name DisplaySwitch, Chinese first in the UI. Technical identifiers stay put — bundle file name, `CFBundleName`, bundle id and the LaunchAgent plist remain `DisplaySwitch` / `com.displayswitch.app`; only `src-tauri/Info.plist` merges `CFBundleDisplayName = 快切屏` and `LSUIElement` into the generated Info.plist (Tauri 2 reads and merges it automatically). macOS surfaces such as Login Items then show the Chinese name, while dmg names, scripts and paths never contain non-ASCII characters.

## Two frontend paths

The runtime environment is detected through `window.__TAURI_INTERNALS__`: in a browser, `src/api.js` serves a built-in mock (three fake displays; applying a change really mutates the mock state, so mirroring, pinning, presets and both languages are all clickable) with exactly the same data shape as the real backend. Reviewers can therefore look at the UI without installing Rust.

## Development

Requirements: macOS (macOS only) + Xcode Command Line Tools + Node.js 18+ + a Rust toolchain.

```bash
npm install
npm run tauri dev          # development run (hot reload)
npm run tauri build        # bundle
cd src-tauri && cargo test # parser / settings / language / release-allowlist / layout-preservation unit tests
```

- Browser preview: `npm run dev`, then http://localhost:5173 — the footer notes it is mock data with no real switching.
- **Debugging the flag means going around `tauri dev`**: `npm run tauri dev -- -- -quick-switch` hands the argument to cargo, which fails on usage. Start vite first with `npm run dev`, then `cd src-tauri && cargo run -- -qs` — the debug build reads `devUrl`, so the frontend still hot-reloads. Note that a copy in `/Applications` competes for the same single-instance lock, so whichever of the two starts last quits itself.
- displayplacer is bundled in `src-tauri/binaries/` (universal binary + MIT license). At runtime `displayplacer_path()` prefers `Contents/Resources/binaries/` and falls back to PATH, so a development machine can also `brew install displayplacer` and use the system copy.
- **Do not run `cargo fmt`**: this repository is not rustfmt-clean, so one run reformats four or five unrelated files and mixes formatting noise into a feature commit. Hand-format new code to match its surroundings.
- Frontend code is **Options API** throughout — no `<script setup>`, no Composition API.

## Bundling and releasing

- `npm run tauri build` writes to `src-tauri/target/release/bundle/` (`.app` and `.dmg`). Binaries are universal (arm64 + x86_64) and ad-hoc signed, **not Apple-notarized**: the "Apple cannot verify" prompt on first launch is expected and takes one pass through System Settings → Privacy & Security → Open Anyway. If you do sign and distribute properly, `binaries/displayplacer` must be signed along with the app.
- **The version lives in three places**: `package.json`, `src-tauri/tauri.conf.json` and `src-tauri/Cargo.toml` (plus the `display-switch` entry in `src-tauri/Cargo.lock`). Both the About row and the update check read `version` from `package.json`, so a release tag must be `v<version>` (for example `v1.0.0`) — otherwise the app compares itself against something it will never match.
- Create the release on both hosts: GitHub `WitsonX/DisplaySwitch` and Gitee `Witson/DisplaySwitch`. Gitee mirrors commits only — releases and attachments are not mirrored, so they have to be published there separately. Until at least one host has a release, "Check for updates" can only report "No releases yet".

## Known traps

- `CGDisplayScreenSize` returns the whole mirror group's size while mirroring; it cannot be used as a per-display size.
- Bilingual error strings are runtime templates, so `format!` inline interpolation does not work — use `tr_fill`.
- Tray click coordinates are physical pixels while window size is logical; one division by `scale_factor` is mandatory.
- In the settings view at 380×520 the content is 498px tall against 469px of viewport: even with an empty setup list you scroll a little to see the whole Quit button, and any saved setup overflows it anyway. That is inherent to a fixed window height; we did not compress approved spacing just to make the empty state fit.
- Mirrored displays show no star for favorites — their resolution follows the target, so starring something there could never take effect.
- **A second double-click drags the app back to the foreground**: Tauri only exposes `set_activation_policy` on `App`, so calling it in `setup` is already late — at check-in LaunchServices registers the process as a normal foreground app (`lsappinfo` shows `type="Foreground"`). Double-clicking again does not spawn a process; it delivers a reopen event, and AppKit restores the policy from that registration, so the Dock icon stays. Adding `LSUIElement` to `src-tauri/Info.plist` makes the registration itself an agent (`type="UIElement"`), which removes both the startup flash and the stuck icon. To inspect: read `activationPolicy` from `NSWorkspace.shared.runningApplications` (0=Regular / 1=Accessory).
- **The first click after the panel reappears can feel dead**: macOS by default spends the first click on an inactive window activating that window, and this panel hides on blur, so it often reappears unfocused. `acceptFirstMouse: true` in `tauri.conf.json` delivers that first click straight to the webview.
