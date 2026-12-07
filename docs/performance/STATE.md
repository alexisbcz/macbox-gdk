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

- Active experiment and phase: E010 running (batch 3: `MACBOX_VIEW_CACHE_TYPED=1`, `MACBOX_METAL_HW_RT=1`, `MACBOX_METAL_HW_RT_SHADERS=1`)
- Base and working commits: `macbox-perf-srt` at `80817e7`, which merges `srt54558/main` `4cfa0af` (worktree `/Users/alex/game/macbox-host`)
- Current process and log: E010, `macbox-performance/e010/launch.log`
- Last verified result: E009: 23.5 FPS median in the heavy scene with default switches, GPU-bound (41 ms of GPU per 42 ms frame). Earlier 6–10 FPS runs most likely ran under machine contention. The fence round trip is ruled out; 93% of view-cache misses were typed buffer views
- Next concrete action: compare E010 with an E009-settings control run (ABBA). If GPU time drops with HW RT and the image is correct, adopt it. Then profile GPU buckets (`MACBOX_METAL_STATS=2`) to find the largest GPU cost
- Working rule from the operator: batch code changes and validate with workspace and synthetic tests, then run the game once per batch rather than once per change
- Blockers and recovery: the fork lacks PRs #93/#98/#83/#92 from `macbox-perf`; if it hits Metal OOM at world entry, merge `macbox-perf` into the worktree
- Pending checks, local commits or push: none
