This version is considered as first public beta, mainly just show case which is working in Unity3d Editor and Android as target platforms.

[Milestone info](https://github.com/reinterpretcat/utymap/milestone/1)

[Release page](https://github.com/reinterpretcat/utymap/releases/tag/ver1.0)

### Features

1. Detailed zoom level (zoom = 16) using OpenStreetMap data:
    * Basics 3D buildings
    * Trees and Forests
    * Roads with offseting
    * Colored regions (parks, beaches, parking, etc)

2. Bird Eye zoom level (zoom = 14) using OpenStreetMap data:
   * Drive roads
   * Green zones
   * Water

2. Globe zoom level (zoom = 1) using NaturalEarth data:
    * Oceans
    * Rivers
    * Lakes
    * Countries

### Documentation
* No plans to create comprehensive documentation
* Public announcement in specific places (TBD: YCombinator, Unity/OSM forums) 

### Out of scope

* Non flat terrain with SRTM elevation. It is implemented, but there are couple of issues:
    * buildings processing should be adopted to prevent hanging or diving issues due to elevation changes
    * SRTM data not always accurate
    * Some SRTM data processing issues in specific regions (e.g. Moscow Red Square region)
This issues are planned to be fixed in next release (aprox. 2.0).
* Editor: adding/editing/removing elements. Simple editor which supports element adding is already implemented mainly for testing purpose. More features are planned for next version (approx. 2.x)
* Texturing. So far, core library does not know about uv mapping: it is done on Unity scripting side. Should be moved to core logic. Version: TBD
* Mesh modification. ASM project demonstrates that it is possible, but requires some efforts. Decided to postpone approx. to 3.0 version.