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

- Active experiment and phase: E004, branch `macbox-perf-srt` (fork + tracing) with the 256 px cap and submit trace
- Base and working commits: `macbox-perf-srt` in worktree `/Users/alex/game/macbox-host`; old line `macbox-perf` kept as the PR #93 control
- Current process and log: E004 launched 15:22 local, `MACBOX_METAL_MAX_TEX_DIM=256 MACBOX_METALFX_FG=0 MACBOX_METAL_RT_COMPRESS=1 MACBOX_METAL_STATS=1 MACBOX_METAL_SUBMIT_TRACE_MS=25 macbox-host/target/fps-launch.sh`; log `/Users/alex/game/macbox-performance/e004/launch.log`
- Last verified result: [E003b](EXPERIMENTS.md#e003b--fork-with-its-own-24-gb-bench-preset): fork plus 256 px texture cap, 9.86 FPS median in the heavy scene (baseline 3.39)
- Next concrete action: confirm E004 matches E003b FPS, then rank its submit-trace phases and pick the next intervention
- Blockers and recovery: the fork lacks PRs #93/#98/#83/#92 from `macbox-perf`; if it hits Metal OOM at world entry, merge `macbox-perf` into the worktree
- Pending checks, local commits or push: none
