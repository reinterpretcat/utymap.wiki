UtyMap is procedural generation library for building real city environment dynamically using various map data sources (so far  OpenStreetMap and Natural Earth). It includes:
* rendering of different models (e.g. buildings, roads, parks, rivers, POI, etc.) using map data for given location on the fly by terrain tiling approach and different zoom levels
* easy customization of rendered models using mapcss file
* support of custom 3D models instead of provided by map data
* support of texture atlases
* non-flat terrain using raw SRTM data, Mapzen server or your custom heightmaps
* modification of city environment (terrain craters, corrupt buildings, etc..)[**planned**]

The library can be used to build different 3D-games (like car simulations or GTA 2/3 ) or some map tools. Target platforms are planned as all popular mobile OS and VR devices supported by Unity3D.

## Documentation
Some information about implementation can be found on [Documentation page] (https://github.com/reinterpretcat/utymap/wiki/Docs).

## How to
Some answers to expected questions can be found on [How To page] (https://github.com/reinterpretcat/utymap/wiki/How-To).

## Install

### Install from release
Download source code and archive with binaries from [the latest release](https://github.com/reinterpretcat/utymap/releases), extract source code and copy content of Plugins.zip to _unity/demo/Assets/Plugins_.

### Build from sources
Core library has some dependencies. The following versions are used in development environment:
* <b>CMake 3.1 or higher.  </b> Some specific flags (CMAKE_CXX_STANDARD, POSITION_INDEPENDENT_CODE) are used. 
* <b>Boost 1.55 or higher. </b> Boost is used only for parsing mapcss, xml deserialization and unit testing.
* <b>Protobuf library and compiler 2.6.1 or other compatible. </b> Protobuf is used for parsing osm pbf files.
* <b>zlib 1.2.8 or other compatible. </b> Used for osm pbf files decompression.

UtyMap.Unity has <b>dependency</b> on Unity3D specific dlls which can lead to some compiler errors if you have different Unity3D version. In this case, replace _UnityEditor.dll_ and _UnityEngine.dll_ in /unity/library/packages with appropriate versions of these dlls.

OS specific instructions can be found here:
* [Linux](https://github.com/reinterpretcat/utymap/wiki/Install-on-Linux)
* [Windows](https://github.com/reinterpretcat/utymap/wiki/Install-on-Windows)
* [Android](https://github.com/reinterpretcat/utymap/wiki/Install-on-Android)
* [Mac] (https://github.com/reinterpretcat/utymap/wiki/Install-on-Mac)