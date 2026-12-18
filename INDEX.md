# GENESIS CLASS-A — EXECUTION INDEX (v2)
*All ten directly-attackable National Challenges now carry verified content. Compiled 2026-12-18.
Every number traces to a primary source inside each artifact; gaps are recorded, not smoothed.*

| # | Challenge | Status | Artifact |
|---|---|---|---|
| 1 | Root Causes of Chronic Disease | **COMPUTED** | 02_chronic_disease/ — CDC PLACES 2025 Socrata aggregate |
| 4 | Veterans Health Outcomes | **COMPUTED** | 03_veterans/ — VA county data, 3,147 counties |
| 7 | Critical Minerals Supply | **COMPLETE — NIR table 18 commodities (pass 5)** | 05_critical_minerals/ — 18 commodities, 2021-25 NIR + import sources; strategic chokepoints (gallium/antimony/lithium/tantalum/niobium/bismuth/beryllium) added pass 5 |
| 9 | Data Centers Leadership | **COMPUTED** | 04_datacenters/ — LBNL-2001637 w/ page cites |
| 10 | Infrastructure Lifecycle | **COMPUTED** | 09_infrastructure/ — ARTBA 2025 NBI + Dec 2026 update |
| 13 | Nuclear Cleanup ($540B) | **COMPUTED** | 13_nuclear_cleanup/ — watchdog baseline |
| 14 | Water for Energy | **COMPUTED** | 08_water_energy/ — USGS 2020 + PP 1894D |
| 15 | Scaling the Grid | **COMPUTED** | 06_grid_queues/ — LBNL Queued Up 2026 |
| 24 | Space Mission Data Mining | **COMPUTED — PDS census done (pass 4)** | 10_space_mission_data/ — 4,138 PDS collections, dormancy census |
| 32 | Software Understanding | **COMPUTED** | 07_software_estate/ — local estate metrics |

**Scoreboard: 10/10 COMPUTED — FULL CLASS-A SWEEP COMPLETE (2026-12-18, pass 4: PDS dormant-archive census; minerals NIR on pass 3; LBNL on pass 2).**

## The cross-challenge finding (the analysis the institutions didn't publish)
- Data centers need **74–132 GW by 2028** (LBNL p.6)
- **2,061 GW** sits in interconnection queues; historically only **~13% of requested capacity** completed
- The July thermoelectric withdrawal peak (**80,827 mgd**) collides with data-center cooling demand
- $467B bridge backlog and grid buildout compete for the same trades and steel
- Critical-mineral chokepoints are not hypothetical: China banned antimony exports to the US (Dec 2024, price 2.5x), China holds 73% of cobalt and 26% of US tungsten imports under new export controls
→ The Genesis Mission's hardest constraint is not model quality. It is **power, water, materials, and crews** — four queues the platform does not control.

## Next passes (queued — capacity-gated on this box; run when headroom allows)
1. ~~MCS NIR% per-commodity table~~ — **DONE 2026-12-18 (pass 5): deepened 11→18 commodities with the strategic chokepoints (gallium/antimony/lithium/tantalum/niobium/bismuth/beryllium); pdfplumber was available after all; MCS 2026 source PDFs published. Quantified the China export-control cluster: gallium 100% NIR, antimony 91%, germanium >50% (41% China), tungsten 26% of imports.**
2. ~~LBNL XLSX per-project completion analysis~~ — **DONE 2026-12-18 (PASS 2, openpyxl read-only stream; starvation ratio 14.4 GW withdrawn : 1 GW built, IR→IA median 13.3→44.8 mo; see 06_grid_queues/ANALYSIS.md)**
3. ~~NASA PDS dormant-archive sweeps~~ — **DONE 2026-12-18 (pass 4): 4,138 collections censused; 28.2% >5y untouched, 352 (8.5%) >10y; PDS_RMS: all 329 collections >25y. See 10_space_mission_data/ANALYSIS.md.**
4. FHWA NBI state cohorts (age/condition by state, replacement-age deciles) — raw NBI fetch is heavy; FHWA page fetch timed out on this box 2026-12-18, needs a cloud-headroom job or a lighter NBI summary source
