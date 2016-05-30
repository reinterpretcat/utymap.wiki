## Version 1.0

This version is considered as first public version, mainly just show case and only for Unity3d Editor as target platform.

### Features

1. Detailed zoom level (zoom is 16) using OpenStreetMap data:

    * Basis 3D buildings
    * Trees and Forests
    * Roads with offseting
    * Colored regions (parks, beaches, parking, etc)

2. Globe zoom level (low level and more precise level) with NaturalEarth data:
    * Oceans
    * Rivers
    * Lakes
    * Countries

### Release type

Planned as free unity asset which includes platform specific dlls and demo scenes:
* UtyMapLib: native library
* UtyMapLib.Unity: Mono/.NET library
* Unity infrastructure scripts/resources
* Demo scenes in 3D:
    * with detailed zoom level for predefined regions (TBD)
    * textured globe with less details
    * textured glob with more details

### Documentation
* No plans to create comprehensive documentation. 
* Record couple of videos with usage demonstration
* Public announcement in specific places (TBD: YCombinator, Unity/OSM forums) 

### Out of scope

* Non flat terrain with SRTM elevation. It is implemented, but there are couple of issues:
    * buildings processing should be adopted to prevent hanging or diving issues due to elevation changes
    * SRTM data not always accurate
    * Some SRTM data processing issues in specific regions (e.g. Moscow Red Square region)
This issues are planned to be fixed in next release (aprox. 2.0).
* Editor: adding/editing/removing elements. Simple editor which supports element adding is already implemented mainly for testing purpose. More features are planned for next version (approx. 2.x)
* Texturing. So far, core library does not know about uv mapping: it is done on Unity scripting side. Should be moved to core logic. Version: TBD
* Mesh modification. ASM project demonstrates that it is possible, but requires some efforts. Decided to postpone approx. to 3.0 version .

### ETA
August, 2016

### Current progress

See [MVP_1.0](https://github.com/reinterpretcat/utymap/milestones/)