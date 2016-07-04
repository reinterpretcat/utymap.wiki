## Home
Utymap is a library for building real city environment in 2D/3D dynamically using various map data sources, e.g. OpenStreetMap, Natural Earth.

## Documentation
Some information about implementation can be found on [Documentation page] (https://github.com/reinterpretcat/utymap/wiki/Docs).

## How to
Some answers to expected questions can be found on [How To page] (https://github.com/reinterpretcat/utymap/wiki/How-To).

## Install
Core library has some dependencies. The following versions are used in development environment:
* <b>CMake 3.1 or higher.  </b> Some specific flags (CMAKE_CXX_STANDARD, POSITION_INDEPENDENT_CODE) are used. 
* <b>Boost 1.55 or higher. </b> Boost is used only for parsing mapcss, xml deserialization and unit testing.
* <b>Protobuf library and compiler 2.6.1 or other compatible. </b> Protobuf is used for parsing osm pbf files.
* <b>zlib 1.2.8 or other compatible. </b> Used for osm pbf files decompression.

OS specific instructions can be found here:
* [Linux](https://github.com/reinterpretcat/utymap/wiki/Install-on-Linux)
* [Windows](https://github.com/reinterpretcat/utymap/wiki/Install-on-windows)

## Milestones
* [MVP] (https://github.com/reinterpretcat/utymap/wiki/MVP)