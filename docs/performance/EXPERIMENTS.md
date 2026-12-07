# Performance experiment ledger

Append a short record after every experiment, including inconclusive runs. Update [STATE.md](STATE.md) separately so the next session has a single place to resume. Put research sources and long-lived technical conclusions in [RESEARCH.md](RESEARCH.md) and change sequencing in [ROADMAP.md](ROADMAP.md) when the evidence warrants it.

## E001 — Instrumented restart

- **Question:** Where do the delays occur between title submission entry and Metal execution?
- **Build and evidence:** `d0057a2`, warm 1280×720 run with trace threshold 25 ms. [Aggregate capture](RESTART-TRACE.md)
- **Result:** 1.85 FPS median in the slow scene. Among the selected submissions, median entry-to-commit was 1.6 ms and median commit-to-start was 650 ms. No GPU errors in the captured window.
- **Decision:** Prioritize queue scheduling and dependencies. Current traces do not identify the cause and do not cover every submission.
- **Validation and checkpoint:** [Synthetic trace validation](FIRST-PROFILE.md) · [Pushed aggregate](https://github.com/alexisbcz/macbox-gdk/commit/bc8e658)

## Entry format

Use an ID, hypothesis, source links and revisions, experiment branch and build SHA, state of caches and exact settings, control and variant, scene and sample boundaries, local evidence location, FPS and frame-time tails, image and memory observations, test results, decision, next runnable action, and pushed ref. Note interrupted runs and what can be recovered. Avoid copying titles, raw logs or identifiers from commercial programs into the ledger.
