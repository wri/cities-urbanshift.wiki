- [Definition](#definition)
- [Tools](#tools)
- [Technical components](#technical-components)
  * [Data model](#data-model)
    + [datasets](#datasets)
      - [Properties](#properties)
      - [Example](#example)
    + [fields](#fields)
      - [properties](#properties)
      - [example](#example)
  * [Metadata referencing process](#metadata-referencing-process)

# Definition

A data catalog is a tool for listing, classifying, documenting and sharing available data sources. It is a **metadata registry** for describing the different datasets used and generated within UrbanShift project. A data catalog is an essential tool for setting up a data governance.

A data catalog may provide multiple features:

- **Identify & describe**: list the datasets with description of their properties and respective fields.
- **Index & Search**: Search among the datasets available via an API and an interface, with spatial search and filtering capabilities.
- **Serve**: Provision of the data ecosystem contained in a dataset via a generic query API or a file download system
- **View**: Display of the datacatalog: description of the datasets, preview, links to get the data…
- **Integrate**: Upload and integrate data within the application
- **Access**: Authentification management system (public and internal datasets)


# Tools 

There are several tools that can be used for developing a data catalog: Arcgis Hub, GeoNode, CKAN, Google Data Catalog, AWS Glue Data Catalog, CartoDB Data catalog...

Examples of spatial data catalogs:
- [Carto spatial data catalog](https://carto.com/spatial-data-catalog/)
- [Google Earth Engine Data Catalog](https://developers.google.com/earth-engine/datasets)
- [ArcGis Hub](https://hub.arcgis.com/search)

# Technical components

## Data model

The Urbanshift data catalog data model can is composed of two files:
- datasets: contain the dataset properties 
- fields: contain the dataset fields properties 

### datasets

#### Properties

| property name | property description | examples |
| ------- | ------- | ------- |
| id | A unique identifier of the dataset | |
| name | A human readable title of the dataset | |
| objectType | The object referenced by the dataset | `administrative-boundaries`, `amenity`, `population `|
| format | A string specifying the format of the dataset | `csv`, `geojson`, `json`|
| dataSource | The names of the data sources used for generating the dataset| `OSM`, `geoBoundaries`, `WorldPop`...|
| dataProvider | The names of organism providing the dataset | `WRI`, `NASA`, `OSM`...|
| description | A description for the dataset | |
| spatialAggregation| The spatial aggregation of the dataset|  `city`, `country`, `census region`...|
| temporalAggregation| The temporal aggregation of the dataset|  `yearly`, `monthly`, `daily`...|
| extent| TThe bounding rectangle of the item. [`xmin`, `ymin`, `xmax`, `ymax`]|  [-110.05, 44.13, -110, 44.98] |
| projectName | A name of the project considered for the use of the dataset | `urbanshift`, `deepdive`, `data-portal`|
| tags | A list of tags that can be used for searching the dataset | `administrative-boundaries`, `urbanshift`, `geojson`...|
| storageArea | A name of the area where the dataset is stored  | `github`, `GEE assets`, `GCS`...|
| storagePath | A complete path to access to dataset  | `https://developers.google.com/earth-engine/datasets/catalog/WorldPop_GP_100m_pop`|
| creationDate | A date of the creation of the dataset  | |
| lastUpdate| A date of the last update of the dataset  | |
| updateFrequency |  The frequency of dataset updates |  `yearly`, `quarterly`, `monthly`, `daily`... |
| contactInfo |   | |
| license |  The license category for the use of the dataset | |



The dataset properties are stored as a json file containing an array of the different datasets referenced within the data catalog:

```json
{

  "dataset": [
    {
      "id": "The identifier of dataset 1",
      "name": "The name of dataset 1",
      "ObjectType": "The object type of dataset 1",
      "description": "A description for the dataset 1",
      "projectName": "A name of the project considered for the use of the dataset 1",
      "tags": "A list of tags that can be used for searching the dataset 1",
      "storagePath": "A path to access to dataset 1",
      "storageArea": "A name of the area where the dataset 1 is stored",
      "creationDate": "A date of the creation of the dataset 1",
      "LastUpdate": "A date of the last update of the dataset 1"
    },
   {
      "id": "The identifier of dataset 2",
      "name": "The name of dataset 2",
      "ObjectType": "The object type of dataset 2",
      "description": "A description for the dataset 2",
      "projectName": "A name of the project considered for the use of the dataset 2",
      "tags": "A list of tags that can be used for searching the dataset 2",
    },
  ]

}
```

#### Example

The following example presents the properties of the amenity datasets:

```json
{

  "dataset": [
    {
      "id": "amenity-Freetown",
      "name": "Amenity dataset",
      "ObjectType": "Amenity",
      "format": "geojson",
	  "datasources": "OSM",
      "description": "This dataset contains the location of amenities with their properties provided by Open Street Map amenity database",
	  "projectName": "UrbanShift",
	  "tags": [ 
	  "Amenity","geojson", "Freetown"
	  ],
	  "storagePath": "https://code.earthengine.google.com/?asset=users/saifshabou/wri-cities/urbanshift/amenity/amenity_Freetown_Region",
	  "storageArea": "GEE",
	  "creationDate": "2021-07-30",
	  "LastUpdate": "2021-07-30"
    },
  ]

}

```

### fields

#### properties

| property name | property description | examples |
| ------- | ------- | ------- |
| name | The name of the field | `cityName`, `id`, `integrationDate`...  |
| title| A human readable title of the field | `City name`, `Identifier`, `Inegration date`... |
| type | A string specifying the format of the field| `string`, `date`, `integer`|
| description | A complete description of the field | |
| objectType | It refers to the referenced dataset type containing the field | `amenity`, `population` |

These information are stored as a json file with an array listing the referenced fields in an array structure:

```json
{

  "fields": [
    {
      "name": "Name of the field 1",
      "title": "Title of the field 1",
      "type": "Type of the field 1",
      "description": "Description of the field 1",
      "objectType": "Object type of the field 1",
    },
    {
      "name": "Name of the field 2",
      "title": "Title of the field 2",
      "type": "Type of the field 2",
      "description": "Description of the field 2",
      "objectType": "Object type of the field 2",
    },

}

```

#### example 

The following example presents the properties of the amenity data fields:

```json
{

  "fields": [
    {
      "name": "cityName",
      "title": "City name",
      "type": "string",
      "description": "The name of the city where the amenities are extracted"
      "objectType": "amenity",
    },
    {
      "name": "featureCategory",
      "title": "Amenity category",
      "type": "string",
      "description": "The category of the amenity feature as extracted from OSM database"
      "objectType": "amenity",
    },
    {
      "name": "featureType",
      "title": "Amenity type",
      "type": "string",
      "description": "The type of the amenity feature as extracted from OSM database"
      "objectType": "amenity",
    },
    {
      "name": "id",
      "title": "Amenity identifier",
      "type": "string",
      "description": "The OSM identifier of the amenity feature"
      "objectType": "amenity",
    },
    {
      "name": "integrationDate",
      "title": "Amenity integration date",
      "type": "date",
      "description": "The date of the extraction of the amenity feature from OSM database"
      "objectType": "amenity",
    },
    {
      "name": "geometry",
      "title": "Goegraphical coordinates of the amenity feature",
      "type": "geometry",
      "description": "The geographical coordinates of the amenity feature"
      "objectType": "amenity",
    },
    {
      "name": "objectType",
      "title": "Dataset type",
      "type": "string",
      "description": "The object type to which the dataset is refering"
      "objectType": "amenity",
    },
    {
      "name": "projectName",
      "title": "Project Name",
      "type": "string",
      "description": "The name of the project"
      "objectType": "amenity",
    },

}

```

## Metadata referencing process