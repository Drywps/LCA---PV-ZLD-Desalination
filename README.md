# Life Cycle Assessment of Grid- and PV-Supplied Zero Liquid Discharge in Larnaca, Cyprus

**Status:** Work in progress, inventory reconstruction and background-dataset validation.   
**Project type:** Independent research / reproducibility and scenario analysis  
**Tools:** openLCA, Python, PVGIS, spreadsheet-based inventory audit  
**Reference unit:** 1 m³ of recovered water

## Objective

Reconstruct the foreground Life Cycle Inventory (LCI) for **Scenario II, nanofiltration (NF) – reverse osmosis (RO) – multi-effect distillation (MED) – vapour compression (VC) Zero Liquid Discharge**, from the published supplementary **Table S14**, and evaluate how electricity supply affects environmental impacts. The intended comparison is a grid-powered reference against a physically time-matched PV-plus-grid supply, with and without appropriately defined export treatment.

This is a **model of a published treatment configuration**, not evidence that a new plant has been built or operated by the author.

## Source and scope

- Primary foreground source: *Applied Sciences* (2026), volume 16, issue 18, article 9362, supplementary Table S14. https://www.mdpi.com/2076-3417/16/18/9362
- Supplementary inventory: https://www.mdpi.com/article/10.3390/app16189362/s1
- Functional unit: **1 m³ recovered water**.
- Life-cycle modules in the source: **A1–A5** (materials, manufacturing, transport, construction), **B1** (operation and membrane-related inputs), **C2–C4** (end-of-life transport and treatment), and **D** (potential substitution credits for recovered salts).
- Intended LCIA: Environmental Footprint midpoint indicators, conditional on consistent, available characterization data and complete background linking.

## Methodology

1. Transcribe the S14 foreground exchanges into a stage-labelled register, preserving original units and full numerical precision.
2. Build the `ZLD_Larnaca_Grid` unit process in openLCA with `Recovered water` as the reference output, **1 m³**.
3. Connect technosphere flows to suitable providers. Document every geographical, technological, temporal, and database-version mismatch. A linked provider is necessary but does not itself establish scientific equivalence.
4. Build the grid reference and PV-plus-grid scenario using hourly PV generation and an explicit demand profile. Do **not** equate annual PV output with instantaneous self-consumption.
5. Model C3/C4 waste treatment with correctly directed waste flows and separately report Module D substitution credits.
6. Run impact calculations and contribution/sensitivity checks only once the inventory and product-system links pass quality assurance.

## Verified foreground values from Table S14

| Stage | Exchange | Quantity per m³ recovered water | Unit |
|---|---|---:|---|
| A2 | Road freight, >32 t | 0.06139445 | tkm |
| A4 | Road freight, >32 t | 0.11916150 | tkm |
| A4 | Transoceanic sea freight | 0.09096000 | tkm |
| A5 | Diesel burned in machine | 0.02400000 | MJ |
| B1 | Low-voltage electricity, Cyprus | 12.21000000 | kWh |
| B1 | Hydrochloric acid, 30% solution | 0.26300000 | kg |
| B1 | Sodium hydroxide, 50% solution | 0.00217279 | kg |
| B1 | Tap water | 0.05560000 | kg |
| C2 | Road freight, >32 t | 0.01574000 | tkm |
| C3 | Waste reinforcement recycling | 0.06994852 | kg |
| C3 | Cake from recycling waste plastic / WEEE | 0.00064880 | kg |
| C3 | Waste polyethylene/polypropylene recycling | 0.00356780 | kg |
| C4 | Waste electrical/electronic equipment treatment | 0.00097333 | kg |
| C4 | MSWI residues treatment | 0.11356783 | kg |
| D | Avoided sodium chloride powder | 0.33677000 | kg |
| D | Avoided sodium chloride brine solution | 0.86344000 | kg |

**Important:** The full S14 also contains multiple A1 component-specific material flows and A3 steel, not exhaustively reproduced in the short table above. Consult S14 before claiming a complete transcription. The source specifies **A3 chromium steel 18/8 = 0.05833333 kg**. `Chromium steel pipe production` is a manufacturing process, not an extra mass of raw chromium steel.

### B1 membrane material totals (NF + RO)

