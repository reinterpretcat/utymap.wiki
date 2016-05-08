Visual Studio 2013 is proven for usage on development environment.

<h5>1. Download and build/install dependencies. </h5>
See dependencies list in README file.
<h5>2. Make sure that Cmake can find dependencies. </h5>
You can register dependencies in your PATH variable or update main CMakeLists.txt, e.g.:

```
set(BOOST_ROOT c:/_libs/boost_1_55_0)
set(BOOST_DIR ${BOOST_ROOT})
set(BOOST_LIBRARYDIR ${BOOST_ROOT}/stage/lib)
set(Boost_UNIT_TEST_FRAMEWORK_LIBRARY_DEBUG ${BOOST_LIBRARYDIR}/libboost_unit_test_framework-mgw46-mt-d-1_55.a)
set(Boost_USE_STATIC_LIBS TRUE)

set(PROTOBUF_ROOT  c:/_libs/protobuf-2.6.1)
set(PROTOBUF_INCLUDE_DIR $(PROTOBUF_ROOT)/src)
set(PROTOBUF_LIBRARY $(PROTOBUF_ROOT)/vsprojects/Debug/libprotobuf.lib)
set(PROTOBUF_PROTOC_EXECUTABLE $(PROTOBUF_ROOT)/vsprojects/Debug/protoc.exe)

set(ZLIB_INCLUDE_DIR c:/_libs/zlib-1.2.8)
set(ZLIB_LIBRARY $(ZLIB_INCLUDE_DIR)/zlibd.lib)
```

<h5>3. Create Visual Studio project by make:</h5>

``` shell
cd core
mkdir build
cd build
<path_to_cmake>\cmake.exe -G "Visual Studio 12 Win64" ..
```
<h5>4. Open created solution and build all projects.</h5>

<h5>5. Copy UtyMapLib.dll </h5>

This file is build artefact in build/shared directory and should be copied into unity/Assets/Plugins directory. Ensure that zlib.dll (or zlibd.dll) is also there or in your PATH variable.

<h5>6. Import Unity3d example project. </h5>
Launch Unity Editor and open unity folder as existing project.
