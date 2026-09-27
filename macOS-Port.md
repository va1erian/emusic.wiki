# macOS Port

**Status:** proposal / design. Not implemented.

A plan to bring emusic to macOS **from the same codebase**, keeping the Windows
build and behaviour unchanged. Windows keeps the portable `xui_core` widget
layer, `Win32Backend`, the Acrylic backdrop and the custom caption; macOS uses
`xui_canvas::WinitBackend` (winit + softbuffer + tiny-skia).

Scope: **emusic only.** No Linux, no esmail, and no declarative form layer in
this effort.

## Confirmed decisions

- **Audio:** reuse BASS via `libbass.dylib` (closest to the Windows path).
- **Window chrome:** native macOS decorations (traffic lights); emusic's custom
  caption and its own min/max/close buttons are suppressed on macOS.
- **SID:** force a GCC-compatible compiler on macOS so vendored cRSID builds.
- **xui changes:** add Command/primary-modifier support and canvas resize
  regions now; real macOS vibrancy (blur) is a later follow-up.

## Current state

emusic's UI is **already portable**: it uses explicit `Rect`s and
`ui.apply_moves`, not the Win32-native layout macros, and every widget is an
`xui_core` widget. `crates/app/src/main.rs` already has a `run_canvas` path
behind `cfg(any(not(windows), feature = "canvas"))`, and
`crates/app/src/window.rs` builds a portable `PlatformSpec`. The blockers are
**build/crate-graph and OS services, not the UI**.

Relevant seams already in place:

- `emusic_platform::ShellIntegration` (+ `NullShell`) for OS shell services.
- `emusic_player::AudioBackend` / `BackendChannel` for playback.
- `xui_core::backend::Backend` for the UI backend.

## P0 — Make the workspace compile on macOS (blocking)

1. **Gate `winshell` to `cfg(windows)`** in `crates/ui/Cargo.toml` and
   `crates/library/Cargo.toml`; add non-Windows fallbacks for `IpcBridge`
   (`ui/src/backend/ipc.rs`), `handle_ipc_message` (`ui/src/shell/mod.rs`) and
   `is_remote_root` (`library/src/watch/remote.rs`). This is the largest single
   blocker: `winshell` is depended on unconditionally but its source is
   Windows-only.
2. **SID build:** in `crates/sid/build.rs`, select a GCC-compatible compiler on
   macOS (Homebrew `gcc`); keep the existing Windows MinGW path. Upstream cRSID
   uses GCC nested functions that Apple clang does not implement.
3. **Exclude/gate `crates/win32ui-demo`** (unconditional Windows-only `win32ui`
   git dependency) from non-Windows workspace builds.
4. **Gate the `projectm` DLL loader** to Windows (latent today).
5. Add `[target.'cfg(target_os = "macos")'.dependencies]` where needed.

Acceptance: `cargo check --workspace --all-targets` passes on macOS, and the
Windows build/tests are unchanged.

## P1 — Window chrome and shell on canvas

1. **`window_spec` becomes per-OS** (`crates/app/src/window.rs`):
   - Windows: `Backdrop::Acrylic`, `Decorations::None`, `caption_inset(36)`
     (unchanged).
   - macOS: `Decorations::System`, `caption_inset(0)`, `Backdrop::Opaque` (the
     canvas backend has no blur yet).
2. **Custom caption suppressed on macOS** where it is suppressed on Windows
   today (`views/top_bar.rs`, `app/layout.rs`), so the native title bar is the
   only chrome. `WindowChrome` (`set_drag_region`, `minimize`,
   `toggle_maximize`) continues to go through the backend trait.
3. **Menu bar:** keep the in-window portable `Menu::bar` on macOS for one code
   path; winit also installs the standard macOS app menu (Cmd-Q). A native app
   menu (About/Settings) is an optional follow-up.
4. **xui additive changes:**
   - Document/alias `Modifiers.win` as Super/Meta/Command — the canvas backend
     already maps winit `super_key` to it (`xui-canvas/backend/app/mod.rs`).
   - Add resize-region support to `WinitBackend` (winit `drag_resize_window`
     plus a portable region API) so a borderless canvas window is resizable
     like the Win32 one. Not strictly required with native macOS decorations,
     but it makes the canvas backend Windows-like.
5. Verify with `OffscreenBackend` snapshots and a live `--features canvas`
   smoke run.

## P2 — macOS shortcuts and audio

1. **Shortcuts:** resolve the primary modifier per OS (Command on macOS, Ctrl on
   Windows) in the toolkit-agnostic shortcut table
   (`crates/ui/src/state/shortcuts.rs`) so `Cmd+…` matches the Windows
   `Ctrl+…` actions.
2. **BASS on macOS** (`crates/bass`):
   - load `libbass.dylib` (and `libbassmidi.dylib` etc.) with macOS naming;
   - use UTF-8 paths and drop `BASS_UNICODE` on macOS;
   - keep `emusic_player::AudioBackend`/`BackendChannel` unchanged; touch only
     the loader/encoding seams.
   - Ship the macOS BASS libraries under the existing licence arrangement (the
     DLLs/dylibs are never committed).

## P3 — Services, bundle, polish

1. **`platform/src/mac/`** implementing `ShellIntegration` (start with
   `NullShell`, then media keys / Now Playing via `souvlaki`, which supports
   macOS).
2. **Single-instance/IPC and file associations:** already skipped on
   non-Windows (`main.rs` `cfg(not(windows))` path); leave as functional
   follow-ups (a lock file or app-bundle registration later).
3. **Clipboard / host actions:** port "Copy path"/"Open file location" through a
   small portable host seam, or keep the existing stubs.
4. **`.app` bundle:** `Info.plist`, `.icns`, minimum macOS version,
   `CFBundleDocumentTypes` for audio. `XUI_BACKEND=canvas` selects the backend.

## P4 — CI, docs, verification

1. Add a `macos-latest` job to emusic CI: `cargo fmt --all --check`,
   `cargo check`, `clippy`, tests, and an auto-close `--features canvas` smoke
   run. Keep the Windows job identical.
2. Add a macOS screenshot to the existing workflow; document macOS setup (BASS
   dylibs, GCC, bundle).

## Guardrails

- **No behaviour change on Windows.** Every difference lives behind `cfg` or an
  existing trait.
- Keep the emusic UI source and layout code identical across OSes; the only
  differences are backend selection, the primary shortcut modifier, and
  unavailable OS services.
- Only additive changes in `xui-canvas` (modifier docs, resize regions);
  `Win32Backend` untouched.

## Risks

- `winshell` call sites are spread across `ui`, `library` and `main`; P0 is the
  only sizable refactor.
- Reusing BASS on macOS depends on Un4seen's macOS dylibs and their
  Unicode/plugin differences — test early.
- Native macOS decorations change the top-bar/caption layout assumptions
  (`caption_inset`, `cfg!(windows)` branches); verify the main window and every
  secondary window/dialog.

See also: [Declarative Forms (RON)](Declarative-Forms).
