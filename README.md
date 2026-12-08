
# GIS-Based Urban Green Space Accessibility Analysis System in Ankara

**Course:** GMT352 – Geographical Information Systems  
**University:** Hacettepe University  
**Department:** Geomatics Engineering  
**Project Stage:** Week 1 – Problem Definition and Requirements

## 1. Project Overview

This project aims to develop a GIS-based system to evaluate the accessibility of urban green spaces in Ankara, Türkiye. The system will integrate spatial data, database management and network analysis to identify residential buildings with limited access to public parks.

## 2. Problem Definition

Urban green spaces are important for environmental sustainability, public health and quality of life. However, green spaces may not be equally accessible to all residents.

Traditional straight-line distance measurements may not represent actual walking distances because of road networks, buildings and physical barriers.

The proposed system will calculate walking distances between residential buildings and public green spaces using a pedestrian network.

## 3. United Nations Sustainable Development Goals

The project is related to Sustainable Development Goal 11: Sustainable Cities and Communities.

### Target 11.7

This target focuses on providing safe, inclusive and accessible green and public spaces.

### Indicator 11.7.1

This indicator concerns the proportion of urban built-up areas dedicated to public open spaces.

The proposed system will support this indicator by:

- Calculating walking distances to public parks.
- Identifying buildings within a 400-meter walking distance of public parks.
- Identifying areas with limited green space accessibility.
- Calculating the percentage of residential buildings with convenient park access.

Building-based accessibility will be used as a supporting measure rather than a complete official SDG indicator.

## 4. Mini-World Definition

The mini-world represents a selected urban area in Ankara containing residential buildings, public green spaces and pedestrian networks.

The system will include five main entities:

- Buildings
- Green Spaces
- Network Nodes
- Road Segments
- Accessibility Results

Spatial relationships between these entities will be used to calculate accessibility.

## 5. Stakeholders

| Stakeholder | Role |
|---|---|
| Citizens | Obtain information about accessible public parks. |
| Municipality | Identify areas requiring additional green spaces. |
| Urban Planners | Support sustainable urban development decisions. |
| GIS Specialists | Manage spatial data and perform accessibility analysis. |
| System Administrators | Maintain the database and ensure data quality. |

## 6. Legal and Ethical Aspects

- OpenStreetMap data will be used in accordance with the Open Database License (ODbL).
- Appropriate attribution will be provided.
- Personal information will not be collected.
- Data handling will respect the Turkish Personal Data Protection Law No. 6698.
- Artificial records will be clearly identified as synthetic data.
- Data limitations and uncertainties will be documented.
- Accessibility results will not be presented as a complete assessment of accessibility for people with disabilities.

## 7. Functional Requirements – Part I

- FR01: The system shall store residential building locations.
- FR02: The system shall store public green space geometries.
- FR03: The system shall store pedestrian network data.
- FR04: The system shall calculate network-based walking distances.
- FR05: The system shall identify the nearest accessible public park.
- FR06: The system shall identify buildings outside a 400-meter walking distance.
- FR07: The system shall display accessibility results on a map.
- FR08: The system shall support spatial database queries.

## 8. Non-Functional Requirements – Part I

- NFR01: The system shall provide a user-friendly GIS environment.
- NFR02: The database shall maintain spatial data integrity.
- NFR03: The system shall use a suitable projected coordinate reference system for distance calculations.
- NFR04: The analysis shall be reproducible.
- NFR05: The system shall distinguish real-world data from synthetic records.

## 9. Proposed Technologies

- QGIS
- PostgreSQL
- PostGIS
- pgRouting
- Python
- Draw.io
- GitHub
- OpenStreetMap

## 10. Project Schedule

| Date | Planned Tasks |
|---|---|
| 8 December 2026 | Repository, problem definition, SDG research, legal and ethical aspects, requirements I |
| 15 December 2026 | Requirements II, ER diagram and three additional design diagrams |
| 22 December 2026 | Database implementation and spatial queries |
| 27 December 2026 | Final report submission |

## 11. Preliminary Literature Review

The study *Access to urban parks: Comparing spatial accessibility measures using three GIS-based approaches* (2021) examines different methods of measuring park accessibility.

The proposed system will incorporate network-based walking distances and consider park access points rather than relying only on straight-line distances.

DOI: https://doi.org/10.1016/j.compenvurbsys.2021.101713

## 12. References

- [United Nations – Sustainable Development Goal 11](https://sdgs.un.org/goals/goal11)
- [UN – SDG Indicator Metadata](https://unstats.un.org/sdgs/metadata/?Target=11.7)
- [OpenStreetMap – Copyright and License](https://www.openstreetmap.org/copyright)
- [Turkish Personal Data Protection Law](https://www.kvkk.gov.tr/Icerik/6649/Personal-Data-Protection-Law)
- [Access to Urban Parks – Academic Research](https://doi.org/10.1016/j.compenvurbsys.2021.101713)

