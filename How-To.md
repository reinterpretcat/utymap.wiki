### Build your app using Unity3D
The simplest way is to explore demo app. It consists of the following parts:
* platform depended native library (**UtyMap.Shared**). You need to compile it for each platform.
* unity specific managed library (**UtyMap.Unity**). You may need to rebuild it with different platform specific compilation symbols if you plan to use it outside UnityEditor.
* Some additional libraries used by UtyMap.Unity (UtyRx, UtyDepend). Just copy them to Plugin directory.
* Demo app which demonstrates the simplest use cases. 

Platform specific instruction can be found on "Install on .." pages.

### Build your app without Unity3D
Native library has no dependency on Unity3D. You can use it inside other game engine or app framework. 

###  Load map data for your region
UtyMap demo app supports dynamic map data loading and it is used by default if there is no map data. However, this mode is quite slow and is not recommended:
* it requires internet connection
* it loads data from OpenStreetMap server which is slow (Mapzen server is used only for city level)
* OSM server returns sometimes "truncated" geometry (non-completed relations)
Recommended approach is to download map data manually and import it into persistent storage in advance. 

### Change default colors
All colors are defined in MapCss files. You can easily tweak any color here by changing gradient string. The changes will be applied after application restart.

### Customize POI
By default, Place of Interest data is rendered as textured cube by demo app except tree. If you want to customize this, check poi builder in demo app. You may replace default implementation with more complex. In future, there are plans to start adding specific builders for specific poi (e.g. builder for cache machine, street lights, etc.). 

### Customize specific buildings
If you are not satisfied with OSM representation of some specific buildings or any other object, you can use your own 3D model instead or just remove object from scene. To achieve this, you should add specific rule in mapcss:

`element|z16[id=777] {`
`// your declarations`
`}`

where _id_ is osm id.

### Render non-flat terrain using elevation data
So far, this feature is not exposed explicitly because of the issue with buildings (see #20).

### I want to change zoom level dynamically from Globe to Ground level
This can be implemented as part of demo application, but it is out of scope so far due to complexity:
* Need to overcome float precision problem
* Need to implement good dynamic quadkey loading/uloading algorithm

### My app is crashing all the time at specific location
This can be an issue inside core library related to polygon geometry processing, mapcss rules problems or something else. In such case, you can report exact location in glitter chat.

###  Get support
You may ask me using [gitter chat] (https://gitter.im/reinterpretcat/utymap). 