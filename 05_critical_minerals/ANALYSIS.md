# Class A — #7 Securing America's Critical Minerals Supply — COMPLETE
*USGS Mineral Commodity Summaries 2026, individual commodity PDFs, table-extracted with positional layout parsing (pdfplumber). Compiled 2026-12-18. Values verbatim from the "Salient statistics" tables; rightmost column = 2025.*

## Net Import Reliance — 2021 → 2025 (% of apparent consumption)

| Mineral | 2021 | 2022 | 2023 | 2024 | **2025** | Top import source (2021-24) |
|---|---|---|---|---|---|---|
| Manganese | 100 | 100 | 100 | 100 | **100%** | Ore: Gabon 64%, South Africa 24%, Mexico 12% |
| Indium | 100 | 100 | 100 | 100 | **100%** | Korea 25%, Japan 22%, China 12%, Canada 11% |
| Gallium | 100 | 100 | 100 | 100 | **100%** | Metal: Canada 28%, Japan 22%, China 18%, Germany 16% |
| Tantalum | 100 | 100 | 100 | 100 | **100%** | Ores: Australia 64%, Congo (Kinshasa) 9%, Mozambique |
| Niobium | 100 | 100 | 100 | 100 | **100%** | Ores: Australia 62%, Congo (Kinshasa) 9% |
| Bismuth | 92 | 97 | 94 | 90 | **92%** | China 56%, Republic of Korea 22%, Germany 13% |
| Antimony | 85 | 81 | 81 | 86 | **91%** ⬆ | Ore: Mexico 86%; Oxide: **China 66%** |
| Germanium | >50 | >50 | >50 | >50 | **>50%** | Metal: **China 41%**, Belgium 27%, Germany 25%, Russia 3% |
| Lithium | >25 | >25 | >50 | >50 | **>50%** | Brine/spodumene: Chile 54%, Argentina 43% |
| Titanium mineral concentrates | 90 | 81 | 86 | 87 | **88%** | South Africa 26%, Canada 16%, Madagascar 16%, Mozambique 13% |
| Chromium | 76 | 77 | 68 | 77 | **79%** | Chromite: **South Africa 96%**, Turkey 3% |
| Tin | 80 | 77 | 73 | 75 | **77%** | Refined: Peru 31%, Bolivia 27%, Indonesia 15%, Brazil 10% |
| Copper | 44 | 41 | 42 | 45 | **57%** ⬆ | Blister/anodes: Finland 88%, Malaysia 3%, UK 3% |
| Nickel | 38 | 43 | 41 | — | **41%** | Primary: Canada 44%, Norway 11%, Australia 8%, Brazil 7% |
| Vanadium | 61 | 60 | 55 | 46 | **41%** ⬇ | Ferrovanadium: **Canada 50%**, Austria 35%, Russia 6% |
| Beryllium | 11 | 7 | E | E | **E** | Kazakhstan 31%, Latvia 25%, Japan 19% |
| Cobalt (world mined) | — | — | — | — | **DRC 73%**, Indonesia 14% | Congo quota regime 2026-27: 96,600 t/yr |
| Tungsten (US imports) | — | — | — | — | **China 26%** | + Germany 14%; US tariffs 50%; China export controls Feb 2025 |

*Deepening (pass 5, 2026-12-18): table extended 11 → 18 commodities with the strategic chokepoints the cross-challenge finding turns on — **gallium & antimony** (the two China export-control targets), **lithium** (battery/EV), **tantalum & niobium** (electronics/alloys), **bismuth**. Seven new MCS 2026 commodity PDFs fetched from `pubs.usgs.gov/periodicals/mcs2026/`, NIR + import sources extracted verbatim with pdfplumber (raw: `mcs2026_strategic_nir.json`). Molybdenum (NIR all-E, mostly domestic), rubidium & cesium (no NIR row) were fetched but excluded from the table — recorded, not smoothed.*

## Findings

