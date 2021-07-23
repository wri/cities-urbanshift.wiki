# Introduction

The administrative boundaries are legally documented and attributed jurisdictional boundaries. They define the rights, responsibilities, and interests on the land. They provide a sub-division of the world into different entities at multiple levels: national and subnational. 

We need administrative boundaries at multiple levels for every UrbanShift city in order to:
- Extract data layers from global datasets based on the geographical extent of the city
- Provide indicators aggregated at different geographical entities inside the city

# Data sources

Two datasources have identified to extrat the administrative boundaries of UrbanShift cities:

| Data source | Description | 
|------------ |------------ | 
| geoBoundaris database | [The geoBoundaries global database](https://www.geoboundaries.org/)  is an online, open license resource of boundaries for every country in the world. We currently track approximately 300,000 boundaries across 199 entities, including all 195 UN member states, Greenland, Taiwan, Niue, and Kosovo. All boundaries are available to view or download in common file formats, including shapefiles. It is produced and maintained by the William & Mary [geoLab](https://www.wm.edu/as/data-science/researchlabs/geolab/index.php) since 2017. The code source of geoBoundaries is provided in this [github repos](https://github.com/wmgeolab/geoBoundaries). |
| GADM database | [GADM](https://gadm.org/) provides [maps](https://gadm.org/maps.html) and [spatial data](https://gadm.org/data.html) for all countries and their sub-divisions. Only national and one subnational levels are provided. |

The geoBoundaries solution provides a complete database for extracting the administrative boundaries needed for UrbanShift by download or by querying their API. You can find here an [exploratory report](https://github.com/wri/cities-urbanshift/blob/main/geospatial-layers/scripts/administrative-boundaries/explore-data-source.md) describing the content of this database and the method to extract the geojson files corresponding to administrative boundaries.

# UrbanShift Administrative boundaries

## Data extraction process

<p align="center">
   <img src="https://raw.githubusercontent.com/wri/cities-urbanshift/main/geospatial-layers/imgs/Workflow-Administrative-boundaries.png" />
</p>


- Download the geoBoundaries database *(version 3_0_0)* for  the whole countries containing UrbanShift cities (`ARG`, `BRA`, `CHN`, `COL`, `CRI`, `ETH`, `IDN`, `IND`, `KEN`, `MAR`, `MEX`, `RWA`, `SLE`, `TUR`, `UGA`) in Google Earth Engine assets ([Link to the Asset](
https://code.earthengine.google.com/?asset=projects/wri-datalab/geoBoundaries/v3_0_0))
- Build a java library *(cities360)* enabling the extraction of the different administrative boundaries for a list of cities. ([Link to use GEE script using cities360](https://code.earthengine.google.com/8bfe634945b5d6bff54101c513155174))
- Extract administrative boundaries of UrbanShift cities and store geojson files in ..  ([Link to use GEE script using cities360](https://code.earthengine.google.com/8bfe634945b5d6bff54101c513155174))

## cities360

- Description of how the library works
- Description of the output data