# Datasets status monitoring

We have identified the available datasets that can be used for addressing the previously listed topics. Each dataset is considered as a **feature** that may be characterized by 5 development status:

- `collected`: The dataset is collected from the data source with respect to the city administrative boundaries and stored in AWS S3 bucket.
- `explored`: Providing a raw data exploration notebook for collecting needed information about the metadata.
- `documented`: Filling the necessary metadata that will be exposed through the data catalog.
- `integrated San-Jose`: Uploading the extracted dataset in the datahub and the corresponding metadata in the [data catalog json file](https://github.com/wri/cities-urbanshift/blob/main/geospatial-layers/urbanshif_geolayers_metadata.json).
- `published  San-Jose`: The dataset is made publicly available in the data hub.
- `integrated All-cities`: Uploading the extracted dataset in the datahub and the corresponding metadata in the [data catalog json file](https://github.com/wri/cities-urbanshift/blob/main/geospatial-layers/urbanshif_geolayers_metadata.json).
- `published  All-cities`: The dataset is made publicly available in the data hub.

The table below lists the different datasets we are considering to process for this project with their respective status.

| Theme | Layer | Data source | Status |  Comments| 
| ---- |---- |---- | ---- |---- |
| Boundaries | Administrative boundaries | geoBoundaries | `collected` `explored` `documented` `integrated San-Jose` `published  San-Jose`| |
| Land Use/Land cover | Dynamic World land use | Dynamic World | `collected` `explored` `integrated` | |
| Land Use/Land cover | ESA World Cover | European SpatialAgenecy | `collected` `explored` | |
| Land Use/Land cover | NDVI | | `collected` `explored` | |
| Land Use/Land cover | Inra-Urban Land Use | | `collected` `explored` | |
| Land Use/Land cover | Tree cover | Tree Outside of Forst (WRI) | `collected` `explored` | |
| Infrastructure | Physical amenities | Open Street Map | `collected` `explored` | |
| Biodiversity | Protected areas | World Database on Protected Areas | `collected` `explored` | |
| Biodiversity | Species locations and counts | Global Biodiversity Information Facility | `collected` `explored` `integrated` | |
| Demographic | Population count | WorldPop |  | |
| Infrastructure | Road network | Open Street Map |  | |
| Land Use/Land cover | Global Human Settlement Layers, Built-up Grid | GHS-BUILT (ESA) |  | |
| Land Use/Land cover | Global Human Settlement Layers, Settlement Grid  | GHS-SMOD (ESA) |  | |
| Land Use/Land cover | World Settlement Footprint  | WSF2019 (DLR) |  | |
| Air quality | Nitrogen Dioxide (NO₂) Satellite Measurements  | Sentinel-5P OFFL NO2 (ESA) |  | |
| Air quality | Carbon Monoxide (CO)   | Sentinel-5P OFFL CO (ESA) |  | |
| Air quality | Aerosol Index Satellite Measurements  | Sentinel-5P OFFL AER AI (ESA) |  | |
| Emissions | GHG & local pollutant emissions  | CAMS global emission inventories |  | |
| Climate | Land Surface Temperature estimation | Landsat |  | |
| Climate | Precipitation | NEX-GDDP (NASA) |  | |
| Climate | Temperature | NEX-GDDP  (NASA) |  | |
| Climate | Flooding | Aqueduct Floods  (WRI) |  | |
| Climate | Water risk | Aqueduct Water Risk Atlas  (WRI) |  | |

# Data Hub

You can visit the working version of the data hub through this link: https://urbanshift-data-hub-worldresources.hub.arcgis.com/