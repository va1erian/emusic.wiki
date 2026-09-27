# macOS Port

**Status:** in progress. P0 (workspace compiles off Windows + macOS CI) is
merged; P1 (window chrome) is in review. projectM on macOS is scoped as P2b
below and is deferrable.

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
- `xui-gpu` / `xui-canvas::GlWidget` for a portable OpenGL surface (see P2b).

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

## P2b — projectM visualization on macOS (feasible, deferrable)

**Verdict: feasible, and no fork of libprojectM is needed.** Upstream
libprojectM 4.x builds and runs on macOS: its CMake targets OpenGL Core 3.3
through Apple's OpenGL framework (no GLEW off Windows; `ENABLE_GLES` is
rejected on macOS), its CI produces `arm64`/`x86_64` shared/static builds plus
optional `projectM-4.framework` bundles, and it can render "to a dedicated
OpenGL context or a texture". The blockers are entirely in emusic's seams and
packaging, not in projectM.

This is **not required for the port** and can be deferred: without it macOS
falls back to the existing portable CPU plasma (`emusic-milkdrop`), exactly as
Windows does when the DLLs are missing. It should be its own issue once P2/P3
land.

### Why it does not work today

- The engine is bound to a **Windows WGL context**: `emusic-projectm` reads its
  current-context id with `wglGetCurrentContext` and loads `opengl32.dll`
  (`ffi/mod.rs`). Off Windows `Libs::current_context()` returns `None`, so
  `Instance::create` always fails with `NoCurrentContext` and the frontend
  draws the placeholder.
- The loader only knows **Windows names**: `projectM-4.dll`,
  `projectM-4-playlist.dll`, `glew32.dll` (`ffi/loader.rs`). Windows projectM
  4.1 resolves GL through GLEW; macOS links the OpenGL framework directly, so
  there is no GLEW dylib.
- The only projectM surface is `views/projectm/`, built on `win32ui`'s
  `Renderer::Gl`/`CustomWidget`. The Canvas branch has no projectM surface yet —
  the Canvas `Visualization` view is currently the preset browser only
  (#301/#371).

### The portable GL seam already exists

`xui` already ships the plumbing, and it is portable:

- `xui-gpu` (`GlContext` + `GlSurface`) owns the frame lifecycle and an
  **offscreen FBO + readback** path for compositing a GL widget into a software
  surface.
- `xui-canvas::GlWidget` (`paint` software fallback, `paint_gl`, `gl_teardown`)
  is installed with `WinitBackend::set_gl_content_on(node, …)` (fills one node's
  pane, laid out like any widget) or `set_gl_content` (covers the whole client
  area).
- `xui-canvas` creates its context through `glutin`, and its `preference()`
  already has a macOS `DisplayApiPreference::Cgl` branch requesting a
  Core-profile 3.3 context — exactly projectM's requirement.

So the frame plumbing is done; the gap is the app-side widget and the loader.

### Options for providing projectM

| Option | Use | Verdict |
| --- | --- | --- |
| **A. Bundle a source-built `libprojectM-4.dylib` + `libprojectM-4-playlist.dylib`**, hosted in a `GlWidget` on the Canvas backend | Production; mirrors the Windows "dylibs next to the exe" model | **Recommended** |
| **B. macOS framework bundle** (`ENABLE_MACOS_FRAMEWORK=ON`, `projectM-4.framework`) | Production, if frameworks are preferred in `emusic.app/Contents/Frameworks` | Alternative to A |
| **C. Homebrew / system libprojectM** | Dev and CI smoke only | Not for shipping: `brew install projectm` is 3.1.12 (old API); `--HEAD` is 4.x |
| **D. Static-link libprojectM into the binary** | Simplest to ship | Avoid: LGPL-2.1 expects a replaceable shared library, which the runtime-load design exists for |
| **E. Native `NSOpenGLView`/`CAOpenGLLayer` child pinned to the region** | Mirrors the Win32 child-window model | Unnecessary: the `GlWidget` seam already composites, and it avoids new `unsafe` Objective-C |
| **F. GLES via ANGLE/Metal** | Getting GLES on macOS | Not needed: projectM rejects `ENABLE_GLES` on macOS; desktop OpenGL 4.1 Core is available |
| **G. Upstream `projectm` crate from crates.io** | Reuse an existing binding | Conflicts with the runtime-loaded LGPL wrapper and the typed `emusic-projectm` API |
| **H. Ship the CPU placeholder only** | Fallback / interim | Already works; acceptable if P2b is dropped |

### Work items (proposed issue)

1. **Make `emusic-projectm` context-agnostic off Windows.** Replace
   `wglGetCurrentContext`/`opengl32.dll` with a backend-supplied opaque context
   id (add `GlContext::context_id()` to the xui seam, backed by
   `CGLGetCurrentContext` inside `xui-canvas`). Keep the `NoCurrentContext` /
   `WrongContext` guards unchanged.
2. **Platform loader.** In `ffi/loader.rs` add the macOS names
   (`libprojectM-4.dylib`, `libprojectM-4-playlist.dylib`; no GLEW), searched in
   `EMUSIC_PROJECTM_DIR`, then `emusic.app/Contents/Frameworks/`, then a
   `projectm/` folder next to the executable. Set `LC_ID_DYLIB`/`@rpath` so the
   playlist dylib resolves the core one.
3. **Port the surface to `GlWidget`.** Keep `views/projectm/engine.rs`,
   `feed.rs`, `presets.rs`, `grace.rs`; swap the `win32ui::CustomWidget` shell
   for an `xui_canvas::GlWidget` installed with `set_gl_content_on`. Create the
   instance in `paint_gl`, free it in `gl_teardown`, and let the offscreen
   readback composite it into the Canvas painter.
4. **Packaging.** Build `libprojectM` `v4.1.x` with
   `-DBUILD_SHARED_LIBS=ON -DENABLE_PLAYLIST=ON -DCMAKE_OSX_ARCHITECTURES=arm64;x86_64`
   and Developer-ID/ad-hoc sign the dylibs. Never commit them (the same rule as
   the BASS and projectM DLLs).
5. **Verification.** Reuse the Windows harness idea: load the dylibs, create an
   instance, render N non-black frames, drain `PresetSwitched`, then `destroy`
   with the context current. Extend the `xui-canvas` GL test to cover the CGL
   path.

### Risks

- **macOS OpenGL is deprecated** (frozen at 4.1 Core, still functional).
  projectM has no Metal/wgpu backend, so macOS support is accepted technical
  debt.
- **LGPL-2.1:** shipping dylibs is only fine with replaceability; document the
  upstream source and the exact build command next to the binaries.
- **Hardened runtime / notarization:** loading third-party dylibs and reading
  preset folders can trip sandbox rules; validate the signed `.app`.
- **CGL on Apple Silicon** (Core 3.3 profile, FBO readback) must be smoke-tested
  early; the seam compiles for it but has so far only run on Windows/Linux.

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
