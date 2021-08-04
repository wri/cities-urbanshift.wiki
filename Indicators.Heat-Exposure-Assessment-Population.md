# Definition

# Input data

| Dataset | Type | Description  | Path | Comments |
| ----- |----- |----- |----- | ----- |
| AUE200cityStudyAreas | FeatureCollection | Administrative boundaries | _projects/wri-datalab/AUE/AUE200cityStudyAreas_| How this data has been generates? |
| LandsatColl | ImageCollection |  | | Store this intermediate dataset in a specifi asset? |
| WorldPop | ImageCollection | ImageCollection | _WorldPop/GP/100m/pop_age_sex_cons_unadj_|  |

# Data processing

## Land Surface Data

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
- Compute the average of the LST variable (land surface temperature) and substract `273.15`

```java
var LSTmean = LandsatColl.select('LST').reduce(ee.Reducer.mean()).subtract(273.15)

var cmap1 = ['blue', 'cyan', 'green', 'yellow', 'red'];
Map.addLayer(LSTmean,{min:20, max:45, palette:cmap1}, 'Mean land surface temperature C',false)
```

- Compute the LST mean at the geographical level of the selected city 

```java
var LSTmeanfull = LSTmean.reduceRegions({collection:AOI, reducer:ee.Reducer.mean().setOutputs(['LSTmean']), scale:500})
var areaMean = ee.Number(LSTmeanfull.first().get('LSTmean'))
```
- Compute the 90th percentile of LST at the geographical level of the selected city 

```java
var LST90pfull = LSTmean.reduceRegions({collection:AOI, reducer: ee.Reducer.percentile({percentiles:[90,95], maxRaw:1000}), scale:500})
var area90p = ee.Number(LST90pfull.first().get('p90'))
```

## Population Data

- read world population data
```java
var popASun = ee.ImageCollection("WorldPop/GP/100m/pop_age_sex_cons_unadj");
```
- filter population data based on selected country, year and get the `population` image collection

```java
var pop = popASun
  //ee.ImageCollection("WorldPop/GP/100m/pop")
  .filter(ee.Filter.inList('country',[country]))
  .filter(ee.Filter.inList('year',[2020]))
  .select('population')
var popScale = pop.first().projection().nominalScale()
```
- Get the population scale???
```java
var popScale = pop.first().projection().nominalScale()
```
- Split population data by age and gender by computing the sum of each population category

```java
var population = popASun
    .select(['population'])
    .mean()
    .reduce(ee.Reducer.sum())
    .rename('population')
var popChildren = popASun
    .select(['M_0','M_1','M_5','M_10','M_15','F_0','F_1','F_5','F_10','F_15'])
    .mean()
    .reduce(ee.Reducer.sum())
    .rename('popChildren')
var popElderly = popASun  
    .select(['M_60','M_65','M_70','M_75','M_80','F_60','F_65','F_70','F_75','F_80'])
    .mean()
    .reduce(ee.Reducer.sum())
    .rename('popElderly')
var popMale = popASun  
    .select(['M_0','M_1','M_5','M_10','M_15','M_20','M_25','M_30','M_35','M_40','M_45','M_50','M_55','M_60','M_65','M_70','M_75','M_80'])
    .mean()
    .reduce(ee.Reducer.sum())
    .rename('popMale')
var popFemale = popASun  
    .select(['F_0','F_1','F_5','F_10','F_15','F_20','F_25','F_30','F_35','F_40','F_45','F_50','F_55','F_60','F_65','F_70','F_75','F_80'])
    .mean()
    .reduce(ee.Reducer.sum())
    .rename('popFemale')
```

# Output data