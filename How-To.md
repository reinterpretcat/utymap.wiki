### Build your app using Unity3D
The simplest way is to explore demo app. It consists of three parts:
* platform depended native library (UtyMap.Core). You need to compile it for each platform.
* unity specific managed library (UtyMap.Unity). You may need to rebuild it with different platform specific compilation symbols if you plan to use it outside UnityEditor.
* Demo app scripts which demonstrates the simplest use cases. 

### Build your app without Unity3D
Native library has no dependency on Unity3D. You can use it inside other game engine or app framework. 

###  Load map data for your region
UtyMap demo app supports dynamic map data loading and it is used by default if there is no map data. However, this mode is not recommended:
* it requires internet connection
* it loads data from OpenStreetMap server which is slow
* OSM server returns sometimes "truncated" geometry (non-completed relations)
Recommended approach is to download map data manually and import it in advance into one of two data storage types. 

### Change default colors
All colors are defined in MapCss files. You can easily tweak any color here by changing gradient string. The changes will be applied after application restart.

### Customize POI
By default, Place of Interest data is rendered as textured cube by demo app. If you want to customize this, check poi builder in demo app. You may replace default implementation with more complex. In future, there are plans to start adding specific builders for specific poi (e.g. builder for cache machine, street lights, etc.) 

### Render non-flat terrain using elevation data
This is undocumented feature so far.

### I want to change zoom level dynamically from Globe to Ground level
This can be implemented as part of demo application, but it is out of scope so far.

### My app is crashing all the time at specific location
This can be an issue inside core library. In such case, you can report exact location in glitter chat.

###  Get support
You may ask me using [gitter chat] (https://gitter.im/reinterpretcat/utymap). 