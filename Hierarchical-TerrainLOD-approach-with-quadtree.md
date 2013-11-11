Preview:

http://wonderfl.net/c/4lG7

I figured by overlaying multiple TerrainLODs at varying scales, with their own grid of pages where certain pages gets rendered while others remain "blank". it's possible to create a scalable lod terrain system across vast distances. Somewhat similar to GeoClipmaps,  but much simpler using the current upgraded  chunked LOD/geomipmap system which doesn't have to rely on VTF.

The idea is to create multiple TerrainLOD levels at varying scales (scaleX/scaleY) that follow 2D camera position (simulated with mouse pointer). When the tree changes, it reconfigures the grid layout to load for any new samples for each TerrainLOD level.

The scaled sample of each paged square can be loaded from filesystem, or procedurally generated asynchronously with AS3 workers. I have to keep each payload small at 128x128 resolution if loading is to be fast, since there's normal/texture maps that go along with it besides the heightmap and precomputed lod geometric errors to load/generate along with each sample, unless streamign from harddisk is done or you're using a fast internet connection.

Detail of terrain is high up to a tile resolution of 2 by 2 meters per triangle. The smallest paged square is planned to be 250m x 250m if standing at sea-level altitude. This expands outwards to 2km. This provides a total  visual distance of over 4km. It's possible to use more levels to support distances longer than 4km if needed or simply a larger (less detailed) scale.

Since each TerrainLOD's maximum LOD is capped to a level that is only a difference of 1 level from the immediate outlying neighbor TerrainLOD, stitching by swapping index buffers (for the edges) is simply done with the current system without needing to use skirts. http://dice.se/wp-content/uploads/Chapter5-Andersson-Terrain_Rendering_in_Frostbite.pdf  5.4.1

I use a quadtree approach because i want to minimize the number of re-samplings approach (or having to load multiple file references per page and re-sample by CPU). Quadtree storage is easy to reference from a filesystem, just x/y position and zoom level, like how Google Maps does it.  http://wonderfl.net/c/k9HO  . A lot of utilities out there can export out your maps into tiles at varying quadtree zoom levels, making it easy to store assets in a scalable way.

Of course, sometimes, a quadtree approach to streaming in terrain assets may be overkill, particularly if your viewing distances isn't that long to justify such an approach. As such, a simple regular grid loading approach would work better in such a case.