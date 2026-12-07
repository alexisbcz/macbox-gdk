# MacBox GDK performance roadmap

Target sustained 30 FPS on Apple M4 Pro with 24 GB unified memory, using the Series S profile, a fixed 1280×720 drawable and the native Metal backend. Treat this as a research target. The current evidence leaves both host and GPU work well over budget, and it does not establish that the target is feasible at the current rendering settings.

## Starting point

- The baseline fork revision is `320354d`. The `macbox-fps-test` branch at `6ddf29b` adds upstream PRs #83 and #92. Workspace checks and 98 synthetic Metal tests passed on this branch.
- A local run reached visible 3D at 3.2 FPS. A later set of 12 consecutive five-second log summaries had a median of 3.28 FPS, 305 ms/frame, 102 ms in the GPU counter and 2.05 ms upload time. All 12 reported zero skipped operations and zero GPU errors. These are medians of aggregate windows and cannot establish per-frame percentiles.
- A separate profiled run measured about 26–46 ms/frame in game compute and 0.5–0.7 ms in MetalFX in selected heavy windows. Some long frames reported over 100 ms of submission idle. GPU totals may sum overlapping command buffers. Determine the critical path before subtracting or adding timings.
- PR #93’s memory settings and PR #98’s residency changes got the game through an earlier out-of-memory failure. Preserve those settings while measuring other changes. The #83/#92 trial also changed cache history and profiling settings across runs, so it did not isolate either PR’s FPS effect. [Upstream PR #93](https://github.com/0xjohnnydev/macbox-gdk/pull/93) · [Upstream PR #98](https://github.com/0xjohnnydev/macbox-gdk/pull/98)

## Ordered work

| Order | Work | First experiment | Decision |
|---|---|---|---|
| 0 | Build a trustworthy benchmark | Record per-frame present intervals and monotonic timestamps for guest work, submission, GPU start/end and present. Run a fixed opening route through first control and a second streaming-heavy route. | Proceed once repeated baselines expose run-to-run variance and comparisons can use equivalent scene windows. |
| 1A | Find why the GPU waits | Correlate long submission gaps with sampled threads and explicit blocking reasons. Separate guest simulation and Wine waits from Rust encoding, guarded-page faults, descriptor work, residency commits and queue backpressure. | Optimize the largest repeated critical-path contributor. If waits dominate, identify the producer being waited on and check how late it becomes runnable. |
| 1B | Make translated compute cheaper | Use per-pipeline GPU timing to shortlist expensive dispatch families locally. Measure wave split and LDS traffic, divergence, occupancy, barriers and indirect group sizes. Build synthetic equivalents before changing translation rules. | Advance changes that reduce GPU critical-path time and pass differential wave, memory-order and aliasing tests. |
| 2 | Reduce submission and memory churn | Compare #83 in `pipeline` versus `direct` mode on one build. Collect encoder breaks, barriers, enqueue/commit/start delay, new wraps, residency commits and wire time. Test safe batching or reuse on the dominant path. | Require reliable speedup plus stable memory, full resource visibility and hazard correctness. Avoid broad removal of ordering. |
| 3 | Remove streaming and first-use spikes | Track pipeline request, translation, Metal compile, archive hit and first bind separately. Look for duplicate work, lock contention, bad key granularity and cache-save stalls. Label faults and streaming reads by phase. | Require improved cold and traversal tails with no warm regression or stale cache after driver/compiler changes. |
| 4 | Invest in architecture only with evidence | If native encoding still dominates after steps 1–3, prototype one Metal 4 command path with equivalent submission and completion semantics. If most time is in guest execution or Wine waits, prototype only a narrow, measured boundary change first. | Compare the prototype against the existing backend before proposing a full migration. A different CPU translator becomes a separate feasibility study. |

Steps 1A and 1B can run in parallel on separate checkouts. Schedule actual game benchmarks sequentially on the same Mac. At 30 FPS the interval is 33.33 ms. The host and GPU can overlap, so a CPU or GPU time budget is only useful alongside an actual timeline. Aim first for measured improvements in the same scene, then stable 10, 20 and 30 FPS across all scenes. At each milestone rerun the previous scene set.

## Definition of sustained 30 FPS

Use a fixed 30 FPS cap and measure **new game frames**. Keep displayed presents, repeated frames and generated frames as separate counters. For each of three warm runs, cover the intro, first controllable section, a dense outdoor route, and a transition or repeatable save reload. Use at least 60 seconds per controllable scene and one 15-minute streaming run. A proposed initial release gate is median throughput of at least 29.5 FPS, p95 frame interval at most 35 ms, p99 at most 50 ms, and no unexplained post-load hitch over 100 ms. Report cold-cache results separately, then set a cold-start gate from their baseline.

Require no crashes, GPU errors, correctness skips, sustained memory pressure, or visible regressions in scene rendering, audio sync and controls. Compare motion and lighting, not just a still image. Record quality changes as separate profiles with their own measurements.

## What to do with upstream PRs

- **Keep #93 and #98 as baseline dependencies** for this Mac pending an isolated memory A/B. The previous failure was reproducible at world entry. [#93](https://github.com/0xjohnnydev/macbox-gdk/pull/93) · [#98](https://github.com/0xjohnnydev/macbox-gdk/pull/98)
- **Isolate #83 and #92.** Compare `pipeline` vs `direct`, then clean verification off vs on, then amortized pruning off vs on. The last warm run had negligible pruning work in sampled windows. Clean verification did skip upload planning, but this alone says little about frame time. [#83](https://github.com/0xjohnnydev/macbox-gdk/pull/83) · [#92](https://github.com/0xjohnnydev/macbox-gdk/pull/92)
- **Use #91 for measurement if its timestamps fill a gap.** Check overlap with the bridge’s existing long-frame logs. Use #94 only when testing memory hypotheses. [#91](https://github.com/0xjohnnydev/macbox-gdk/pull/91) · [#94](https://github.com/0xjohnnydev/macbox-gdk/pull/94)
- **Review #80 and #95 as wave correctness or translation experiments.** Test a small representative kernel and inspect lane semantics before trying a game run. Classify other PRs by what they actually change. Frame generation, presentation changes and longer waits need separate metrics and cannot close the real-frame throughput target. [#80](https://github.com/0xjohnnydev/macbox-gdk/pull/80) · [#95](https://github.com/0xjohnnydev/macbox-gdk/pull/95)

See [benchmark procedure](BENCHMARK.md), [source research](RESEARCH.md) and [agent instructions](AGENT-BRIEF.md).

The [first profiling pass](FIRST-PROFILE.md) records the initial measurements and their limitations.
