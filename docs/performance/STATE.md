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

- Active experiment and phase: E002, instrumented replay running
- Base and working commits: E001 benchmark build `d0057a2`; fetch `macbox-perf` for current head
- Current process and log: E002 replay at `/Users/alex/game/macbox-performance/e002/launch.log`; verify the live process on open
- Last verified result: [E001](EXPERIMENTS.md#e001--instrumented-restart)
- Next concrete action: summarize the E002 heavy window, matching shared-event target serials with completed submission records
- Blockers and recovery: none recorded; use bridge tracing if Instruments is unavailable
- Pending checks, local commits or push: verify on open
