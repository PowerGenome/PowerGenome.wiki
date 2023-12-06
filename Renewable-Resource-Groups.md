# Renewable Resource Groups

Renewable resources are generally location-specific, with unique generation profiles and interconnection costs. Rather than representing all potential new-build renewable resources as individual sites, PowerGenome lets the user specify how much capacity of each resource type should be available for consideration in a model region and how many clusters the resource should be represented by. To reduce the size of data sets we provide a pre-clustered dataset.

## Specifying resource groups

Renewable resource groups are specified using the `renewables_clusters` parameter in the settings file. Users should specify a list of dictionaries, where required keys include:

- `region`: The name of the model region. Use "all" to apply a single set of parameters to all model regions.
- `technology`: One of `utilitypv`, `landbasedwind`, or `offshorewind` (technology names are from [NREL ATB](https://github.com/PowerGenome/PowerGenome/wiki/Namespaces#nrel-atb)).

Offshore wind resource groups also require the keys:

- `turbine_type`: Either `fixed` or `floating`. Refers to how turbines are anchored (fixed to the seafloor or floating).
- `pref_site`: A boolean value (`0` or `1`). Preferred sites are designated offshore wind leasing areas and wind planning areas identified by the U.S. Bureau of Ocean Energy Management (BOEM).

With only these keys, all sites will be included without any clustering. Sites can be filtered and aggregated with the following keys:

- `filter`, with a list of dictionaries with keys `feature` and either `max` or `min`
- `bin`, with a list of dictionaries with keys `feature`, `q` (quantiles), `bins`, and `weights`. Either specify `bins` (an integer or a list of bin edges) or `q` (an integer or a list of floats). `weights` is optional and can only be used with `q`
- `group` with a list of categorical features to group by
- `cluster`, with a list of dictionaries with keys `feature`, `n_clusters`, and `method` (the only accepted value here is "agg")

This might look like

```yaml
renewables_clusters:
  - region: all
    technology: offshorewind
    turbine_type: fixed
    pref_site: 1
    min_capacity: 10000
    filter:
      - feature: lcoe
        max: 125
    bin:
      - feature: lcoe
        weights: mw
        q: 3
      - feature: dummy_feature
        q: [0, .25, .75, 1]
      - feature: dummy_lcoe_feature
        bins: [0, 30, 40, 100]
    group:
      - county
    cluster:
      - feature: profile
        n_clusters: 2
        method: agg
```
**IMPORTANT OFFSHORE WIND NOTE**: If you include offshore wind clusters, make sure that the correct [NREL ATB technology detail](https://github.com/PowerGenome/PowerGenome/wiki/New-build-generators#atb-technologies) is included in your `atb_new_gen` parameter. If you want fixed-bottom offshore wind in New Jersey but only ask PowerGenome to include `[OffShoreWind, Class12, Moderate, 1]` you won't get any offshore wind resources in that region. The suggested tech details are Class 3 for fixed turbines and Class 12 for floating.