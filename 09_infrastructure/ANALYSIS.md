# Class A — #10 Reimagining the Lifecycle of American Infrastructure — COMPUTED
*Sources: ARTBA 2025 Bridge Report (FHWA NBI, downloaded June 24, 2025) + ARTBA Dec 16, 2026 update. Compiled 2026-12-18.*

## Verified numbers
- **624,167 bridges** (2025 NBI): 272,774 good (43.7%), 309,716 fair (49.6%), **41,677 poor (6.7%)**
- 1-in-3 needs repair or replacement; 220,295 spans need work, **74,472 should be replaced**
- Poor bridges carry **163 million crossings/day** (2026 update: 148.6M on 41,142 bridges, 6.6%)
- **$467 billion** estimated repair bill (ARTBA, from state cost data)
- Worst states (% poor): **Iowa 19%** (4,424 bridges), West Virginia 18%, South Dakota 16%, Maine 15% (worsening), Rhode Island 14%
- Trend: poor count falling slowly (-390 yr/yr); fair share growing as repair money lands
- Bridge Formula Program: $27.5B through FY26; 55% committed as of July 2025 → **77% as of Sept 30, 2026** (~11,000 projects)

## The analysis
The lifecycle problem is a funding-velocity problem: the poor-bridge count falls ~1%/yr against a
$467B backlog — a 60+ year payback at current velocity. Genesis-relevant angle: grid buildout
(#15) and data-center siting (#9) consume the same construction trades and steel as bridge
rehabilitation — infrastructure competition is a labor-and-materials queue, not just a money queue.

## Next pass
FHWA NBI raw tables (public) → state-level age/condition cohorts; compute replacement-age
distributions per decile of construction vintage.


---
## PASS 2 — FULL NBI row-level analysis via BTS NTAD ArcGIS (2026-12-18)

Source: services.arcgis.com/xOi1kZaI0eWDREZv/.../NTAD_National_Bridge_Inventory/FeatureServer/0 (BTS National Transportation Atlas Database — official NBI distribution), server-side grouped statistics. Raw: data.json. Note: this is the live FHWA-submitted register — 624,193 bridges (ARTBA's independent count: 624,167).

### Condition distribution (official BRIDGE_CONDITION)
Good 272,779 · Fair 309,729 · **Poor 41,685 (6.7%)**

### Worst states (% poor of state inventory)
| State | Poor | Total | % |
|---|---|---|---|
| Iowa | 4,423 | 23,716 | **18.6%** |
| West Virginia | 1,307 | 7,345 | 17.8% |
| South Dakota | 945 | 5,883 | 16.1% |
| Maine | 392 | 2,542 | 15.4% |
| Puerto Rico | 344 | 2,434 | 14.1% |
| Rhode Island | 110 | 787 | 14.0% |
| Pennsylvania | 2,813 | 23,314 | 12.1% |
| Louisiana | 1,423 | 12,684 | 11.2% |
| North Dakota | 470 | 4,250 | 11.1% |
| Michigan | 1,250 | 11,397 | 11.0% |
| New York | 1,741 | 17,666 | 9.9% |

### The age-decay curve (% poor by construction decade) — the report's core
| Built | Bridges | Poor | % poor |
|---|---|---|---|
| pre-1900 | 1,900 | 560 | 29.5% |
| 1910s | 4,885 | 1,609 | **32.9%** |
| 1920s | 15,577 | 3,228 | 20.7% |
| 1930s | 36,902 | 5,618 | 15.2% |
| 1940s | 22,743 | 3,143 | 13.8% |
| 1950s | 57,500 | 6,101 | 10.6% |
| **1960s** | **92,892** | **7,925** | **8.5%** |
| 1970s | 78,587 | 5,934 | 7.6% |
| 1980s | 76,607 | 3,480 | 4.5% |
| 1990s | 80,858 | 1,898 | 2.3% |
| 2000s | 72,584 | 679 | 0.9% |
| 2010s | 57,413 | 157 | 0.3% |
| 2020s | 21,122 | 30 | 0.1% |

**The finding:** failure is an age function with a ~60-year fuse. The 1960s Interstate-boom
cohort is the largest inventory mass ever built (92,892 bridges) and is now crossing into the
poor band (8.5%, the steepest absolute contributor: 7,925 bridges). Projected on this curve,
the 1960s-70s cohorts put ~15,000+ bridges into poor condition by the mid-2030s absent
intervention. Iowa's 18.6% is the canary: oldest rural-bridge inventory in the nation.

### Method
ArcGIS FeatureServer grouped statistics (server-side): total count, condition distribution,
poor-by-state, poor-by-year-built + totals-by-year-built, decade aggregation client-side.
Faults recorded: condition-letter casing ('P' not 'Poor'), ArcGIS count-field rename
(COUNT_OBJECTID), 404 slugs for zirconium-family NBI variants (n/a here).
