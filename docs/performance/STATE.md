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

- Active experiment and phase: E003, A/B of the `srt54558/macbox-gdk` fork (`b45df64`, 46 commits ahead of upstream main) against the E002 baseline
- Base and working commits: baseline `042a385` (E002); variant worktree `/Users/alex/game/macbox-srt`, branch `exp/srt-main`
- Current process and log: E003b launched 15:13 local, `MACBOX_METAL_MAX_TEX_DIM=256 MACBOX_METALFX_FG=0 MACBOX_METAL_RT_COMPRESS=1 MACBOX_METAL_STATS=1 macbox-srt/target/fps-launch.sh`; log `/Users/alex/game/macbox-performance/e003/bench-preset.log`
- Last verified result: [E003](EXPERIMENTS.md#e003--srt54558macbox-gdk-fork-at-b45df64-baseline-launcher-settings): fork defaults exhaust GPU memory on 24 GB
- Next concrete action: compare the same warm slow scene (first summaries with ≥ 50 ms GPU) against E002; check GPU errors, skips and memory
- Blockers and recovery: the fork lacks PRs #93/#98/#83/#92 from `macbox-perf`; if it hits Metal OOM at world entry, merge `macbox-perf` into the worktree
- Pending checks, local commits or push: none
