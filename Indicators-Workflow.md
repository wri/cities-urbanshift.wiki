# Introduction

The baseline indicators consists of a list of metrics computed for all UrbanShift cities in order to provide insights about selected themes:
- Land restoration
- GHG emissions
- Biodiversity

# Data workflow

- Extract city wide layers from global datasets and store them with respect to a defined schemas. Store the outputs as geotiff or geojson files depending on the data type
- For land cover/land use data, calculate intermediate tables regrouping the areas and percent of each land class compared to the whole city/region area and store them as csv files
- For final indicators, calculating the values at different geographical levels and store them in the final aggregated table with respect to a common defined schemas.

<img src="https://github.com/S-AI-F/wri-cities-urbanshift/blob/main/Data-Workflow.png" width="1000">

# Intermediate outputs

## Aggregated tables
### cities-land-cover-esa

| Field| Description| Type|
| ----- |  ----- |-----   |
| geo_level |  The aggregation level of the indicator (`municipality`,` metropolitan region`...)  | string |
| geo_id |  The unique identifier of the area of analysis. This identifier is used for joining with the shapefiles (`CRI-San_jose`...)  | string |
| geo_name |  The name of the area of analysis (`San_jose`...)   | string |
| land_class|  The land class as extracted from ESA land cover  data (`Trees`,`Shrubland`, `Grassland`...)  | string |
| area|  The area of land corresponding to the land class (unit: m²)  | float|
| percent|  Percent of land class area compared to the total area (unit: %)  | float|
| year |  Percent of land class area compared to the total area (unit: %)  | date |
| source |  Land cover data source (esa) | string |

### cities-land-cover-glad

| Field| Description| Type|
| ----- |  ----- |-----   |
| geo_level |  The aggregation level of the indicator (`municipality`,` metropolitan region`...)  | string |
| geo_id |  The unique identifier of the area of analysis. This identifier is used for joining with the shapefiles (`CRI-San_jose`...)  | string |
| geo_name |  The name of the area of analysis (`San_jose`...)   | string |
| land_class|  The land class as extracted from GLAD land cover  data  | string |
| area|  The area of land corresponding to the land class (unit: m²)  | float|
| percent|  Percent of land class area compared to the total area (unit: %)  | float|
| year |  Percent of land class area compared to the total area (unit: %)  | date |
| source |  Land cover data source (glad) | string |

### cities-ulu

| Field| Description| Type|
| ----- |  ----- |-----   |
| geo_level |  The aggregation level of the indicator (`municipality`,` metropolitan region`...)  | string |
| geo_id |  The unique identifier of the area of analysis. This identifier is used for joining with the shapefiles (`CRI-San_jose`...)  | string |
| geo_name |  The name of the area of analysis (`San_jose`...)   | string |
| land_class|  The land class as extracted from Intra-Urban land use data  | string |
| area|  The area of land corresponding to the land class (unit: m²)  | float|
| percent|  Percent of land class area compared to the total area (unit: %)  | float|
| year |  Percent of land class area compared to the total area (unit: %)  | date |
| source |  Urban Land Use | string |

### City-wide layers

| Theme | datasource | naming| example|
| ----- |  ----- |-----   |-----   |
| Boundaries |  geoBoundaries | boundary-city_id-year  | `boundary-CRI-San_jose-2017.geojson` |
| Land cover |  ESA| landcover-esa-city_id-year  | `landcover-esa-CRI-San_jose-2020.geotiff` |
| Land cover |  GLAD | landcover-glad-city_id-year  | `landcover-glad-CRI-San_jose-2020.geotiff` |
| Land use|  ULU| landuse-ulu-city_id-year  | `landuse-ulu-CRI-San_jose-2020.geotiff` |
| Native species|  GBIB | gbif-species_name-city_id-year  | `gbif-brids-CRI-San_jose-2020.geojson` |
| Protected areas |  WDPA | wdpa-city_id-year  | `wdpa-CRI-San_jose-2020.geojson` |
| Key Biodiversity areas |  KBA | kba-city_id-year  | `kba-CRI-San_jose-2020.geojson` |

# Indicators table

## Schema

The calculated indicators are stored in a dataframe with respect to the following schemas:

| Field| Description| Type|
| ----- |  ----- |-----   |
| geo_level |  The aggregation level of the indicator (`municipality`,` metropolitan region`...)  | string |
| geo_id |  The unique identifier of the area of analysis. This identifier is used for joining with the shapefiles (`CRI-San_jose`...)  | string |
| geo_name |  The name of the area of analysis (`San_jose`...)   | string |
| indicator_name|  The name of the calculated indicator (`proportion of natural area`, `Native Biodiversity in built up areas`...)  | string |
| indicator_code |  The technical corresponding code of the indicator (`SICB-1`, `SICB-2`...)  | string |
| value |  The value of the calculated indicator  | float|
| year |  Percent of land class area compared to the total area (unit: %)  | date |
| source |  The data sources names used for calculating the indicator (`[esa, gbif]`, `[glad]`...) | list |
| unit | The corresponding unit  (`percent`, `m²`...)  | string |


