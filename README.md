# Environmental Performance of Photovoltaic-Assisted Zero Liquid Discharge Desalination in Cyprus

**Independent research portfolio | openLCA 2.7.0 · Python · PVGIS**  
**Author:** Christos Christou  
**Status:** Screening model and methodological case study; not a validated comparative LCA.

## Project overview

This project independently reconstructs and extends a published pilot-scale nanofiltration, reverse osmosis, multi-effect distillation and vapour-compression (NF–RO–MED–VC) desalination system. It investigates the effect of hourly matching of rooftop photovoltaic generation to an idealised plant load, and documents the practical modelling choices and limitations of an attributional life-cycle assessment.

The functional unit is **1 m³ of recovered water**. The project is an independent research and software demonstration, not an assessment of an operating PROTEAS installation or a study endorsed by the Cyprus Institute.

**[Read the three-page recruiter portfolio (PDF)](docs/PROTEAS_Portfolio.pdf)**

## Hourly electricity matching

The illustrative model uses 8,760 hourly PVGIS observations from 2023 for a 67 kWp rooftop PV system. It assumes continuous production of 1 m³/h and a constant 12.21 kW electrical demand, including the electric boiler that supplies MED heat. These are model assumptions, not measured plant operation.

| Annual quantity | Modelled amount |
|---|---:|
| PV generation | 112.11 MWh |
| Plant electricity demand | 106.96 MWh |
| PV used simultaneously on site | 42.39 MWh |
| Grid imports | 64.57 MWh |
| Potential PV surplus | 69.72 MWh |

Direct PV use covers approximately 39.6% of plant demand; approximately 37.8% of generated PV is used simultaneously. The two annual energy balances close before rounding. Potential surplus is not measured export or curtailment.

The scenario framework considers grid-only supply, unrestricted export, zero-export curtailment and a hypothetical restricted-export case using a 40.2 kW export limit. The limit is a modelling assumption, not a verified requirement for a specific site. No avoided-grid electricity credit is assigned to potential exports. PV life-cycle burdens require allocation consistent with each physical scenario, which is a separate issue from avoided-grid credits.

## Methods and checks

- Reconstructed foreground processes and linked selected background providers in a separate openLCA working database.
- Built hourly electricity balances and compared energy-supply scenarios.
- Checked selected provider links, reference flows, exchange directions and units; these checks do not validate the full background database.
- Examined chemical proxies, elementary-flow compartments, characterization coverage, end-of-life assumptions and version-mixed sensitivity cases.
- Documented model assumptions, potential double counting, licence conditions and unresolved limitations.

## Limitations and current status

- **HCl co-product allocation:** It is not confirmed whether source exchange quantities are already allocated. Additional mass scaling is an exploratory stress test and may double allocate. The unscaled chain is not verified as an original cut-off reconstruction. Written source clarification is pending.
- **Characterization:** Direct emissions of vinylidene fluoride and HCFC-142b do not have verified factors in the installed EF method. A separate external climate-only sensitivity is not an EF result and does not resolve other categories.
- **Proxies and geography:** Some electricity, chemical, steam, wastewater and end-of-life links are approximations. The version-mixed model is a sensitivity, not a harmonised database. Cyprus 2024 electricity is not represented by a verified 2024 background dataset.
- **PV operations:** The constant demand and continuous availability are assumptions. Site-specific export agreements, inverter curtailment and disconnection records were unavailable.
- **Interpretation:** Finite LCIA outputs do not establish inventory completeness or validated characterization. A definitive environmental ranking requires resolution or defensible bounding of these uncertainties.

## Data and licensing

Licensed inventories, exchange quantities, impact factors, numerical LCIA outputs, private databases and scripts containing restricted values are not included in the current portfolio. Written confirmation of private transfer into openLCA remains pending. Background data include ecoinvent accessed through Circa and BAFU datasets and remain subject to their own licences; the repository's code licence does not grant rights to third-party data.

Historical repository commits and older documentation may reflect earlier assumptions and preliminary results. They are not the current model status and require independent licensing and methodological review before reuse.

## Sources

- [Published NF–RO–MED–VC study](https://doi.org/10.3390/app16189362) and [supplementary information](https://www.mdpi.com/article/10.3390/app16189362/s1), including Table S14.
- [European Commission PVGIS](https://re.jrc.ec.europa.eu/pvg_tools/en/), hourly photovoltaic generation.
- [ecoinvent system models](https://support.ecoinvent.org/system-models), allocation context.
- [Circa allocation documentation](https://support.circa.ai/allocation), model-allocation context.

The repository does not currently include the full model or a complete reproducible dataset. This portfolio demonstrates the modelling approach and its limits rather than a final comparative environmental claim.
