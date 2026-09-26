# Android server-only client — exploratory plan

> **Status:** exploration / RFC. Nothing here is implemented yet.
> **Scope:** a phone app that plays an [`emusic-server`](https://github.com/va1erian/emusic/blob/main/docs/server.md) library over the
> network, including the uncommon formats (SID, tracker modules, MIDI), without
> ever scanning local files. The desktop core stays as-is.

## 1. Goal & non-goals

**Goal.** Turn a phone into a player for a homelab `emusic-server` — the same
library the desktop app already syncs and streams — with correct playback of
`.sid`/`.psid`, `.mod`/`.xm`/`.it`/`.s3m`/`.mo3` and `.mid`/`.midi`, not just
MP3/FLAC/OGG.

**Non-goals (initially).**

- No local library scanning on Android; the app is *server-only*.
- No trackers/visualisers/channel inspection on the phone; that stays a desktop
  feature.
- No rewrite of the desktop UI or the audio pipeline.
- No attempt to make `crates/bass` or `crates/sid` compile for the Android NDK
  unless we choose the on-device option deliberately.

## 2. What already exists and can be reused

| Piece | Location | Reuse on Android? |
| --- | --- | --- |
| Device pairing, PASETO tokens, refresh, revoke | `crates/server/src/auth/` | Yes — protocol unchanged |
| Sync delta API, tombstones, `version` | `crates/server/src/api/library_routes.rs` | Yes |
| Range streaming for standard audio | `crates/server/src/api/stream_routes.rs` | Yes |
| Raw specialized delivery + `specialized` flag | `crates/server/src/scanner/formats.rs` | Yes |
| SID metadata/subtunes/Songlengths | `crates/server/src/scanner/sid.rs`, `songlengths.rs` | Yes |
| Client pairing/sync/cache library | `crates/client` (`emusic-client`) | Yes, cross-compiled |
| `server_only` mode + remote decorator | desktop `crates/ui/src/backend/` | Model to copy |
| Rendering engines | `crates/sid` (cRSID), `crates/bass`, `crates/player` | Server-side, not on device |

The current server deliberately ships specialized files **raw** so the desktop
client renders them with its native engines, preserving subtune selection,
soundfont choice and channel inspection ([`docs/server-design.md`](https://github.com/va1erian/emusic/blob/main/docs/server-design.md) §4.2). Android
breaks that assumption: it has no SID emulator, no tracker engine, and only a
bare-bones EAS MIDI synth.

## 3. The central problem: specialized formats on Android

- **SID** — `crates/sid` wraps vendored **cRSID**, which uses **GCC nested
  functions**. MSVC and clang reject those (`crates/sid/build.rs` forces a
  MinGW GCC on Windows). The Android NDK is clang, so cRSID does **not** build
  for Android as-is.
- **Tracker modules** — desktop uses `BASS_MusicLoad`; the `bass` crate loads
  DLLs at runtime via `libloading` from `EMUSIC_BASS_DIR` and is Windows-shaped.
  BASS does publish Android `.so`s, but the crate’s loader/FFI would need work.
- **MIDI** — desktop uses BASSMIDI + local SoundFonts. Android’s `MediaPlayer`
  can play SMF through the EAS synth, but quality/behaviour differ from the
  desktop and it is unavailable to ExoPlayer without a custom renderer.

So there are two families of answers: **render on the server** (which already
runs Linux/GCC and can host the engines) or **port/rebuild the engines for
Android** (SID is the blocker).

## 4. Option A — how the *app shell* is built

| | Approach | Pros | Cons |
| --- | --- | --- | --- |
| A1 | **Pure Kotlin**: Compose UI + Retrofit/OkHttp + Media3 | Smallest moving parts; fast prototype; idiomatic Android | Reimplements pairing/sync/cache and PASETO in Kotlin → protocol drift, second source of truth |
| A2 | **Rust core + Kotlin UI** (recommended): `emusic-client` compiled with `cargo-ndk`, exposed via **uniffi**; Compose + Media3 on top | One protocol implementation; reuses sync/cache; shareable with desktop later; typed bindings | Build/tooling setup (NDK, uniffi, CI); larger AAR |
| A3 | **Compose Multiplatform** + Rust core | Shares UI with a possible future desktop rewrite | Desktop is Win32; large gamble; not aligned with “keep the core identical” |

**Recommendation: A2.** The server protocol is already a friction point worth
sharing, not re-implementing. A thin `emusic-mobile` crate wraps
`emusic-client` and exposes exactly: `pair(code, name)`, `sync()`,
`track_stream_url(id)`, `track_render_url(id, subtune)`, `download(id)`,
`library_page(query)`, `auth_state()`. Kotlin owns UI, media session and
storage policy.

## 5. Option B — how *specialized formats* are played

| | Approach | Pros | Cons |
| --- | --- | --- | --- |
| B1 | **Server-side render + cache** to FLAC/Opus, served like normal audio | Reuses cRSID/BASS-quality engines verbatim; Android is a dumb player; one place to fix format bugs; no native port | Server CPU + disk; rendered audio is bigger than raw files; needs new endpoint/cache |
| B2 | **On-device engines** (libopenmpt/native SID/MIDI in Rust or NDK) | No server CPU; offline after download; low bandwidth | SID blocked by cRSID/clang (needs a different emulator); native build matrix; parity then differs per platform |
| B3 | **Hybrid**: on-device where portable (modules via libopenmpt, MIDI via rustysynth), server render only for SID | Best of both | Two code paths; still needs the server endpoint for SID; parity differences |

**Recommendation: B1 first, evolve to B3.** It is the only option that keeps
the *sound* identical to the desktop (same cRSID, same module engine family)
with the least new native code, and it makes the phone thin. Bandwidth is a
non-issue on a LAN, and renditions are cached.

## 6. Recommended architecture

```
+---------------------------- Android phone ----------------------------+
|  Compose UI  |  Media3/ExoPlayer  |  MediaSessionService (background) |
|              |  custom DataSource: bearer token + Range                |
|  Kotlin  <-> uniffi  <->  emusic-mobile (Rust)                        |
|                              |                                        |
|                     emusic-client: pair / sync / cache / urls         |
|                     app-private SQLite (synced library)               |
+-----------------------------|----------------------------------------+
                              | HTTPS + WS (PASETO bearer)
+-----------------------------v----------------------------------------+
|                         emusic-server                                  |
|  existing API:  sync / stream (raw+Range) / art / songlengths / ws     |
|  NEW:           rendition endpoint + cache + render worker             |
|     emusic-render:  SID -> cRSID (emusic-sid)                          |
|                     MOD/XM/IT/S3M/MO3 -> libopenmpt                    |
|                     MID -> rustysynth + configured SoundFont           |
|                     PCM -> FLAC (lossless) or Opus (lossy)             |
+------------------------------------------------------------------------+
```

Standard audio (FLAC/MP3/AAC/OGG/Opus/WAV) keeps using the existing raw
`/stream` endpoint; Android’s Media3 decodes those natively, with Range/seek.

## 7. Server changes required

1. **New crate `emusic-render`** (server-side; may live in `crates/render`).
   One trait per format family behind a `Renderer` interface:
   - `sid` → `emusic-sid` (already in the workspace) → PCM, with
     `subtune` + songlength/clamp to end.
   - `module` → **libopenmpt** via a small `-sys` FFI crate (BSD-3-Clause,
     handles MO3; libxmp is MIT but lacks MO3). Build with `cc`/`cmake`.
   - `midi` → **rustysynth** (pure Rust, no C deps) plus an operator-supplied
     SoundFont (`.sf2`/`.sf3`); no SoundFont shipped by default.
   - Encode PCM → **FLAC** (symphonia’s encoder or `flacenc`) and optionally
     Opus. Default: FLAC for fidelity, low CPU.
2. **Rendition cache.** `<data_dir>/renditions/<track-hash>_<subtune>_<codec>_v<renderer>.flac`,
   written to a temp file then renamed (same discipline as `crates/client`
   `replace_file`). LRU eviction with a configurable size cap.
3. **Endpoint** `GET /api/v1/tracks/{id}/render?subtune=N&codec=flac`:
   - `200` + `Accept-Ranges`/`ETag` when cached (reuse `stream_routes::serve`).
   - `202 Accepted` + `Retry-After` while a render is in flight (or honour
     `?wait=1` to block until done).
   - `404` when the format is not renderable or the SoundFont is missing.
   - A bounded render worker pool (rendering is CPU-bound) keyed by cache key,
     so concurrent requests for the same rendition coalesce.
4. **Capability metadata.** Extend `TrackView` with `renderable: bool` and
   `renditions: ["flac"]` so clients can decide raw-vs-rendered without
   probing. (Keeps `specialized` as-is for the desktop.)
5. **Config** (`crates/server/src/config.rs`): `[render]` section —
   `enabled`, `codec = "flac"`, `sample_rate`, `soundfont_path`,
   `cache_max_bytes`, `max_concurrent`. Plus `[library]` allowance for a
   SoundFont path.
6. **Docker/deploy.** `deploy/Dockerfile` builder already has `cmake` + a C
   toolchain; add `g++` for libopenmpt and ensure the runtime image carries
   any libopenmpt shared objects (or build it statically).
7. **Docs.** New section in [server](https://github.com/va1erian/emusic/blob/main/docs/server.md) and a design note next to
   [`docs/server-design.md`](https://github.com/va1erian/emusic/blob/main/docs/server-design.md).

> **cRSID caveat.** GCC nested functions compile into *trampolines on the
> stack*, which need an executable stack. On Linux this generally works, but
> hardened hosts/kernels may refuse it. If that bites, replace the SID renderer
> with **libsidplayfp/libresid** (clang/gcc-friendly, no nested functions) for
> the server only; the desktop keeps cRSID. This is the single riskiest
> dependency in the plan.

## 8. Android app plan

**Modules**

- `:core` — Rust (`emusic-mobile`) built with `cargo-ndk` for
  `arm64-v8a`, `armeabi-v7a`, `x86_64`; uniffi-generated Kotlin bindings.
- `:app` — Compose UI, navigation, settings, pairing.
- `:playback` — Media3 `ExoPlayer` + `MediaSessionService`; a custom
  `DataSource` that injects `Authorization: Bearer …` and forwards `Range`,
  pointing at either `/stream` or `/render`.

**Behaviour**

- **Pairing:** enter the 6-digit code from the server; the Rust core generates
  and stores the Ed25519 keypair (Android Keystore / encrypted prefs) and the
  device id; refresh handled by `emusic-client` (`ensure_token` equivalent).
- **Sync:** full sync on first run, then `?since_version` deltas into an
  app-private SQLite; the WS endpoint updates scan progress and library
  versions.
- **Library screens:** Albums / Artists / Tracks / Search / Starred, plus the
  server indicator; mirror the desktop “server-only” model.
- **Playback:** standard formats stream directly; specialized tracks resolve to
  `/render` (raw `/stream` remains the desktop path). Gapless queue, repeat,
  shuffle.
- **Offline:** download renditions to app storage for offline play.
- **Background:** foreground service + media notification; audio focus; lock
  screen / Bluetooth controls.
- **Storage:** cached renditions and downloads under the app’s private dir,
  evictable by the OS/user.

**Testing:** JVM unit tests for URL/token logic; instrumentation tests for the
player; `emusic-client`’s existing e2e suite already exercises pairing/sync
against a real server and should be reused from the mobile crate.

## 9. Keeping the core identical

The guiding rule: **the desktop never learns about Android, and the server
gains one capability, not a new library model.**

- `emusic-client` stays the single protocol implementation; the mobile crate is
  a thin wrapper, so pairing/sync/cache cannot drift.
- `crates/bass`, `crates/sid`, `crates/player`, `crates/ui` remain uncovered by
  any Android target. Feature gates keep mobile builds lean.
- Specialized rendering is a *server* concern (B1), reusing the same engines
  where they run (`emusic-sid`) and the same format taxonomy
  (`scanner/formats.rs`).
- The desktop can later opt into `/render` too (e.g. to stream instead of
  caching), but raw delivery stays the default so no desktop behaviour changes.

## 10. Phased roadmap

| Phase | Deliverable | Exit criteria |
| --- | --- | --- |
| **M0** | `emusic-mobile` cross-compiles; pair + sync + play standard audio via Media3 | Phone plays an MP3/FLAC from the live server |
| **M1** | `emusic-render` + `/render`: SID (subtunes), MIDI (SoundFont), modules (libopenmpt); capability metadata | A `.sid`, `.mid` and `.mod` from the homelab play on the phone |
| **M2** | Library browsing, search, art, queue, background service, offline downloads | Daily-driver usable on the LAN |
| **M3** | Optional on-device fast path (B3): libopenmpt/rustysynth on Android; SID still server-rendered | Low-power playback without server renders for modules/MIDI |

## 11. Risks & open questions

- **cRSID + clang / executable stack** on the server (see caveat) — decide
  cRSID-on-Linux vs libsidplayfp fallback early.
- **MIDI parity** — rustysynth ≠ BASSMIDI; sound depends on the SoundFont.
  Acceptable? Or require the operator’s `.sf2` and document it?
- **Licensing** — libopenmpt (BSD-3), libxmp (MIT), rustysynth (MIT),
  libsidplayfp/libresid (GPL) and cRSID: confirm redistribution terms for the
  server image; render libraries never ship in the Android APK under B1.
- **Server load** — bound concurrency; pre-render on scan (optional) vs on
  demand.
- **Codec choice** — FLAC (safe, lossless, larger) vs Opus (smaller, lossy).
  Start FLAC; make it configurable.
- **Auth storage** — keypair in Android Keystore; revocation UX on the phone.
- **Server on Windows** — cRSID there needs MinGW GCC; libopenmpt builds with
  MSVC. Keep the render feature Linux-first.
- **Desktop reuse** — should the desktop also play `/render` for very large
  modules, or keep caching raw? (Keep raw by default.)

## 12. Verification matrix

| Requirement | Mechanism | Area |
| --- | --- | --- |
| Pair/sync identical to desktop | Shared `emusic-client` + existing e2e suite | `emusic-mobile`, `crates/client` |
| Standard audio streams with seek | Existing `/stream` Range + Media3 | `stream_routes.rs`, `:playback` |
| SID (incl. subtunes) plays on Android | `/render` via cRSID + cached FLAC | `emusic-render`, `/render` |
| Modules (incl. MO3) play | `/render` via libopenmpt | `emusic-render` |
| MIDI plays with chosen SoundFont | `/render` via rustysynth + `.sf2` | `emusic-render`, config |
| Offline playback | Saved renditions in app storage | `:playback`, `:core` |
| Core untouched | No Android target for `bass`/`sid`/`player`/`ui` | workspace features |
