Welcome to the PowerGenome wiki. Until complete documentation is assembled, this is where important/useful information for PowerGenome users will live.

## Namespaces
PowerGenome uses technology names from 3 different data sources: NREL’s Annual Technology Baseline (ATB), EIA’s Form 860, and EIA’s “Cost and Performance Characteristics of New Generating Technologies” from the Annual Energy Outlook (AEO). It is helpful to understand the names from each source, what they represent, and how they map across sources.

### NREL ATB
ATB is PowerGenome’s primary source of information on cost and heat rates of new-build resources. Generation technologies in ATB have a naming convention built on \<technology> and <tech_detail> categories. Each <tech_detail> has some feature that leads to a different LCOE within the <technology> class. In some cases the <tech_detail> refers to completely different technologies (e.g. natural gas combined cycle vs combustion turbine). In other cases the difference is only due to annual capacity factor. PowerGenome uses ATB data for capex, O&M, and heat rates, so different capacity factors (`HighCF` vs `AvgCF` for thermal resources or `Seattle` vs `LosAngeles` for solar PV) don't make any difference.

The table below gives names for technology families in [AEO 2020](https://atb-archive.nrel.gov/electricity/2020/).

| Technology              | Tech details (family groupings)                                                                               | Notes                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Biopower                | Dedicated, CofireOld, CofireNew                                                                               |
| CSP                     | Class5, Class3, Class1                                                                                        |
| Coal                    | - newHighCF, newAvgCF<br>- IGCCHighCF, IGCCAvgCF<br>- CCS90HighCF, CCS90AvgCF<br>- CCS30HighCF, CCS30AvgCF                                                                                          | Coal techs include without capture, capture at 30%, and capture at 90%                                                                                                                                                                                                                                                                                                                                                  |
| CommPV                  | Seattle, LosAngeles, KansasCity, Daggett, Chicago                                                             | Each city has a different capacity factor                                                                                                                                                                                                                                                                                                                                                                                   |
| Geothermal              | NFEGSFlash, NFEGSBinary, HydroFlash, HydroBinary, DeepEGSFlash, DeepEGSBinary                                 |
| Hydropower              | NSD4, NSD3, NSD2, NSD1, NPD4, NPD3, NPD2, NPD1                                                                | See the [ATB documentation](https://atb-archive.nrel.gov/electricity/2020/index.php?t=hp) for descriptions of different hydropower resources.|
| LandbasedWind           | LTRG9, LTRG8, LTRG7, LTRG6, LTRG5, LTRG4, LTRG3, LTRG2, LTRG10, LTRG1                                         | Beginning in [ATB 2020](https://atb.nrel.gov/electricity/2021/land-based_wind) each wind class (or TRG) has a different capex, representing different turbine technologies. In ATB 2021, NREL states that wind class 4 (moderate quality wind regime) is intended to be representative of the majority of projects installed in the US. Wind class 1 is the highest quality resource.                                       |
| NaturalGas              | - CTHighCF, CTAvgCF<br>- CCHighCF, CCAvgCF<br>- CCCCSHighCF, CCCCSAvgCF                                                                                              | Natural Gas techs include combustion turbine, combined cycle without capture, and combined cycle with 90% capture.                                                                                                                                                                                                                                                                                                          |
| OffShoreWind            | OTRG9, OTRG8, OTRG7, OTRG6, OTRG5, OTRG4, OTRG3, OTRG2, OTRG15, OTRG14, OTRG13, OTRG12, OTRG11, OTRG10, OTRG1 | As with LandbasedWind, each TRG (or wind class) has a different capex. Classes 1-7 represent fixed-bottom technology and 8-14 are floating technology.  In [ATB 2020](https://atb-archive.nrel.gov/electricity/2020/index.php?t=ow), NREL states that near term deployment opportunities for fixed-bottom resources are best represented with wind class 3, and floating resources are best represented with wind class 13. |
| ResPV                   | Seattle, LosAngeles, KansasCity, Daggett, Chicago                                                             |
| UtilityPV               | Seattle, LosAngeles, KansasCity, Daggett, Chicago                                                             |
| Battery                 | \*                                                                                                            |                                                                                                                                                                                                                                                                                                                                                                                                                             |




### EIA-860
Technology names for existing generators are found in EIA-860. The full list of technologies, and their installed nameplate capacity in 2020, includes:
| Technology                                  | Capacity (GW) |
| ------------------------------------------- | ------------- |
| Natural Gas Fired Combined Cycle            | 310.3         |
| Conventional Steam Coal                     | 227.4         |
| Natural Gas Fired Combustion Turbine        | 149.0         |
| Onshore Wind Turbine                        | 126.7         |
| Nuclear                                     | 99.9          |
| Natural Gas Steam Turbine                   | 78.6          |
| Conventional Hydroelectric                  | 75.4          |
| Solar Photovoltaic                          | 53.4          |
| Petroleum Liquids                           | 26.2          |
| Hydroelectric Pumped Storage                | 21.1          |
| Wood/Wood Waste Biomass                     | 8.7           |
| Natural Gas Internal Combustion Engine      | 5.1           |
| Geothermal                                  | 3.7           |
| Batteries                                   | 2.9           |
| Municipal Solid Waste                       | 2.6           |
| Other Gases                                 | 2.4           |
| Landfill Gas                                | 1.9           |
| Petroleum Coke                              | 1.6           |
| All Other                                   | 1.6           |
| Solar Thermal without Energy Storage        | 1.2           |
| Coal Integrated Gasification Combined Cycle | 1.0           |
| Other Waste Biomass                         | 0.7           |
| Solar Thermal with Energy Storage           | 0.4           |
| Other Natural Gas                           | 0.2           |
| Natural Gas with Compressed Air Storage     | 0.1           |
| Offshore Wind Turbine                       | 0             |
| Flywheels                                   | 0             |

### EIA AEO
PowerGenome uses regional cost correction factors from EIA’s AEO to change capex values for technologies in different regions of the country. All resources from ATB and any custom resources should be matched against one of these AEO technologies:
* Ultra-supercritical coal (USC)
* USC with 30% CCS
* USC with 90% CCS
* CC - single shaft
* CC - multi shaft
* CC with 90% CCS
* Internal combustion engine
* CT - aeroderivative
* CT - industrial frame
* Fuel cells
* Advanced nuclear
* Dist. Generation base
* Dist. Generation - peak
* Battery storage
* Biomass
* Geothermal
* MSW - landfill gas
* Conventional hydropower
* Wind
* Wind offshore
* Solar thermal
* Solar PV - tracking

## Geospatial Mappings
IPM regions serve as the foundation of all model region in PowerGenome, but it is necessary to map IPM or model regions to other regional definitions. Load growth (both historical and into the future) is based on NEMS electricity market module (EMM) regions. Regional cost corrections are also based on EMM regions. Fuel costs from AEO, however, are given for each Census division. 

### IPM regions 
Constructed from [EPA shapefiles](https://www.epa.gov/airmarkets/epas-power-sector-modeling-platform-v6-using-ipm-summer-2021-reference-case)
[[https://github.com/PowerGenome/PowerGenome/blob/master/docs/_static/IPM_regions.png|alt=IPM_regions]]

### NEMS EMM Regions 
**Current EMM Regions** (https://www.eia.gov/outlooks/aeo/pdf/nerc_map.pdf)
[[https://github.com/PowerGenome/PowerGenome/blob/master/docs/_static/current_emm_regions.png|alt=current_emm_regions]]


The names used for each region in EIA’s Open Data API do not match those shown on maps of EIA’s current EMM regions (above) or their historical EMM regions from AEO 2014 (below). The region names in a PowerGenome settings file were determined by matching the actual names listed in EIA’s Open Data query search against each map and then looking at example API urls.

**Historical (AEO 2014) NEMS EMM Regions** (https://www.eia.gov/outlooks/archive/aeo14/assumptions/pdf/electricity.pdf)
[[https://github.com/PowerGenome/PowerGenome/blob/master/docs/_static/historical_emm_regions.png|alt=historical_emm_regions]]

### US Census Divisions 
The [Census divisions](https://www2.census.gov/geo/pdfs/maps-data/maps/reference/us_regdiv.pdf) used for fuel prices in AEO (and the PowerGenome setting `aeo_fuel_region_map`) are below the Census region level. Users must map their model regions against the Census divisions, which is why a complete mapping is not included in example settings files.

[[https://github.com/PowerGenome/PowerGenome/blob/master/docs/_static/census_divisions.png|alt=census_divisions]]


