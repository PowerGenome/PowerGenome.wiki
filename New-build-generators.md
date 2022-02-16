# New-build Generators

New generating resources can be added using technologies from NREL's ATB, modified copies of ATB technologies, or technologies supplied by the user.

## ATB technologies

The cost and heat rate data for new ATB technologies are included in the [pg_misc_tables.sqlite](https://drive.google.com/file/d/1LM0ShpM69yLhZX9ScyVDmVBjC3iyyEg4/view?usp=sharing) database. ATB technologies are defined in the `technology_costs_nrelatb` and `technology_heat_rates_nrelatb` tables. See the [Namespaces wiki page](https://github.com/PowerGenome/PowerGenome/wiki/Namespaces) for a complete listing of `technology`, `tech_detail`, and `cost_case` (aka cost scenario) names available in ATB 2021 and ATB 2020.

To select ATB technologies in the settings file, use the `atb_new_gen` parameter. Throughout the settings file, the NGCC with CCS technology included below would be referred to as `naturalgas_ccccsavgcf` for the purpose of string matching.

```
atb_new_gen:
  - [NaturalGas, CCCCSAvgCF, Conservative, 500] # ATB CCCCS conservative case represents combined cycle technology.
  - [NaturalGas, CCAvgCF, Moderate, 500]
  - [NaturalGas, CTAvgCF, Moderate, 100]
  - [LandbasedWind, Class3, Moderate, 1]
  - [OffShoreWind, Class10, Moderate, 1]
  - [UtilityPV, Class1, Moderate, 1]
  - [Battery, "*", Moderate, 1]
  - [Nuclear, Nuclear, Moderate, 500]
```

For offshore wind, keep in mind that Classes 1-7 represent fixed-bottom technology and 8-14 are floating technology. You need to include one of each in your settings if both `fixed` and `floating` are specified as `turbine_type` values in your `renewables_clusters` parameter.

### Custom versions of ATB technologies

Modified copies of an ATB technology can be added using the `modified_atb_new_gen` parameter. The parameters `capex_mw`, `heat_rate`, `fixed_o_m_mw`, and `variable_o_m_mwh` can be modified using a 2-part list of `[<operator>, <value>]` (allowed operators are `add`, `mul`, `truediv`, and `sub`), or a new value can be set directly.

```
modified_atb_new_gen:
  NGCCS100:
    new_technology: NaturalGas
    new_tech_detail: CCS100
    new_cost_case: Moderate
    atb_technology: NaturalGas
    atb_tech_detail: CCCCSAvgCF
    atb_cost_case: Conservative
    size_mw: 500
    capex_mw: [add, 116000]
    heat_rate: [add, 0.365]
    fixed_o_m_mw: 70000  # Directly set a new value rather than modifying the existing value using an operator
    variable_o_m_mwh: [mul, 1.076]
```

The top key in this nested dictionary (`NGCCS100`) is not used anywhere else in the settings file. Expect that the format may change to a list of dictionaries instead of a nested dictionary in a future version of PowerGenome. This technology would be called `naturalgas_ccs100` elsewhere in the settings file.

## User technologies

Users can include their own technologies in a CSV file (`additional_technologies_fn`) in the `input_folder` folder. Only technologies listed under the parameter `additional_new_gen` will be included. Look at [an example of this file](https://github.com/PowerGenome/PowerGenome/blob/master/example_systems/CA_AZ/extra_inputs/AZ_additional_tech.csv) and [its documentation](https://github.com/powergenome/powergenome/blob/master/example_systems/CA_AZ/extra_inputs/additional%20tech%20documentation.md) for more information.

## Regional cost adjustments

The capex for each technology is adjusted based on where in the country it is being built. These regional adjustments -- which are based on data from EIA's AEO -- are [stored in a CSV file ](https://github.com/PowerGenome/PowerGenome/tree/master/data/cost_multipliers). Users have to map their model regions to [EIA's Electricity Market Module (EMM) regions](https://github.com/PowerGenome/PowerGenome/wiki/Geospatial-Mappings#nems-emm-regions) in the `cost_multiplier_region_map` parameter. All of the IPM regions have been mapped (by visual comparison) in the example settings file but you need to add any aggregated model regions to the parameter.

```
cost_multiplier_region_map:
  TRE: [ERC_PHDL, ERC_REST, ERC_WEST]
  FRCC: [FRCC]
  MISW: [MIS_WUMS, MIS_MNWI, MIS_IA]
  MISE: [MIS_LMI]
  PJMC: [PJM_COMD]
  MISC: [MIS_IL, MIS_MO, S_D_AECI, MIS_INKY]
  SPPN: [MIS_MAPP, SPP_WAUE, SPP_NEBR, MIS_MIDA]
  SPPC: [SPP_N]
  SPPS: [SPP_WEST, SPP_SPS]
  MISS: [MIS_AMSO, MIS_WOTA, MIS_LA, MIS_AR, MIS_D_MS]
  SRSE: [S_SOU]
  SRCA: [S_VACA]
  PJMD: [PJM_Dom]
  PJMW: [PJM_West, PJM_AP, PJM_ATSI]
  PJME: [PJM_WMAC, PJM_EMAC, PJM_SMAC, PJM_PENE]
  SRCE: [S_C_TVA, S_C_KY]
  NYUP: [NY_Z_A, NY_Z_B, NY_Z_C&E, NY_Z_D, NY_Z_F, NY_Z_G-I,]
  NYCW: [NY_Z_J, NY_Z_K]
  ISNE: [NENG_ME, NENGREST, NENG_CT]
  RMRG: [WECC_CO]
  BASN: [WECC_ID, WECC_WY, WECC_UT, WECC_NNV]
  NWPP: [WECC_PNW, WECC_MT]
  CANO: [WEC_CALN, WEC_BANC, CA_N]
  CASO: [WECC_IID, WECC_SCE, WEC_LADW, WEC_SDGE, CA_S]
  SRSG: [WECC_AZ, WECC_NM, WECC_SNV]
```

Technologies also need to be mapped to the EIA technology categories in the parameter `cost_multiplier_technology_map` to determine regional adjustment factors. These mappings are done using partial string matching of the ATB or user technology.

```
cost_multiplier_technology_map:
  Ultra-supercritical coal (USC): [Coal_newAvgCF, Coal_newHighCF]
  USC with 30% CCS: [Coal_CCS30AvgCF, Coal_CCS30HighCF]
  USC with 90% CCS: [Coal_CCS90AvgCF, Coal_CCS90HighCF]
  CT - aeroderivative: []
  CT - industrial frame: [NaturalGas_CTAvgCF, NaturalGas_CTHighCF]
  CC - single shaft: []
  CC - multi shaft: [NaturalGas_CCAvgCF, NaturalGas_CCHighCF]
  CC with 90% CCS: [NaturalGas_CCCCSAvgCF, NaturalGas_CCCCSHighCF, NaturalGas_CCS100]
  Fuel cells: []
  Advanced nuclear: [Nuclear_Nuclear, Nuclear_mid, Nuclear_low, Nuclear_high]
  Biomass: [Biopower_CofireOld, Biopower_CofireNew, Biopower_Dedicated]
  MSW - landfill gas: []
  Wind: [LandbasedWind]
  Wind offshore: [OffShoreWind]
  Solar thermal: [CSP]
  Solar PV - tracking: [UtilityPV, CommPV, ResPV]
  Battery storage: [Battery_*]
  Geothermal: [Geothermal_HydroBinary, Geothermal_HydroFlash, Geothermal_NFEGSBinary, Geothermal_DeepEGSBinary, Geothermal_NFEGSFlash, Geothermal_DeepEGSFlash]
  Conventional hydropower: [Hydropower]
```

In the output `Generators_data.csv` file, the `capex_mw` column is an unadjusted capex for each technology. Regional adjustments are included in the annualized investment cost (`Inv_Cost_per_MWyr`).