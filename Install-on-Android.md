This page roughly describes one of the possible ways to create an Android build for armeabi-v7a architecture using demo scenes. 
* Optional: if you're struggling with compiling protobuf/zlib for armeabi-v7a, you can try to comment out functionality which requires these dependencies: osm pbf import. 
**TODO add patch here**
* Install Android NDK and Android Studio 2.2+ which has gradle plugin with NDK support   
* Create new Android Studio project which has "Include C++ support" options set.    
* Ensure that build.gradle has:    
```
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
* **TODO**: describe unity specific settings (e.g. external storage permissions, DemoPathResolver)
* **TODO**: describe where to put mapdata/mapcss data (sdcard instead of Assets/Resources)