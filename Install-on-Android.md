This page describes how to create an Android build for armeabi-v7a architecture using Android Studio with NDK support. 

1. Install boost. You don't need to compile boost for target architecture as utymap uses header-only parts of boost (e.g. spirit, lexical_cast) If cmake cannot find boost, specify path explicitly in android/app/CMakeLists.txt:

```
set (BOOST_ROOT your_absolute_path_to_boost)
set (Boost_INCLUDE_DIR ${BOOST_ROOT}) 
```

2. Import project from utymap's android folder using Android Studio
3. Click Make Project button in IDE

4. Once library is built, copy it from android/app/build/intermediates/cmake/debug/obj/armeabi-v7a to Assets/Plugins/Android/libs/armeabi-v7a/. 
5. Compile UtyMap.Unity if needed using mono or .net framework

* **NOTE** Reconfigure unity specific settings if needed (Player Settings -> Configuration; Write Access = SDCard, Device Filter = ARMv7)
* **NOTE** Do not forget to remove unused files in StreamingAssets folder as they are embedded to apk.
* **NOTE** Import from Pbf is disabled by default as it requires compiling protobuf and zlib for armeabi-v7a which complicates setup.
* **NOTE** More details about android plugins for Unity can be found here: https://docs.unity3d.com/Manual/PluginsForAndroid.html