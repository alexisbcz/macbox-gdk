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

- Active experiment and phase: none running. Batch 2 is coded (miss-reason counters, `MACBOX_HOT_RECHECK`) and awaits one game run
- Base and working commits: `macbox-perf-srt` at `17dc555` (worktree `/Users/alex/game/macbox-host`)
- Current process and log: game stopped after E008
- Last verified result: E008: the front thread is stable but not faster (6.34 FPS against 9.2–9.9 for the control and best runs). The best measured configuration remains E003b, the fork with a 256 px texture cap, at 9.86 FPS median in the heavy scene against the 3.39 baseline
- Next concrete action: (1) add round-trip timing from fence Signal to title wake to the submit trace; (2) one batched game run with the batch 2 counters, using a fixed 60 s window and an ABBA control; (3) cache the dominant uncacheable view kind if the counters show one
- Working rule from the operator: batch code changes and validate with workspace and synthetic tests, then run the game once per batch rather than once per change
- Blockers and recovery: the fork lacks PRs #93/#98/#83/#92 from `macbox-perf`; if it hits Metal OOM at world entry, merge `macbox-perf` into the worktree
- Pending checks, local commits or push: none
