Welcome dear contributor 🖐

This page explains how you can contribute to this ambitious project 💪💪💪
Two areas of contribution have been identified:
- Extracting a new layer
- Referencing an extracted layer
- Computing a new indicator
- Integrating a new city

# Extracting a new layer

One of the goal of Urbanshift project consists of extracting and documenting geospatial data for our partners cities. The extracted data and generated metadata describing it are shared within our [Data Hub](). These data can be then explored, visualized and downloaded by the cities.

In order to extract city-wide data we need: 
- **The city-wide administrative boundaries:** The administrative boundaries of UrbanShift cities are stored as separate geojson files hosted in aws s3 bucket: _s3://cities-urbanshift/data/boundaries/v_0/_.
Every city is characterized by two geojson files: 
  - one file corresponding to the list of geometries of the sub-city administrative areas (called units of analysis)
  - one file corresponding to the union of the units of analysis and referring to the city-wide geometry (called areas of interest)

The geojson files names follow a specific format representing a concatenation of: the country isco code 3, the city name and administrative level. For example the boundary file of sub-city level 2 administrative areas of SanJose city-wide area is named as _boundary-CRI-San_Jose-ADM2.geojson_
- **The global data source** from which we want to extract subset of data. 

The extraction of city-wide layers consists of generating a subset the global data source based on the city-wide geometry. The generated subset file need to be stored in a specific file in aws s3 and it will be reused by the apps and reports consuming the output data. Only geojson and Geotiff formtas are accepted for the extracted layers. The name of the extracted layers should contain the cities' identifiers (country code + city name) as defined in the administrative boundaries files. 

For example, the extracted layer from ESA World cover data for San Jose city is stored in this file: _https://cities-urbanshift.s3.eu-west-3.amazonaws.com/data/land_use/esa_world_cover/v_0/CHN-Ningbo-ADM3union-ESA-world_cover-2000.tif_. An example of notebook used for extracting this layer is available [in this link](https://github.com/wri/cities-urbanshift/blob/main/geospatial-layers/notebooks/extract-esa-worldcover.ipynb).


# Referencing a new layer

Once we extracted the layers for the different available cities, we need to reference the new extracted data by adding the metadata describing various properties: data source, spatial and temporal resolution and extent, format...

For each layer, we generate a _json_ metadata file compiling the metadata for the list of cities. This metadata file is stored in the same folder as the corresponding extracted layers and is named _metadata.json_. You can find an example of a metadata file for ESA World Cover layers [in this link](https://cities-urbanshift.s3.eu-west-3.amazonaws.com/data/land_use/esa_world_cover/v_0/metadata.json). 

An example of notebook used for generating the metadata file is available [in this link](https://github.com/wri/cities-urbanshift/blob/main/geospatial-layers/notebooks/catalog-esa-worldcover.ipynb).

# Computing a new indicator

If we are using an additional data source for computing a new indicator, we should start by extracting the city-wide layers and referencing as explained previously them before computing the indicator.

The indicators should be calculated at the different levels: Areas of interest and the units of analysis.

The computed indicators are stored in a csv file combining all the cities and sub-cities identifiers. Every new indicator should be added to this dataframe in a sperate column. This can be done by making a simple left-join between the new calculated indicator table and the existing indicator table using the _geo_id_ field. An example of notebook used for computing the indicator _"percent of tree cover"_ using _"Tree Modaic Land dataset"_ is available [in this link](https://github.com/wri/cities-urbanshift/blob/main/baseline-indicators/biodiversity/notebooks/compute-indicator-SICB-11.ipynb).

| geo_id | geo_level | geo_name | indicator 1 | indicator 2 | ... | indicator n |
| ----| ----| ---- | ---- | ---- | ---- | ---- |
| CRI-San_jose_ADM-2_1 | ADM2 | CRI-San_jose | x1 | x2 | .... | xn |
| CRI-San_jose_ADM-2_2 | ADM2 | CRI-San_jose | x1 | x2 | .... | xn |
| ... | |  |  |  |  | |

The indicator table compiling the list of computed indicators a specific csv file sored here: _s3://cities-urbanshift/indicators/cities_indicators.csv_. This file is updated every time we integrate a new indicator.

The indicator table should be initialized in these cases: integration of a new city, deletion of an existing city, a change in the sub-city features. You can find the notebook to initialize the indicator table [in this link](https://github.com/wri/cities-urbanshift/blob/main/baseline-indicators/initiate-indicators.ipynb).


