# NBI: Build-Vintage Cohorts and the Replacement-Age Gradient (Genesis Class-A pass — 09_infrastructure enhancement)

*Challenge #10 (Infrastructure Lifecycle). 2026-12-18. All numbers computed from real FHWA National Bridge Inventory records; method, sampling rule, and withheld items below.*

## What this pass is

The queued enhancement was **state-level age/condition cohorts and replacement-age deciles** from the raw NBI. The raw NBI is unreachable from this box (gate below), so the pass was completed against a **published 0.25% deterministic hash sample of the real NBI files** — `mehmetsean/bridgeplan/examples/panel_sample.csv`, which per its [DATA.md](https://raw.githubusercontent.com/mehmetsean/bridgeplan/main/DATA.md) contains **real public NBI records, not synthetic data**: bridges kept when `blake2b(state code + structure number) < 0.0025` of the hash range, so the same bridges appear in every year 2000–2025 (routine inspections, lowest applicable rating, later file wins on dedup).

- 22,417 observations → **17,937 bridge-only rows** (culverts excluded; flag=1 dropped 4,480)
- Jurisdictions observed: 52; observation years 2000–2025; build years 1876–2024
- Obs year used for age: **2025**

## The gate that shaped this pass (recorded, not smoothed)

1. `fhwa.dot.gov` **unreachable from this box** — HTTP 000 on every path probed (homepage, `/bridge/`, all three direct-ZIP patterns, disclaim.cfm), 15 s timeouts. Confirmed twice on 2026-12-18.
2. `data.transportation.gov` Socrata dataset `uack-gist` ("National Bridge Inventory (NBI)") is **non-tabular** — every resource query returns `no row or column access to non-tabular tables`; `rows.csv` returns **410**. Its metadata's 34 `additionalAccessPoints` (1992–2025) all point back to fhwa.dot.gov.
3. `web.archive.org` **temporarily offline** during this pass; availability API returned no snapshots for the NBI disclaimer URL.
4. Live source for any future run with headroom: **`https://www.fhwa.dot.gov/bridge/nbi/ascii<YEAR>.cfm`** (per-year pages linking the all-states fixed-width zip, 2000–2025 confirmed listed as of 2026-11-17 per bridgeplan's DATA.md).

## Finding 1 — the deterioration gradient is textbook, and quantified

Median bridge age (2025) by lowest applicable NBI condition rating, national sample:

| Rating | n | Median age | p75 age |
|---|---|---|---|
| 9 (excellent) | 520 | 25 | 33 |
| 8 | 1,875 | 30 | 43 |
| 7 | 5,107 | 41 | 58 |
| 6 (satisfactory) | 4,871 | 59 | 76 |
| 5 (fair) | 3,397 | 65 | 81 |
| 4 (poor) | 1,480 | 71 | 84 |
| 3 (serious) | 487 | 77 | 89 |
| 2 (critical) | 146 | 72 | 92 |
| 1 (imminent failure) | 21 | 85 | 89 |
| 0 (failed) | 33 | 71 | 90 |

A new bridge sits at median age 25; by the time a bridge is "poor" (4) its median age is 71, and "serious" (3) at 77. The slope through ratings 9→5 (25→65) is ~5 years of age per rating step; below 5 it flattens at 71–77 — the failing stock is essentially the pre-1950 cohort (Finding 2).

## Finding 2 — the poor-bridge burden is a pre-1950 inheritance, not a maintenance-age problem

Poor share (rating ≤ 4) by build decade, national sample:

| Built in | n | Poor share |
|---|---|---|
| 1900s | 348 | **38.8%** |
| 1910s | 228 | **40.8%** |
| 1920s | 513 | **29.4%** |
| 1930s | 1,368 | 23.8% |
| 1940s | 832 | **33.1%** |
| 1950s | 1,993 | 17.9% |
| 1960s | 3,538 | 12.6% |
| 1970s | 2,615 | 9.5% |
| 1980s | 2,091 | 4.7% |
| 1990s | 2,134 | 0.7% |
| 2000s | 1,606 | 0.7% |
| 2010s | 585 | 0.0% |

The headline: **bridges built before 1950 are 18.3% of the sample stock (3,289 of 17,937) but 45.2% of the poor stock (≈980 of 2,167)**. Overall poor share in the sample is 12.1%; the 1910s cohort runs 3.4× that. Post-1980 construction is nearly clean (≤4.7%).

**The replacement-age signal:** poor-share crosses ~25% between the 1930s cohort (age ~95, 23.8%) and the 1940s cohort (age ~85, 33.1%) — i.e., American bridges hit their structural reckoning around **age 85**. Note the non-monotone bump: the 1940s cohort is *worse* than the 1930s (33.1% vs 23.8%) — the WWII-era construction quality dip, preserved in the data 80 years later.

## Withheld (recorded, not smoothed): the per-state table

The original pass spec asked for **per-state** cohorts. The sample's `state` column cannot be decoded to jurisdictions: it holds 52 distinct values ranging `014`–`721`, of which **48 fall outside both FIPS (01–56) and legacy NBI (1–54) state-code ranges** (e.g. `486`, `395`, `297`, `474`), and the bridgeplan README states results are "not for any owner's network." Only 4 values land in the code range (1,519 rows) — consistent with coincidence, not attribution.

Computing a state ranking from an undecodable key would be fabrication, so **the per-state table is withheld**. The vintage-cohort and gradient findings above are jurisdiction-independent and stand. A full per-state pass requires the raw all-states files (gate item 4) on a box that can reach fhwa.dot.gov.

## Sampling caveat (stapled to every number)

This is a **0.25% deterministic hash sample** of the NBI (median 364 observations per jurisdiction-code, min 2, max 1,704), not a census. Counts are sample-level; shares/medians are the correct statistics for a uniform sample but carry sampling error a 600 K-row census would not. No synthetic data was used; no jurisdiction attribution was inferred.

## Reproduction

- Sample: `https://raw.githubusercontent.com/mehmetsean/bridgeplan/main/examples/panel_sample.csv` (sha256 in that repo's `manifest.json`; retrieved 2026-12-18)
- Script logic: load CSV → drop `culvert==1` and non-numeric `rating`/`year_built` → age = 2025 − `year_built` → poor = `rating ≤ 4` → group by `year_built` decade and rating. Machine-readable output: `state_cohorts.json` (this directory).

## Cross-validation against the full census (added 2026-12-23 — supersedes two claims above)

The sibling full-census pass (top-level `09_infrastructure/`, BTS NTAD FeatureServer, official NBI distribution, **624,193 bridges, June 20 2025 snapshot**) permits direct cross-validation. Results:

**1. Unit-of-analysis correction.** The cohort table above counts inspection **records** (17,937), not unique bridges (1,814). Re-derived per unique bridge (last inspection, rating ≤ 4), the sample's decade rates shift materially.

**2. WWII-era quality dip — WITHDRAWN.** The record-level table shows 1940s (33.1%) > 1930s (23.8%); per unique bridge it inverts to 1940s 36.5% < 1930s 37.2% — and the full census agrees: **1940s 13.8% poor < 1930s 15.2%**. Census year-level rates (queried 2026-12-23 from the NTAD FeatureServer, `YEAR_BUILT_027` × `BRIDGE_CONDITION`) show war years 1942–45 at 14.3% weighted vs post-war 1946–49 at 10.9%, but pre-war 1936–41 at 14.6% — no decade-scale dip. The apparent 1945 elevation (18.5%) coincides with the 5-year-mark years (1930 20.4%, 1935 20.3%, 1940 18.1%, 1950 14.9% — all elevated), consistent with approximate-year coding, not wartime construction quality. **The WWII-dip claim was a record-mix artifact of this panel and should not be cited.**

**3. Pre-1950 overrepresentation among the poor — CONFIRMED.** Census: pre-1950 bridges are **13.9% of stock but 37.1% of poor (2.7×)**; this sample: 18.3% / 45.2% (2.5×). Direction and order replicate.

**4. Replacement-age signal — revised.** Census year-level rates put the 25%-poor crossing between the 1920s (20.7%) and 1910s (32.9%) cohorts — a structural reckoning around **age 100–110**, not ~85. The 85 figure was panel-specific (overall last-inspection poor rate 15.4% here vs census 6.7%; the panel over-samples old, deteriorating structures).

All absolute levels above are panel-specific; treat cohort *shares and ordering* as the transferable findings, with the census as the citable source of record.
