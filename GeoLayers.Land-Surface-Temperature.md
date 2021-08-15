# Definition

- High resolution satellite-derived LST data can be used for assessing land surface conditions, analyzing urban extent and estimating the intensity of urban micro-climates.
- The Landsat series, which provides high spatial resolution observations in the thermal infrared (~100 m)
available over 38 years, is among the most wide-spread used sensors for high resolution LST retrievals

# Data sources

| Data source | Data provider | Description | Links |
| ----- |----- |----- |----- |
| Land Surface Temperature Estimation form the Landsat series (Ermida et al., 2020) | Sofia L. Ermida (Instituto Português do Mar e da Atmosfera) | Estimation of land surface temperature based on Landsat 4,5,7 and 8 computed within Google Earth Engine. | [Article](https://www.mdpi.com/2072-4292/12/9/1471); [GEE script](https://code.earthengine.google.com/?accept_repo=users/sofiaermida/landsat_smw_lst) |
| MOD11A1.006 Terra Land Surface Temperature and Emissivity Daily Global 1km | [NASA LP DAAC at the USGS EROS Center](https://lpdaac.usgs.gov/products/mod11a1v006/) | The MOD11A1 Version 6 product provides daily per-pixel Land Surface Temperature and Emissivity (LST&E) with 1 kilometer (km) spatial resolution in a 1,200 by 1,200 km grid. The pixel temperature value is derived from the [MOD11_L2](https://lpdaac.usgs.gov/products/mod11_l2v006/) swath product. | [GEE Data Catalog](https://developers.google.com/earth-engine/datasets/catalog/MODIS_006_MOD11A1); [Product page](https://lpdaac.usgs.gov/products/mod11a1v006/t) |

## Land Surface Temperature Estimation form the Landsat series (Ermida et al., 2020)

- A code repository with all the GEE scripts (in JavaScript) necessary to compute LSTs from Landsat data at 30m resolution
- The repository allows users to perform any data analysis they require within GEE without the need to store data locally: [link to the script in GEE](https://code.earthengine.google.com/?accept_repo=users/sofiaermida/landsat_smw_lst)
- The LST is computed using the Statistical Mono-Window (SMW) algorithm developed by the Climate Monitoring Satellite Application Facility (CM-SAF) for deriving LST climate data records from Meteosat First and Second Generation (MFG and MSG)
- Besides **Landsat data**, the LST production code makes use of two other datasets available within GEE, **atmospheric data** from the re-analyses of the National Center for Environmental Prediction (NCEP) and National Center for Atmospheric Research (NCAR) and **surface emissivity** from the Advanced Spaceborne Thermal Emission and Reflection Radiometer Global Emissivity Database (ASTER GED) developed by the National Aeronautics and Space Administration’s (NASA) Jet Propulsion Laboratory (JPL).
- The quality of the LST data retrieved with the algorithm described above is evaluated by comparing the retrievals with in-situ LST from validation stations.

## MOD11A1.006 Terra Land Surface Temperature and Emissivity Daily Global 1km 

- The MOD11A1 Version 6 product provides daily per-pixel Land Surface Temperature and Emissivity (LST&E) with 1 kilometer (km) spatial resolution in a 1,200 by 1,200 km grid. The pixel temperature value is derived from the [MOD11_L2](https://lpdaac.usgs.gov/products/mod11_l2v006/) swath product.
- Temporal Resolution: Daily
- Temporal Extent: 2000-02-24 to Present
- Spatial Extent: Global
