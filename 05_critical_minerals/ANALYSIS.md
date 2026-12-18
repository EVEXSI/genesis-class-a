# Class A — #7 Securing America's Critical Minerals Supply — COMPLETE
*USGS Mineral Commodity Summaries 2026, individual commodity PDFs, table-extracted with positional layout parsing (pdfplumber). Compiled 2026-12-18. Values verbatim from the "Salient statistics" tables; rightmost column = 2025.*

## Net Import Reliance — 2021 → 2025 (% of apparent consumption)

| Mineral | 2021 | 2022 | 2023 | 2024 | **2025** | Top import source (2021-24) |
|---|---|---|---|---|---|---|
| Manganese | 100 | 100 | 100 | 100 | **100%** | Ore: Gabon 64%, South Africa 24%, Mexico 12% |
| Indium | 100 | 100 | 100 | 100 | **100%** | Korea 25%, Japan 22%, China 12%, Canada 11% |
| Germanium | >50 | >50 | >50 | >50 | **>50%** | Metal: **China 41%**, Belgium 27%, Germany 25%, Russia 3% |
| Titanium mineral concentrates | 90 | 81 | 86 | 87 | **88%** | South Africa 26%, Canada 16%, Madagascar 16%, Mozambique 13% |
| Chromium | 76 | 77 | 68 | 77 | **79%** | Chromite: **South Africa 96%**, Turkey 3% |
| Tin | 80 | 77 | 73 | 75 | **77%** | Refined: Peru 31%, Bolivia 27%, Indonesia 15%, Brazil 10% |
| Copper | 44 | 41 | 42 | 45 | **57%** ⬆ | Blister/anodes: Finland 88%, Malaysia 3%, UK 3% |
| Nickel | 38 | 43 | 41 | — | **41%** | Primary: Canada 44%, Norway 11%, Australia 8%, Brazil 7% |
| Vanadium | 61 | 60 | 55 | 46 | **41%** ⬇ | Ferrovanadium: **Canada 50%**, Austria 35%, Russia 6% |
| Cobalt (world mined) | — | — | — | — | **DRC 73%**, Indonesia 14% | Congo quota regime 2026-27: 96,600 t/yr |
| Tungsten (US imports) | — | — | — | — | **China 26%** | + Germany 14%; US tariffs 50%; China export controls Feb 2025 |

## Findings

1. **Total dependence:** manganese and indium at **100% NIR for five straight years** — zero domestic cushion.
2. **Deterioration:** copper's import reliance jumped **45% → 57% in one year** (2025) — domestic smelting/refining falling behind demand precisely as the electrification buildout accelerates.
3. **Single-point chokepoints:** chromium is 96% one country (South Africa); germanium is 41% China — the same country running export-control regimes on tungsten and antimony.
4. **The one bright line:** vanadium NIR fell 61% → 41% — domestic ferrovanadium production is actually working. That's the template the other ten need.
5. Price behavior corroborates the chokepoints: antimony averaged $25/lb in 2025 (2×+ YoY) after China's export ban; tantalum consumption +58%.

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

- 9 commodity PDFs (pubs.usgs.gov/periodicals/mcs2026/) downloaded to `pdfs/`; text extracted with a
  stdlib zlib/TJ-array parser, then positional layout parsing via pdfplumber (`extract_text(layout=True)`),
  NIR rows matched on "Net import reliance". Raw outputs: `nir_extract.json`, `nir_tables_pdfplumber.json`,
  `nir_layout.json`. Failed slugs recorded: zirconium-and-hafnium / hafnium (404 — commodity split naming unresolved).
- Nothing inferred; every value above is verbatim from the tables.

## Response routing

This table is the factual core of a Challenge #7 response (template: ../GENESIS_RESPONSE_TEMPLATE.md):
the ask is domestic refining/smelting capacity for the 100%-NIR pair (manganese, indium) and the
copper 45→57 reversal — verifiable, falsifiable, and already public-source backed.
