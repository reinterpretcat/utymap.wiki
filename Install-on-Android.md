This page roughly describes one of the possible ways to create an Android build for armeabi-v7a architecture. 
* Optional: if you're struggling with compiling protobuf/zlib for armeabi-v7a, you can try to comment out or remove functionality which requires these dependencies: osm pbf import: 
```` Diff
diff --git a/core/CMakeLists.txt b/core/CMakeLists.txt
index 3aed592..0a45455 100644
--- a/core/CMakeLists.txt
+++ b/core/CMakeLists.txt
@@ -16,14 +16,5 @@ IF (Boost_FOUND)
     add_definitions("-DHAS_BOOST")
 ENDIF()
 
-#initialize protobuf package
-find_package(Protobuf REQUIRED)
-include_directories(${PROTOBUF_INCLUDE_DIR})
-
-#initialize zlib
-find_package(ZLIB REQUIRED)
-include_directories(${ZLIB_INCLUDE_DIR})
-
 add_subdirectory(src)
-add_subdirectory(test)
 add_subdirectory(shared)
diff --git a/core/src/CMakeLists.txt b/core/src/CMakeLists.txt
index 9679436..b53f8c2 100644
--- a/core/src/CMakeLists.txt
+++ b/core/src/CMakeLists.txt
@@ -1,11 +1,6 @@
 set(LIBRARY_NAME UtyMap)
 
-PROTOBUF_GENERATE_CPP(PROTO_SRCS PROTO_HDRS
-    ${MAIN_SOURCE}/formats/osm/pbf/fileformat.proto
-    ${MAIN_SOURCE}/formats/osm/pbf/osmformat.proto)
-
 set(HEADER_FILES
-        ${PROTO_HDRS}
         ${LIB_SOURCE}/clipper/clipper.hpp
         ${LIB_SOURCE}/hashing/MurmurHash3.h
         ${LIB_SOURCE}/triangle/triangle.h
@@ -51,7 +46,6 @@ set(HEADER_FILES
         formats/osm/OsmDataContext.hpp
         formats/osm/OsmDataVisitor.hpp
         formats/osm/RelationProcessor.hpp
-        formats/osm/pbf/OsmPbfParser.hpp
         formats/osm/xml/OsmXmlParser.hpp
         formats/shape/ShapeParser.hpp
         formats/shape/ShapeDataVisitor.hpp
@@ -88,7 +82,6 @@ set(HEADER_FILES
 
 add_library(${LIBRARY_NAME}
         ${HEADER_FILES}
-        ${PROTO_SRCS}
         ${LIB_SOURCE}/clipper/clipper.cpp
         ${LIB_SOURCE}/hashing/MurmurHash3.cpp
         ${LIB_SOURCE}/triangle/triangle.c
@@ -122,6 +115,6 @@ add_library(${LIBRARY_NAME}
 set_target_properties(${LIBRARY_NAME} PROPERTIES POSITION_INDEPENDENT_CODE ON)
 set_target_properties(${LIBRARY_NAME} PROPERTIES LINKER_LANGUAGE CXX)
 
-target_link_libraries(${LIBRARY_NAME} ${PROTOBUF_LIBRARY} ${ZLIB_LIBRARY})
+target_link_libraries(${LIBRARY_NAME})
 
 include_directories(${MAIN_SOURCE} ${LIB_SOURCE} ${CMAKE_CURRENT_BINARY_DIR})
diff --git a/core/src/index/GeoStore.cpp b/core/src/index/GeoStore.cpp
index e0a3409..d7f1b3f 100644
--- a/core/src/index/GeoStore.cpp
+++ b/core/src/index/GeoStore.cpp
@@ -3,7 +3,6 @@
 #include "formats/shape/ShapeDataVisitor.hpp"
 #include "formats/shape/ShapeParser.hpp"
 #include "formats/osm/xml/OsmXmlParser.hpp"
-#include "formats/osm/pbf/OsmPbfParser.hpp"
 #include "formats/osm/OsmDataVisitor.hpp"
 #include "index/GeoStore.hpp"
 #include "index/InMemoryElementStore.hpp"
@@ -120,14 +119,6 @@ public:
                 visitor.complete();
                 break;
             }
-            case FormatType::Pbf: {
-                OsmPbfParser<OsmDataVisitor> parser;
-                std::ifstream pbfFile(path, std::ios::in | std::ios::binary);
-                OsmDataVisitor visitor(stringTable_, functor);
-                parser.parse(pbfFile, visitor);
-                visitor.complete();
-                break;
-            }
             default:
                 throw std::domain_error("Not implemented.");
         }
@@ -178,8 +169,6 @@ GeoStore::GeoStore(StringTable& stringTable) : pimpl_(new GeoStore::GeoStoreImpl
 
 GeoStore::~GeoStore()
 {
-    // according to docs, should be called only once on app end.
-    google::protobuf::ShutdownProtobufLibrary();
 }
 
 void utymap::index::GeoStore::registerStore(const std::string& storeKey, const std::shared_ptr<ElementStore>& store)                   
```
* You don't need to compile boost, if you applied patch above: the rest of functionality uses header-only parts of boost (e.g. spirit, lexical_cast)
* Install Android NDK and Android Studio 2.2+ which has gradle plugin with NDK support   
* Create new Android Studio project which has "Include C++ support" options set.    
* Ensure that build.gradle has:    
````
android { 
     //... 
     defaultConfig { 
         //... 
         externalNativeBuild { 
              cmake { 
                 cppFlags "-std=c++11 -fexceptions -frtti -Wl -s" 
             }   
         }
         ndk { 
             abiFilters "armeabi-v7a" 
         }
     }
     //... 
} 
```
* Specify path to root CMakeLists.txt in build.gradle
* Once library is built, put it into Assets/Plugins/Android/libs/armeabi-v7a/. More details can be found here: https://docs.unity3d.com/Manual/PluginsForAndroid.html
* Compile UtyMap.Unity with UNITY_ANDROID symbols
* **TODO**: investigate whether UtyRx and UtyDepend should be compiled with UNITY_ANDROID
* **TODO**: describe unity specific settings (Player Settings -> Configuration; Write Access = SDCard, Device Filter = ARMv7, DemoPathResolver)
* **TODO**: describe where to put mapdata/mapcss data (sdcard instead of Assets/Resources)
* **NOTE** Do not forget to remove unused files in StreamingAssets folder as they are embedded to apk.