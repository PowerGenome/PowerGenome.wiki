# Namespaces
PowerGenome uses technology names from 3 different data sources: NREL’s Annual Technology Baseline (ATB), EIA’s Form 860, and EIA’s “Cost and Performance Characteristics of New Generating Technologies” from the Annual Energy Outlook (AEO). It is helpful to understand the names from each source, what they represent, and how they map across sources.

## NREL ATB
ATB is PowerGenome’s primary source of information on cost and heat rates of new-build resources. Generation technologies in ATB have a naming convention built on \<technology> and <tech_detail> categories. Each <tech_detail> has some feature that leads to a different LCOE within the <technology> class. In some cases the <tech_detail> refers to completely different technologies (e.g. natural gas combined cycle vs combustion turbine). In other cases the difference is only due to annual capacity factor. PowerGenome uses ATB data for capex, O&M, and heat rates, so different capacity factors (`HighCF` vs `AvgCF` for thermal resources or `Seattle` vs `LosAngeles` for solar PV) don't make any difference.

### ATB2021
The table below gives names for technology families in [AEO 2021](https://atb.nrel.gov/electricity/2021/technologies).

| Technology    | Tech details (family groupings)                                               | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------- | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Biopower      | Dedicated, CofireOld, CofireNew                                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| CSP           | Class5, Class3, Class1                                                        |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Coal          | \- newHighCF, newAvgCF                                                        | Coal techs include without capture, capture at 30%, and capture at 90%                                                                                                                                                                                                                                                                                                                                                                                                                  |
|               | \- IGCCHighCF, IGCCAvgCF                                                      |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|               | \- CCS90HighCF, CCS90AvgCF                                                    |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|               | \- CCS30HighCF, CCS30AvgCF                                                    |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| CommPV        | Class1 through Class10                                                        | Each Class has a different capacity factor but CAPEX is the same across all classes                                                                                                                                                                                                                                                                                                                                                                                                     |
| Geothermal    | NFEGSFlash, NFEGSBinary, HydroFlash, HydroBinary, DeepEGSFlash, DeepEGSBinary |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Hydropower    | NSD4, NSD3, NSD2, NSD1, NPD4, NPD3, NPD2, NPD1                                | See the ATB documentation for descriptions of different hydropower resources.                                                                                                                                                                                                                                                                                                                                                                                                           |
| LandbasedWind | Class1 through Class10                                                        | Each wind class in ATB2021 has the same CAPEX, which is a change from ATB2020. In ATB 2021, NREL states that wind class 4 (moderate quality wind regime) is intended to be representative of the majority of projects installed in the US. Wind class 1 is the highest quality resource.                                                                                                                                                                                                |
| NaturalGas    | \- CTHighCF, CTAvgCF                                                          | Natural Gas techs include combustion turbine, combined cycle without capture, and combined cycle/fuel cell with 90% capture.<br><br>**IMPORTANT:** In ATB2021 NREL has used NETL data for NG technologies. But the Advanced and Moderate NGCCCCS do not represent combined cycle plants. Advanced technology is a solid oxide fuel cell and Moderate technology is an average of Conservative/Advanced. Use **Conservative** if you want to represent a combined cycle plant with carbon capture. |
|               | \- CCHighCF, CCAvgCF                                                          |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|               | \- CCCCSHighCF, CCCCSAvgCF                                                    |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| OffShoreWind  | Class1 through Class7 (fixed bottom) and Class8 through Class14 (floating)    | Unlike LandbasedWind, each wind Class has a different CAPEX. Classes 1-7 represent fixed-bottom technology and 8-14 are floating technology.  In ATB 2020, NREL states that near term deployment opportunities for fixed-bottom resources are best represented with wind class 3, and floating resources are best represented with wind class 13.                                                                                                                                       |
| ResPV         | Class1 through Class10                                                        | Each Class has a different capacity factor but CAPEX is the same across all classes                                                                                                                                                                                                                                                                                                                                                                                                     |
| UtilityPV     | Class1 through Class10                                                        | Each Class has a different capacity factor but CAPEX is the same across all classes                                                                                                                                                                                                                                                                                                                                                                                                     |

### ATB2020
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




## EIA-860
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

## EIA AEO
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