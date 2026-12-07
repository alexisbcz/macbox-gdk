# Performance session state

**Objective:** Sustained 30 new game FPS across the roadmap's gameplay and streaming gate on the 24 GB M4 Pro.

**Status:** In progress. The most recent saved benchmark is the instrumented restart in [RESTART-TRACE.md](RESTART-TRACE.md). The median of its slow-scene frame summaries was 1.85 FPS. Verify whether the game process is still alive before starting another run.

## Resume here

1. Recover or archive the previous run. Its machine-local log is `/Users/alex/game/macbox-performance/reboot-trace/launch.log`. Confirm the live process and its build before using new rows.
2. Start experiment E002. Reproduce the same warm slow scene and capture queue depth, auxiliary and present timing, and predecessor dependencies. Compare against the E001 trace and a control with profiling disabled. Start from the submission scheduling path because the largest observed delays were after commit.
3. Pick one verified cause, implement the smallest safe change, and run a matched benchmark and repository checks. Push the result or a sanitized negative-result checkpoint.
4. Proceed to the next item in [ROADMAP.md](ROADMAP.md) when evidence no longer supports the current lead.

## Checkpoint fields

Replace this section's current values before starting a long run and after every material result.

- Active experiment and phase: none running. Best configuration so far: `MACBOX_METAL_FAST_IR=2 MACBOX_METAL_LOOSE_FENCE=1 MACBOX_VIEW_CACHE_TYPED=1` on the bench preset (`MACBOX_METAL_MAX_TEX_DIM=256 MACBOX_METALFX_FG=0 MACBOX_METAL_RT_COMPRESS=1`)
- Base and working commits: `macbox-perf-srt` (worktree `/Users/alex/game/macbox-host`), which merges `srt54558/main` `4cfa0af`
- Current process and log: game stopped after E018
- Last verified result: E017, 25.6–25.9 FPS with 37.6 ms of GPU per frame, in normal power mode (on battery). E018 repeated it on AC in Low Power Mode at 7.4 FPS. **The machine's AC profile has Low Power Mode on**, which explains all earlier variance
- Next concrete action: benchmark only in normal power mode (the operator decides the AC power setting). GPU-side candidates: an async-compute Metal queue (at most about 9% of the stream words), finding which part of FAST_IR=2 gains, and store-action discards
- Working rule from the operator: batch code changes and validate with workspace and synthetic tests, then run the game once per batch rather than once per change
- Blockers and recovery: the fork lacks PRs #93/#98/#83/#92 from `macbox-perf`; if it hits Metal OOM at world entry, merge `macbox-perf` into the worktree
- Pending checks, local commits or push: none
