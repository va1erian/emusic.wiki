# Android client — implementation plan

> **Status:** decided / in progress.
> **Base branch:** `feat/381-emusic-server` (the server + `emusic-client` are
> implemented there; the desktop *Homelab Server* UI is not wired yet).
> **Scope of this plan:** the **Android client only**, against the existing
> documented HTTP API (`docs/server.md`). Server-side rendering is a follow-up
> (see [Deferred work](#8-deferred-work)).

This refines the [exploratory plan](Android-Server-Client) into a concrete,
committed scope.

## 1. Goal & non-goals

**Goal.** A small, native, modern Android app that pairs with an
`emusic-server`, delta-syncs the library, browses it, and **streams standard
formats with Range/seek**, reusing the Rust core (`emusic-client`) rather than
re-implementing the protocol.

**Non-goals (this branch).**

- No local library scanning; the app is *server-only*.
- No visualisers / channel inspection / trackers.
- No on-device SID/module/MIDI engines.
- No server `/render` endpoint or `crates/render` (deferred).
- No `armeabi-v7a`, no Compose Multiplatform.

## 2. Decisions

| Decision | Choice | Rationale |
| --- | --- | --- |
| Specialized formats | **Server render (Path A), deferred** | Keeps sound identical to desktop with the least new native code; avoids the cRSID/clang blocker. |
| Rust ↔ Kotlin bridge | **uniffi** | Typed generated Kotlin over `emusic-client`; one protocol implementation; host-testable. |
| Playback | **Media3 ExoPlayer** | Native decoding, media session/notification, custom `DataSource` for bearer + Range. |
| Rust core | `emusic-mobile` (`crates/mobile`) | Thin uniffi wrapper over `emusic-client`; no Win32/BASS/SQLite. |
| ABIs | **`arm64-v8a` + `x86_64`** | Real devices + x86_64 emulator for local testing. |
| Worktree | `E:\repos\emusic-android` | Branch `feat/android-server-client` from `origin/feat/381-emusic-server`. |

## 3. Architecture

```
+---------------------------- Android phone ----------------------------+
|  Compose UI  |  Media3/ExoPlayer  |  MediaSessionService (background) |
|              |  custom DataSource: bearer token + Range                |
|  Kotlin  <-> uniffi  <->  emusic-mobile (Rust)                        |
|                              |                                        |
|                     emusic-client: pair / refresh / sync / cache      |
|                     app-private storage (synced library)              |
+-----------------------------|----------------------------------------+
                              | HTTPS + WS (PASETO bearer)
+-----------------------------v----------------------------------------+
|                         emusic-server                                  |
|  existing API:  sync / stream (raw + Range) / art / songlengths / ws   |
+------------------------------------------------------------------------+
```

Standard audio (`aac/aif/aiff/flac/m4a/mp3/ogg/opus/wav`) uses
`GET /tracks/{id}/stream` with HTTP Range; Media3 decodes it natively.
Specialized tracks arrive with `specialized: true` and are surfaced as
"needs server render" until `/render` lands.

## 4. Module layout

```
android/            Gradle project (single :app module)
  app/              Kotlin: Compose UI, Media3, MediaSessionService, bearer DataSource
crates/mobile/      emusic-mobile: uniffi wrapper over emusic-client (host-testable)
.github/workflows/  android.yml -> debug + release APK artifact
```

`crates/*` is the cargo workspace member glob; `emusic-mobile` therefore builds
on the host too (`cargo test -p emusic-mobile`). The Gradle project lives under
`android/`, a first-class module of the emusic project, not a cargo crate.

## 5. Rust core API (`emusic-mobile`)

uniffi-exported surface, deliberately small:

- `pair(base_url, code, device_name)` → persists credentials
- `auth_state(base_url)` / `disconnect(base_url)`
- `sync(base_url)` → changed tracks + tombstones + `version`
- `library(base_url, query)` → page of `TrackView`
- `stream_url(base_url, track_id)` → authenticated `/stream` URL
- `render_url(base_url, track_id, subtune)` → reserved for the deferred endpoint
- `download(base_url, track_id)` → local path

Storage dirs are injected from Kotlin (`filesDir`) via
`CredentialStore::with_dir` / `TrackCache::with_root`; `emusic-client`'s
`dirs`-based defaults do not work on Android and `EMUSIC_DATA_DIR` cannot be
set without `unsafe`, so explicit paths are mandatory.

## 6. App behaviour

- **Pairing:** server mints the 6-digit code (`emusic-server pair` or
  `POST /devices/pairing-codes`); the Rust core generates the Ed25519 keypair,
  calls `POST /auth/pair`, stores device id + token.
- **Sync:** full sync on first run, then `?since_version` deltas into
  app-private storage.
- **Library screens:** Albums / Artists / Tracks / Search, plus a server/status
  indicator (mirrors the desktop *server-only* model).
- **Playback:** custom Media3 `DataSource` injects `Authorization: Bearer …`
  and forwards `Range`; queue, repeat, shuffle; foreground media session,
  audio focus, lock-screen / Bluetooth controls.
- **Offline:** download tracks into app storage (evictable).

## 7. Phases

| Phase | Deliverable | Exit criteria |
| --- | --- | --- |
| **P0** | Worktree/branch from `origin/feat/381-emusic-server`; NDK + `cargo-ndk` + rust Android targets installed | Clean worktree; `cargo ndk` works |
| **P1** | `crates/mobile` uniffi wrapper; cross-compiles `arm64-v8a` + `x86_64`; uniffi Kotlin generated; host tests | `cargo test -p emusic-mobile` + `cargo ndk -t … build -p emusic-mobile` |
| **P2** | `android/` Compose app: pairing, sync, browse, play standard audio via Media3 | Phone/emulator plays an MP3/FLAC from the test server |
| **P3** | CI: `android.yml` builds debug + release APK artifacts | APK downloadable from CI |
| **P4** | Background service, offline downloads, revocation/disconnect, error surfacing | Daily-driver usable on a LAN |

## 8. Deferred work

Tracked separately (not in `feat/android-server-client`):

1. **Server render** — `crates/render` + `GET /tracks/{id}/render`:
   - SID → `emusic-sid` (cRSID); modules → libopenmpt; MIDI → rustysynth +
     operator SoundFont; PCM → FLAC (`flacenc`). Rendition cache + bounded
     worker pool; `202`/`?wait=1`; `renderable` / `renditions` on `TrackView`.
   - **cRSID caveat:** GCC nested functions need an executable stack on Linux;
     fallback is libsidplayfp/libresid (GPL) server-only.
2. **Legacy lossless on Android** — `ape` / `mpc` / `wv` are standard (`/stream`)
   but Media3 cannot decode them. Accepted gap for now; the render path should
   eventually transcode them to FLAC too.
3. **`armeabi-v7a`**, on-device engines (hybrid B3), visualisers.

## 9. Risks

- `ureq` TLS backend (`ring` / `aws-lc-rs`) under the NDK — validate in P1.
- AGP / Gradle / JDK compatibility (local JDK 25 breaks many AGP versions; CI
  pins a supported JDK).
- The SDK platform available locally is the `android-37.0` preview.
- Credentials are plain JSON in app-private storage; Android Keystore wrapping
  is a later hardening step.
- No tracking issue number yet; the PR body needs `Closes #<issue>`.

## 10. Verification matrix

| Requirement | Mechanism | Area |
| --- | --- | --- |
| Pair/sync identical to desktop | Shared `emusic-client` + its e2e suite | `emusic-mobile`, `crates/client` |
| Standard audio streams with seek | `/stream` Range + Media3 `DataSource` | `stream_routes.rs`, `:app` |
| Core untouched | No Android target for `bass` / `sid` / `player` / `ui` | workspace features |
| APK builds in CI | `android.yml` (NDK + cargo-ndk + uniffi + Gradle) | `.github/workflows` |