## Indicators status and notebooks

| Indicator core code | Indicator name | Related indicators | Status | Notebook |
| ----- | ----- |----- |----- | ----- |
| BIO-1 | percent of land classified as natural area | SICB-1 | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/biodiv/baseline-indicators/biodiversity/scripts/compute-BIO-1.ipynb) |
| BIO-2 | Habitat connectivity | SICB-2 | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/biodiv/compute-indicator-SICB-2.ipynb) |
| BIO-3 | Diversity within built-up areas | SICB-3 | draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/biodiv/baseline-indicators/biodiversity/scripts/compute-SICB-3.ipynb) |
| BIO-4, BIO-5, BIO-6 | number of (bird or arthropod or plant) species, with IUCN Red List counts | SICB-4, SICB-5, SICB-6 | Draft | [link to BIO-4 notebook](https://github.com/wri/cities-urbanshift/blob/biodiv/baseline-indicators/biodiversity/scripts/compute-BIO-4.ipynb), [link to BIO-5 notebook](https://github.com/wri/cities-urbanshift/blob/biodiv/baseline-indicators/biodiversity/scripts/compute-BIO-5.ipynb), [link to BIO-6 notebook](https://github.com/wri/cities-urbanshift/blob/biodiv/baseline-indicators/biodiversity/scripts/compute-BIO-6.ipynb) |
| BIO-7A, BIO-7B | habitat restoration | SICB-7 | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/biodiversity/scripts/Biodiversity-GLADhabitat.ipynb)|
| GRE-4.5 | Trends (significant loss or gain) of vegetation and water cover | SDG 6.6.1 | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-NDVI-NDWI_trends.ipynb)|
| GRE-1.4, BIO-11 | percent of land with tree cover | SDG 15.1.1, SICB-11 | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-TreeCoverbyLULC.ipynb)|
| GRE-1.1 | Expected extreme heat event hazard (expected days above 35C in 2050) and trend |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-heat_hazard.ipynb)|
| GRE-1.2 | % built land with high (3C+ above built mean) land surface temperature during hot season |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-LSTbyLULC.ipynb)|
| GRE-1.3 | % built land with low (below 0.2 albedo) surface reflectivity |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-AlbedobyLULC.ipynb)|
| GRE-3.1 | % built-up area that is open space for public use | SDG 11.7.1 | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-BuiltupOpenSpace.ipynb)|
| GRE-3.2 | % population with access to public open space within walking distance (400m) |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-PopwOpenSpace%2BTreeCover.ipynb)|
| GRE-3.3 | % population with threshold level (10%+) of tree cover within walking distance (400m) |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-PopwOpenSpace%2BTreeCover.ipynb)|
| LND-1 | % impervious area | SICB-10 | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/biodiv/baseline-indicators/biodiversity/scripts/compute-LND-1.ipynb) |
| LND-6 | % percent protected | SICB-8 | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/biodiv/baseline-indicators/biodiversity/scripts/compute-LND-6.ipynb) |
| LND-7 | % of Key Biodiversity Areas under formal protection |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/biodiv/baseline-indicators/biodiversity/scripts/compute-LND-7.ipynb) |
| LND-8 | % of Key Biodiversity Area that is built up |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/biodiv/baseline-indicators/biodiversity/scripts/compute-LND-8.ipynb) |

# Data pipeline


