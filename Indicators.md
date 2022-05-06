# Introduction

The baseline indicators consists of a list of metrics computed for all UrbanShift cities in order to provide insights about selected themes:
- Land restoration
- GHG emissions
- Biodiversity

# Data workflow

# Intermediate tables

## land-cover-esa

| Field| Description| Type|
| ----- |  ----- |-----   |
| geo_level |  The aggregation level of the indicator (`municipality`,` metropolitan region`...)  | string |
| geo_id |  The unique identifier of the area of analysis. This identifier is used for joining with the shapefiles (`CRI-San_jose`...)  | string |
| geo_name |  The name of the area of analysis (`San_jose`...)   | string |
| land_class|  The land class as extracted from ESA land cover  data (`Trees`,`Shrubland`, `Grassland`...)  | string |
| area|  The area of land corresponding to the land class (unit: m²)  | float|
| percent|  Percent of land class area coparing to the total area (unit: %)  | float|
| year |  Percent of land class area coparing to the total area (unit: %)  | date |


# Indicators table

| Theme | Indicator name | Calculation metric | Datasets | Scripts |
| ----- |  ----- | ----- | -----  | ----- |
| Urban development | Urban Growth (SDG 11.3.1) |  Average rate of land development by admin district (km2/yr); Average rate of population growth by admin district (people/yr) | `Administrative boundaries` `Population` `Built-up Area` | |
| Urban development | Urban Growth  |   |  | |
| Urban development | Urban Growth and spatial risks |   |  | |
| Urban development | Impervious area | Impervious area of all area within built-up area of admin boundary (km2)  | `GHSL % built-up or high-res land cover` `Administrative boundaries` `Buildup area (converted to vector)` | |
