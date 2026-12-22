# WaveDesk

**WaveDesk** is a macOS-focused fork of [RustDesk](https://github.com/rustdesk/rustdesk)
maintained by MODIN COMPANY. It adds a few macOS quality-of-life features and a
distinct app identity, while staying as close to upstream as possible so it can
be rebased easily.

The fork keeps the diff from upstream intentionally small. All changes are
captured as a single patch (`patches/wavedesk.patch`) that can be re-applied to a
fresh upstream checkout with `scripts/apply-wavedesk.sh`.

---

## Features

### 1. Local desktop-switch passthrough (macOS + Windows)
While controlling a remote host, the keyboard hook normally forwards every
keystroke to the remote, so the **local** machine's "switch desktop" shortcuts
stop working. This feature optionally passes those shortcuts to the local OS
instead:

- **macOS:** `Ctrl + ←/→/↑/↓` → Mission Control / Spaces.
- **Windows:** `Win + Ctrl + ←/→` → virtual desktops, `Win + Tab` → Task View.

- Toggle: remote session toolbar → keyboard menu → **"Pass Ctrl+Arrow to local
  (Mission Control)"**. Off by default.
- **Instant toggle hotkey: `Ctrl + Shift + \`** — flips the option on/off mid
  session without opening the menu (handled in the grab loop, then consumed).
- Backed by the global local option `allow-ctrl-arrow-local`, read directly by
  the rdev grab loop (`src/keyboard.rs`). `Ctrl` is sent to both remote and
  local (to avoid an orphan modifier); only the arrow is withheld from the
  remote.
- Requires the keyboard grab (Input source 1 / Input Monitoring permission).

### 4. Mouse wheel sensitivity (per connection)
macOS emits many high-frequency momentum scroll events; sending one wheel tick
per event over-scrolls the remote. WaveDesk accumulates the raw scroll delta and
emits ticks proportional to the actual physical scroll distance, scaled by an
adjustable sensitivity.

- Adjust: remote session toolbar → mouse menu → **"Mouse wheel speed"**
  (10–300%, default 100%). Higher = more scroll per physical wheel movement.
- **Saved per connection** in the peer's flutter options
  (`sessionGetFlutterOption` / `sessionSetFlutterOption`, key `wheel-speed`), so
  each remote machine keeps its own setting. macOS uses a delta accumulator;
  Windows scales the discrete wheel ticks by the same percentage (default 100%
  leaves upstream behavior unchanged).
- Implemented in `flutter/lib/models/input_model.dart`
  (`onPointerSignalImage`, `updateWheelSpeed` / `setWheelSpeed`).

### 2. Always start remote session in full screen
New remote-desktop windows can start in full screen automatically.

- Toggle: **main window** Settings → General → Other → **"Always start remote
  session in full screen"** (next to "Open connection in new tab"). On by
  default.
- Option `start-remote-fullscreen` (default true; `option2bool` treats the
  unset value as on). Reuses the existing fullscreen path in
  `restoreWindowPosition()` (`flutter/lib/common.dart`) — the same
  `setFullscreen(true)` / `kWindowEventSetFullscreen` the toolbar's "Enter full
  screen" uses.
- The remote sub window is often not on screen yet when the option first
  fires, and macOS silently ignores a `setFullscreen` call issued too early;
  `setFullscreen()` also short-circuits once its cached flag is set, so a plain
  retry is a no-op. `setStartRemoteFullscreen()` therefore polls the real
  window state (`WindowController.isFullScreen` — the `window_manager` channel
  is not registered in sub windows) and re-applies with `force` (added to
  `stateGlobal.setFullscreen`; sent as `'force_true'` across windows) until the
  window actually enters fullscreen. Success is latched right after each apply
  so a deliberate user exit is not overridden, and on give-up the cached flag
  is resynced to the real windowed state.

### 3. Prompt for Input Monitoring on explicit input-source switch
When the user explicitly selects **Input source 1** (rdev grab), the app now
prompts for the "Input Monitoring" permission instead of failing silently
(`change_input_source` uses `is_can_input_monitoring(true)`). This is needed for
a separately-signed fork that doesn't inherit upstream's permission grant.

---

## Bug fixes (vs upstream)

These fix long-standing macOS issues that also affect upstream RustDesk. Each
was diagnosed to root cause and verified, not worked around.

### #1 — Keyboard input dead after reconnecting
- **Symptom:** occasionally, after entering / reconnecting to a remote session,
  the keyboard stops reaching the remote — **the mouse still works** — and only
  quitting and restarting the client recovers it.
- **Root cause:** macOS disables an active `CGEventTap` when its callback runs
  past the system timeout (`kCGEventTapDisabledByTimeout`, e.g. during the busy
  reconnect). rdev never handled that event, and the grab loop creates the tap
  **once per process**, so a disabled tap stayed dead until restart. The mouse
  keeps working because mouse → remote uses Flutter's separate pointer path, not
  the keyboard tap.
- **Fix:** vendored rdev (`libs/rdev`, pinned upstream commit `bfb285414`) — its
  macOS `raw_callback` now detects `kCGEventTapDisabledBy*` and re-enables the
  tap with `CGEventTapEnable(tap, true)`. Wired in via a Cargo
  `[patch."https://github.com/rustdesk-org/rdev"]`.

### #2 — Keyboard not released to the local Mac on focus loss (now upstream)
- **Symptom:** while typing to the remote, switching to a **local** Mac window
  (Cmd+Tab, clicking another window) keeps sending keystrokes to the remote —
  you cannot type into the local window.
- **Root cause:** on macOS the keyboard grab was gated **only by the mouse
  pointer being over the remote image** (`enterView` / `leaveView`); the global
  `CGEventTap` keeps capturing keys regardless of which app has focus. With the
  Flutter input source (Input source 2) the same hole existed in the key focus
  node, which was never released on blur.
- **Status:** the fork carried a local fix (release the grab in `onWindowBlur`)
  until upstream landed a comprehensive one in
  `eefd22b20 fix(macos): prevent remote keyboard focus leaks` (#15629):
  `_syncMacOSKeyboardGrab()` gates the grab on window / tab / lifecycle /
  primary-focus state, handles fullscreen Space switches and relative mouse
  mode, and drops the key focus node when input should not be active. The
  fork's own fix was **removed** in favour of it — calling `enterOrLeave()`
  outside that state machine desyncs its `_macOSInputActive` bookkeeping.

### #3 — Input source silently downgraded to 2 (and never restored)
- **Symptom:** the keyboard grab stops working with no visible cause — the
  Ctrl+Arrow passthrough toggle does nothing, and `Ctrl+Arrow` always triggers
  the **local** Mission Control even with the option off (nothing intercepts
  the shortcut any more). Restarting does not help; only manually switching
  the input source back to 1 does.
- **Root cause:** `init_input_source()` checked macOS Input Monitoring at
  startup and, when it was missing, **wrote `Input source 2` into the config**
  and returned. That is persistent: once written it survives restarts, so the
  grab stayed disabled even after the permission came back — e.g. after the
  app bundle was replaced by an update, which makes macOS re-evaluate the
  Input Monitoring grant.
- **Fix:** `src/keyboard.rs` — keep the user's configured source in the config
  and fall back **in memory only** (`GRAB_UNAVAILABLE`) for that run;
  `get_cur_session_input_source()` re-checks the permission and restores the
  grab (`IS_RDEV_ENABLED` + `start_grab_loop()`) by itself once it is granted.
- The toolbar toggle is also shown **disabled with "Requires Input source 1"**
  when the Flutter input source is active, instead of a switch that silently
  does nothing.

### #4 — Main window stranded off-screen after a monitor change
- **Symptom:** the main window (connection info, menus) was last positioned on
  a second display. Unplug that display — or switch to a different monitor
  layout — and the window sits outside every screen. It cannot be clicked,
  dragged or reached, so the app is effectively unusable until the config is
  hand-edited.
- **Root cause:** the saved window position was only sanity-checked **at
  startup** (`_adjustRestoreMainWindowOffset`). Nothing re-checked it when the
  display configuration changed while the app was running, and nothing brought
  the window back when it was raised from the tray or the Dock.
- **Fix:** `ensureMainWindowVisible()` (`flutter/lib/common.dart`) re-homes the
  window when less than 80x80 px of it overlaps any screen's `visibleFrame`,
  centring it on the screen the cursor is on. It runs
  - on every `windowOnTop(null)` — so the tray's **Open**, the Dock icon and a
    second launch all recover the window, and
  - on `didChangeMetrics()` in the main window (debounced 500 ms) — so
    unplugging a monitor re-homes it immediately.
- **Tray → "Show on current monitor"** forces the move even when the window is
  technically visible, for the case where it is on a monitor you are not
  looking at. It reaches the running instance through the url scheme
  (`<app>://show-here`), so it works no matter where the window is parked.

### #5 — Session window opened on the wrong monitor
- **Symptom:** the remote session window always opened on the primary display,
  no matter which monitor the main window was on. Worst on a display placed
  *above* the primary, where even an explicit request landed on the primary.
- **Root causes (three, all needed fixing):**
  1. `restoreWindowPosition()` skipped positioning entirely on macOS when
     "start in fullscreen" was on (`if (!isMacOS) await restoreFrame()`), so
     the window went fullscreen wherever it happened to be.
  2. The reuse path in `_newSession()` restores the position in the *main*
     process, so parameters carried inside the session message never reached
     it — a window that had been opened and closed before ignored the request.
  3. `window_size` reports screen rects **flipped against the topmost screen
     edge**, while `WindowController.setFrame()` takes raw Cocoa coordinates.
     Mixing them put the window on the wrong display.
- **The one that hid the rest:** desktop_multi_window's `setFrame` **animates**
  (`animate: true`). macOS picks the fullscreen display from the window's
  screen association, which has not settled while that animation runs — so the
  window visibly moved to the right monitor and then went fullscreen on the old
  one. Positioning now goes through `setWindowFrameNative` (Cocoa,
  un-animated), the same path the Dock menu uses, and the fullscreen retry loop
  re-asserts the frame until fullscreen actually takes on the target screen.
- **Behaviour:** a remembered position is still honoured (nothing moves for
  people happy with their layout); the main window's screen is used only when
  the remembered spot is on a display that is gone, or when the user picks
  **"현재 모니터에서 연결"** from the peer's menu.
- **Trap worth remembering:** `setWindowFrameNative` moves the window of the
  *engine that invokes it*. `restoreWindowPosition()` also runs in the **main**
  window's engine (the reuse path in `_newSession`) while targeting a sub
  window, so the native call is gated on `kWindowId == windowId` — without that
  gate it resized the main window to the session window's frame.
- A frame recorded while the session was fullscreen/maximized is screen-sized,
  not a windowed size; restoring it made the window balloon on the way into
  fullscreen, so it is only applied when `isFullscreen`/`isMaximized` are false.
- The remembered position is now applied on macOS too. Upstream skipped it
  there, so a session last used on another display came back on the primary
  one — nothing had moved the window, and macOS starts fullscreen on whichever
  screen the window occupies.
- The new position is persisted the moment the window is moved, while it is
  still windowed: once fullscreen, every save falls back to `setPreFrame()`,
  which rewrites the OLD position, so a session killed while fullscreen came
  back on the previous display. Written directly to both the global and the
  per-peer key — `saveWindowPosition()` routes the per-peer copy through
  `kWindowEventGetRemoteList`, which is not answerable that early, and
  `restoreWindowPosition()` prefers the per-peer value.
- Leaving the remote image snapped the remote cursor to the nearest screen edge
  (`tryMoveEdgeOnExit`), which pops the remote Dock open. That belongs to edge
  scrolling but ran on every exit — including one caused by a local Space
  switch — so it is now gated on `useEdgeScroll`. View-style refreshes
  (`updateViewStyle`) likewise re-sent a stale `lastMousePos`; that is now
  skipped unless the pointer really is on the image, and without edge
  scrolling.

### 5. Send Alt+Ctrl+Arrow to the remote as Ctrl+Arrow
`Alt + Ctrl + Arrow` reaches the remote as a plain `Ctrl + Arrow`, so a remote
macOS runs Mission Control / Spaces. Complements feature 1 rather than
replacing it: bare `Ctrl + Arrow` can still drive the LOCAL desktop, so both
sides are usable at once instead of having to pick one.

- Toggle: remote session toolbar -> keyboard menu, under the Ctrl+Arrow item.
  On by default (`alt-ctrl-arrow-to-remote`, no `allow-`/`enable-` prefix).
- macOS binds nothing to `Ctrl+Alt+Arrow`, so unlike a bare `Ctrl+Arrow` the
  local WindowServer never claims it before the event tap sees it.
- In map mode modifiers travel as their own key events, so Alt is released on
  the remote (synthesised from the last physical Alt press) before the arrow is
  forwarded. Ctrl is re-pressed at the same time: releasing the grab releases
  every key on the remote, so a Ctrl the user never let go of could be up on
  the far side.
- Detection asks macOS for the real modifier state
  (`CGEventSourceFlagsState`) rather than the tracked `MODIFIERS_STATE`, which
  only advances while keys are being forwarded — i.e. not while the grab is
  released.
- Forwarded even when the grab is not engaged, provided the app is frontmost:
  the grab can stay off for many seconds after a local Space switch (it waits
  for the pointer to be over the remote image again) and everything typed in
  that window was being dropped. Frontmost is the safety gate.

### #6 — Windows: flicker / resize loop after a reconnect
- **Symptom (Windows only):** after a connection retry the session flickered
  and grew/shrank roughly once or twice a second, and a window that opened
  fullscreen dropped back to a slightly smaller frame.
- **Root cause:** the start-in-fullscreen retry loop added for macOS ran on
  every platform. It re-asserts the target frame and re-applies fullscreen with
  `force` up to 24 times. On macOS that is needed (fullscreen is a Space
  transition that silently drops early requests); on Windows the plugin's
  `SetFullscreen` saves and re-applies window styles on every call, so the
  repeats *were* the flicker, and the frame re-assert pulled the window out of
  fullscreen to the restored size.
- **Fix:** the retry loop, the frame re-assert and the screen-targeting are
  macOS-only. Windows and Linux keep upstream's behaviour — restore the frame,
  then ask for fullscreen once.

### Server-side memory leak while being controlled
- **Symptom:** when this Mac is **controlled** (server role), memory grows
  steadily — past 2 GB after about a week. `ps` RSS looks small because most of
  the leak is swapped out; the real `phys_footprint` is the leak.
- **Root cause:** the server polls the displays and the cursor **continuously**
  (`server::display_service::check_update_displays`, cursor-change detection).
  Those polls call Cocoa / CoreGraphics APIs (`BackingScaleFactor`, display
  geometry, `NSCursor` / `NSImage` / `TIFFRepresentation`) that return
  **autoreleased** objects, but the polling threads have **no autorelease
  pool**, so the temporaries are never drained and accumulate forever
  (~448 bytes per display query).
- **Fix:** wrap the macOS display / cursor query paths in an autorelease pool —
  `libs/scrap/src/quartz/{ffi.rs,display.rs}` (`Display::scale/width/height`, via
  the objc runtime `objc_autoreleasePoolPush/Pop`, no new dependency) and
  `src/platform/macos.rs` (`unsafe_get_cursor`'s `get_cursor_id` call). The
  cursor half is now upstream (1.5.x: `get_cursor` reads only the cursor seed,
  inside an autorelease pool), so the fork dropped its own version.
- **Verified** with `MallocStackLogging` + `malloc_history`: the leaking path
  grew **+468 live allocations per connect/disconnect cycle** before the fix and
  **0** after; footprint stays flat.

---

## Branding & identity

| Aspect | Upstream | WaveDesk |
|---|---|---|
| App name (Dock/Finder/menus/window) | RustDesk | **WaveDesk** |
| Bundle id (macOS TCC identity) | `com.carriez.rustdesk` | **`com.modin.rustdesk`** |
| Signing | RustDesk team | **Developer ID: MODIN COMPANY (8AC9KUZJ5P)** |
| App icon | RustDesk | WaveDesk wave icon (`flutter/macos/Runner/AppIcon.icns`) |
| **Connection settings** (peers/IDs/passwords) | — | **Shared with installed RustDesk** |

Key design points:

- **Settings are shared** with an installed RustDesk on the same machine because
  the config path is derived from the Rust `APP_NAME` ("RustDesk") and `ORG`
  ("com.carriez"), which are intentionally left unchanged. Only the *displayed*
  name is changed.
- **TCC permissions are independent** (Accessibility, Input Monitoring, Screen
  Recording) because the bundle id and signing certificate differ. WaveDesk must
  be granted these permissions separately — they cannot be inherited from a
  differently-signed app. The grant persists across rebuilds because the
  Developer ID designated requirement (`com.modin.rustdesk` + team `8AC9KUZJ5P`)
  is stable.
- The Swift module name is kept as `RustDesk` (`PRODUCT_MODULE_NAME = RustDesk`)
  so `MainMenu.xib`'s `customModule="RustDesk"` still resolves while
  `PRODUCT_NAME = WaveDesk` renames the executable / `.app`.

---

## Files changed vs upstream

- `src/keyboard.rs` — Ctrl+Arrow passthrough + global option; `Ctrl+Shift+\`
  toggle hotkey; input-source prompt.
- `flutter/lib/common.dart` — start-in-fullscreen; `getWindowName()` → "WaveDesk".
- `flutter/lib/common/widgets/toolbar.dart` — Ctrl+Arrow keyboard-menu toggle.
- `flutter/lib/desktop/pages/desktop_setting_page.dart` — fullscreen setting;
  About page WaveDesk version + releases link.
- `flutter/lib/desktop/pages/remote_page.dart` — macOS grab release on window
  focus loss / re-grab on focus (keyboard fix #2).
- `flutter/lib/models/input_model.dart` — macOS wheel accumulator + sensitivity.
- `flutter/lib/models/model.dart` — load wheel speed on session attach.
- `flutter/lib/common/widgets/dialog.dart` — "Mouse wheel speed" dialog.
- `flutter/lib/desktop/widgets/remote_toolbar.dart` — wheel-speed menu item.
- `flutter/lib/consts.dart` — option keys; wheel-speed bounds.
- `src/lang/en.rs`, `src/lang/ko.rs` — UI strings; permission prompts → "WaveDesk".
- `flutter/macos/Runner/Info.plist` — CFBundleName/DisplayName/URLName.
- `flutter/macos/Runner/Configs/AppInfo.xcconfig` — PRODUCT_NAME, PRODUCT_MODULE_NAME, bundle id.
- `flutter/macos/Runner.xcodeproj/project.pbxproj` — bundle id; deployment
  target 12.0 (Xcode 27 minimum).
- `flutter/macos/Podfile` (+ `Podfile.lock` checksum) — pods' deployment
  target 12.0 (Xcode 27 minimum).
- `flutter/macos/Runner/AppIcon.icns` — WaveDesk icon.
- `docs/macos-local-passthrough.md` — feature design notes.

Bug-fix changes (see **Bug fixes** above):

- `libs/rdev/` (vendored fork of `rustdesk-org/rdev` @ `bfb285414`) +
  `Cargo.toml` `[patch]` — re-enable the macOS `CGEventTap` after the system
  disables it (keyboard fix #1).
- `libs/scrap/src/quartz/ffi.rs`, `libs/scrap/src/quartz/display.rs` —
  autorelease pool around `Display::scale/width/height` (memory-leak fix).
- `src/platform/macos.rs` — `is_app_active()` (frontmost check for the
  Alt+Ctrl+Arrow chord). The cursor-poll leak fix is upstream now.

---

## Updating from upstream

When upstream RustDesk changes, re-apply the fork on a fresh checkout:

The patch's current base is upstream **`a43ac7886`** on `master` (tag 1.5.5
plus 80 commits; merged into the fork as 1.5.5.2). Earlier bases: `115f0e8cb`
(tag 1.5.5 plus 39 commits, fork 1.5.5.1), `669cb8ac6`
(tag 1.5.3 plus 38 commits, fork 1.5.3.1), `cda384733`
(tag 1.5.1 plus one commit, fork 1.5.1.2), `074006386`
(pre-1.5.1-tag master, fork 1.5.1.1), `630b53110`
(post-1.4.9, for the macOS keyboard-focus fix #15629). Check out that upstream
version first, then apply:

```bash
# in a fresh upstream checkout at the tracked version
git checkout a43ac7886        # current base; bump when rebasing onto a newer tag
./scripts/apply-wavedesk.sh
```

The script applies `patches/wavedesk.patch` (a `git diff --binary` of all fork
changes vs the base tag, including the vendored `libs/rdev`, generated bridge
files, and the icon). Regenerate the patch after committing new fork changes:

```bash
git diff --binary a43ac7886..HEAD -- . ':!patches' > patches/wavedesk.patch   # <base-tag>..HEAD
```

---

## Build & sign (macOS arm64)

See the build steps in the project memory / `docs/`. In short:

```bash
# 1. native deps (vcpkg), bridge codegen, submodules — one-time
# 2. cargo build
VCPKG_ROOT=~/vcpkg MACOSX_DEPLOYMENT_TARGET=10.14 \
  cargo build --locked --features hwcodec,flutter --release
cp target/release/liblibrustdesk.dylib target/release/librustdesk.dylib
#    Xcode 27.2's ld rejects the dylib that rustc's own strip (profile
#    `strip = true`) writes: "mis-aligned LINKEDIT string pool". Build it with
#    CARGO_PROFILE_RELEASE_STRIP=false and run `strip -x` on it yourself.
# 3. flutter build (Flutter 3.24.5)
#    The app's macOS deployment target is 12.0 (Runner project + Podfile):
#    Xcode 27 rejects anything lower. A universal build also needs Rosetta
#    (Flutter 3.24.5's x64 gen_snapshot is an Intel binary).
( cd flutter && flutter build macos --release )   # -> WaveDesk.app
cp -rf target/release/service \
  flutter/build/macos/Build/Products/Release/WaveDesk.app/Contents/MacOS/
# 4. sign + notarize
codesign --force --deep --options runtime --timestamp \
  --entitlements flutter/macos/Runner/Release.entitlements \
  --sign "Developer ID Application: MODIN COMPANY (8AC9KUZJ5P)" WaveDesk.app
```
