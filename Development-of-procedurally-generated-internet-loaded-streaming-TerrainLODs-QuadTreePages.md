How long does it take to generate high-res/high-detailed terrain heights/normals (excluding perhaps other stuffs/details..) asynchronously? (or downloading through a not-so-fast internet connection...) while exploring the gameworld?

1.5 seconds -128 tiles:: 250 meters (3 levels of LOD per page)   	 (Acceptable load threshold)
4 seconds -  256 tiles   :: 500 meters  (4 levels of LOD per page) ( Slighly heavier acceptable load threshold)
12 seconds - 512 tiles  :: 1km2   (5 levels of LOD per page)   	 (Heavier than acceptable load threshold)
44 seconds - 1024 tiles :: 4km2 					 (Unacceptable loadtime threshold)


Method #1: LOD Tree hierachical resolution grids
_______________
Varying resolution LOD Tree: 4 TerrainLODs, resample to 128x128 acceptable load threshold packets and write into 4 TerrainLODs at 4 varying resolutions.

No problem across any set of visibility distances. Draw calls controlled and deteremined by Minimum/Maximum LOD tree constraint which keeps things consistent (not dependant on the number of islands around..). Only need to resample across different sample query sizes only to procedurally generate a unique image over a particular sampled area, since that area can consist of multiple island portions at the current area. 

Here's how the hierarchical resolution grid looks like: http://wonderfl.net/c/k9HO


Method #2: Single islands or regular grid
__________________________________________
1 TerrainLOD per island (Any island above acceptable load-time threshold is split by acceptable threshold grid size into multiple QuadTreePages arranged in regular grid format.) Draw calls determined by the number of islands around, and their sizes...thus more unpredicatable number of draw calls. However, it is often easier to implement.

The PROBLEM:
Across 4km visbile distance:
Acceptable load threshold per page 
1.5 seconds - Min 256 draw calls (Unaccceptable number of draw calls)  128x128 sized page
4 seconds - Min 64 draw calls (Kinda too much draw calls here. Not optimal.) 256x256 sized page
12 seconds - 16 (Acceptable number of draw calls)  512x512 sized page

Actually, 256 draw calls is still quite acceptable if you're not considering other aspects of the application (ie. just rendering the terrain alone). But again, keeping everything as optimized as possible may still be needed.

Across 2km visible distance (or much lower detailed terrain meshes across 4km visible distances):
Everything drops down/up by 1 level favorably. 64 draw calls. (Kinda too much draw calls here. Not optimal.)

Across 1 km visible distance. (or much lower detailed meshes across 2km visible disance)
Everything downs down/up by 2 levels favorably  16 draw calls. (Acceptable number of draw calls and load time!)

Conclusion: Regular grid/regular sample resolutions only works well for terrain in a foggy environment whose visibility distances lies somewhere between 1km to 2km (terrain detail scaled accordingly). In such cases, is terrain LOD really that necessary? Not very necessary if your video card can easily push this amount of polies at full detail (ie. 1-3 million polygons). 

An example of such a regular grid system can be found here: http://www.zephyrosanemos.com/ . The FPS is like around 20fps to 40 fps depending on the situation (window size and such..). 