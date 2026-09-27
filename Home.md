# emusic wiki

Project documentation for **emusic**, a Windows music player & library in Rust
with a native Win32 UI (audio via BASS), plus its homelab companion
**emusic-server**.

## Pages

- [Android server-only client — exploratory plan](Android-Server-Client) —
  streaming a homelab library to a phone, including SID, tracker modules and
  MIDI.
- [Android client — implementation plan](Android-Client-Plan) — the committed
  scope, decisions and phases for the phone client.
- [Declarative Forms (RON)](Declarative-Forms) — describing emusic's forms as
  RON documents built on the portable `xui-core` widget layer.
- [macOS Port](macOS-Port) — bringing emusic to macOS from the same codebase via
  the `xui-canvas` backend.
- [Gapless playback](Gapless-Playback-Plan) — investigation and phased plan for
  removing the silence between consecutive tracks.

## In-repo docs (canonical)

- [Server operator guide](https://github.com/va1erian/emusic/blob/main/docs/server.md)
- [Server architecture & design](https://github.com/va1erian/emusic/blob/main/docs/server-design.md)
- [Agent workflow](https://github.com/va1erian/emusic/blob/main/docs/agent-workflow.md)
- [Sandbox testing](https://github.com/va1erian/emusic/blob/main/docs/sandbox-testing.md)
- [Win32 UIA](https://github.com/va1erian/emusic/blob/main/docs/win32-uia.md)
- [Visualizer](https://github.com/va1erian/emusic/blob/main/docs/visualizer.md)
- [projectM](https://github.com/va1erian/emusic/blob/main/docs/projectm.md)
- [Installer](https://github.com/va1erian/emusic/blob/main/docs/installer.md)
- [Performance baseline](https://github.com/va1erian/emusic/blob/main/docs/perf-baseline.md)
