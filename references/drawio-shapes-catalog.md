# Draw.io Shapes Catalog

## Scope
This file is a practical reference for native draw.io / diagrams.net categories, libraries, and diagram families.
It is based on the editor taxonomy and repository-discoverable native library structure.
It is not a complete dump of every individual stencil or shape.

## Primary source policy
- Native repository sources are the primary reference for built-in libraries.
- `resources/dia.txt` is the main taxonomy source for category and label names.
- `drawio-libs` is only a supplemental source for public custom libraries.

## Native categories
- Basic
- Business Processes
- Charts
- Engineering
- Flowcharts
- Material Design
- Mindmaps
- Mockups
- Network Diagrams
- Other
- Software Design
- Venn Diagrams
- Wireframes

## Named libraries and notations
- ArchiMate 2.1
- AWS
- AWS 3D
- Azure
- BPMN
- Cisco
- Electrical
- Entity Relation
- Floorplans
- GCP
- Isometric
- Lean Mapping
- Maps
- Misc
- Network
- Proc. Eng.
- Rack
- Signs
- Software
- Tables
- UML
- SysML

## Diagram families
- Class Diagram
- Entity Relationship Diagram
- Flowchart
- Mindmap
- Org Chart
- Requirement Diagram
- Sequence Diagram
- State Diagram
- Swimlane Diagram

## Generic shapes explicitly represented in taxonomy
- Arc
- Arrow
- Block
- Circle
- Container
- Diamond
- Diamond (thin)
- Divider
- Ellipse
- Image
- Line
- Note
- Open Arrow
- Oval
- Rectangle
- Rhombus
- Simple Arrow
- Table
- Text

## Practical mapping

### Software architecture
Prefer:
- C4
- UML
- SysML
- Software
Fallback:
- Basic
- Flowcharts

### Cloud architecture
Prefer:
- AWS
- AWS 3D
- Azure
- GCP
Fallback:
- Network
- Software

### Process modeling
Prefer:
- BPMN
- Flowcharts
- Swimlane Diagram
Fallback:
- Basic

### Data modeling
Prefer:
- Entity Relation
- UML
Fallback:
- Tables

### Network diagrams
Prefer:
- Cisco
- Network
- Rack
Fallback:
- Basic

### UI and product flows
Prefer:
- Wireframes
- Mockups
- Material Design
Fallback:
- Basic

### Business visuals
Prefer:
- Charts
- Org Chart
- Venn Diagrams
- Lean Mapping
Fallback:
- Basic

## Important limits
- Some native libraries, such as C4, are available in draw.io but are not fully represented in public custom-library indexes.
- A complete inventory of all native shapes requires parsing native repository sources such as `Sidebar-*.js` and stencil references.
- When an exact verified shape name is unavailable, recommend the best matching native library first and clearly state that the exact item needs repository-level verification.
