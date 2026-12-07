# First profiling pass

The game stayed open during three local macOS `sample` captures. Each capture requested six seconds of sampling at a 2 ms interval. The machine’s Command Line Tools do not include `xctrace`. Across all three captures the most frequent collapsed leaf was unresolved, with Rosetta appearing among other leaves. The counts aggregate many threads, including sleeping ones. These samples cannot attribute individual frame stalls to guest code, Wine, Rosetta or the graphics backend.

## Two different GPU gap patterns

The idle summary covers 90 reported events in an earlier profiled run. Use the command below to apply the same analysis to another log. This is a thresholded diagnostic log and the counts apply only to the gaps it reported.

| Reported idle | Time since previous commit | Time from this commit to GPU start | What the timestamps support |
|---:|---:|---:|---|
| 886 ms | 886 ms | 1 ms | Work arrived late and started almost immediately. |
| 766 ms | 764 ms | 3 ms | A second interval with the same late-submission pattern. |
| 341 ms | 1 ms | 577 ms | The work had already been committed. Inspect dependencies, residency, and queue scheduling. |

There were 45 reports with at least 100 ms between commits and 41 with at most 10 ms between commits. The idle duration and queue delay use different reference points and should not be added. In particular, these data do not establish that the driver was doing residency work or that guest simulation was slow. The later host samples are from a different run and cannot be paired with these events.

## Compute attribution

Most of the cost lands in the bridge’s `multi` bucket. In the heavy level-2 report, sampled mixed compute encoders accounted for roughly 27–52 ms per frame across selected windows. The individual compute rows in those windows were mostly below 1 ms each. The code at `GPROF_CPIPE` in `tools/macos/metal-bridge.sh` assigns a mixed label when an encoder uses different pipelines. The dominant cost therefore cannot yet be attributed to an individual kernel.

Level 3 adds encoder breaks on pipeline changes to expose more single-pipeline data. That can change synchronization, overlap and the measured cost. Use separate short level-3 captures for candidate discovery and level-2 or unprofiled runs to confirm throughput. Keep shader identifiers and extracted data local.

The existing GPU-produced indirect-dispatch tests in `crates/gdk-gpu/src/metal/tests/gpu_produced_indirect.rs` are the synthetic correctness starting point. They exercise argument generation and an explicit dependency in the same submission. They do not model the cost of the game’s mixed encoders. A useful next synthetic measurement alternates two authored indirect compute kernels with disjoint output regions, then adds a producer/consumer dependency after an explicit barrier. Compare GPU time, encoder count and output under `pipeline` and `direct` while varying the number of records. Add split-wave kernels only after the level-3 capture indicates which kind of compute warrants reproduction.

## Instrumentation to add next

1. Correlate a monotonic frame and submission ID across command-list replay, residency commit, Metal commit, start, completion and present. Add scopes for queue waits and residency commits before adding broad guest tracing. Record predecessor dependencies and outstanding queue depth at the two kinds of gaps.
2. Use a short Metal System Trace plus host time profile if full Xcode is available. If it is unavailable, emit the bridge spans and wait identities directly. Validate the trace first on an authored mixed-encoder workload so its timeline can be checked against known dependencies.
3. Collect the same spans on a fixed scene, warm cache, and stable drawable. Take a short level-3 GPU capture in a separate replay after preserving the current session’s progress.

## Synthetic correctness check

All 98 Metal tests passed in both `pipeline` and `direct` modes using an isolated CrossOver test bottle. The earlier attempt in the active game’s bottle exited before the suite reported any results. The isolated suite timings are not FPS evidence because the game remained running on the same GPU. This baseline used the existing MacBox instrumentation.


## Reproduce the idle classification

```sh
awk '/GPU idle/ {
    seen++
    for (i = 1; i < NF; i++) {
        if ($i != "committed") continue
        if ($(i+1) <= 10) short++
        else if ($(i+1) >= 100) long++
        else middle++
    }
}
END { printf "reported=%d short=%d long=%d middle=%d\n", seen, short, long, middle }' launch.log
```

## Submission trace checkpoint

Set `MACBOX_METAL_SUBMIT_TRACE_MS=25` for a short replay on the development branch. A line identifies the final command buffer in a title submission by its serial and reports monotonic timestamps for entry, commit, GPU start/end and the completion callback. The residency durations cover the submission's explicit flushes. The previous completed serial shows progress at commit time, and it can differ from the actual number of queued buffers because auxiliary buffers can share a submission.

Subtract commit from GPU start to measure queue delay and GPU start from GPU end to measure command execution. With a matching GPU idle report, these spans can separate a late submission from dependency or scheduling delay. Time since the prior commit alone cannot identify the cause. The trace leaves presentation and auxiliary command buffers outside its scope and does not resolve guest thread stacks.

The bridge built and all 98 synthetic Metal tests passed with tracing enabled. The low test threshold produced 143 records, all ordered entry → commit → GPU start → GPU end → callback. A trace from the game scene is still needed.
