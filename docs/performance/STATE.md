# Performance session state

**Objective:** Sustained 30 new game FPS across the roadmap's gameplay and streaming gate on the 24 GB M4 Pro.

**Status:** In progress. The most recent saved benchmark is the instrumented restart in [RESTART-TRACE.md](RESTART-TRACE.md). The median of its slow-scene frame summaries was 1.85 FPS. Verify whether the game process is still alive before starting another run.

## Resume here

The workstation's operating manual is `/Users/alex/game/CLAUDE.md` (outside the repo; commands, rules and the run procedure).

1. Confirm the machine is clean: no `gdk-run.exe` or stuck `wine` process in state `E`, GPU idle (`ioreg -r -d 1 -w 0 -c IOAccelerator | grep "Device Utilization"`), and `pmset -g | grep powermode` shows `0`.
2. **E024:** run the best configuration on this branch, which now includes the merged `srt54558/main` (fast-trace BVH, single-call hardware ray queries, render IMP cache, faster descriptor sync, eviction-stall fixes). The first launch rebuilds and retranslates; measure once at steady state. Compare against E021 (26.1–26.5 FPS, enc_sum 37.6 ms). Check snapshots.
3. If E024's ray tracing changed, repeat the hardware-RT comparison (`MACBOX_METAL_HW_RT_SHADERS=1` against unset).
4. Safety: implement nxnative-style loop containment in the translator (a per-thread cap on every compute loop, plus a GPU-side abort word that capped loops poll every 1,024 iterations; seedds/nxnative PR #2709, landed as bb574c70) so a shader looping on garbage can't hold the GPU after a crash.
5. GPU time, about 4 ms to find: elide compute barriers between dispatches that provably touch different resources; a second fence chain so compute after render can skip waits the title didn't ask for; find which part of `MACBOX_METAL_FAST_IR=2` gains, to keep only that; store-action discards for render passes.

## Checkpoint fields

- Active experiment and phase: none running. Next: E024.
- Best configuration so far: `MACBOX_METAL_ASYNC_LANE=1 MACBOX_METAL_FAST_IR=2 MACBOX_METAL_LOOSE_FENCE=1 MACBOX_VIEW_CACHE_TYPED=1` on the bench preset (`MACBOX_METAL_MAX_TEX_DIM=256 MACBOX_METALFX_FG=0 MACBOX_METAL_RT_COMPRESS=1`), `MACBOX_METAL_STATS=2` for profiling.
- Base and working commits: `perf-srt` in worktree `/Users/alex/game/macbox-host`, pushed as `fork/macbox-perf-srt`; it merges `srt54558/main` up to cb21839.
- Last verified result: E021, 26.1–26.5 FPS on AC with Low Power Mode off (enc_sum 37.6 ms, frames 38 ms). Without the async lane 25.8 FPS.
- Power: the user turned Low Power Mode off on AC (`powermode 0`). Check it with every run.
- Blockers and recovery: a crashed run can leave a shader spinning on the GPU (E023); only a restart clears it, and the user decides when to restart.
- Pending checks, local commits or push: none.
