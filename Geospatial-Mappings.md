
# Geospatial Mappings
IPM regions serve as the foundation of all model region in PowerGenome, but it is necessary to map IPM or model regions to other regional definitions. Load growth (both historical and into the future) is based on NEMS electricity market module (EMM) regions. Regional cost corrections are also based on EMM regions. Fuel costs from AEO, however, are given for each Census division. 

## IPM regions 
Constructed from [EPA shapefiles](https://www.epa.gov/airmarkets/epas-power-sector-modeling-platform-v6-using-ipm-summer-2021-reference-case)
[[https://github.com/PowerGenome/PowerGenome/blob/master/docs/_static/IPM_regions.png|alt=IPM_regions]]

## NEMS EMM Regions 
**Current EMM Regions** (https://www.eia.gov/outlooks/aeo/pdf/nerc_map.pdf)
[[https://github.com/PowerGenome/PowerGenome/blob/master/docs/_static/current_emm_regions.png|alt=current_emm_regions]]


The names used for each region in EIA’s Open Data API do not match those shown on maps of EIA’s current EMM regions (above) or their historical EMM regions from AEO 2014 (below). The region names in a PowerGenome settings file were determined by matching the actual names listed in EIA’s Open Data query search against each map and then looking at example API urls.

**Historical (AEO 2014) NEMS EMM Regions** (https://www.eia.gov/outlooks/archive/aeo14/assumptions/pdf/electricity.pdf)
[[https://github.com/PowerGenome/PowerGenome/blob/master/docs/_static/historical_emm_regions.png|alt=historical_emm_regions]]

## US Census Divisions 
The [Census divisions](https://www2.census.gov/geo/pdfs/maps-data/maps/reference/us_regdiv.pdf) used for fuel prices in AEO (and the PowerGenome setting `aeo_fuel_region_map`) are below the Census region level. Users must map their model regions against the Census divisions, which is why a complete mapping is not included in example settings files.

[[https://github.com/PowerGenome/PowerGenome/blob/master/docs/_static/census_divisions.png|alt=census_divisions]]

