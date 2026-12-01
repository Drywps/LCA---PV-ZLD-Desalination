# Model status and decision log — 2026-12-01

## Decisions
- Reference year selected for future Cyprus electricity scenario: **2024**; **not yet implemented** in the background inventory.
- Source aggregate operation: **12.21 kWh electricity per m³ recovered water**, including NF, two-stage RO, MED, VC and the MED electric boiler.
- MED thermal supply at **80°C** is from an **electric boiler**; no additional fuel/steam/waste-heat input in the published Scenario II. Confirmed by corresponding author on **2026-12-01**.
- Reject 40/80/120 kWhth/m³ **additive natural-gas heat** runs for the original plant due to double counting. Keep results as rejected-hypothesis audit trail only.
- Original study electricity: **ecoinvent v3.10 Cyprus medium-voltage**. Current openLCA CY residual mix is **UVEK 2022, reference year 2018, low-voltage**, not equivalent.
- Do not claim completion of cradle-to-grave ISO LCA or validated PV savings.

## Climate change results, EF 3.1 adapted (kg CO2-eq/FU)

| Scenario | Result | Status |
|---|---:|---|
| Greek grid, initial | 6.77560 | Preliminary |
| Greek grid + partial C3/C4 | 6.78127 | Preliminary |
| Greek grid + PV allocation | 4.76583 | Preliminary |
| CY residual grid + partial C3/C4 | 13.36598 | Preliminary |
| CY residual + 144 MJ gas heat | 24.91849 | Rejected for original configuration |
| CY residual + 288 MJ gas heat | 36.47100 | Rejected for original configuration |
| CY residual + 432 MJ gas heat | 48.02352 | Rejected for original configuration |

## Open items
- Cyprus 2024 electricity background, generation versus residual mix, voltage.
- Full A1/A3 foreground audit, equipment and membrane dataset fidelity.
- Remaining C3/C4 and Module D salt substitution, with explicit no-credit case.
- Hourly PV model reproducibility and PV allocation/export rules.
- 16-category LCIA, data-quality and uncertainty assessment, boundary-matched validation.

## Technical caution
The historical Cyprus residual mix includes an old oil-based European electricity proxy; the high climate-change result must not be described as a measured Cyprus 2024 intensity. The 67 kWp PV annual figures in README are preliminary simulation estimates, not measured operation.
