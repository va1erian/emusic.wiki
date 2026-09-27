# Gapless playback — implementation plan

> **Status:** investigation / proposed — no issue or code yet.
> **Scope of this plan:** removing the audible silence between consecutive
> queue entries during normal playback. Crossfade is a later, optional phase.

## 1. Goal & non-goals

**Goal.** When a track ends and the queue advances, the next track should start
with no audible gap, for the formats BASS decodes accurately.

**Non-goals (phase 1).**

- No crossfade — the same machinery can grow into it later (phase 3).
- No change to the queue semantics, repeat/shuffle behaviour, or the transport
  controls.
- No new committed DLLs; anything new still loads at runtime and tests skip
  when it is absent (per `AGENTS.md`).

## 2. Root cause: the gap is architectural, not codec-level

`emusic_player::Player` holds exactly **one** channel
(`crates/player/src/player/mod.rs:98`). When a track ends,
`handle_track_ended` (`crates/player/src/player/loading.rs:184`) does, in order:

1. `drop_current_and_account()` → `channel.stop()` (`loading.rs:26`) — tears the
   channel down, inserting silence,
2. `queue.advance()`,
3. `start_open(...)` — spawns a **fresh worker thread** (`emusic-player-open`)
   that does disk I/O and BASS decode init (`loading.rs:46`),
4. `process_pending_open` picks the result up on a later `tick`, then calls
   `play(false)` (`loading.rs:113`).

So the next track is not even *opened* until the previous one has fully ended.
Repeat-One is no better: it drops and **reopens the same file**
(`loading.rs:191`). The observed gap is hundreds of ms of teardown +
setup, dwarfing any MP3 encoder-delay gap (a few ms, which BASS largely handles
from Xing/LAME tags).

There is currently no preloading, no mixer/DSP, no second channel — no
`gapless`/`crossfade`/`preload` code anywhere.

## 3. Where the change goes

The seam is already shaped for this:

- `AudioBackend::open` / `BackendChannel` (`crates/player/src/backend.rs:68,97`)
  separate *open* from *play* — `open` never plays, so a channel can be opened
  and held silent.
- `on_end` (`backend.rs:116`) is the only callback; today only `BASS_SYNC_END`
  is wrapped (`crates/bass/src/sync.rs:52`).
- `BASS_SYNC_MIXTIME` is already defined but unused
  (`crates/bass/src/ffi/consts.rs:158`).
- The queue is BASS-free and could gain a non-mutating "peek next" (today only
  the mutating `advance` exists, `crates/player/src/queue/mod.rs:240`).
- `crates/player/tests/player_with_mock.rs` (`end_current_track` at `:182`,
  `MockBackend` at `:133`) is where transitions can be tested without BASS.

```
                  current ─────────────▶ ends
                      │                    │
   preopen while playing                    ▼
   next (silent)  ───────────────▶ promote: play(next) ──▶ preopen following
                      │                    │
                      └──── retired after the swap ──────┘
```

## 4. Options

### Family 1 — pre-open the next channel + handoff (recommended, phase 1)

- Add a second resident slot (`next: Option<PreparedTrack>`) to `Player`,
  populated asynchronously while `current` plays (reuse the async-open
  machinery, but with a slot target and no `TrackStarted` / auto-play).
- On track end, **promote** the already-open `next` to `current` and
  `play(false)`; then start pre-opening the following track. No teardown first.
- For a sample-accurate handoff, register the end sync with
  `BASS_SYNC_MIXTIME` (fires at mix-time, not after the buffer is output) so the
  `play` on the next channel is sample-close. This alone removes virtually all
  of the audible gap.

Pros: keeps the current backend shape; works with the existing runtime-loaded
DLLs; testable with the mock.
Cons: not truly sample-accurate for MP3 codec delay in every case (BASS trims
most via LAME tags); holds two live decoders (memory, and a SID push stream
spins a feeder thread).

### Family 2 — `bassmix` mixer queue (optional, phase 3)

The canonical BASS gapless/crossfade approach: route playback through a
`BASS_Mixer_StreamCreate` mixer and schedule the next source with
`BASS_Mixer_StreamAddChannelEx(start, length)`. Sample-accurate and the
foundation for **crossfade**.

Cost: a new runtime-loaded add-on DLL plus new `unsafe` bindings in
`crates/bass` (`ffi/raw.rs` symbols and a mixer channel type); all
playback/position/duration/FFT routed through the mixer; a new "DLL absent →
skip" test path. Every `unsafe` block needs review. Only worth it when
crossfade is actually wanted.

## 5. Phases

| Phase | Deliverable | Notes |
| --- | --- | --- |
| 1 | Pre-open + handoff state machine | Family 1, still `BASS_SYNC_END`. Removes the bulk of the gap. |
| 2 | Sample-accurate end | Switch the end sync to `BASS_SYNC_MIXTIME`. |
| 3 | Crossfade | Family 2 (`bassmix`), only if wanted. |

## 6. Correctness details for phase 1

- **Stale end signals.** `end_rx` carries a bare `()` and the `on_end` callback
  has no channel identity (`loading.rs:55`). With two channels resident, tag end
  events with a generation/sequence id so a late or old signal cannot promote
  the wrong track.
- **Invalidation.** Manual `next` / `previous` / `jump_to` / `seek` / `stop`
  (`crates/player/src/player/transport.rs`, `mod.rs:252,395`) must discard the
  prepared channel. `pending_resume` already has this "applies only to the open
  it was set for" pattern.
- **Accounting / events.** The handoff must still emit `TrackEnded` +
  `PlayFinished` and reset `ListenAccounting` exactly as
  `drop_current_and_account` does (`loading.rs:26`), just retiring the old
  channel *after* the swap.
- **Preopen latency.** If the next file is on a slow/offline NAS the preopen
  worker may still be in flight at end — fall back to the current open-on-end
  path (and the existing shuffle skip logic, `loading.rs:148`); never stall.
- **Per-format quirks.** SID push stream + feeder thread, tracker `STOPBACK`,
  MIDI, repeat-one (preopen the same path), and end-of-queue (must still tear
  down).

## 7. Testing

- **Mock** (`crates/player/tests/player_with_mock.rs`): assert `open` is called
  for the next path *before* end; that end promotes without a second `open`;
  that manual skip discards the prepared channel; that a stale-generation signal
  is ignored.
- **Real BASS** (`crates/player/tests/bass_integration.rs`, silent device, skip
  when DLLs are absent): assert the next channel is active immediately after
  end. A wall-clock gap assertion is unreliable; prefer state assertions.

## 8. References

- `crates/player/src/player/loading.rs` — open/end pipeline.
- `crates/player/src/player/mod.rs` — `Player`, `CurrentTrack`.
- `crates/player/src/backend.rs` — `AudioBackend`, `BackendChannel`.
- `crates/player/src/queue/mod.rs` — queue advance/repeat/shuffle.
- `crates/bass/src/sync.rs`, `crates/bass/src/ffi/consts.rs` — sync callbacks.
