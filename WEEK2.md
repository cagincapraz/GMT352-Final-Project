# Week 2 – System Design and Requirements Part II

**Course:** GMT352 – Geographical Information Systems  
**Project:** GIS-Based Urban Green Space Accessibility Analysis System in Ankara  
**Milestone:** 15 December 2026

## 1. Mini-world refinement

The proposed study area is Çankaya, Ankara. The exact study boundary will be defined using the real-world dataset during implementation. The system represents residential buildings, publicly accessible green spaces, park entrances and the pedestrian network. It estimates the shortest walking distance from each building to a reachable park entrance. A separate entrance entity is introduced in addition to the five entities proposed in Week 1 because a park may have multiple entrances.

A building and a park entrance are associated with suitable pedestrian network nodes through validated access connections. The network consists of walkable road segments joining nodes. For this prototype, eligible segments are assumed to be bidirectional. Connections must not cross known barriers or inaccessible areas. If an access connection cannot be established, the building or entrance is excluded from routing until validated. The result is stored with its analysis timestamp and data origin.

## 2. Functional Requirements – Part II

| ID | Requirement |
|---|---|
| FR09 | The system shall import and validate building, park, entrance and pedestrian network data. |
| FR10 | The system shall connect buildings and park entrances to suitable network nodes and store the access connection distances in metres. |
| FR11 | The system shall construct a walkable network using valid road segments and their lengths as routing costs. |
| FR12 | The system shall identify the nearest reachable public park entrance using shortest-path analysis. |
| FR13 | The system shall classify buildings as accessible (distance ≤ 400 m), limited access (distance > 400 m), or unknown/unreachable. |
| FR14 | The system shall store the selected entrance, total walking distance, status and analysis timestamp for each result. |
| FR15 | The system shall display building accessibility classes and public green spaces in QGIS. |
| FR16 | The system shall calculate the percentage of buildings within the 400 m threshold and report the number with unknown/unreachable results separately. |
| FR17 | The system shall support queries by building, park, accessibility class, analysis timestamp and data origin. |
| FR18 | The system shall allow authorised GIS specialists to update spatial data and repeat the analysis. |

## 3. Non-Functional Requirements – Part II

| ID | Requirement |
|---|---|
| NFR06 | Spatial geometries shall use a consistent projected CRS suitable for Ankara (proposed EPSG:32636); distances shall be stored in metres. |
| NFR07 | Primary keys, foreign keys, geometry validation and non-negative distance constraints shall maintain data integrity. |
| NFR08 | Real-world and synthetic data shall be labelled and analysed separately; cross-origin links shall be rejected. |
| NFR09 | Spatial and relevant foreign-key indexes shall be created to support spatial searches and routing queries. |
| NFR10 | Database editing shall be restricted to authorised roles; other users shall have read-only access to relevant outputs. |
| NFR11 | Data sources, assumptions, SQL scripts, analysis parameters and software versions shall be documented for reproducibility. |
| NFR12 | The system shall display data limitations, including missing entrances, disconnected routes and incomplete pedestrian mapping. |
| NFR13 | The system shall not collect personal identifiers or individual movement histories. |

## 4. Stakeholders and system actors

| Actor | System interaction |
|---|---|
| Citizen | Views public parks and building-level accessibility maps. |
| Municipality / urban planner | Identifies underserved areas and reviews summary indicators for planning. |
| GIS specialist | Imports and validates spatial data, builds the network, runs analysis and prepares maps. |
| System administrator | Manages permissions, database integrity and backups. |

These are proposed system roles; no municipal integration or public deployment is claimed.

## 5. Entity–Relationship Diagram (ERD)

![Entity Relationship Diagram](diagrams/01_ER_Diagram.png)

### Data dictionary

PK = primary key; FK = foreign key; geometry types are proposed PostGIS types. Every table also has `data_origin` (real or synthetic) and `source_ref` (data provenance).

