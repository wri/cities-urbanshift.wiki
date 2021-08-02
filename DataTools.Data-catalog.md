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
| datasource | The names of the datasources used for generating the dataset| `OSM, `geoBoundaries`, `WorldPop`|
| description | A description for the dataset | |
| projectName | A name of the project considered for the use of the dataset | `urbanshift`, `deepdive`, `data-portal`|
| tags | A list of tags that can be used for searching the dataset | `administrative-boundaries`, `urbanshift`, `geojson`...|
| storageArea | A name of the area where the dataset is stored  | `github`, `GEE assets`, `GCS`...|
| storagePath | A complete path to access to dataset  | `https://developers.google.com/earth-engine/datasets/catalog/WorldPop_GP_100m_pop`|
| creationDate | A date of the creation of the dataset  | |
| lastUpdate| A date of the last update of the dataset  | |
| contactInfo |   | |


The dataset properties are store as a json file containing an array of the different datasets referenced within the data catalog:

```json
{

  "dataset": [
    {
      "id": "A unique identifier of the dataset",
      "name": "A nicer human readable title of the dataset",
      "ObjectType": "The object referenced by the dataset (e.g. administrative-boundaries, amenity, population)",
      "format": "A string specifying a format (e.g. csv, geojson, json)",
      "description": "A description for the dataset",
	  "projectName": "A name of the project considered for the use of the dataset",
	  "tags": "A list of tags that can be used for searching the dataset",
	  "storagePath": "A path to access to dataset",
	  "storageArea": "A name of the area where the dataset is stored (e.g. github, GEE assets)",
	  "creationDate": "A date of the creation of the dataset",
	  "LastUpdate": "A date of the last update of the dataset"
    },
   {
      "id": "A unique identifier of the dataset",
      "name": "name of field (e.g. column name)",
      "title": "A nicer human readable label or title for the field",
      "type": "A string specifying the type",
      "format": "A string specifying a format",
      "description": "A description for the field"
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

## Metadata referencing process