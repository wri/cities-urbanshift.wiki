# Introduction

This project is focused on developing baseline indicators and related maps for several UrbanShift cities. Selected indicators are in four themes: 
1. [Biodiversity (BIO)](#BIO-1-Natural-Areas)
2. [Land protection and restoration (LND)]()
3. [Greenspace access (GRE)]()
4. [Climate mitigation(GHG)]()

## Indicators status and notebooks

| Theme | Indicator core code | Indicator name | Related indicators | Status | Notebook |
| ----- | ----- | ----- |----- |----- | ----- |
| Biodiversity | BIO-1 | Natural Areas |  | | [link to notebook](https://github.com/wri/cities-urbanshift/blob/main/baseline-indicators/biodiversity/notebooks/compute-indicator-SICB-1.ipynb)|

# Indicator definition, importance and methods 

## BIO: Biodiversity

### BIO-1: Natural Areas

#### Definition 
This indicator is computed as the average percent of natural areas within the administrative boundaries of the city.

#### Data sources

- [ESA WorldCover](https://developers.google.com/earth-engine/datasets/catalog/ESA_WorldCover_v100)

#### Importance
Natural areas support biodiversity by providing habitat. They also provide human beings with ecosystem services. The portion of the total city area that is close to a natural state thus provides information both about a city’s biodiversity and about the benefits provided by biodiversity.
#### Methods
Natural ecosystems are defined as all areas that are natural and not highly disturbed or completely human-altered landscapes. Examples of natural ecosystems include forests, mangroves, freshwater swamps, natural grasslands, streams, lakes, etc. Parks, golf courses, cropland, and roadside plantings are not considered natural. This indicator is calculated as the percent of natural area within the city boundary: (Total area of natural, restored and naturalized areas) ÷ (Area of city) × 100%. We calculated this indicator using the ESA WorldCover 10 m 2020 V100 land-classification map. We included as natural area all land classified as trees, shrubland, grassland, herbaceous wetland, mangrove, or moss and lichen.


## LND: Land protection and restoration
## GRE: Greenspace access

## GHG: Climate mitigation
