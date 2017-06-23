This page describes how to create an Android build for armeabi-v7a architecture using Android Studio with NDK support. 

1. Install boost. You don't need to compile boost for target architecture as utymap uses header-only libs (e.g. spirit, lexical_cast) If cmake cannot find boost, specify path explicitly in _android/app/CMakeLists.txt_:

```
set (BOOST_ROOT your_absolute_path_to_boost)
set (Boost_INCLUDE_DIR ${BOOST_ROOT}) 
```

2. Import project from utymap's android folder using Android Studio
3. Click Make Project button in IDE

![as_make](https://user-images.githubusercontent.com/1611077/27253076-2e7477fa-536d-11e7-9947-ec921d93ccf1.PNG)

4. Once library is built, copy it from _android/app/build/intermediates/cmake/debug/obj/armeabi-v7a_ to _Assets/Plugins/Android/libs/armeabi-v7a_. 
5. Compile UtyMap.Unity if needed using mono or .net framework and copy output library to _Assets/Plugins_
6. Import Unity3d project from demo _folder_ using Unity Editor. 
7. Replace TouchScript plugin with the version built for Android platform (you can use dll from the latest release)


* **NOTE** Reconfigure unity specific settings if needed (Player Settings -> Configuration; Write Access = SDCard, Device Filter = ARMv7)
* **NOTE** Do not forget to remove unused files in _StreamingAssets_ folder as they are embedded to apk.
* **NOTE** Import from OSM Pbf format is disabled by default as it requires compiling protobuf and zlib for armeabi-v7a. This overcomplicates setup for most users
* **NOTE** More details about android plugins for Unity can be found here: https://docs.unity3d.com/Manual/PluginsForAndroid.html