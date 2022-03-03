# Creating Model Regions

One of the first decisions to make about a system is the extent of geographic coverage and how many regions it should contain. Without going into serious customization, model regions should be either [IPM regions](https://github.com/PowerGenome/PowerGenome/wiki/Geospatial-Mappings#ipm-regions) or groups of IPM regions. Model regions are defined in the settings file using the parameters `model_regions` and `region_aggregations`.

## Defining model regions
The example system "CA_AZ" has model regions representing Arizona, northern California, and southern California. `WECC_AZ` is a single IPM region. The `CA_N` and `CA_S` regions are aggregation of the 6 IPM regions within CA.

```
model_regions:
  - CA_N
  - CA_S
  - WECC_AZ

region_aggregations:
  CA_N: [WEC_CALN, WEC_BANC]
  CA_S: [WEC_LADW, WECC_SCE, WEC_SDGE, WECC_IID]
```

## Settings that require user model regions

There are a number of settings parameters where regional values can be defined. But if you aggregate any IPM regions into a model region, you **must** include these model regions in the following parameters.

### `cost_multiplier_region_map`

This parameter maps model regions to new-build resource cost multipliers for [Electricity Market Module (EMM) regions](https://github.com/PowerGenome/PowerGenome/wiki/Geospatial-Mappings#nems-emm-regions) in EIA's NEMS model. You will need to make choices about which EMM region is the best fit for each of your model regions.

This pre-populated mapping of IPM to EMM regions is included in the example settings files.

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

### `aeo_fuel_region_map`

EIA's AEO provides fuel prices for each of the [9 US Census Divisions](https://github.com/PowerGenome/PowerGenome/wiki/Geospatial-Mappings#us-census-divisions). Model regions should be mapped to Census Divisions in a way that best reflects the appropriate price for fuels paid by the Electric Power sector. My suggested mapping of IPM regions to Census Divisions is:

```
aeo_fuel_region_map:
  mountain: [WECC_AZ, WECC_NM, WECC_CO, WECC_SNV, WECC_ID, WECC_WY, WECC_UT, WECC_NNV, WECC_NW]
  pacific: [WECC_PNW, WEC_CALN, WEC_BANC, WECC_IID, WECC_SCE, WEC_LADW, WEC_SDGE, CA_N, CA_S]
  west_south_central: [ERC_PHDL, ERC_REST, ERC_WEST, SPP_WEST, SPP_SPS, MIS_AMSO, MIS_WOTA, MIS_LA, MIS_AR]
  east_south_central: [MIS_D_MS, S_C_TVA, S_C_KY]
  south_atlantic: [FRCC, S_SOU, S_VACA, PJM_Dom, PJM_SMAC, PJM_AP]
  west_north_central: [MIS_MAPP, SPP_WAUE, SPP_NEBR, MIS_MIDA, SPP_N, MIS_MNWI, MIS_IA, MIS_MO, S_D_AECI]
  east_north_central: [MIS_WUMS, MIS_LMI, PJM_COMD, MIS_IL, MIS_INKY, PJM_West, PJM_ATSI]
  middle_atlantic: [PJM_WMAC, PJM_EMAC, PJM_SMAC, PJM_PENE, NY_Z_A, NY_Z_B, NY_Z_C&E, NY_Z_D, NY_Z_F, NY_Z_G-I, NY_Z_J, NY_Z_K]
  new_england: [NENG_ME, NENGREST, NENG_CT]
```

Mapping regions in PJM can get especially tricky. For example, PJM_West covers the `east_north_central`, `east_south_central`, and `south_atlantic` divisions. I have placed it in `east_north_central`, based on the lower natural gas prices in that division. You are ultimately responsible for making informed choices about these mappings!

