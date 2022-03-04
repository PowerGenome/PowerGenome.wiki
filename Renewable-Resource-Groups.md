# Renewable Resource Groups

Renewable resources are generally location-specific, with unique generation profiles and interconnection costs. Rather than representing all potential new-build renewable resources as individual sites, PowerGenome lets the user specify how much capacity of each resource type should be available for consideration in a model region and how many clusters the resource should be represented by. To reduce the size of data sets we provide a pre-clustered dataset.

## Specifying resource groups

Renewable resource groups are specified using the `renewables_clusters` parameter in the settings file. Users should specify a list of dictionaries, where required keys include:

- `region`: The name of the model region.
- `technology`: One of `utilitypv`, `landbasedwind`, or `offshorewind` (technology names are from [NREL ATB](https://github.com/PowerGenome/PowerGenome/wiki/Namespaces#nrel-atb)).
- `max_clusters`: The maximum number of clusters to include for the technology in this region.
- `min_capacity`: The minimum capacity (MW) of resource potential to include.

Offshore wind resource groups also require the keys:

- `turbine_type`: Either `fixed` or `floating`. Refers to how turbines are anchored (fixed to the seafloor or floating).
- `pref_site`: A boolean value (`0` or `1`). Preferred sites are designated offshore wind leasing areas and wind planning areas identified by the U.S. Bureau of Ocean Energy Management (BOEM).

**IMPORTANT OFFSHORE WIND NOTE**: If you include offshore wind clusters, make sure that the correct [NREL ATB technology detail](https://github.com/PowerGenome/PowerGenome/wiki/New-build-generators#atb-technologies) is included in your `atb_new_gen` parameter. If you want fixed-bottom offshore wind in New Jersey but only ask PowerGenome to include `[OffShoreWind, Class10, Moderate, 1]` you won't get any offshore wind resources in that region.

Optional keys include:

- `max_lcoe`: The pre-clustered data include an approximate LCOE. This parameter filters the data so only clusters with an LCOE at or below this value are considered. It will restrict the available capacity within a region but can be helpful if there is a wide range of LCOE values and you want to ensure that individual clusters don't have a mix of high/low LCOE sites.
- `cap_multiplier`: *Will be depreciated in future versions*. Resource capacities per cluster are multiplied by this value. It is used for the first set of resource group data released with PowerGenome, where solar project capacities included the full capacity for all land area within the project site.

## Clustering method

Individual project sites are pre-clustered using a [hierarchical clustering method](https://en.wikipedia.org/wiki/Hierarchical_clustering) with LCOE as the distance metric^. LCOE for each site is calculated using 2030 resource costs, interconnection costs, and capacity factors for each site. Because it uses resource costs for 2030, it is not (generally) the same LCOE that would be calculated for a cluster of sites using the outputs of PowerGenome.

Sites are clustered based on the Metropolitan Statistical Area (MSA) where they interconnect. A maximum of 50 base-level clusters is saved for each MSA, although the number may be less if the RMSE of generation profiles is low enough. Saving to level 50 of the cluster tree means that 99 unique clusters are saved (the base 50, plus 49 unique clusters created while aggregating to a single cluster). The clustering tree with parent:child relationships for each MSA is saved for use by PowerGenome along with a unique generation profile for each cluster.

When a user specifies that they want 5,000 MW of `utilitypv` in a model region, PowerGenome begins by combining all `utilitypv` base-level clusters for MSAs in that region and sorting them by LCOE. The clusters that meet (or exceed) the requested `min_capacity` value are kept. These base clusters are aggregated within MSAs using the saved trees, and then across MSAs using the same hierarchical clustering method.

^ For those interested in the details, the [Scipy Ward linkage method](https://docs.scipy.org/doc/scipy/reference/generated/scipy.cluster.hierarchy.ward.html#scipy.cluster.hierarchy.ward) is used to create the linkage matrix.