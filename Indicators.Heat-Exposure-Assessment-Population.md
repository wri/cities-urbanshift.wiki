# Definition

# Input data

| Dataset | Type | Description  | Link | Comments |
| ----- |----- |----- |----- | ----- |
| AUE200cityStudyAreas | FeatureCollection | Administrative boundaries | [Get the data](projects/wri-datalab/AUE/AUE200cityStudyAreas)| How this data has been generates? |

# Data processing

- filter administrative boundaries of one city from `AUE200cityStudyAreas` dataset and select useful columns.
```java
var AOI = 
  AUEcities.select(['City Name','Country','Region']).filterMetadata('City Name','equals','Kigali')//
```

- Define the country code ???
```java
var country = 'RWA' 
```

- Define map visualization zoom level based on the selected city

```java
var BACKGROUND='SATELLITE'
var ZOOM=11
Map.setOptions(BACKGROUND)
Map.centerObject(AOI,ZOOM)
```

- Get landsat collection based on the `Landsat_LST1` free code by specifying the parameters

--> Put this part in another script, store output data and read it in the exposure script

```java
// link to the code that computes the Landsat LST
var LandsatLST = require('users/emackres/DataPortal:/Landsat_LST.js');
var cloudmask = require('users/emackres/DataPortal:/cloudmask.js');

// select region of interest, date range, and landsat satellite
var satellite = 'L8';
var date_start = '2018-03-01';
var date_end = '2021-04-30';
var month_start = 6;
var month_end = 9;
var use_ndvi = true;

// get landsat collection with added variables: NDVI, FVC, TPW, EM, LST
var LandsatColl = LandsatLST.collection(satellite, date_start, date_end, AOI, use_ndvi)
  .filter(ee.Filter.calendarRange(month_start, month_end, 'month'))

```

# Output data