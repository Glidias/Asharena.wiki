[Depeciated]

How long does it take to generate high-res/high-detailed terrain heights/normals (excluding perhaps other stuffs/details..) asynchronously? (or downloading through a not-so-fast internet connection...) while exploring the gameworld?

* 128x128 tiles - 1.5 seconds :: 250 meters across (3 levels of LOD per page)   	 (Acceptable load threshold)
* 256x256 tiles  - 4 seconds  :: 500 meters across   (4 levels of LOD per page) ( Slighly heavier acceptable load threshold)
* 512x512 tiles  - 12 seconds::  1 km across :: 1km2   (5 levels of LOD per page)   	 (Heavier than acceptable load threshold)
* 1024x1024 tiles - 44 seconds :: 2 km across :: 4km2 					(Unacceptable loadtime threshold)


## Method #1: LOD Tree hierachical resolution grids

Varying resolution LOD Tree: 4 TerrainLODs, resample to 128x128 acceptable load threshold packets and write into 4 TerrainLODs at 4 varying resolutions.

No problem across any set of visibility distances. Draw calls controlled and deteremined by Minimum/Maximum LOD tree constraint which keeps things consistent (not dependant on the number of islands around..). Only need to resample across different sample query sizes only to procedurally generate a unique image over a particular sampled area, since that area can consist of multiple island portions at the current area. 

Here's how the hierarchical resolution grid looks like: http://wonderfl.net/c/k9HO


## Method #2: Single-paged islands (if small enough) or regular grid QuadTreePages for an island.

1 TerrainLOD per island (Any island above acceptable load-time threshold is split by acceptable threshold grid size into multiple QuadTreePages arranged in regular grid format.) Draw calls determined by the number of islands around, and their sizes.

**The PROBLEM:**
Across realistic  >=4km visible distance:

Acceptable load threshold per page 
* 128x128 sized page - 1.5 seconds - Min 256 draw calls (Unaccceptable number of draw calls)  
* 256x256 sized page - 4 seconds - Min 64 draw calls (Not too optimal since number of draw calls will go beyond this.)
* 512x512 sized page - 12 seconds - Min 16 draw calls (Acceptable number of draw calls to start with and increase from) 

Across 2km visible distance (or much lower detailed terrain meshes across 4km visible distances):
Everything drops down/up by 1 level favorably. 64 draw calls. (Kinda too much draw calls here. Not optimal.)

Across 1 km visible distance. (or much lower detailed meshes across 2km visible disance)
Everything downs down/up by 2 levels favorably  16 draw calls. (Acceptable number of draw calls and load time!)

**Conclusion:** Regular grid/regular sample resolutions only works well for terrain in a foggy environment whose visibility distances lies somewhere between 1km to 2km (terrain detail scaled accordingly). In such cases, is terrain LOD really that necessary? Not very necessary if your video card can easily push this amount of polies at full detail (ie. 1-3 million polygons). 

An example of such a regular grid system can be found here: http://www.zephyrosanemos.com/ . The visibility distance can be adjusted to around 1.5 to 2 kilometers (based on the overhead view, assuming 512 tile pixel units is 1 kilometer). This tries to keep the visiblity settings somewhere between 1km to 2km for fairly acceptable performance. If it was possible to drop visiblity down to 1km, i'm sure the performance would be much more acceptable. On a slower internet connection, it takes like around 12 seconds to download each 512x512 terrain asset. So, not ideal as well. 

Thus, for any visibility distance between 1-2 kilometers, the grid loading approach should be considered. For 1km visibility distance, ALWAYS use the grid loading approach, and consider not even using terrain LOD at all.