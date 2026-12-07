# Performance experiment ledger

Append a short record after every experiment, including inconclusive runs. Update [STATE.md](STATE.md) separately so the next session has a single place to resume. Put research sources and long-lived technical conclusions in [RESEARCH.md](RESEARCH.md) and change sequencing in [ROADMAP.md](ROADMAP.md) when the evidence warrants it.

## E001 — Instrumented restart

- **Question:** Where do the delays occur between title submission entry and Metal execution?
- **Build and evidence:** `d0057a2`, warm 1280×720 run with trace threshold 25 ms. [Aggregate capture](RESTART-TRACE.md)
- **Result:** 1.85 FPS median in the slow scene. Among the selected submissions, median entry-to-commit was 1.6 ms and median commit-to-start was 650 ms. No GPU errors in the captured window.
- **Decision:** Prioritize queue scheduling and dependencies. Current traces do not identify the cause and do not cover every submission.
- **Validation and checkpoint:** [Synthetic trace validation](FIRST-PROFILE.md) · [Pushed aggregate](https://github.com/alexisbcz/macbox-gdk/commit/bc8e658)

## E002 — Instrumented replay with shared-event wait trace

- **Question:** Do the long commit-to-start delays from E001 also stall the CPU, and is the submit worker starved or saturated?
- **Build and evidence:** `042a385` (adds `wait trace` for `wait_serial` CPU waits ≥ threshold), same launcher and settings as E001, `MACBOX_METAL_STATS=1`, `MACBOX_METAL_SUBMIT_TRACE_MS=10`. Local log `macbox-performance/e002/launch.log` (run ended 14:09 local).
- **Result:** 23 five-second summaries with ≥ 50 ms GPU time: median 3.39 FPS, median GPU counter 74 ms/frame. The submit worker's idle wait (`sub_wait`) had a median of 180 ms per frame and p95 714 ms, so the submit thread was mostly idle waiting for title work. 1,356 CPU waits on the shared event exceeded the threshold: median 16 ms, p95 38 ms, max 101 ms, 26 s in total. Long frames reported a median of 255 guarded-page exceptions; 194 of 206 sampled write faults per frame were on descriptor heaps.
- **Interpretation:** The frame is latency-bound. The title repeatedly blocks on GPU completion for short submissions, and the host does not keep the GPU fed between those round trips. GPU execution alone does not explain the frame time. Descriptor-heap write faults are a measurable recurring host cost.
- **Decision:** Test the `srt54558/macbox-gdk` fork (E003), which moves eviction off the submit thread, enables concurrent compute, reduces descriptor-heap write-fault contention and cuts encoder count. If it improves the matched scene, bisect its commits into reviewable changes on top of `macbox-perf`.

## E003 — `srt54558/macbox-gdk` fork at `b45df64`, baseline launcher settings

- **Question:** Do the fork's 46 commits (concurrent compute default, eviction moved off the submit thread, fewer descriptor-heap write faults, inline small copies, async low-wait shader compilation, paired wave64 lowering, NaN-safe IR) raise FPS in the matched slow scene?
- **Setup:** Worktree `/Users/alex/game/macbox-srt` (branch `exp/srt-main`). Same CrossOver runtime, Series S, 1280×720 drawable and launcher keys as E002. Isolated copy of the warm Metal cache. The fork has no `MACBOX_METAL_SAMPLED_MIP_DROP` (PR #93), so that setting was ignored.
- **Cold run:** The intro held 25–30 FPS with GPU time of 2–5 ms. In the heavy scene the low-wait compiler skipped 20k–99k operations per summary while compiling. After warm-up the scene ran at 0.6–1.9 FPS with 160–390 ms of GPU time per frame, compared with 3.4 FPS and 74 ms on the baseline.
- **Warm run:** It reached the heavy scene at 3–4 FPS with 82 ms of GPU time and zero skips. GPU time then grew to 1.7 s, 3.5 s and 5.4 s per frame. The device reached 17.5 of 17.8 GiB working set and Metal began ignoring command buffers (`kIOGPUCommandBufferCallbackErrorSubmissionsIgnored`). Afterwards the GPU did no work.
- **Decision:** Reject the fork's defaults as a whole on this 24 GB Mac without a texture-memory cap. Next, E003b reruns with the fork's own 24 GB bench preset (`MAX_TEX_DIM=256`, RT compression, frame generation off). If it is stable, port its host-side changes one at a time onto `macbox-perf`, which keeps PR #93's mip drop.

## E003b — Fork with its own 24 GB bench preset

- **Setup:** As E003 plus `MACBOX_METAL_MAX_TEX_DIM=256 MACBOX_METALFX_FG=0 MACBOX_METAL_RT_COMPRESS=1 MACBOX_METAL_STATS=1`, warm cache. Local log `macbox-performance/e003/bench-preset.log`.
- **Result:** 35 summaries over 3 minutes in the heavy scene (window starts at the first summary with ≥ 30 ms GPU): median **9.86 FPS** (min 5.86, max 12.13), median frame 101 ms, p90 123 ms, median GPU 45 ms. Submit-worker idle fell to 63 ms per frame from 254 ms in E002. Up to 175 skipped operations per summary (303 in total), zero GPU errors and no ignored command buffers. Live textures were about 1.2 GB, compared with 5.9 GB in E002.
- **Caveats:** Not a single-variable change. The 256 px streamed-texture cap reduces texture detail and memory, and visual output could not be checked because screen capture is unavailable to this session. Frame generation was off in both runs.
- **Decision:** The best measured configuration so far, at about 2.9× baseline. E003c reruns with a 1024 px cap to separate the cap's contribution from the fork's code changes.

## E003c — Fork with a 1024 px texture cap

- **Setup:** As E003b with `MACBOX_METAL_MAX_TEX_DIM=1024`. Local log `macbox-performance/e003/tex1024.log`.
- **Result:** The intro was capped at 30 FPS as in every run. In the heavy scene three summaries reached 3.4–4.1 FPS with 59 ms GPU and 4.1 GB of live textures. Two GPU errors followed, and the title then crashed with an unhandled page fault about 40 s into the scene.
- **Decision:** Only the 256 px cap is stable with the fork on this Mac. Most of the E003b gain appears tied to the cap, but one crashed run cannot settle the split. The fork's host-side changes remain unmeasured in isolation.

## Branch decision — rebase instead of merge

A trial merge of `srt/main` into `macbox-perf` produced 42 conflict hunks. Two incompatible physical-mip schemes were involved: PR #93's `host_mip_base` and the fork's `base_mip` texture cap. Stacking them risks double level offsets in copies, uploads and downloads. The new branch `macbox-perf-srt` puts this branch's tracing and docs on top of the fork. On that branch the trace keeps entry, lock, commit and GPU start/end timestamps. Residency sub-timings read zero because the fork rewrote residency commits.

## E004 — `macbox-perf-srt` with the 256 px cap and a 25 ms submit trace

- **Setup:** Branch `macbox-perf-srt` (fork + tracing), E003b settings plus `MACBOX_METAL_SUBMIT_TRACE_MS=25`. Local log `macbox-performance/e004/launch.log`.
- **Throughput:** 16 heavy summaries had a median of 6.21 FPS and 62 ms of GPU time, with zero GPU errors. That is lower than E003b's 9.86 FPS. Trace output (5,322 records) and scene timing differ, so this run is not a throughput comparison.
- **Trace (last two-thirds of records):** Median entry-to-commit was 1.5 ms. Commit-to-start had a median of 137 ms and p95 325 ms. Median GPU execution was 2.9 ms. About 10 command buffers were in flight (median backlog). Traced GPU work covered only 31% of the 59 s span.
- **Apparent finding (retracted in E005):** In 24% of consecutive traced pairs, the GPU sat idle for more than 5 ms while the next buffer was already committed, about 32 s in total. The trace logs only the final command buffer of each submission, and only when entry-to-end time reaches the threshold. Short, intermediate and present buffers are invisible, so these "idle" gaps can hold untraced GPU work.
- **Next:** E005 records the allocations and bytes added to residency sets before each command buffer.

## E005 — Residency growth versus GPU gaps, and threshold bias

- **Setup:** As E004 with the bridge now recording allocations and MiB added to residency sets before each traced buffer, threshold 10 ms. Local log `macbox-performance/e005/launch.log`. Scripts `gap_residency.py` and `idle_split.py` are in the local workbench.
- **Result:** 8.72 FPS median over 15 heavy summaries. Gaps over 5 ms followed 23% of buffers that added residency and 21% of those that did not. Residency growth does not explain the gaps (hypothesis rejected). The GPU-idle split reversed between thresholds. At 25 ms (E004), 61% of the span was idle with committed work waiting. At 10 ms (E005), 57% was idle with an empty queue and 12% idle with work waiting.
- **Decision:** Thresholded final-buffer traces cannot establish GPU-side stalls. The GPU counter (about 45 of 115 ms per frame) and the submit worker's idle time (48 ms per frame in E003b) both indicate that the host is the limiter. The title thread pays for `sync_heaps` (about 20 ms per frame, of which 13 ms processes about 32k changed descriptors) and `upload_viewed` (about 9 ms) inside `ExecuteCommandLists`. Make these the next target. A trace of every final buffer (`MACBOX_METAL_SUBMIT_TRACE_MS=0.001`) runs as E005b to confirm the split.

## E005b — Every final command buffer traced

- **Setup:** As E005 with `MACBOX_METAL_SUBMIT_TRACE_MS=0.001` (14,004 records). Local log `macbox-performance/e005/all.log`.
- **Result:** 9.32 FPS median. Over the last 60% of the trace the GPU was busy 40% of the time, idle with an empty queue 50%, and idle with committed work waiting 10%. The GPU counter agrees (48 of 107 ms per frame).
- **Per-thread CPU:** In the heavy scene one thread ran at 90–98% CPU while all others ran at 20–40%. The frame follows one saturated serial thread, most likely the title's render thread, which also calls `ExecuteCommandLists`.

## E006 — Cost of view-cache misses in `sync_heaps`

- **Change:** Stats-only counter of CPU time spent building views for view-cache misses (`miss_cpu` in the `cpu breakdown` line).
- **Result:** 9.20 FPS median. Each frame saw about 7,400–7,800 misses costing 18.7–21.6 ms of sync-worker CPU, about 2.6 µs per miss. Cache hits (about 9k per frame) are nearly free. Sync's wall time was 17.6–21 ms per frame, of which 13–14 ms was change processing.
- **Cause found in code:** `resolve_cached_entry` rejects any cached view of a wrap once the global `wrap_epoch` has changed. That epoch increments whenever any wrap is added, and wraps are added continually, so wrap-backed views are rebuilt almost every sync. Removed wraps all pass through `descriptor::metal::wrap_gone`, which nulls dependent slots but leaves `VIEW_CACHE` untouched.

## E007 — Keep cached views until their own wrap is released

- **Change:** `wrap_gone` records the released wrap ID in a 4,096-entry ring. Each cached view stores the ring's epoch from before it was resolved. With `MACBOX_VIEW_CACHE_WRAP_CHECK=gone`, a cached view stays valid unless its own wrap was released since then, or more than 1,024 releases have passed, which is treated as stale. The default behavior is unchanged. A counter (`wrap_stale`) reports misses caused by the wrap check in either mode.
- **Result (variant only, `e007/gone.log`):** The wrap check caused 84–204 of the 8,400–9,400 misses per frame. Miss CPU stayed at 22–31 ms per frame. The heavy window ran at 5.10 FPS median with a busier descriptor load (35k–41k changes per frame against 24k–29k in E006), so this window does not measure throughput.
- **Decision:** The hypothesis is rejected. The global wrap epoch is not the main source of misses. The switch stays opt-in and is not proposed as a default. The misses are records that are new or that the cache refuses to store (texback, typed buffer views, partial coverage, no owner). The next batch counts misses by these reasons and fixes the dominant one before the next game run.

## E008 — Front thread for queue operations (`MACBOX_METAL_FRONT_THREAD=1`), first batched run

- **Build:** `17dc555`, E006 settings plus the switch. Workspace tests and all 88 synthetic Metal tests passed with and without it. Local log `macbox-performance/e008/front.log`.
- **Result:** Stable through the intro (capped at 30 FPS) and 2.5 minutes of the heavy scene, with zero GPU errors and 9 skips in total. Heavy-scene median was **6.34 FPS** (min 3.57, max 9.63), with 61 ms GPU per frame. Submit-worker idle rose to 127 ms per frame. Sync (20–26 ms) and full uploads (6–11 ms) now run on the front thread.
- **Interpretation:** Moving the work off the title thread did not raise throughput. The title waits on GPU completion many times per frame (E002 found a 16 ms median per wait), so its own per-frame work plus each completion round trip set the pace. A second thread adds a hop to every round trip. The same configuration has already spanned 6.2–9.9 FPS across single runs (E004, E005b, E003b), so one run cannot rule out a small effect either way.
- **Decision:** Keep the switch opt-in and off. Before the next batch run, lower run-to-run variance: use longer fixed windows (60 s after a fixed delay from the first heavy summary) and ABBA order, as BENCHMARK.md requires. The next code target is the critical path itself: the cost of each fence round trip (submission → GPU done → title wake), not where the sync runs.

## Batch 2 (run in E009)

- View-cache misses now report why the built view could not be cached (`uncached=[...]` in `cpu breakdown`).
- `MACBOX_HOT_RECHECK=<takes>` tunes how long a hot page stays unguarded (default 180, unchanged).

## E009 — Batch 2 and 3 counters, default switches

- **Build:** `78b8837` (batch 2 counters, plus completion-thread, queue-lock and fence-wait timings in the stats line: `lock_wait`, `comp_lock`, `comp_rounds`, `comp_pay`, `fence_ev`, `fence_polls`). E006 settings. Local log `macbox-performance/e009/launch.log`.
- **Result:** Heavy-scene median **23.5 FPS** (min 11.8, max 24.4), with 41 ms of GPU time per 42 ms frame. The submit worker was idle 31 ms per frame and sync took 9.8 ms. Per-frame work matches E006 (34 sync calls, about 7,400 misses, about 85k wraps, same pipeline counts), so this is the same scene. Earlier runs at 6–10 FPS spent 17–20 ms per frame on the same sync work. That points to machine contention during those runs, not a code effect. Nothing heavy was running alongside this one; the game used about 7 cores.
- **Fence round trip ruled out:** `fence_ev=0`, 3 `GetCompletedValue` polls per frame, `lock_wait=0`, `comp_lock=0.04ms`. The title neither waits on fence events nor spins on fences.
- **Miss reasons:** 6,888 of 7,435 misses per frame (93%) are typed buffer views, which the view cache refused. Then come 163 for kind and 22 with no view. Miss CPU is 11.2 ms per frame.
- **Write faults:** About 205 per frame, with 2.8 ms of protection calls and 0.8 ms of guard-lock waits.
- **Decision:** At this run's speed the GPU is the limit. Next: (1) cache typed buffer views; (2) cut GPU time. Merge `srt54558/main`, which adds hardware RayQuery and skips the title's software BVH build, and measure it.

## Batch 3 (run in E010)

- Merged `srt54558/main` at `4cfa0af` (16 RT commits): `MACBOX_METAL_HW_RT=1` mirrors the title's BLAS/TLAS builds into Metal acceleration structures. `MACBOX_METAL_HW_RT_SHADERS=1` lowers its RayQuery sites to Metal ray queries and skips the software BVH builder's dispatches. Both are opt-in.
- `MACBOX_VIEW_CACHE_TYPED=1`: typed buffer views enter the view cache as a `Weak<TypedView>`. A hit refreshes `last_used` and gives the slot its strong reference back, so `evict_unused_typed` still sees live views. A view evicted in the meantime is a miss.
- All 89 synthetic Metal tests pass with the switch both off and on.

## E010 — Typed-view cache plus hardware RT (first try)

- **Build:** `80817e7`, E009 settings plus `MACBOX_VIEW_CACHE_TYPED=1`, `MACBOX_METAL_HW_RT=1` and `MACBOX_METAL_HW_RT_SHADERS=1`. Local log `macbox-performance/e010/launch.log`.
- **Typed cache:** Misses fell from 7,435 to about 970 per frame, and miss CPU from 11.2 to 2.6–3.4 ms. Sync wall time stayed at 9.6 ms, but the host is not the bottleneck at this speed.
- **Hardware RT:** It was active (about 26k BLAS and 2k TLAS builds). Steady state was 22.5 FPS with 43.4 ms of GPU per frame, against E009's 23.5 and 41. **This run is invalid for RT:** the translation cache key did not include `MACBOX_METAL_HW_RT_SHADERS`, so cached translations without the RayQuery substitution were reused (fixed later, see E014).

## E011 — GPU profile (`MACBOX_METAL_STATS=2`)

- **Settings:** E009 plus the typed cache. 23.6 FPS, the same as E009, so the profiler costs nothing measurable.
- **GPU breakdown per frame:** 41.2 ms of command-buffer time. Compute: title 16.9 ms, title mixed with our clamps 9.1, aux 0.2. Render: vertex 4.8, fragment 9.9, depth 3.1, color 11.0. MetalFX 0.5. Blits 0.5. About 25.5 ms of the compute sits in about 53 encoders per frame that mix pipelines. The main 1280×720 color passes (37 per frame) take about 9 ms.

## E012 — Per-pipeline GPU profile (`MACBOX_METAL_STATS=3`)

- Splitting encoders per pipeline costs about 6 ms of GPU (17.9 FPS). The 12 hottest compute pipelines total only about 8.8 of 31.8 ms (largest 1.34 ms), so compute time is spread across many large translated programs (40–280 KB of DXIL). No single shader is worth hand-tuning.

## E013 — Shader converter without globally coherent views (`MACBOX_METAL_IR_COHERENT=0`)

- **Change:** New switches `MACBOX_METAL_IR_COHERENT=0|1` and `MACBOX_METAL_IR_BOUNDS=0|1`, folded into the IR cache key and directory tag. All 89 Metal tests pass with each.
- **Result:** The switch was confirmed active (new cache directory). It ran at 23.3–24.0 FPS, with title compute at 16.6 ms against 16.9. **No effect:** coherence is not what makes compute slow. The switch stays opt-in.

## E014 — Hardware RT with correctly keyed translations

- **Fix:** Shader translations now key on `MACBOX_METAL_HW_RT_SHADERS`, so translations cached without the RayQuery substitution are not reused (E010's flaw).
- **Result (`MACBOX_METAL_HW_RT=1`, `MACBOX_METAL_HW_RT_SHADERS=1`, typed cache):** Steady 23.5–23.7 FPS with 41.2 ms of GPU per frame, the same as without RT. Compute moved between buckets (title 14.3, mix 11.9) but totals the same, about 26 ms. **No gain.** It stays off.

## E015 — Cost of the title's software ray walks (`MACBOX_BVH_MISS=1`)

- **Result:** 24.3–25.0 FPS with 39.0–39.8 ms of GPU, so all BVH traversal costs only about 1.5–2 ms of GPU per frame. It is not the lever. The switch would also blank reflections, so it stays off.
- **Queues (new `exec_kind` counter):** Per frame, the direct queue gets 10 `ExecuteCommandLists` calls with 200 segments, and the compute queue 7 calls with 9 segments. The title uses async compute. Our Metal path serializes everything on one queue behind one fence.
- **Encoders per frame (bridge stats):** 69 compute, 113 render and 29 blit encoders; about 2,470 dispatches (910 indirect); 444 compute memory barriers; command-buffer gaps of only 0.8 ms per frame. The GPU is fully busy running the title's work.

## E016 — Loose render-to-compute fence (`MACBOX_METAL_LOOSE_FENCE=1`) and frame snapshots

- **Changes:** `MACBOX_METAL_SNAPSHOT=<folder>` (with `MACBOX_METAL_SNAPSHOT_EVERY`, default 600) writes the presented picture as a PNG from the bridge, which allows image checks without screen capture. `MACBOX_METAL_LOOSE_FENCE=1` lets a compute encoder skip waiting for the preceding render pass when no title barrier came after it. The render fence stays armed for later passes. Blits, presents and the first compute encoder of a command buffer still wait. All 89 Metal tests pass with the switch both off and on.
- **Result:** 22 of 69 compute encoders per frame skipped the wait. Steady 24.1–24.2 FPS against 23.5, about +3%. Snapshots at frames 4800 and 5400 show a correct picture, with no flicker or corruption visible in the stills. (Snapshots stay in the local evidence folder; they are not committed.)

## E017 — `MACBOX_METAL_FAST_IR=2` with loose fences

- **Result:** Steady **25.6–25.9 FPS** with 37.6 ms of GPU per frame (compute title 16.1, mix 8.3; fragment 9.4). That is about +2 FPS over E016 and +2.3 over E009. Snapshots at frames 4800 and 7200 match E016's picture. Mode 2 drops bounds checks, sample-NaN-to-zero, inf-to-NaN positions, position invariance, coherence and FP64 emulation. E013 showed coherence alone does nothing, so the gain comes from the rest.
- **Note:** The benchmark scene is the opening shot, which the title loops while it waits. It is the heavy window all runs since E003 have measured.

## E018 — Repeat of the E017 configuration: power mode found as the source of variance

- **Result:** 7.2–7.6 FPS (135 ms frames). GPU encoder time was 42.6 ms (like the fast runs), but command buffers sat 63 ms per frame in GPU gaps. Host work slowed down across the board: bridge encoding 30.5 ms per frame against 8.4, sync 16.9 ms against 9.7, full uploads 5.0 ms against 1.0.
- **Cause:** `pmset -g custom` shows **AC Power `powermode 1` (Low Power Mode)** and Battery `powermode 0` (automatic). The power log puts E003–E008 (6–10 FPS) and E018 on AC, and E009–E017 (22.5–25.9 FPS) on battery. All earlier "run-to-run variance" was the power mode, not the code. Comparisons are valid only within one power mode.
- **Queues:** Per frame, the direct queue gets 10 calls, 200 segments and 166k stream words; the compute queue gets 7 calls, 9 segments and 16k words (about 9% of the words). An async-compute Metal queue could overlap at most that share.
- **Rule from here:** Record `pmset -g | grep powermode` and the power source with every run. GPU-side changes can also be compared by encoder GPU time (`enc_sum`), which depends little on the host.

## E019 — Queue lane tags in the GPU profile

- **Change:** Each submitted segment carries a `K_TAG` word with its D3D12 queue type and whether the title waited before it. The GPU profile reports the compute queue's encoder time as `async=`.
- **Result (AC, Low Power Mode):** The compute queue costs **5.6 ms** of the 41 ms encoder total per frame. That is the most an async lane could hide.

## E020 — Async lane (`MACBOX_METAL_ASYNC_LANE=1`)

- **Change:** Compute and blit encoders from the compute queue wait for and update their own fence (`afence`) instead of the global one, so direct work encoded after them may overlap them. The lanes join through an empty blit at the title's fence and memory waits, and before each command buffer's first async work. Segments that render, upscale, resolve or move data to or from the CPU stay on the direct lane. Every lane joins before a command buffer's completion signal whenever fences are loosened (async lane or loose fence), so completion serials never pass work still running.
- **Runs (all AC, Low Power Mode, E017 switches plus the async lane):**
  - E020 and E020d launched while the previous game's memory was still being reclaimed (49% free). Both hit `kIOGPUCommandBufferCallbackErrorOutOfMemory` on the first command buffers (21 errors) and stalled on a light screen. E020b and E020c, launched later, had no errors. **Rule:** `macbox-performance/launch.sh` now waits until the previous game has exited and 70% of memory is free.
  - E020b: the first version joined lanes at every direct segment with a wait: **209 joins per frame**, enc_sum 48 ms, 4–6 FPS. Joining only async work not yet joined brought it down to 16 joins.
  - E020c: 7.1–7.9 FPS, enc_sum 42.7 ms, but a snapshot showed **block corruption on a face**. A command buffer could complete (and its serial free its scratch and staging memory) while async work from it was still running.
  - E020e (with the completion join): 7.6–7.9 FPS, enc_sum 40.4 ms (async 5.4), 9 joins per frame, no GPU errors. Snapshots are clean.
- **Decision:** Kept as opt-in. In Low Power Mode it is within noise of E018 (7.2–7.6 FPS). Its real gain needs a battery-mode run, where the GPU rather than the host sets the frame time.

## E021 — Low Power Mode off on AC: the async lane measured

- **Setup:** AC power, `powermode 0` (the user turned Low Power Mode off). E017 switches.
- **Result:** With `MACBOX_METAL_ASYNC_LANE=1`: **26.1–26.5 FPS**, enc_sum 37.6 ms, cb 36.8 ms, 9 lane joins per frame, no GPU errors. Without it (E021b): 25.7–25.8 FPS, enc_sum 38.8 ms. The async lane is worth about +0.6 FPS (+2.4%) and stays in the best configuration.
- **Gap left:** frames are 38 ms against 33.3; GPU time is 36.6 ms, so about 4 ms of GPU time per frame still has to go.

## E022 — `MACBOX_QUAD_SWAP=1` with `MACBOX_VIEW_INLINE=1`

- **Result:** 17.3–17.9 FPS. GPU time did not improve (enc_sum 38.9 ms), and frames grew to 56 ms on the host side. Rejected.

## E023 — Cost of compute barriers (`MACBOX_METAL_DROP_CBARRIER=1`, diagnostic)

- **Idea:** about 444 compute barriers and 220 encoder boundaries per frame each drain the GPU. Dropping every compute barrier would bound what eliding redundant ones could save.
- **Result:** The title faulted while loading (page fault on a read in title code) once its compute work ran unordered. No measurement. The switch stays as a diagnostic only.
- **Aftermath:** A compute shader of the crashed run kept running on garbage data. The GPU stayed at 100% utilization with no game running, about 15 GB stayed wired, and the process sat in state `E` (exiting), unkillable even by root `kill -9`. The next run (E024) hit GPU out-of-memory on its first command buffers. Sleep was refused (`SleepDisabled 1`). Nothing short of a restart freed it; the same symptom and outcome are reported on the same chip in [seedds/nxnative#2664](https://github.com/seedds/nxnative/issues/2664). The launcher now refuses to start while the GPU is busy or 10 GB or more is wired with no game running.
- **Prevention to do:** nxnative contains this with a per-thread cap on every compute loop (spin and flag waits included) plus an abort word raised on the GPU by the first thread at the cap, which every capped loop polls every 1,024 iterations (PR #2709, landed as bb574c70). Our translator's loop limit is per loop, so nested loops on garbage can still run for hours.
- **Shader IR look:** The converted Metal IR (`llvm-dis` from Homebrew LLVM on the metallib inside the IR cache) of the largest compute program has 41k predicated selects on 8.7k distinct lane conditions, 25k `and i1`, and about 24k float multiply/add/fma. The structurizer already proves EXEC where it can and caches each guard per block, so the remaining selects mostly mirror the console compiler's own if-converted code. No quick, exact win there.

## Fork survey (2026-12-07)

- `0xjohnnydev/macbox-gdk` PR #83 (indirect compute overlaps until the title's barrier): our base already defaults to fully concurrent compute, which goes further. Nothing to take.
- PR #92 (amortized view-cache pruning), #98 (separate residency set for wraps), #71, #76, #77: correctness or host-side; not merged here.
- `srt54558/main` (15 commits): fast-trace SAH BVH, single-call opaque hardware ray queries across all 31 RT sites, render IMP cache, faster descriptor sync, eviction-stall fixes and background release. **Merged** (b9d7887). Two conflicts were resolved: the descriptor cache now inserts after the stripe loop and keeps our miss timing, and the bridge uses `commit_residency_rt()`. The merged code called `crate::metal::on()` outside its Windows gate, which broke the host build; that is fixed (7850320).

## Entry format

Use an ID, hypothesis, source links and revisions, experiment branch and build SHA, state of caches and exact settings, control and variant, scene and sample boundaries, local evidence location, FPS and frame-time tails, image and memory observations, test results, decision, next runnable action, and pushed ref. Note interrupted runs and what can be recovered. Avoid copying titles, raw logs or identifiers from commercial programs into the ledger.
