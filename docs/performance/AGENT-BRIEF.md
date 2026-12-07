# Brief for Claude Code or Codex

Copy the prompt below into a coding-agent session. Start one agent per investigation on its own branch or worktree. Assign one operator to schedule and run hardware benchmarks on the M4 Pro.

## Prompt

> Read ROADMAP.md, BENCHMARK.md and RESEARCH.md in `docs/performance`. Work in the MacBox GDK checkout. Inspect its AGENTS.md, contribution rules and asset policy. Record the branch, base commit and dirty status before edits.
>
> Pursue one investigation from the list below. Start by reproducing or reading the baseline trace. Use specific upstream commits, official platform documentation and relevant PR discussion to support a hypothesis. Cite the source path and revision and identify a material difference between that implementation and MacBox.
>
> Instrument the dominant path if the available data cannot isolate it. Make the smallest title-agnostic experiment that could disprove the hypothesis. Use authored synthetic cases for correctness. Keep the known 24 GB configuration for game benchmarks, test one variable at a time, and record a matched scene comparison. Keep title data, captures, shader identifiers and derived artifacts out of commits, shared trace dumps and PR bodies.
>
> Deliver the patch or reproducible negative result, the completed run record, test commands and results, residual uncertainty, and the next highest-value experiment. Coordinate GPU time with the operator and use local build/test work while another experiment owns the hardware. Keep experiments isolated until the evidence justifies moving them into the integration branch.

## Choose an investigation

- **Host timeline.** Explain three heavy submission gaps using a host stack trace and submission markers. Locate time before encode, runnable delay, blocked waits, guarded memory fault handling, and runtime completion. Start at `tools/macos/metal-bridge.sh`, `crates/gdk-gpu/src/list/metal.rs`, the queue code and `crates/gdk-gpu/src/nmt_pages.rs`. Return a ranked breakdown with one intervention.
- **Compute.** Time expensive dispatch families using Metal stats level 3. Use a generic shader to separate wave64 emulation, synchronization, divergence, indirect dispatch and occupancy. Start at `crates/gdk-shader/src/emit/lower.rs`, `crates/gdk-shader/src/emit/walk.rs` and the Metal bridge. Compare both execution and output.
- **Descriptors and memory.** Measure changes per frame, churn per resource, wait time, wires, reuse and pressure. Start at `crates/gdk-gpu/src/descriptor/metal.rs`, `crates/gdk-gpu/src/metal/memory.rs` and `crates/gdk-gpu/src/metal/texture/staging.rs`. Preserve late-wrap repair and GPU lifetime across reuse.
- **Cold and traversal hitches.** Track pipeline deduplication, archive coverage, first use and scheduling. Start at `crates/gdk-gpu/src/pipeline/make.rs`, `pipeline/library.rs` in the same crate and `shader_cache.rs`. Include a warm control and a deliberately cold run with isolated cache paths.
- **Upstream review.** Verify the current PR head, read the diff and relevant history, classify it as correctness, memory, observability or throughput, and give it a disposition with evidence. A review can close an investigation when it establishes that a PR targets a different bottleneck.

## Patch review

Start each change from the recorded benchmark commit. Run the asset policy and workspace tests. For Metal changes rebuild the bridge and run the synthetic Metal suite under Wine. Report every unavailable or failed check. Supply both performance and correctness evidence for anything proposed as a default. Keep a negative result in the experiment record when the baseline wins or the visual result regresses. The integration branch should contain changes that independently pass their acceptance criteria.
