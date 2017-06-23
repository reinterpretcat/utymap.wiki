## Build instructions

utymap is proven to work on the following platforms:
* **Windows**
* **Linux**
* **Mac**
* **Android**

There are two options for building utymap for Unity.

### Build using release artifacts
Download source code and platform specific archive with binaries from [the latest release](https://github.com/reinterpretcat/utymap/releases) and copy content of Plugins.zip to _unity/demo/Assets/Plugins_. Then just import Unity project from _unity/demo_ folder.

### Build from sources
Core library is written on C++11 and has some dependencies. The following versions are used in development environment:
* **CMake 3.1 or higher.** Some specific flags (CMAKE_CXX_STANDARD, POSITION_INDEPENDENT_CODE) are used.
* **Boost 1.55 or higher.** If you're not considering of running unit tests, then you don't need to build it as utymap uses boost's header only libraries (spirit, lexical_cast, property tree, etc.).
* ***[Optional]*** **Protobuf library and compiler 2.6.1 or other compatible.** Protobuf is used for parsing osm pbf files. Has to be compiled for target platform.
* ***[Optional]*** **zlib 1.2.8 or other compatible.** Used for osm pbf files decompression. Has to be compiled for target platform.

**NOTE** Protobuf and zlib are required for importing map data from osm pbf format. If you don't need this feature, you can skip these dependencies by switching corresponding feature off in _core/CMakeLists.txt_

UtyMap.Unity is written on  C# and has <b>dependency</b> on Unity3D specific dlls which can lead to some compiler errors if you have different Unity3D version. In this case, replace _UnityEditor.dll_ and _UnityEngine.dll_ in /unity/library/packages with appropriate versions of these dlls from your distribution.

OS specific instructions can be found here:
* [Linux](Build-on-Linux.md)
* [Windows](Build-on-Windows.md)
* [Android](Build-on-Android.md)
* [Mac](Build-on-Mac.md)
