# Cyprus 2024 HFO/Diesel electricity LCI — reconstruction protocol (2026-12-01)

**Status:** source-grounded implementation protocol, **not an executed openLCA model**. Do not treat these as verified 2024 fuel-specific net efficiencies.

## Source data (Cyprus NIR 2026, Table 3-6, p. 54)

| Item | HFO | Diesel |
|---|---:|---:|
| Fuel consumption 2024 | 698.9 kt | 321.5 kt |
| Net calorific value | 40.76 MJ/kg | 42.57 MJ/kg |
| Fuel energy | 28,487 TJ | 13,687 TJ |
| Direct CO2 | 2,205.0 Gg | 1,004.0 Gg |
| Implied direct CO2 EF | 77.40 g/MJ | 73.30 g/MJ |
| IPCC-default CH4 | 0.003 g/MJ | 0.003 g/MJ |
| IPCC-default N2O | 0.0006 g/MJ | 0.0006 g/MJ |

NOx, SO2, PM per net kWh remain unresolved. CH4 and N2O factors are **defaults**, not plant measurements.

## Technology assumptions (MSFD Cyprus report 2017–2022, p. 57)

- Vasilikos conventional HFO steam units: ~38%; Vasilikos combined cycle: ~48%.
- Dhekelia steam: ~30%; Dhekelia internal combustion: ~42%.
- Moni gas turbines: ~24%.
- These are not verified fuel-specific **2024 net** efficiencies.

For each proposed process, choose a documented technology-specific efficiency η, then:
- `fuel_MJ_per_kWh = 3.6 / η`
- `direct_CO2_kg_per_kWh = fuel_MJ_per_kWh * (0.07740 for HFO; 0.07330 for diesel)`
- `direct_CH4_kg_per_kWh = fuel_MJ_per_kWh * 0.000003`
- `direct_N2O_kg_per_kWh = fuel_MJ_per_kWh * 0.0000006`

## openLCA implementation

1. Create `CY2024_HFO_Electricity_Generation` and `CY2024_Diesel_Electricity_Generation` as separate processes, each with a distinct 1 kWh reference product flow.
2. Add fuel supply using compatible **cut-off** upstream providers; ensure matching fuel heating value and system boundaries. **Do not double-count combustion emissions** if using a provider that already includes burning.
3. Add direct elementary flows with EF 3.1-compatible names/compartments, distinguishing documented CO2 factors from IPCC-default CH4/N2O.
4. Compose `CY2024_Disclosed_Electricity_Mix` only after verifying 2024 **electricity-generation shares** by fuel/technology. The existing 0.50010 kWh oil input is provisional, not validated.
5. Apply grid transformation and losses once, and keep disclosed generation, residual mix and consumption market conceptually distinct.
6. Compare weighted **direct fossil CO2 only** against EAC's reported **3,215,451 t CO2 / 4,358,444 MWh = 0.7378 kg CO2/kWh**. NIR fuel-specific sum is 3,209,000 t (0.20% below EAC); reconcile gross/net and boundary differences before validation.
7. Only then calculate cradle-to-grave LCIA. It cannot be directly equated to the EAC direct-CO2 intensity.

Aggregate fuel input ~42.175 PJ / 4,358,444 MWh implies ~9.68 MJ fuel/kWh and ~37.2% **fleet-average** conversion efficiency, not fuel-specific efficiency.

**ZLD energy boundary:** author clarification (Dr Maria Avramidi, 2026-12-01) confirms 12.21 kWh/m³ includes MED electric-boiler demand. Do not add a separate baseline MED heat input.

**Remaining gaps:** verified 2024 generation by fuel/plant, net fuel-specific efficiency, NOx/SO2/PM, compatible upstream fuel inventories, grid losses, plus original ZLD material/EOL completeness. This is a **GO for reconstruction, NO-GO for declaring a complete verified ISO LCA**.

Sources: Cyprus National Greenhouse Gas Inventory 2026 (Table 3-6); EAC Sustainable Development Report 2024 (generation/CO2 table); MSFD-CY Report 2017–2022 (p. 57); Applied Sciences 2026 16(18) 9362, Supplementary Table S14.
