# Class A — #14 Predicting U.S. Water for Energy — COMPUTED
*Sources: USGS Total Water Use (2020 model, Sept 2026 update); USGS PP 1894D (WY 2010-20); USGS thermoelectric water use 2020 release. Compiled 2026-12-18.*

## Verified numbers
- **CONUS 2020 total withdrawals: 259,533 Mgal/day** (fresh+saline, all sectors; livestock 2022 proxy, aquaculture 2023 proxy)
- **Thermoelectric 2020: 59,889 Mgal/d fresh + 18,740 Mgal/d saline**; only **3.9% consumptive** (2,359 mgd) — withdrawals are big, consumption is small; siting risk is local, not global
- **WY 2010-20 shares (PP 1894D): irrigation 43%, thermoelectric 42.5%, public supply 14.5%** of 244,817 Mgal/d
- Irrigation: 105,497 Mgal/d withdrawn, **75,698 Mgal/d consumptive** (the real water cost lives in agriculture, not power)
- Thermoelectric peaks in **July (80,827 mgd)** — exactly when basin stress peaks
- California-Nevada region leads withdrawals: 15% (36,132 mgd)

## The analysis
The energy-water collision is seasonal and regional, not national: national thermoelectric
consumptive use is ~4%, but July withdrawals nearly double the April floor (45,094 → 80,827 mgd),
concentrated in the Midwest (21.3%) and Tennessee-Missouri (18.6%). Data-center siting (Challenge #9)
multiplies cooling demand in exactly those July windows. The two challenges must be modeled together.

## Data access for next pass
Monthly 2000-2020 modeled withdrawals for thermoelectric/irrigation/public supply are public via
the National Water Availability Data Companion (water.usgs.gov/nwaa-data/) — ready for per-basin runs.
