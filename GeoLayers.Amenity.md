# Introduction

Amenity data represents physical features on the ground with their corresponding geographic attributes. These data are useful for assessing for example sectors exposure to natural hazards.

# OpenStreetMap features

OpenStreetMap (OSM) provides a free access to the different geographical features mapped by OSM contributors. The physical features are represented using tags attached to its basic data structures: 
- nodes: defining points in space
- ways: defining linear features and area boundaries
- relations: which are sometimes used to explain how other elements work together

For more details about OSM data structure, please refer to the [OSM Elements page](https://wiki.openstreetmap.org/wiki/Elements).

OpenStreetMap's [free tagging system](https://wiki.openstreetmap.org/wiki/Tags) allows the map to include an unlimited number of attributes describing each feature. These tags are represented in *key: value* structure. The *key*, is used to describe a topic, category, or type of feature (e.g., highway or name). The *value* provides detail for the key-specified feature. For example, school features can be tagged with `key = amenity and value = school`. 

## Features categories

| key | values | description page |
|---- | ---- | ---- |
| aerialway | `cable_car`, `gondola` , `station`... | [aerialway  tags](https://wiki.openstreetmap.org/wiki/Aerialway) |
| aeroway| `aerodrome`, `gate` , `terminal`... | [aeroway tags](https://wiki.openstreetmap.org/wiki/Key%3Aaeroway) |
| amenity | `bar`, `cafe` , `fast_food`, `restaurant`, `college`, `school`, `university`, `bus_station`, `parking`, `bank`, `hospital`, `cinema`... | [amenity tags](https://wiki.openstreetmap.org/wiki/Key:amenity) |
| barrier| `city_wall`, `wall`, `border_control`.... | [barrier tags](https://wiki.openstreetmap.org/wiki/Key%3Abarrier) |
| boundary| `administrative`, `hazard`, `national_park` .. | [boundary tags](https://wiki.openstreetmap.org/wiki/Key:boundary) |
| building | `apartments`, `hotel`, `residential`, `commercial`, `retail`, `church`, `hospital`, `train_station` .. | [building tags](https://wiki.openstreetmap.org/wiki/Key:building) |

