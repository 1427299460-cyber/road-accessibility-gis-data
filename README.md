# GIS Data for Post-Earthquake Accessibility Analysis

This repository provides the pre-earthquake GIS layers of the study area used to assess the accessibility of hospitals and emergency shelters after an earthquake.

## Files

This repository contains six GeoPackage (`.gpkg`) files, which can be opened in QGIS, ArcGIS Pro, or Python (GeoPandas).

| File | Content | Geometry | Features | Coordinate system |
|---|---|---|---|---|
| `Buildings.gpkg` | Building footprints and heights | MultiPolygon | 41,710 | EPSG:32651 |
| `Roads_Baseline.gpkg` | Pre-earthquake road network | MultiLineString | 1,872 | EPSG:32651 |
| `Hospitals.gpkg` | Hospitals | Point | 19 | EPSG:32651 |
| `Shelters.gpkg` | Emergency shelters | Point | 138 | EPSG:32651 |
| `Substations.gpkg` | Electrical substations | Point | 19 | EPSG:4326 |
| `Fuel_Facilities.gpkg` | Gas stations and oil depots | Point | 30 | EPSG:4326 |

EPSG:32651 is WGS 84 / UTM zone 51N (metres). EPSG:4326 is WGS 84 longitude/latitude (degrees). Reproject the layers to a common coordinate system before any distance or overlay analysis.

## Fields

Every layer also contains `fid` (feature number) and `geom` (geometry).

### Buildings

| Field | Description | Unit |
|---|---|---|
| `building_id` | Building identifier | – |
| `length` | Building length | m |
| `width` | Building width | m |
| `height` | Building height | m |
| `main_road_dist` | Distance to the nearest main road, initial calculation | m |
| `main_road_dist_new` | Distance to the nearest main road, updated calculation | m |
| `main_road_dist_single` | Distance to the nearest main road, single-line road representation | m |
| `perimeter` | Footprint perimeter | m |
| `area` | Footprint area | m² |

### Roads_Baseline

| Field | Description | Unit |
|---|---|---|
| `road_id` | Road segment identifier | – |
| `length_m` | Segment length | m |
| `drive_time` | Driving time at 30 km/h | min |
| `walk_time` | Walking time at about 5 km/h (83 m/min) | min |
| `min_width`, `max_width`, `avg_width` | Minimum, maximum and average width from centreline processing | decimal degrees |
| `shape_leng` | Segment length before projection; use `length_m` instead | decimal degrees |
| `collapsed` | Flag from centreline processing. It does **not** indicate earthquake damage | – |

### Hospitals

| Field | Description | Unit |
|---|---|---|
| `hospital_id` | Hospital identifier (H1–H19) | – |
| `beds` | Number of beds | count |
| `medical_staff` | Number of medical staff | count |

### Shelters

| Field | Description | Unit |
|---|---|---|
| `shelter_id` | Shelter identifier (EM1–EM138) | – |
| `green_area` | Shelter area | m² |
| `site_type` | `Park` (23) or `Campus` (115) | – |

### Substations

| Field | Description | Unit |
|---|---|---|
| `substation_id` | Substation identifier (S1–S19) | – |
| `voltage` | Voltage level: 110kV (13), 220kV (5), 500kV (1) | – |
| `weight` | Weight by voltage level: 1 (110kV), 2 (220kV), 5 (500kV) | – |

### Fuel_Facilities

| Field | Description | Unit |
|---|---|---|
| `facility_id` | Facility identifier. G1–G28 are gas stations; G29 and G30 are oil depots | – |