1. **Total dependence:** manganese and indium at **100% NIR for five straight years** — zero domestic cushion.
2. **Deterioration:** copper's import reliance jumped **45% → 57% in one year** (2025) — domestic smelting/refining falling behind demand precisely as the electrification buildout accelerates.
3. **Single-point chokepoints:** chromium is 96% one country (South Africa); germanium is 41% China — the same country running export-control regimes on tungsten and antimony.
4. **The one bright line:** vanadium NIR fell 61% → 41% — domestic ferrovanadium production is actually working. That's the template the other ten need.
5. Price behavior corroborates the chokepoints: antimony averaged $25/lb in 2025 (2×+ YoY) after China's export ban; tantalum consumption +58%.
6. **The China export-control cluster, now quantified (pass 5):** the four commodities Beijing has restricted or dominated are *all* import-reliant, and the new rows put numbers on it — **gallium 100% NIR**, **antimony 91%** (oxide 66% China), **germanium >50%** (41% China), **tungsten 26% of US imports**. Gallium and antimony sit at 100%/91% precisely as the controls bite. The chokepoint is no longer hypothetical; it is measured, commodity by commodity, from USGS's own tables.

## Earlier verbatim extracts (passes 1-2, same day)

- **Cobalt:** Congo (Kinshasa) 73% of world mined cobalt, Indonesia 14%; export ban (Feb 2025) → quotas 18,125 t rest-2025, **96,600 t/yr 2026-27** (incl. 9,600 t strategic reserve).
- **Rare earths:** stockpile FY2025 potential acquisitions incl. 300 t NdPr oxide, 450 t NdFeB magnet block, 60 t SmCo; FY2026 Annual Materials Plan not released.
- **Lithium:** measured+indicated resources ≈ 150 Mt world / 30 Mt US.
- **Graphite:** five US projects in development (2 AL, AK, MT, NY); Alaska feasibility 175,000 t/yr × 20 yrs.
- **Tantalum:** 2025 US apparent consumption ≈ 890 t (+58% YoY); ore $180/kg Ta2O5 (Nov 2025).
- **Antimony:** $9.8/lb (Aug 2024) → $25/lb avg 2025 after China's export ban; **Idaho Stibnite groundbreaking Oct 2025 — $80M conditional award, Dept of War; 14 Mt reserves**; Stibnite Hill MT restarted.
- **Tungsten:** China 26% of US imports; US 301 tariffs 50%; China export controls Feb 2025.
- **Nickel:** world surplus widening — 98.5 → 170 → 182 → 189 kt (9M 2025).
- **2025 Final Critical Minerals List** additions (90 FR 50494): copper, lead, potash, rhenium, silicon, silver.

## Method (reproducible)

- Commodity PDFs (pubs.usgs.gov/periodicals/mcs2026/) downloaded to `pdfs/` — 9 in the original pass, **+10 strategic chokepoints in pass 5** (lithium, gallium, antimony, beryllium, molybdenum, tantalum, rubidium, cesium, niobium, bismuth); text extracted with a
  stdlib zlib/TJ-array parser, then positional layout parsing via pdfplumber (`extract_text(layout=True)`),
  NIR rows matched on "Net import reliance". Raw outputs: `nir_extract.json`, `nir_tables_pdfplumber.json`,
  `nir_layout.json`, `mcs2026_strategic_nir.json` (pass 5). Failed slugs recorded: zirconium-and-hafnium / hafnium / zirconium (404 — commodity split naming unresolved). Molybdenum (NIR all-E), rubidium & cesium (no NIR row) fetched but excluded — recorded, not smoothed.
- Nothing inferred; every value above is verbatim from the tables.

## Response routing

This table is the factual core of a Challenge #7 response (template: ../GENESIS_RESPONSE_TEMPLATE.md):
the ask is domestic refining/smelting capacity for the 100%-NIR pair (manganese, indium) and the
copper 45→57 reversal — verifiable, falsifiable, and already public-source backed.
