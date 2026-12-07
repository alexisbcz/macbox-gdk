# Instrumented restart

Build `d0057a2` on `macbox-perf`, native Metal, Series S, 1280×720 drawable, warm cache, direct compute scheduling and the existing 24 GB memory settings. Enabled `MACBOX_METAL_STATS=1` and `MACBOX_METAL_SUBMIT_TRACE_MS=25`. The process was left running and the launch log continues to grow.

## Slow scene capture

The fixed summary window runs from 2026-12-07T12:58:02.015284Z through 2026-12-07T12:59:10.867734Z. It starts at the first five-second frame summary reporting at least 50 ms GPU time. Across 14 summaries, FPS ranged from 1.11 to 6.12 with a median of 1.85. Reported GPU time had a median of 125.8 ms per frame. The highest skipped-operation count was 29 and the highest GPU error count was 0.

| Phase | Median (ms) | P95 (ms) | Max (ms) |
|---|---:|---:|---:|
| Entry to commit | 1.60 | 17.46 | 151.80 |
| Submit lock wait | 0.00 | 0.00 | 0.15 |
| Residency lock wait | 0.00 | 0.00 | 0.22 |
| Residency commits | 0.00 | 8.14 | 144.96 |
| Commit to GPU start | 649.97 | 1355.26 | 2211.48 |
| GPU start to end | 4.39 | 38.07 | 95.76 |
| GPU end to callback | 0.13 | 167.27 | 277.24 |

These percentiles describe 1546 traced final command buffers that took at least 25 ms from entry to GPU completion. They do not describe all submissions or frame latency. The queue interval includes waits and dependencies before GPU execution. It does not identify their cause. The residency timings cover explicit flushes inside the traced submission, so they cannot rule out driver-side residency work.

There were 259 reported GPU idle events in the window. Of these, 222 followed commits no more than 10 ms apart and 3 followed commits at least 100 ms apart. The largest observed idle gap was 430 ms.
