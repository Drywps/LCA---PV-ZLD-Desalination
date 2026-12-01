# Life Cycle Assessment of Grid- and PV-Supplied Zero Liquid Discharge in Larnaca, Cyprus

**Status (1 December 2026):** Work in progress — foreground reconstruction, linked openLCA models and preliminary LCIA scenarios; **not a completed or validated full LCA**.  
**Tools:** openLCA 2.7.0, Python, PVGIS, spreadsheet inventory audit  
**Functional unit:** 1 m³ of recovered water  
**Impact method:** EF 3.1 Method (adapted), with climate-change results reported below

## Research objective

Reconstruct the life-cycle inventory of a published **NF–RO–MED–VC Zero Liquid Discharge (ZLD)** configuration (Scenario II, supplementary Table S14), then compare grid electricity with physically time-matched rooftop PV plus grid supply for a **67 kWp** PV system in Larnaca, Cyprus.

This is **independent modelling of a published configuration**, not a claim that the author constructed or operated the plant. The goal is a transparent, reproducible cradle-to-grave comparison; several material and end-of-life exchanges remain unresolved.

## Primary sources and boundaries

- [Applied Sciences (2026), 16(18), 9362](https://doi.org/10.3390/app16189362); [supplementary information](https://www.mdpi.com/article/10.3390/app16189362/s1), especially **Table S14**.
- Functional unit: **1 m³ recovered water**.
- Intended coverage: **A1–A5** (materials, construction, transport), **B1** (operation and replacements), **C2–C4** (end of life), **D** (separately reported potential substitution credits).
- The **2024 Cyprus electricity mix** is the intended reporting reference year, but **has not yet been implemented as a verified 2024 background dataset**. The hourly PV simulation uses 2023 meteorological data.
- The currently linked Cyprus residual-mix datasets are older **UVEK 2022** datasets with a **2018** reference mix and European technology proxies; they must **not** be labelled as measured 2024 Cyprus electricity.

## Crucial correction: MED energy is already included

**Author clarification received 1 December 2026 from Dr Maria Avramidi:** Scenario II's **12.21 kWh/m³** is a **single aggregated electricity input** covering NF pumping, two-stage RO, MED and VC. The MED is heated by an **electrically heated boiler** supplying heat at **80°C**. Boiler electricity is **already included** in the 12.21 kWh/m³, and the boiler equipment is included in A1. The source study uses **ecoinvent v3.10 Cyprus medium-voltage electricity**.

**Therefore, adding an independent heat input to the original configuration double-counts energy.** The exploratory natural-gas heat scenarios below are retained **only as an audit trail of a rejected assumption**; they are **not valid original-configuration results** and cannot be interpreted as fuel-switching scenarios without subtracting the displaced electric-boiler demand and rebuilding the energy balance.

## Verified / entered foreground exchanges

Selected quantities per 1 m³ of recovered water:

| Exchange | Amount | Unit | Status |
|---|---:|---|---|
| Electricity, operation (NF–RO–MED–VC, including electric boiler) | 12.21000 | kWh | Source aggregate |
| Hydrochloric acid 30% | 0.26300 | kg | Entered |
| Sodium hydroxide 50% | 0.00217279 | kg | Entered, rounded in UI |
| Tap water | 0.05560 | kg | Entered |
| Chromium steel 18/8, linked proxy | 0.06948 | kg | Entered; reconcile A1/A3 source distinctions |
| Nylon 66, linked membrane proxy | 0.11000 | kg | **Unverified membrane proxy/quantity** |
| Electronics for control units | 0.00162 | kg | Entered |
| PET, NF + RO | 0.00055780 | kg | Entered with proxy |
| Polyurethane rigid foam, NF + RO | 0.00016520 | kg | Entered with proxy |
| Polypropylene, A1 components | 0.00528333 | kg | Source value |
| Polypropylene, B1 membranes | 0.00039720 | kg | Source value |
| Glass fibre, NF + RO | 0.00018180 | kg | Provider unresolved |
| ABS, NF + RO | 0.00008940 | kg | Provider unresolved |
| Polysulfone, NF + RO | 0.00008260 | kg | Provider unresolved |
| Diesel, construction machinery | 0.02400 | MJ | Entered |
| Road freight A2 | 0.06139445 | tkm | Entered |
| Road freight A4 | 0.11916150 | tkm | Entered |
| Sea freight A4 | 0.09096000 | tkm | Entered |
| Road freight C2 | 0.01574000 | tkm | Entered |
| Reinforcement steel recycling C3 | 0.06994852 | kg | Proxy linked |
| Electronics disposal C4 | 0.00097333 | kg | Proxy linked |
| Waste plastic recycling C3 | 0.00356780 | kg | Unresolved |
| Recycling waste plastic/WEEE cake C3 | 0.00064880 | kg | Unresolved |
| MSWI residues treatment C4 | 0.11356783 | kg | Unresolved |
| Potential avoided NaCl powder D | 0.33677000 | kg | **Not credited** |
| Potential avoided NaCl brine D | 0.86344000 | kg | **Not credited** |

These rows are **not a complete, verified transcription of S14**. In particular, A1/A3 component materials, membrane technology, equipment and end-of-life coverage need further reconciliation. The original source reports A3 chromium steel 18/8 of **0.05833333 kg/FU**; pipe manufacturing must not be double-counted as an additional raw-steel mass.

## Preliminary openLCA results

**EF 3.1 Method (adapted), Climate change, kg CO₂-eq per m³ recovered water.** These figures are *model outputs*, not independently validated environmental footprints.

| Model / scenario | Climate change | Interpretation |
|---|---:|---|
| Greek-grid reference, initial foreground | 6.77560 | GR grid proxy |
| Greek-grid reference + selected C3/C4 | 6.78127 | GR grid proxy, partial EOL |
| PV-allocated + Greek grid | 4.76583 | Preliminary PV scenario, allocation and background not final |
| Cyprus residual-mix grid + selected C3/C4 | 13.36598 | **Provisional comparison baseline**, not Cyprus 2024 |
| +144 MJ natural-gas heat (40 kWhth/m³) | 24.91849 | **Excluded: additional heat double-counts original boiler electricity** |
| +288 MJ natural-gas heat (80 kWhth/m³) | 36.47100 | **Excluded: double counting** |
| +432 MJ natural-gas heat (120 kWhth/m³) | 48.02352 | **Excluded: double counting** |

The provisional PV-vs-Greek-grid reduction is approximately **29.7%** under the current model assumptions. **Do not present this as a verified Cyprus 2024 PV benefit.**

For the provisional Cyprus residual-mix case, electricity contributes **11.92110 kg CO₂-eq/m³** of **13.36598** total. Other major entries: Nylon 66 **0.90455**, steel **0.30698**, hydrochloric acid **0.14606** kg CO₂-eq/m³. The oil-electricity background is based on dated European proxies and drives much of the result.

The rejected natural-gas sensitivity models were calculated correctly in openLCA, but are **methodologically inapplicable** to the published plant because the heat is already electrically supplied within the aggregate operational input.

## Hourly PV matching (preliminary)

The intended 2023 PVGIS file is `Timeseries_34.924_33.624_SA3_67kWp_crystSi_14_30deg_0deg_2023_2023.csv` (latitude 34.924, longitude 33.624, SARAH3, 67 kWp, 30° tilt, south-facing, 14% system losses). Another file named `Larnaca_PV_67kWp_2023.csv` reportedly contains **2005 timestamps**; do not treat it as 2023 data.

**Illustrative constant-load assumption:** 1 m³/h recovery, 12.21 kW continuous electrical demand, 8,760 h/year.

| Annual quantity | Preliminary estimate |
|---|---:|
| PV generation | 112.11 MWh |
| ZLD electrical demand | 106.96 MWh |
| Direct PV self-consumption | 42.39 MWh |
| Grid import | 64.57 MWh |
| PV surplus | 69.72 MWh |

The hourly figures are **scenario estimates**, not measured operation; rerun from the correctly dated file and version-controlled code before release. PV infrastructure allocation, lifetime/degradation, export-credit rules, grid-voltage consistency and physical electricity matching remain open.

## Cyprus 2024 HFO/Diesel reconstruction (1 December 2026)

A new source-based protocol documents the proposed `CY2024_HFO_Electricity_Generation` and `CY2024_Diesel_Electricity_Generation` foreground processes: [2024 HFO/Diesel LCI protocol](docs/CY2024_HFO_Diesel_LCI_2026-12-01.md).

Cyprus NIR 2026 Table 3-6 reports 2024 HFO **698.9 kt**, **40.76 MJ/kg**, **2,205.0 Gg CO₂**, **77.40 g CO₂/MJ**, and diesel **321.5 kt**, **42.57 MJ/kg**, **1,004.0 Gg CO₂**, **73.30 g CO₂/MJ**. The EAC Sustainable Development Report 2024 reports **3,215,451 t CO₂** and **4,358,444 MWh**, or approximately **0.738 kg direct CO₂/kWh**. NIR direct CO₂ totals 3,209,000 t, about 0.20% lower than EAC's figure. These data permit a fleet-level direct-CO₂ cross-check, **not** a verified fuel-specific net electrical efficiency.

MSFD technology efficiencies (~30–48% for relevant steam/engine/combined-cycle technologies) are scenario assumptions, not measured 2024 fuel-specific net efficiencies. Full upstream supply, emissions of NOₓ/SO₂/PM and generation shares remain unresolved. **No openLCA process has been claimed created or run** by this documentation update; the 2024 mix is still provisional. Do not equate direct stack CO₂ with cradle-to-grave climate change.

## Data-quality limitations and next steps

1. **Electricity:** Build and document a **2024 Cyprus generation/consumption scenario** with official source shares, appropriate voltage level and technology-specific background processes. The original publication used **ecoinvent v3.10 Cyprus medium-voltage**; the current model uses **older low-voltage CY residual mix**. These are not interchangeable. Avoid treating national generation mix, residual supply mix and contractual GO mix as synonyms.
2. **Foreground completeness:** Reconcile all A1/A3 materials and equipment against S14. Validate membrane replacement quantities and obtain justified datasets for ABS, glass fibre, polysulfone, PVDF, copper, flat glass and pipe production.
3. **End of life:** Complete C3/C4 treatment with composition-appropriate providers and correct waste-flow directions. Current C3/C4 are partial proxies.
4. **Module D:** Model potential salt displacement separately, with defensible composition, quality, market substitution and avoided-production rules; report both **with** and **without** credit. Do not book the NaCl flows as purchased inputs.
5. **PV:** Reproduce the 8,760-hour electricity balance and define PV allocation and export treatment. Verify no double counting of embedded PV manufacturing.
6. **Validation:** Check source consistency, provider links, data provenance, uncertainty, LCIA characterization coverage (target: 16 EF midpoint categories) and comparison to published results using matched boundaries.
7. **Reproducibility:** Publish permitted inventory registers, parameter files, scripts and appropriately licensed openLCA exports. Do not upload proprietary ecoinvent datasets.

**GO/NO-GO:** GO for continued reconstruction and transparent scenario modelling. **NO-GO for claiming a completed ISO 14040/14044 full LCA, a validated 2024 Cyprus baseline, or publication-grade quantified PV benefits until the above checks pass.**

## Suggested repository structure

```text
README.md
data/
  inventory_register.csv
  pvgis/
models/                # share only exports permitted by background-data licences
scripts/               # hourly energy balance and validation
results/               # versioned preliminary and validated outputs
docs/
  MODEL_STATUS_2026-12-01.md
```

## Citation

*Applied Sciences* (2026), **16**(18), article 9362, Scenario II, supplementary Table S14: https://doi.org/10.3390/app16189362

**Author clarification:** Personal correspondence with Dr Maria Avramidi, 1 December 2026. The methodological conclusion is summarized here; the email itself is not reproduced.