| Material | NF (kg/FU) | RO (kg/FU) | Total (kg/FU) | Modeling status at last review |
|---|---:|---:|---:|---|
| PET | 0.00027890 | 0.00027890 | 0.00055780 | Amorphous PET proxy linked |
| Glass fibre | 0.00009090 | 0.00009090 | 0.00018180 | Exact dataset unresolved |
| Polyurethane rigid foam | 0.00008260 | 0.00008260 | 0.00016520 | Regional-storage proxy linked |
| ABS copolymer | 0.00004470 | 0.00004470 | 0.00008940 | Exact dataset unresolved |
| Polysulfone | 0.00004130 | 0.00004130 | 0.00008260 | Exact dataset unresolved |
| Polypropylene granulate | 0.00011390 | 0.00028330 | 0.00039720 | Linked, separate NF and RO rows |

The source also contains **A1 polypropylene = 0.00528333 kg/FU** across NF, RO, MED and VC; it must not be confused with the **B1 membrane polypropylene = 0.00039720 kg/FU**.

## PV scenario: hourly matching, not annual netting

The correctly dated PVGIS file is `Timeseries_34.924_33.624_SA3_67kWp_crystSi_14_30deg_0deg_2023_2023.csv` (2023, SARAH3, latitude 34.924, longitude 33.624, 67 kWp, 30° tilt, south-facing, 14% system loss). **Caution:** another file named `Larnaca_PV_67kWp_2023.csv` contains 2005 timestamps despite its filename; do not use it as the 2023 scenario.

A preliminary constant-load illustration assumes 1 m³/h recovery, corresponding to **12.21 kW continuous electrical demand**. Earlier exploratory results reported approximately **112.11 MWh/year PV production**, **106.96 MWh/year ZLD electricity demand**, **42.39 MWh/year direct PV consumption**, **64.57 MWh/year grid import**, and **69.72 MWh/year surplus PV**. These are **scenario-model estimates, not measured plant operation or finalized LCA outcomes**. Recalculate from the correctly dated file and version-controlled code before publication.

The PV model must specify plant life, annual degradation, allocation of infrastructure burdens, grid voltage/geography, and whether surplus PV receives no credit, is exported, or is handled by another justified system-expansion approach. Avoid double counting embedded PV manufacturing impacts when using an electricity-production dataset that already includes them.

## Implementation status and outstanding issues

**Implemented / evidenced by openLCA screenshots:** Grid unit-process structure; reference output 1 m³; 12.21 kWh electricity; main operational chemicals; selected construction and membrane materials; road and maritime transport; 0.024 MJ diesel; linked providers for many foreground inputs. The two NaCl flows were subsequently entered in the *Inputs* area, but were **not yet shown as correctly modeled avoided products**.

**Unresolved before a defensible full LCA:**

- Exact background datasets for glass fibre, ABS copolymer, polysulfone, PVDF, copper, flat glass and chromium-steel pipe manufacturing, plus complete verification of all A1/A3 exchanges.
- C2 0.01574000 tkm and correct C3/C4 waste-treatment direction, providers, and coverage; searches identified non-equivalent datasets but not verified matches.
- Module D: 0.33677 kg NaCl powder and 0.86344 kg NaCl brine must be modeled as **avoided production**, not ordinary purchased inputs; report impacts both with and without these credits.
- The openLCA electricity flow seen in screenshots is **low-voltage Greece (GR)**, while S14 specifies **Cyprus (CY)**. This is an explicit geographical proxy until replaced or justified.
- MED thermal-energy boundary: verify whether the published 12.21 kWh/FU includes all required heating or whether external thermal input is unaccounted for.
- Dataset provenance, licensing, background version compatibility, LCIA coverage (targeting 16 EF midpoint categories), cut-off/system model consistency, and uncertainty/sensitivity analysis.
- Independent model validation against the publication's reference scenario and internal mass/energy consistency.

**Current verdict:** An auditable, partially linked foreground LCI and a preliminary hourly PV supply analysis. **Do not describe this as a completed cradle-to-grave LCA, ISO-certified assessment, validated 16-category comparison, or quantified PV environmental benefit.**

## Suggested repository layout

```text
ZLD-Larnaca-LCA/
├── README.md
├── data/
│   ├── source/                 # Published supplementary LCI, citation/license permitting
│   ├── pvgis/                  # Correctly dated 2023 hourly file
│   └── inventory_register.csv  # Exact S14 quantities, units, stages, dataset matching
├── models/                     # openLCA exports (when available)
├── scripts/                    # Hourly PV / grid balance and checks
├── results/                    # Scenario outputs, labelled preliminary/final
└── docs/                       # Assumptions, exclusions, validation and references
```

## Reference

*Applied Sciences* (2026), **16**(18), 9362. Primary foreground inventory: supplementary Table S14. Confirm full article authors and title in the final bibliographic entry before public release.
