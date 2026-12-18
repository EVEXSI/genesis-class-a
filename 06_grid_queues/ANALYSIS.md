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


---
## PASS 2 — Per-project dataset analysis (LBNL data file thru-2025; extracted 2026-12-18)

Source: LBNL_Ix_Queue_Data_File_thru2025.xlsx (41 sheets; pre-computed analysis sheets parsed directly: 06, 21-25, 29, 31). Raw extract: lbnl_sheets.json.

### The starvation ratio
- Active queue: **2,290 GW (2024) → +603 GW new requests → 2,061 GW (2025)**
- **756.3 GW was withdrawn in 2025 while only 52.5 GW reached operation** — **14.4 GW withdrawn for every 1 GW built.**
- 113.7→137.2 GW sitting "suspended".

### Queue-to-agreement duration has TRIPLED
Median months from interconnection request to signed agreement: **13.3 (2004) → 32.6 (2020) → 44.8 (2025)**; p75 in 2025 = **60.0 months (5 years)**. Mean 2025 = 42.2 months (n=498).

### Who dies in queues (2000-2020 cohorts, capacity MW)
| Tech | Active | Operational | Withdrawn | Withdrawn share of ever-requested |
|---|---|---|---|---|
| Battery | 36,219 | 9,262 | **86,478** | 64% of all battery MW ever requested died |
| Solar | 121,264 | 77,681 | 497,586 | 6,224 withdrawn vs 1,150 operational (projects) |
| Wind | 51,417 | 136,842 | 679,696 | 3,928 vs 1,070 |
| Gas | 22,574 | 143,175 | 669,742 | completes well by capacity; dies by count (1,745 vs 814) |
| Nuclear | 3,109 | 12,540 | 52,837 | 63 vs 94 |

### By region (median IR→IA months, 2025)
ERCOT 225 requests pending · MISO 108 · SPP 93 · CAISO 72 — the wait is national, worst in Texas (volume) and CAISO (duration 72 projects in 2025 cohort).

### The analysis
The grid challenge is not a generation-shortage problem — it is a **completion-machinery problem**: 2,061 GW of already-requested capacity, 44.8-month median agreement times, and a 14.4:1 withdraw-to-build ratio mean the system destroys requested capacity faster than it delivers it. Genesis Challenge #15's "20-100x faster decisions" target is aimed at exactly this. Any data-center buildout (Challenge #9: 74-132 GW by 2028) that assumes queue-arrival speeds will miss its window by years.


---
## PASS 3 — End-to-end build time: request → commercial operation (2026-12-18)

Source: LBNL data file sheets 34 (IA to COD) + 37 (IR to COD) + 28 (IR to WD, 10,692 withdrawn projects parsed). Raw: lbnl_sheets2.json.

### Median months, interconnection request → commercial operation
| In-service year | Median | p75 |
|---|---|---|
| 2005 | 17.7 | 42.3 |
| 2010 | 33.5 | 50.5 |
| 2015 | 37.8 | 62.3 |
| 2020 | 46.1 | 56.3 |
| 2022 | 55.2 | 71.3 |
| 2024 | **62.7** | 80.3 |
| 2025 | **60.8 (mean 62.4)** | **86.1 (~7.2 years)** |

End-to-end build time has **more than tripled since 2005** (17.7 → 60.8 months median) and is still rising.

### Even after signing, building is slow
Median IA→COD (construction phase alone): **33.5 months in 2024** (p75 48.2). The queue is only half the delay — construction/interconnection build itself runs ~2.8 years median.

### The complete pipeline collision (Challenges #15 + #9 + #10)
- Median project timeline for a plant entering service in 2025: **~75.5 months (~6.3 years)** request-to-operation; p75 ≈ **116 months (~9.7 years)**.
- Data centers need 74-132 GW by 2028 → projects starting in 2026 enter service median **~2032**.
- Conclusion: the 2028 AI-power window cannot be served by normal queue timelines. It will be served by behind-the-meter gas/backup (pollution + cost) or missed. This is the single most actionable finding of the Genesis Class-A sweep.

### Pass 4 footnote — time-to-death (sheet 28, box-plot data)
Median duration from request to withdrawal for the **2025 withdrawal cohort: ~31.5 months (~2.6 years)** — death arrives *faster* than an interconnection agreement (44.8 mo median). Parsing caveat recorded: sheet 28 is a three-panel box-plot layout (A/B/C side-by-side); the 31.5 figure is the all-regions 2025 row, cross-checked against the by-region panel. Full raw rows preserved in lbnl_sheets2.json for a layout-exact re-parse.
