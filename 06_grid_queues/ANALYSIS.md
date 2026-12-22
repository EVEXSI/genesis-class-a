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


---
## PASS 5 — Post-agreement attrition: signing does not save you (sheets 26/27, 2026-12-18)

Source: LBNL data file sheets 26 (withdrawn by phase), 27 (post-IA completion), 32 (duration by size). Raw: lbnl_sheets3.json.

### The finding
For interconnection agreements signed (2000-2020 cohorts), status as of end-2025:
- **By count: 51.4% operational (2,149) · 13.0% active · 0.9% suspended · 34.8% WITHDRAWN (1,453)**
- **By capacity: 43% operational (309 GW) · 15% active · 41% WITHDRAWN (296 GW)**

**Even after signing the agreement — past the queue gate — 34.8% of projects (41% of their
capacity) withdrew anyway.** Withdrawal happens at every phase: Cluster/SIS, Feasibility Study,
IA Draft/Execute (sheet 26 shows deaths across all four phases every year, with spikes like
192 Cluster/SIS withdrawals in 2008 alone).

### The complete death anatomy (all five passes)
1. Request stage: 756 GW withdrawn in 2025 vs 52.5 GW built — 14.4:1
2. Time-to-death: median 31.5 months (2025 cohort)
3. Time-to-sign: median 44.8 months
4. Post-signing: 34.8% of signed projects still withdraw (296 GW)
5. End-to-end: ~6.3 years median, p75 ~9.7 years

**The system loses roughly two-thirds of everything it ever touches.** The queue is not a
waiting room with a slow door — it is a attrition machine at every stage, and the 2028
AI-power window (74-132 GW) cannot be filled by projects that die at every phase.


---
## PASS 6 — Deep cuts: the duration family by region, type, service, and size (sheets 30/33/35/36/38/39/40; 2026-12-21)

Source: LBNL Queued Up 2026 data file (data through end-2025), panels A of the seven
previously-unparsed duration variants. Raw: lbnl_sheets4.json; tidy tables:
lbnl_deep_durations.json; derived: lbnl_deep_summary.json. Panel (B) box-plot
scaffolding dropped. Parsing caveat: the type panel's "All Types" row (n=276, median
62.9 mo) covers slightly fewer projects than sheet 37's all-projects row (n=294, 60.8 mo);
both recorded. Local file note: `lbnl_queue_thru2025.xlsx` in this directory is a corrupted
5 KB HTML download (failed fetch, kept as evidence); `lbnl2.xlsx` (15,571,236 bytes ≈ 14.85 MiB)
is the genuine data file and the source of every number below.

### 1. Where the 6-year end-to-end lives: region (sheet 38, 2025 in-service cohort, IR→COD median months)
| Region | n | Median | p75 |
|---|---|---|---|
| CAISO | 14 | **109.6 (9.1 yr)** | 119.6 |
| PJM | 46 | **82.6 (6.9 yr)** | 99.4 |
| **All regions** | 294 | 60.8 | 86.1 |
| SPP | 138 | 56.1 | 85.6 |
| Southeast | 19 | 54.4 | 84.6 |
| ERCOT | 74 | **48.0 (4.0 yr)** | 59.6 |

A CAISO project reaching COD in 2025 took **1.8× the national median** and **2.3× ERCOT's**.

### 2. Technology (sheet 39, 2025 IR→COD median): the interconnection tax is renewable-weighted
Solar+Battery **85.4** · Wind **85.2** · Solar **71.0** · All types 62.9 · Battery **42.8** · Gas **40.9** months.
The two technologies the queue needs most for the AI buildout (solar, wind) take ~2× as long
end-to-end as gas; hybridization (Solar+Battery) is the slowest of all.

### 3. Post-agreement construction is now the *bigger* half for wind (sheet 36, IA→COD 2025 median)
Wind **64.8** (n=18) · Solar 41.1 · Solar+Battery 37.4 · Battery 26.1 · All 30.7 · Gas **9.5** (n=9) months.
By region (sheet 35, 2025): PJM **68.1** (n=9), CAISO 36.3, SPP 34.3, ERCOT 26.5.
Signing the IA does not start the clock fairly: wind spends 5.4 years building *after* signing.

### 4. Queue-phase wait by region (sheet 30, 2025 signed cohort, IR→IA median)
SPP **66.0** (n=87) · CAISO 53.0 (n=69) · MISO 51.3 (n=105) · All 44.8 (n=498) · ERCOT **22.1** (n=216).
ERCOT signs agreements 3× faster than SPP and still shows the shortest build (26.5 mo).

### 5. Service type (sheet 33, IA years 2021-2025, mean of annual medians)
ERIS (energy-only) **50.1 mo** vs NRIS 45.7 vs ERCOT 20.1. Even the "fast lane"
(energy-only interconnection) waits 2.5× longer than ERCOT's process.

### 6. Size penalty (sheet 40, 2,864 completed projects, IR→COD median)
<5 MW **20.2** · 5-<20 34.0 · 20-<50 47.8 · 50-<100 49.5 · 100-<200 54.4 · **200+ MW 58.4 months** —
a monotonic ~2.9× penalty for scale (2019+ in-service years show the same shape, 21.3 → 58.5).

### The complete picture (passes 2-6)
The queue is slow everywhere, but the depth is uneven: **CAISO 9.1 years and PJM 6.9 years
end-to-end vs ERCOT 4.0**; solar/wind carry a 2× interconnection tax vs gas; wind's
construction phase alone outlasts gas's entire lifecycle; and every doubling of project size
adds months, not weeks. Challenge #15's "20-100× faster decisions" target is aimed at the
~45-month IR→IA median and its 3× regional spread — the wait, not the construction, is the
single largest compressible block in the 2028 AI-power window.
