Visual Studio 2013 is proven for usage on development environment.

### 1. Download and build/install dependencies.
See https://github.com/reinterpretcat/utymap/wiki#build-from-sources

### 2. Make sure that Cmake can find dependencies.
You can register dependencies in your PATH variable or update main CMakeLists.txt, e.g.:

```
set(BOOST_ROOT c:/_libs/boost_1_59_0)
set(BOOST_LIBRARYDIR ${BOOST_ROOT}/stage/lib)

set(PROTOBUF_INCLUDE_DIR c:/_libs/protobuf-2.6.1/src)
set(PROTOBUF_LIBRARY c:/_libs/protobuf-2.6.1/vsprojects/x64/Debug/libprotobuf.lib)
set(PROTOBUF_PROTOC_EXECUTABLE c:/_libs/protobuf-2.6.1/vsprojects/x64/Debug/protoc.exe)

set(ZLIB_INCLUDE_DIR c:/_libs/zlib-1.2.8)
set(ZLIB_LIBRARY c:/_libs/zlib-1.2.8/build/Debug/zlibd.lib)

```

### 3. Create Visual Studio project by make:

``` shell
cd core
mkdir build
cd build
<path_to_cmake>\cmake.exe -G "Visual Studio 12 Win64" ..
```
### 4. Open created solution and build all projects.

### 5. Copy UtyMap.Shared.dll

This file is build artefact in build/shared directory and should be copied into unity/Assets/Plugins directory. Ensure that zlib.dll (or zlibd.dll) is also there or in your PATH variable.

### 6. Build UtyMap.Unity solution and copy output dll to Plugins folder.

### 7. Import Unity3d example project from demo folder.
Launch Unity Editor and open unity folder as existing project.
