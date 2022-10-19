# Introduction

This project is focused on developing baseline indicators and related maps for several UrbanShift cities. Selected indicators are in four themes: 
1. [Biodiversity (BIO)](#BIO-Biodiversity)
2. [Land protection and restoration (LND)](#LND-Land-protection-and-restoration)
3. [Greenspace access (GRE)](#GRE-Greenspace-access)
4. [Climate mitigation (GHG)](#GHG-Climate-mitigation)

## Indicators status and notebooks

| Theme | Indicator core code | Indicator name | Related indicators | Status | Notebook |
| ----- | ----- | ----- |----- |----- | ----- |
| Biodiversity | BIO-1 | Natural Areas | SICB-1 | | [link to notebook](https://github.com/wri/cities-urbanshift/blob/main/baseline-indicators/biodiversity/notebooks/compute-indicator-SICB-1.ipynb)|
| Biodiversity | BIO-2 | Connectivity of ecological networks | SICB-2 | | [link to notebook]()|
| Biodiversity | BIO-3 | Biodiversity in built-up areas (birds) | SICB-3 | | [link to notebook]|
| Biodiversity | BIO-4 | Change in number of vascular plants | SICB-4 | | [link to notebook]|
| Biodiversity | BIO-5 | Change in number of birds | SICB-5 | | [link to notebook]|
| Biodiversity | BIO-6 | Change in number of arthropods | SICB-6 | | [link to notebook]|
| Land protection and restoration | LND-1 | Permeable areas | SICB-10 | | [link to notebook]|
| Land protection and restoration | LND-2 | Tree cover | SICB-11; SDG 15.1.1 | | [link to notebook]|
| Land protection and restoration | LND-3 | Trends (significant loss or gain) of vegetation and water cover | SDG 6.6.1 | | [link to notebook]|
| Land protection and restoration | LND-4 | Proportion of natural areas restored | SICB-7A | | [link to notebook]|
| Land protection and restoration | LND-5 | Number of habitat types restored | SICB-7B | | [link to notebook]|
| Land protection and restoration | LND-6 | Protected areas | SICB-8 | | [link to notebook]|
| Land protection and restoration | LND-7 | Protection of Key Biodiversity Areas |  | | [link to notebook]|
| Land protection and restoration | LND-8 | Built-up Key Biodiversity Areas |  | | [link to notebook]|
| Greenspace access | GRE-1 | Recreational Services: Area of recreational space per capita | SICB-12 | | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/compute-indicator-GRE-1-openspace-per-capita.ipynb)|
| Greenspace access | GRE-2 | Built-up area that is open space for public use | SDG 11.7.1; C4F-3.1 | | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/compute-indicator-GRE-2-builtup-openspace.ipynb)|
| Greenspace access | GRE-3 | Proximity to Parks: population with access to public open space within walking distance (400m) | SICB-13; C4F-3.2 | | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/compute-indicator-GRE-3-GRE-4-population-openspace-tree.ipynb)|
| Greenspace access | GRE-4 | Population with threshold level (10%+) of tree cover within walking distance (400m) | C4F-3.3 | | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/compute-indicator-GRE-3-GRE-4-population-openspace-tree.ipynb)|
| Climate mitigation | GHG-1 | Level and share of GHG emissions by pollutant and sector | SDG 13.2.2; C4F-5.1 | | [link to notebook]|
| Climate mitigation | GHG-2 | Average annual carbon flux from trees per hectare of city area | C4F-5.2 | | [link to notebook]|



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

### BIO-2: Connectivity of ecological networks
#### Definition 

#### Importance
In general, contiguous habitat benefits biodiversity better than habitat that is subdivided by roads, buildings, and other built infrastructure. Connectivity of habitat patches mitigates the effects of habitat fragmentation by allowing animals to access more habitat without having to cross inhospitable terrain. The fragmentation of natural areas affects different species differently. For example, a road might not be a barrier for birds but it can seriously fragment a population of arboreal primates. While consideration of dispersal ability and habitat requirements are important in the management of particular species, the Singapore Index adopts a generalist approach to quantifying connectivity based purely on patch geometry. 

#### Methods
The method involves a two-step process: calculating the effective mesh size, followed by coherence that will normalize for the size of the city.
Step 1: calculate the effective mesh size (EMS):
EMS = 1/ Atotal (A2G1+A2G1+A2G1+...+A2Gn)
Where:
Atotal is the total area of all natural areas
AG1 to AGn are the sizes of each group of connected patches of natural area that are distinct from each other
n is the total number of groups of connected patches of natural area.
AG1 to AGn may consist of areas that are the sum of two or more smaller patches which are connected. In general, patches are considered as connected if they are less than 100m apart. This equation was derived from [Deslauriers et al. (2018)](https://www.sciencedirect.com/science/article/pii/S1470160X17300912).

Step 2: calculate the coherence:
Coherence = EffectiveMeshSize / Atotal
We calculated this indicator using the [UMD GLAD Landsat Analysis Ready](https://www.frontiersin.org/articles/10.3389/frsen.2022.856903/abstract) land cover classification map. We included as natural area all land classified as trees, shrubland, grassland, herbaceous wetland, mangrove, or moss and lichen.

### BIO-3: Biodiversity in built-up areas (birds)
#### Definition 
#### Importance
Cities often include large amounts of built-up land and brownfield sites. These areas are not typically thought of as high-quality habitat, but they can support some species. This indicator reflects the ability of built-up areas to support biodiversity, using birds as an indicator group. Built-up areas include impermeable surfaces like buildings, roads, drainage channels, etc., and anthropogenic green spaces like roof gardens, roadside planting, golf courses, private gardens, cemeteries, lawns, urban parks, etc.

#### Methods
The indicator is calculated as: (Number of bird species observed in built-up areas)/(number of bird species observed in all areas of city). For built-up areas we used the [ESA WorldCover](https://developers.google.com/earth-engine/datasets/catalog/ESA_WorldCover_v100) land-use classification for built-up land. For bird species number, we used all research-grade observations of birds in the years 2016-2021 in the iNaturalist database (accessed through the [Global Biodiversity Information Facility](https://doi.org/10.15468/dl.h4azre)).

### BIO-4, BIO-5, BIO-6: Change in number of species (vascular plants, birds, arthropods)
#### Definition 
#### Importance
Direct measurement of biodiversity is important, but it would be impossible to assess directly the diversity and health of all wild populations in a city. We therefore provide diversity data on the three indicator taxa chosen by the Singapore Index as proxies for overall biodiversity: birds, arthropods, and vascular plants. 
* Birds (the Aves) are one of the most visible species groups in urban areas, and they are often considered as a key indicator of environmental quality. They are well studied by academics and amateur naturalists worldwide, they are sensitive to environmental and habitat changes, and they are comparatively easy to observe and count. The Singapore Index includes the change in the number of bird species over time.
* Arthropods (the Arthropoda) include insects, spiders, crustaceans, and other animals with exoskeletons and jointed limbs. They are important actors in terrestrial ecosystems, driving critical processes such as pollination, food-web relations, and nutrient cycling.
* Vascular plants (the Tracheophyta) are plants with vascular tissues, which conduct water, minerals, and the products of photosynthesis throughout the plant. In contrast to nonvascular plants (for example, the mosses), vascular plants can grow tall and in locations with little moisture on the surface of the soil. Vascular plants include more than 90% of the earth’s vegetation.

The Singapore Index recommends reporting the number of native species in each of these groups in regular time intervals. A local data-collection process would typically involve partnering with a local research institution to carry out a species survey. This survey would be repeated every few years; the indicator is the change in time from a baseline level to the current year. Here we provide baseline species counts estimated from crowdsourced species-occurrence datasets, but this method has several important limitations.

Biologists often interpret species-survey data by examining the number of species found as a function of effort, plotted as a species-accumulation curves (SAC). The SAC plots the cumulative number of species recorded as a function of sampling effort (i.e. number of individuals collected or cumulative number of samples). At the start of a species survey, the total number of species found typically grows quickly with every unit of effort. After some time, however, effort expended yields more and more species that have already been found earlier in the survey—and the total number of species grows more slowly per unit of effort. A plot of species number vs effort will come to a plateau, and this saturation level is a common estimator for the number of species in an area, as shown in the figure below ([source](https://terrestrialecosystems.com/species-accumulation-curves/)).

[ADD FIGURE] 

#### Methods
We estimated species richness by estimating the saturation level of species-saturation curves using individual crowdsourced observations as our effort unit. The estimated counts are the mean saturation levels of 100 species-saturation curves, each generated by randomizing the order of all research-grade iNaturalist observations of the [Aves](https://doi.org/10.15468/dl.h4azre), [Tracheophyta](https://doi.org/10.15468/dl.6wanks) and [Arthropoda](https://doi.org/10.15468/dl.dwv9ap) taxa in the years 2016-2021. Only species’ observations with enough data to generate species-saturation curves are considered for estimating species’ richness.

We use the SAC curve-fitting approach because it is impossible to conduct an exhaustive survey of all species present even in the indicator taxa. However, our reliance on crowdsourced species observations introduces serious limitations, mostly stemming from an inherent bias toward observations in heavily populated or frequently visited locations.

Note also that the Singapore Index Indicators 4-6 require calculation of changes in species number. Our species-number estimates are based on the most recent five full years of observation data, and data from more than five years ago are sparser. We therefore can only provide baseline species numbers. Calculation of these indicator scores will require revisiting species-number estimation in several years’ time.

## LND: Land protection and restoration
### LND-1: Permeable areas
### LND-2: Tree cover
### LND-3: Trends of vegetation and water cover
### LND-4: Proportion of natural areas restored
### LND-5: Number of habitat types restored
### LND-6: Protected areas
### LND-7: Protection of Key Biodiversity Areas
### LND-8: Built-up Key Biodiversity Areas

## GRE: Greenspace access
### GRE-1: Area of recreational space per capita
### GRE-2: Built-up area that is open space for public use
### GRE-3: Population with access to public open space within walking distance
### GRE-4: Population with tree cover within walking distance

## GHG: Climate mitigation
### GHG-1: GHG emissions by pollutant and sector
### GHG-2: Carbon flux from trees


