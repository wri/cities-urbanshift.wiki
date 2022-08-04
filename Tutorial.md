Welcome dear contributor 🖐

This page explains how you can contribute to this ambitious project 💪💪💪
Two areas of contribution have been identified:
- Extracting a new layer
- Adding a new indicator
- Adding new city

# Extracting a new layer

One of the goal of Urbanshift project consists of extracting and documenting geospatial data for our partners cities. The extracted data and generated metadata describing it are shared within our [Data Hub](). These data can be then explored, visualized and downloaded by the cities.

In order to extract city-wide data we need: 
- **The city-wide administrative boundaries:** The administrative boundaries of UrbanShift cities are stored as geojson files hosted in aws s3 bucket: _s3://cities-urbanshift/data/boundaries/v_0/_.
Every city is characterized by two geojson files: 
  - one file corresponding to the list of geometries of the sub-city administrative areas (called units of analysis)
  - one file corresponding to the union of the units of analysis and referring to the city-wide geometry (called areas of interest)

The geojson files names respect a specific format representing a concatenation of: the country isco code 3, the city name and administrative level. For example the boundary file of sub-city level 2 administrative areas of SanJose city-wide area is named as _boundary-CRI-San_Jose-ADM2.geojson_
- **The global data source** from which we want to extract subset of data. 

The extraction of city-wide layers consists of generating a subset the global data source based on the city-wide geometry. The generated subset file need to be stored in a specific file in aws s3 and it will be reused by the apps and reports consuming the output data. Only geojson and Geotiff formtas are accepted for the extracted layers. The name of the extracted layers should contain the cities' identifiers (country code + city name) as defined in the administrative boundaries files. For example, the extratced layer from ESA World cover data for San Jose city is stored in this file: _https://cities-urbanshift.s3.eu-west-3.amazonaws.com/data/land_use/esa_world_cover/v_0/CHN-Ningbo-ADM3union-ESA-world_cover-2000.tif_.





