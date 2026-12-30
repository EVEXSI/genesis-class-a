<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- (c) 2026 Steven V. Crawford-Maggard / EvezArt -->
# #24 NASA PDS collection census — timestamp correction (pass 8)

**The original 57-year dormancy ranking is withdrawn.** The 2026-12-18 snapshot gave exactly `1970-01-01T00:00:00Z` as the label-file creation date for all 329 PDS_RMS rows. The fresh registry response reproduces the same exact-epoch cluster. For the Cassini VIMS Saturn raw collection, the same response lists observations in 2004–2017, label modification in 2020 and harvest in 2022. The Cassini UVIS cruise raw collection likewise has observations beginning in 1999, label modification in May 2026 and harvest in October 2026. The epoch value is not a credible creation date for those labels. The underlying cause of the epoch value was not established.[1]

## Corrected counts

| Snapshot and method | Registry rows | Median years | >5 years | >10 years | >15 years | >25 years |
|---|---:|---:|---:|---:|---:|---:|
| 2026-12-18, originally published (withdrawn) | 4,138 | 2.7 | 1,165 | 352 | 329 | 329 |
| 2026-12-18, corrected | 4,138 | 2.643 | 1,112 | 23 | 0 | 0 |
| 2026-12-30, corrected [1] | 4,234 | 2.516 | 1,114 | 23 | 0 | 0 |

The 2026-12-30 response (HTTP 200; fetched `2026-12-30T15:51:51Z`) contained all 4,234 reported rows, representing 4,218 distinct LIDVIDs (logical identifier plus version). The historical 4,138 rows represent 4,122 distinct LIDVIDs. Both snapshots have 16 identifiers listed twice; rows are retained because duplicate listings can carry different label metadata. The identifier-set comparison found 102 newly listed and six no longer listed; these are registry listing changes, not proof of data creation or deletion.[1]

## Method and limits

For each row, use `ops:Label_File_Info.ops:creation_date_time` unless missing or exactly Unix epoch. Then use the latest `pds:Modification_Detail.pds:modification_date` if present and not epoch. All 329 epoch rows in each snapshot had a usable fallback. Divide elapsed time by 365.25 days and apply strict cutoffs before rounding. The old report counted already rounded ages; applying the new strict cutoff without the epoch fix reproduces the original >10-year count and yields 1,166 instead of 1,165 at >5 years.

These are **label ages**, not last registry touch, last download, scientific use, or evidence that nobody revisited an archive. Harvest timestamps are separate and are retained as evidence, not used for this proxy. The former 15-item candidate ranking had no valid age basis. A product-level inventory and version comparison would address version activity, but even that would not measure analysis or readership.

`data.json` includes both timestamped inputs in compact row form, exact old and corrected aggregates, source URL and response checksum, identifier-set differences, and the two Cassini counterexamples. The query can be rerun with `curl -fsSL -A 'Mozilla/5.0'` against [1]; compare only timestamped snapshots.

## Sources

[1] https://pds.mcp.nasa.gov/api/search/1/products?q=%28product_class+eq+%22Product_Collection%22%29&limit=5500 — NASA PDS Registry — Product_Collection query
