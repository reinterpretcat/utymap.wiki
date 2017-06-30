### Data model
Elements (Node, Way, Area, Relation) are basic components of UtyMap's conceptual data model which is inspired by OpenStreetMap (see [osm docs](http://wiki.openstreetmap.org/wiki/Elements))
In general, data model consists of the following primitives:
* **Node** - point specified by latitude and longitude. Used to define some POI (Place Of Interest) on map.
* **Way** - open polyline specified by two or more points. Common usage is roads.
* **Area** - closed polygon specified by three or more points. Widely used for simple buildings, terrain regions (green zones, water, etc.)
* **Relation** - union of nodes, ways, areas or relations. Used for specifying complex shaped buildings, terrain regions, etc.

Each primitive has unique ID and set of tags. Tags define actual object represented by element data. 
Based on their location, all elements are grouped inside one or more **quadkey**. Each quadkey is defined by zoom (level of details), x, y (longitude and latitude). UtyMap uses [Bing Maps](https://msdn.microsoft.com/en-us/library/bb259689.aspx) quadkey schema.

### Data storage
UtyMap can load data from the following formats:
* osm pbf
* osm xml
* geojson
* shape

During loading, data is converted into internal format which supports simple geo spatial requests. There are two types of data storage:
* **in-memory** - stores all data in memory and all changes are discarded after application is unloaded. This type is useful for storing all changes applied to map data temporary (e.g. adding or removing new buildings).
* **persistent** - stores data on disc in UtyMap's own format. This type is used for importing large regions once as import operation may take a lot of time and consumes RAM. Hint: you can import region on one device and copy to another.

Version 2.1. adds mesh caching mechanism which stores generated terrain meshes on disk to avoid expensive calculations for unchanged data. It is enabled by default and can be disabled if needed.

### Data processing
[MapCss](http://wiki.openstreetmap.org/wiki/MapCSS/0.2) is used for specifying which elements should be rendered, when and how. Please note, UtyMap does not follow current OSM's MapCss format in all details. Instead, it adapts the format by introducing new declarations, e.g.:

* **builders** - comma separated list of builder names. Builder is essential concept in UtyMap implemented inside native library. In general, builder is responsible for building mesh using raw map data (see data model section). By default, UtyMap provides various builders which can build world on different zoom levels (e.g. street, "bird eye", globe). However, application is not limited by built-in builders, it is possible to use custom one.
* **color** - color represented by gradient string. 

When UtyMap processes element, it goes through all MapCss rules in the order they are defined (similar to CSS). So, definition order is important as the same declarations are overridden. Then, it looks for builder declaration and invokes corresponding builder. 

### Terrain mesh
One of the most interesting (and complex) builders is **TerraBuilder**. It is responsible for building terrain mesh and has concept of layers: group of elements which are processed together and do not overlap with others. For example, roads and water are two separate layers where roads are always clipped by water polygon. This is achieved by adding _sort-order_ key.
By default, all terrain objects like roads, parks, etc. are part of one terrain mesh. However, you can render each object as separate mesh if you specify **mesh-name** declaration. This might be useful if you want to interact with given region using specific logic (e.g. add collider for road mesh to simplify car AI logic). 

Terrain is always rendered as square and element's bounds will be clipped if they are outside quadkey bounding box. To avoid storing extra points, there is specific **clip** declaration available. If it specified, element geometry will be clipped during data import procedure.

By default, most of the scenes use flat elevation provider which always returns the same height for the all geocoordinates. Additionally, there are Grid and SRTM elevation providers available which can read elevation data from simple textual format and SRTM files.
 