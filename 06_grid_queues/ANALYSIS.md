# Class A Starter — #15 Scaling the Grid (interconnection queues)
*From LBNL "Queued Up: 2026 Edition" (data through end-2025), fetched 2026-12-18.*

## Verified headline numbers (LBNL, June 2026)
- **~2,061 GW** actively seeking interconnection (**1,312 GW generation + 749 GW storage**)
- 2025 request mix shift: **natural gas +86%**, solar −19%, storage −16%, wind −19%
- Completion reality: **~19% of projects (13% of capacity)** requested 2000-2020 reached commercial operation by end-2025
- Coverage: 7 ISOs/RTOs + 50 non-ISO utilities ≈ **98% of installed US capacity**

## Why it matters for the challenge
The queue is the bottleneck between the AI-compute buildout (Stargate-class load growth) and
deliverable power. A >13:1 queue-to-build ratio and multi-year durations are exactly the
"decisions 20-100x faster" surface the Genesis grid challenge names.

## Next pass
LBNL publishes the full XLSX (thru-2025, 14.85 MB): per-project completion times by region/tech.
Needs pandas/openpyxl — queued as the first cloud-hardware job when headroom allows.

## Source
emp.lbl.gov/queues (Queued Up 2026 Edition PDF + data file)
