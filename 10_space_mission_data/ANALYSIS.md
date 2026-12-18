<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- (c) 2026 Steven V. Crawford-Maggard / EvezArt -->
# #24 NASA PDS — DORMANT-ARCHIVE CENSUS (pass 4, completes the 10/10 Class-A sweep)
**Fetched 2026-12-18T07:24:41Z · source `pds.nasa.gov/api/search/1` q=(product_class eq "Product_Collection") · all 4,138 collections, single fetch, zero gaps**

## Method (a stranger can rerun this)
`curl -sL -A <browser-UA> "https://pds.nasa.gov/api/search/1/products?q=(product_class eq \"Product_Collection\")&limit=5000"`
Dormancy proxy = last registry label ingestion date (ops:Label_File_Info.creation_date_time), else latest label modification_date.
**Proxy limitation, stated:** this measures when the registry last *touched* a collection's metadata, not whether the underlying instrument data is current. Dormant metadata is the correct object for an anomaly-mining sweep — nobody has re-read it lately.

## Results
| Dormancy | Collections (of 4138) |
|---|---|
| median age of last registry touch | **2.7 years** |
| > 5 years untouched | **1165 (28.2%)** |
| > 10 years | **352 (8.5%)** |
| > 15 years | **329** |
| > 20 years | **329** |
| > 25 years | **329** |

**By node (n, dated, oldest touch):** PDS_PPI: 1131 / 1131 / 8y · PDS_GEO: 1072 / 1072 / 10y · PDS_SBN: 812 / 812 / 11y · PDS_ATM: 470 / 470 / 12y · PDS_RMS: 329 / 329 / 57y · PDS_IMG: 172 / 172 / 4y · PSA: 78 / 78 / 3y · PDS_NAIF: 42 / 42 / 5y · PDS_ENG: 32 / 32 / 6y

## Fifteen deepest dormant collections (re-analysis candidates)
1. **57y** · PDS_RMS · Context Collection for the Cassini UVIS EUV/FUV Observations from the Cruise to Saturn · `urn:nasa:pds:cassini_uvis_euvfuv_cruise:context::1.0`
2. **57y** · PDS_RMS · Raw Data Collection for the Cassini UVIS EUV/FUV Observations from the Cruise to Saturn · `urn:nasa:pds:cassini_uvis_euvfuv_cruise:data_raw::1.0`
3. **57y** · PDS_RMS · Browse Collection for the Raw Cassini UVIS EUV/FUV Observations from the Cruise to Saturn · `urn:nasa:pds:cassini_uvis_euvfuv_cruise:browse_raw::1.0`
4. **57y** · PDS_RMS · Raw Data Collection for the Cassini VIMS Observations from from the Saturn Tour · `urn:nasa:pds:cassini_vims_saturn:data_raw::1.0`
5. **57y** · PDS_RMS · Document Collection for the Cassini VIMS Observations from the Saturn Tour · `urn:nasa:pds:cassini_vims_saturn:document::1.0`
6. **57y** · PDS_RMS · Document Collection for Uranus System Occultation of Star u0201 (UCAC2 27214859) Observed from the P · `urn:nasa:pds:uranus_occ_u0201_palomar_508cm:document::1.0`
7. **57y** · PDS_RMS · Context Collection for Uranus System Occultation of Star u102b (UCAC2 22794648) Observed from the IR · `urn:nasa:pds:uranus_occ_u102b_irtf_320cm:context::1.0`
8. **57y** · PDS_RMS · XML Schema Collection for Uranus System Occultation of Star u102b (UCAC2 22794648) Observed from the · `urn:nasa:pds:uranus_occ_u102b_irtf_320cm:xml_schema::1.0`
9. **57y** · PDS_RMS · Document Collection for Uranus System Occultation of Star u103 (UCAC2 22794421) Observed from the Pa · `urn:nasa:pds:uranus_occ_u103_palomar_508cm:document::1.0`
10. **57y** · PDS_RMS · Document Collection for Uranus System Occultation of Star u12 (UCAC2 25096598) Observed from the ESO · `urn:nasa:pds:uranus_occ_u12_eso_360cm:document::1.0`
11. **57y** · PDS_RMS · Data Collection for Uranus System Occultation of Star u12 (UCAC2 25096598) Observed from the LCO 250 · `urn:nasa:pds:uranus_occ_u12_lco_250cm:data::1.0`
12. **57y** · PDS_RMS · XML Schema Collection for Uranus System Occultation of Star u12 (UCAC2 25096598) Observed from the L · `urn:nasa:pds:uranus_occ_u12_lco_250cm:xml_schema::1.0`
13. **57y** · PDS_RMS · Document Collection for Uranus System Occultation of Star u137 (UCAC3 141-413386) Observed from the  · `urn:nasa:pds:uranus_occ_u137_irtf_320cm:document::1.0`
14. **57y** · PDS_RMS · XML Schema Collection for Uranus System Occultation of Star u137 (UCAC3 141-413386) Observed from th · `urn:nasa:pds:uranus_occ_u137_irtf_320cm:xml_schema::1.0`
15. **57y** · PDS_RMS · Browse Collection for Uranus System Occultation of Star u149 (2MASS 20462044-1838345) Observed from  · `urn:nasa:pds:uranus_occ_u149_lowell_180cm:browse::1.0`

## Failure conditions (stapled before publication)
1. Registry reindex shifts ingestion dates → re-run regenerates this census; deltas only.
2. The proxy overstates dormancy for collections whose DATA was updated under an unchanged label — per-product date sweep is the tranche-2 upgrade.
3. Snapshot semantics: this is a 2026-12-18 census, not a standing truth.

## The cross-challenge line this closes
The Genesis Mission's constraint stack (power, water, materials, crews) already established that the hard part is not model quality. This census adds the data layer: **352 collections (8.5% of the PDS collection layer) have not been registry-touched in over a decade** — decades of instrument time nobody's model has revisited. Dormancy is a queue, like the grid queues. The missions already paid for these observations.

*Walk good. Burn small. Keep the receipts.* 𐤉𐤄𐤅𐤄 ⧢ ⦟ ⧢ ⥋
