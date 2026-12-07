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

- Active experiment and phase: none running; preparing a batch of host-side fixes before the next game run (operator asked for fewer, batched game tests)
- Base and working commits: `macbox-perf-srt` in worktree `/Users/alex/game/macbox-host`; old line `macbox-perf` kept as the PR #93 control
- Current process and log: game stopped after E007
- Last verified result: E005b/E006: host-bound at ~9 FPS (GPU busy 40%); sync_heaps view-cache misses cost ~20 ms of worker CPU per frame; E007 rejected the wrap-epoch explanation
- Next concrete action: code the batch, namely miss-reason counters, caching for the dominant uncacheable kind, and cheaper false-dirty texture checks in `upload_viewed` (94% of dirty texture items are unchanged). Run workspace and synthetic Metal tests, then do one matched game run against E003b
- Blockers and recovery: the fork lacks PRs #93/#98/#83/#92 from `macbox-perf`; if it hits Metal OOM at world entry, merge `macbox-perf` into the worktree
- Pending checks, local commits or push: none
