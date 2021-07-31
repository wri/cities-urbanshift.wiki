# Definition

This indicator is intended to use available global gridded datasets to provide estimated calculations of Sustainable Development Goal (SDG) indicator 11.3.1: Ratio of land consumption rate to population growth rate.  It applies the calculations methods as described in the official metadata document for the indicator as updated in March 2021 (https://unstats.un.org/sdgs/metadata/files/Metadata-11-03-01.pdf). The output is a calculation for The ratio of land consumption rate to population growth rate (LCRPGR) for each feature of interest from the AOI dataset. 

# Data sources

The script can make use of any combination of a raster population and raster urbanized/impervious/developed land dataset of sufficient resolution for the area of interest, and a time series available both population and land area for comparable years. Globally gridded datasets will allow for calculations anywhere in the world, but more localized raster datasets will also work. The script is enabled to make use of global datasets available in the Earth Engine Catalog by default. 

For population:
* WorldPop Global Project Population Data: Estimated Residential Population per 100x100m Grid Square https://developers.google.com/earth-engine/datasets/catalog/WorldPop_GP_100m_pop 

For urbanized area:
* GHSL: Global Human Settlement Layers, Built-Up Grid 1975-1990-2000-2015 (P2016) https://developers.google.com/earth-engine/datasets/catalog/JRC_GHSL_P2016_BUILT_LDSMT_GLOBE_V1
* Tsinghua FROM-GLC year of change to impervious surface https://developers.google.com/earth-engine/datasets/catalog/Tsinghua_FROM-GLC_GAIA_v10

# Methodology


# Results