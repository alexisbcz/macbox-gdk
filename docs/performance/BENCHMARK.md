# Benchmark procedure

## Repeat the same workload

Use the repository’s documented `tools/macos/run.sh` with the machine’s Wine and shader converter setup. Keep the executable, cache, launch logs and captures outside version control.

Record runtime, bridge, converter and OS versions, commit, full effective flags, display size after any resize, cache policy, power source, thermal state and memory pressure. Keep a single game instance and avoid compiling or running GPU tests during measurements. Start from the same save and use the same timed input or record the same camera and route manually. Save only scene labels or timestamps in shared records.

The current machine baseline uses:
```sh
MACBOX_METAL_RETINA=0
MACBOX_WINDOW_MAX=1280x720
MACBOX_METAL_SAMPLED_MIP_DROP=2
MACBOX_METAL_STAGING_CACHE_MIB=16
```
Keep defaults for pipeline waits, upscaling and frame cap in the control run. Confirm `drawable=1280x720` and record internal render-target sizes separately. A smaller host window does not by itself establish a smaller internal render resolution.

Use separate cold-cache and preconditioned warm-cache groups. For each commit/configuration, prime the same full route first. Compare ABBA runs with at least three measured repetitions per side for decisions. Record reuse and whether an archive remained compatible rather than assuming equal cache warmth. Keep existing caches intact and use separate paths for deliberately cold runs.

## Instrument the critical path

1. **Start with the unprofiled runs.** Capture intervals between displayed new game frames, p50/p95/p99, throughput, maximum hitch, dropped/skipped counts, GPU errors, and peak device memory. Compare identical scene windows. The built-in frame summary is enough for rough triage and needs per-frame timestamps for percentile claims.
2. **Profile the worst one or two matched windows.** `MACBOX_METAL_STATS=1` for counters, `=2` for pass timings, `=3` for per-pipeline compute timing. Use Metal System Trace for scheduling, command-buffer overlap and waiting, and Time Profiler or System Trace for host thread stacks and scheduling. Use unprofiled performance numbers in decisions.
3. **Account for the gaps.** Correlate guest frame start, title command submission, Wine/D3D12 calls, Rust command-list recording, Metal commit, scheduler start/end and actual present using a frame or submission ID. Keep counter sums separate from elapsed critical-path time, and record queue depth. Where a wait consumes time, log the reason and the event that releases it.
4. **Inspect changes in image and input.** Check geometry, lighting, temporal stability, transitions and responsiveness. Use synthetic captures for anything shared. Use private scene observations in local comparisons.

### First controlled comparisons

| Change | Control | Variant | Observe |
|---|---|---|---|
| #83 hazard scheduling | `MACBOX_METAL_SERIAL_COMPUTE=pipeline` | `direct` | GPU busy spans, indirect dispatch overlap, barriers, corruption |
| #92 clean verification | `MACBOX_METAL_CLEAN_VERIFY=0` | `1` | Planning skips, verification cost, upload time, p95 |
| #92 pruning | `MACBOX_METAL_AMORTIZE_VIEW_PRUNE=0` | `1` | Sweep count and time in descriptor-heavy scenes |
| Host resolution | 1280×720 | 960×540 | Drawable and internal render sizes, GPU critical path, present time |
| Staging reuse | 16 MiB | 32 MiB | Reuse, allocations, GPU errors, peak memory and hitch tail |

Use `MACBOX_METAL_CLEAN_VERIFY=alternate` for quick exploration. A moving intro can correlate changes in workload with the 30-second switch, so use matched scene runs before making a claim. Likewise, longer compile waits are a diagnostic for skipped work. The previous 3000 ms trial reduced skips at the cost of long stalls.

## Run record

```text
Run ID / git commit / settings diff:
Machine, macOS, Wine, Metal converter, power, thermal state:
Scene, input sequence, real frame count, duration, cache state:
New-frame FPS / p50 / p95 / p99 / maximum hitch:
Host critical path / GPU critical path / submission idle:
Peak memory / skipped / GPU errors / repeated or generated frames:
Visual and control observations:
Local trace path / synthetic test / decision:
```