| Goal | input | output | notebook |
| ----- | ----- |----- |----- | 
| Extract administrative boundaries | geoBoundaries database | `Cities boundaries` _(s3://cities-urbanshift/data/boundaries/v_0/)_, `Boundary georef` _(s3://cities-urbanshift/data/boundaries/v_0/boundary_georef.csv)_ | | 
| Extract city-wide ESA land cover rasters | `Cities boundaries`, `ESA World cover` | `ESA World cover - city` _(s3://cities-urbanshift/data/land_use/esa_world_cover/v_0/)_| [notebook](https://github.com/wri/cities-urbanshift/blob/main/geospatial-layers/notebooks/extract-esa-worldcover.ipynb)| 
| Catalog city-wide ESA land cover rasters | `Boundary georef`, `ESA World cover -  city` | `ESA World cover - city - metadata` _(s3://cities-urbanshift/data/land_use/esa_world_cover/v_0/metadata.json)_| [notebook](https://github.com/wri/cities-urbanshift/blob/main/geospatial-layers/notebooks/catalog-esa-worldcover.ipynb)| 
| Compute land cover zonal stats - ESA World cover | `Cities boundaries`, `ESA World cover -  city` | `Land cover cities stats` _(s3://cities-urbanshift/indicators/cities_lulc_stats.csv)_ | [notebook](https://github.com/wri/cities-urbanshift/blob/main/baseline-indicators/biodiversity/notebooks/compute-land-cover-stats.ipynb)| 
| Compute SICB-1: Percent of natural areas | `Boundary georef`, `Cities boundaries`, `ESA World cover -  city`| `cities indicators` _(s3://cities-urbanshift/indicators/cities_indicators.csv)_| [notebook](https://github.com/wri/cities-urbanshift/blob/main/baseline-indicators/biodiversity/notebooks/compute-indicator-SICB-1.ipynb)| 
| Extract city-wide TML tree cover rasters | `Cities boundaries`, `TML tree cover` | `TML tree cover - city` _(s3://cities-urbanshift/data/tree_cover/tree_mosaic_land/v_0/)_| [notebook](https://github.com/wri/cities-urbanshift/blob/main/geospatial-layers/notebooks/extract-tree-mosaic-land.ipynb)| 
| Catalog city-wide TML tree cover rasters | `Boundary georef`, `TML tree cover - city` | `ESA World cover - city - metadata` _(s3://cities-urbanshift/data/tree_cover/tree_mosaic_land/v_0/metadata.json)_| [notebook](https://github.com/wri/cities-urbanshift/blob/main/geospatial-layers/notebooks/catalog-tml-tree-cover.ipynb)| 
| Extract city-wide GLAD land cover rasters | `Boundaries (ADM-1)`, `Boundaries (ADM-2)`, `GLAD land cover`| GLAD city-wide land cover rasters (_cities-urbanshift/data/land_use/GLAD-ARD/city_id-GLAD-2020.tif_)| [link to script](https://colab.research.google.com/drive/1Gju38oPwfwokh6slLP7vGhp7uzirAo1Q?usp=sharing)| 
| Compute SICB-7A & SICB-7B: Land restoration | `Boundaries (ADM-1)`, `Boundaries (ADM-2)`, `GLAD city-wide land cover rasters`| Cities indicator table ADM-1 (_cities-urbanshift/indicators/cities_indicators_adm1.csv'_)| [link to script](https://colab.research.google.com/drive/1t5McvORPByBwxGO2HPcVNPzrWQdtxQeh?usp=sharing)| 

# Outputs

- Dashboard : https://wri-cities.shinyapps.io/UrbanShift-dashboard/

- Reports

| city | Biodiversity Report |
| --- | ---- |
| ARG-Buenos_Aires | [ARG-Buenos_Aires biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-ARG-Buenos_Aires.html) |
| ARG-Mendoza | [ARG-Mendoza biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-ARG-Mendoza.html) |
| ARG-Salta | [ARG-Salta biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-ARG-Salta.html) |
| ARG-Ushuaia | [ARG-Ushuaia biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-ARG-Ushuaia.html) |
| BRA-Belem | [BRA-Belem biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-BRA-Belem.html) |
| BRA-Florianopolis| [BRA-Florianopolis biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-BRA-Florianopolis.html) |
| BRA-Teresina| [BRA-Teresina biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-BRA-Teresina.html) |
| CHN-Ningbo| [CHN-Ningbo biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-CHN-Ningbo.html) |
| CHN-Chongqing| |
| CHN-Chengdu | |
| CRI-San_Jose| [CRI-San_Jose biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-CRI-San_Jose.html) |
| IDN-Balikpapan| [IDN-Balikpapan biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-IDN-Balikpapan.html) |
| IDN-Bitung| [IDN-Bitung biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-IDN-Bitung.html) |
| IDN-Jakarta| [IDN-Jakarta biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-IDN-Jakarta.html) |
| IDN-Palembang| [IDN-Palembang biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-IDN-Palembang.html) |
| IDN-Semarang| [IDN-Semarang biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-IDN-Semarang.html) |
| IND-Chennai| [IND-Chennai biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-IND-Chennai.html) |
| IND-Pune| [IND-Pune biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-IND-Pune.html) |
| IND-Surat| [IND-Surat biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-IND-Surat.html) |
| MAR-Marrakech| [MAR-Marrakech biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-MAR-Marrakech.html) |
| RWA-Kigali|  |
| SLE-Freetown city| [SLE-Freetown biodiversity report](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/baseline-indicators/biodiversity/reports/UrbanShift-Biodiversity-SLE-Freetown.html) |