| Entity | Main attributes | Purpose |
|---|---|---|
| Buildings | building_id (PK), node_id (nullable FK), geom (MultiPolygon), access_m (nullable) | Residential building footprints and their network connections. |
| Green_Spaces | park_id (PK), name, geom (MultiPolygon), public_access | Public green space polygons. |
| Network_Nodes | node_id (PK), geom (Point) | Pedestrian network nodes. |
| Road_Segments | road_id (PK), start_node_id (FK), end_node_id (FK), geom (LineString), length_m | Walkable network edges. |
| Park_Entrances | entrance_id (PK), park_id (FK), node_id (nullable FK), geom (Point), access_m (nullable), is_open | Access points belonging to green spaces. |
| Accessibility_Results | result_id (PK), building_id (FK), entrance_id (nullable FK), distance_m (nullable), status, analysed_at | Accessibility outputs; the park is obtained via its entrance. |

### Relationship and integrity rules

- A node may serve zero or more buildings and park entrances. Each building or entrance has at most one validated node connection.
- Each road segment has exactly one start node and one end node; a node may be the endpoint of multiple segments.
- Each park entrance belongs to exactly one park; a park may have zero or more mapped entrances.
- Each result belongs to exactly one building and may reference one selected entrance. A building or entrance may have multiple historical results.
- For each building and analysis timestamp, at most one result is stored. Accessible and limited-access results require an entrance and a non-negative distance; unknown/unreachable results have no selected entrance or distance. Geometry, origin and access connection validity must be checked before routing.

## 6. Class Diagram

![Class Diagram](diagrams/02_Class_Diagram.png)

The domain classes represent the database entities. AccessibilityService calculates and classifies shortest paths, SpatialRepository manages storage and retrieval, and MapView displays the results. Domain associations are specified in the ERD; this class diagram additionally illustrates the software dependencies.

## 7. Use Case Diagram

![Use Case Diagram](diagrams/03_Use_Case_Diagram.png)

The GIS specialist prepares and analyses the data. Citizens view maps; planners identify underserved buildings and inspect indicators. Administrators manage access and database maintenance. The routing use case includes shortest path calculation and result classification/storage.

## 8. Sequence Diagram

![Sequence Diagram](diagrams/04_Sequence_Diagram.png)

The GIS specialist requests an analysis. The service loads validated inputs from the spatial repository and calls the routing engine. The shortest reachable park entrance is selected, the result is classified and stored, and the map is refreshed. The same process is repeated for each selected building.

## 9. Proposed analysis logic

1. Import and validate input datasets and their provenance.
2. Construct the pedestrian network; attach buildings and park entrances using valid access connections.
3. Calculate the minimum total distance for each building across reachable entrances of public parks that are open to access:

   `total_distance_m = building_access_m + network_path_m + entrance_access_m`

4. Classify each building using the 400 m project threshold. If valid access or a reachable entrance is missing, classify it as unknown/unreachable instead of assuming a numeric distance.
5. Store and display the results. Calculate building accessibility coverage as `100 × accessible_buildings / all_analysed_buildings` (unknown/unreachable included in denominator; also reported separately). If there are no analysed buildings, report N/A. This is a building-based supporting measure, not the official SDG 11.7.1 indicator or a population-based accessibility measure.

## 10. Planned database implementation and validation (Week 3)

- PostgreSQL/PostGIS will store spatial and attribute data; pgRouting will be used for shortest-path analysis; QGIS will display the results.
- At least 200 synthetic records per table (at least 1,200 synthetic records across six tables) will be generated with valid relationships and a connected test network. Real-world OpenStreetMap data will be integrated separately, with attribution and documented limitations.
- Planned SQL queries: nearest park for a building; buildings within 400 m; buildings beyond 400 m; accessibility coverage by data origin and analysis timestamp; parks serving the most buildings. An additional query will list unknown/unreachable results.
- Planned validation cases: 400 m exactly is accessible; 401 m is limited access; missing or disconnected access is unknown/unreachable; origin mismatches and invalid foreign keys are rejected.

## 11. Milestone status

- [x] Requirements Part II specified
- [x] Entity–Relationship Diagram designed
- [x] Class Diagram designed
- [x] Use Case Diagram designed
- [x] Sequence Diagram designed
- [ ] Real-world dataset obtained and validated
- [ ] Database implemented and populated
- [ ] SQL queries executed and verified
- [ ] Final report completed

The design is a proposal for the Week 2 milestone; database execution, data acquisition and result validation are scheduled for Week 3.
