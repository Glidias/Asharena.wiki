Here are some of the technical features used in Asharena that are already available or are part of the roadmap.

### Terrain LOD (Level of Detail) engine

The current quadtree-based terrain LOD engine implementation can present detailed terrain across all distances (without sacrificing much visual fidelity) easily with the following specs as required for the game with high runtime performance on desktop.

* Visible distance: >=4km 
* Polycount: Adjustable to varying systems. 80,000 to 450,000 without hierarchical terrain lod detail drops... 12,000 to 160,000 with hierarchical terrain lod detail drops. Polycount of a single full 4km square island page varies between 10,000 to 200,000 polygons, depending on island complexity and viewpoint. Detail can be dropped further or increased higher if one so wishes.
* Draw count: (Without VTF support, since Flash doesn't have this by default)...around 32-64 draw calls
* Terrain Detail: 2x2 meter tiles at higheest level of detail.
* Fast & accruate per-triangle collision detection against ellipsoids (Using QuadTree and conservative sphere movement loci to grid test, eg. to walk/clip on terrain triangles, detect projectile collisions, etc.)
* Fast & accruate per-triangle raycasting ( Using Quadtree and optimized DDA raycasting per chunk grid. Also allows ranged ray-tests for better performance. Eg. Allows 3rd person camera target back-ray to not clip into terrain, allowing unobstructed view of 3rd-person camera targets)

This is run on top of Alternativa3D 8 rendering engine/framework on Stage3D.

For mobile though, specs would probably be very different, especially with regards to draw count and polycount..

For quad tree specs, each chunk leaf node consist of 32x32 tiles to render. By default, each streaming page size is set to 3 levels of detail tile dimensions (128x128, 64x64, 32x32), but double-scaled up across further 2-dimensional distances thus forming a minus-1 lower LOD cap the further you go at each step to cover a much larger area at the same cost. Tehcnically, a single renderable QoadTreePage can go up to 1024x1024 or even 2048x2048...though 1024x1024 is the reccomended size and anything >= 2048x2048 is gonig to use a lot more RAM. 

------------

### Infinite procedurally generated terrain. including a persistant world

A roguelike where the terrain and environment is generated on the fly via a seed value. You can revisit the same areas, though as time passes and players interact with the world persistantly, things might vary. Islands are all created on the fly from any given world location in the infinite Carribean. There's no need for file storage at all to store the terrain data. With a few megabytes of library assets and code, it's already possible to have a large gameworld to explore. 

Note, however, that not everything is procedurally generated. Players contribute to the state of the gameworld in various ways like re-buildings and conquests...THey make permanent changes to the world, such as once an island is conquered, it remains conquered and history is stamped upon the players that influence that island and make their name on it. That's why the gameworld has to keep providing an infinite number of islands to explore. So, everyone can join in from any charted region and make their mark in the gameworld.  With regards to persistence, it's something to be taken all the way, ie, once an area is explored/conquered, it forever remains conquered (or reconquered, etc.), thus the world has to expand infinitely in order to provide additional opportunities for players without being limited by a finite world size (or magically respawning enemies at pre-defined dungeons, etc.). 

Some games go to the extreme of making everything procedural (down to the items/classes), but we take a bit of a different approach with some "templated" artistic direction/assets, and leaving room for custom content creation as an optional venture outside the game itself. 

Part of the reason of having the environment to be procedurally generated, is because the game has to be accessible from the web without having to download/stream any files from the hard disk. Besides, if the world was infinite, than it needs to be procedurally generated. We simply want an accessible browser game that you can just jump in and play without having to download/preload too many things.

In order to create an infinite procedurally generated terrain environment, bilinear slope sampling (yes, not a very elegant sampling approach) is used across a (sometimes) lower resolution island heightmap, which is than altered upon with noise filters and such at runtime to generate higher terrain assets. Of course, this may not look as good as handcrafted terrains (or handcrafted terrains from procedurally generated ones, thus I might consider having users/contributors/artists create their own loadable island assets for certain "special" regions outside of the game itself. THe purpose of procedural generation is to conveniently provide an immediate sandbox playspace for players without being limited by available content itself.

NOTE: When "infinite" is mentioned, it's not exactly infinite in a true sense since it's limited by the computer's maximum numeric values. Currently, it's capped to the uint.MAX_VALUE surface area of zones.  THis means approximately sqrt(2147483646) = 46340 zones across. Since each zone is 16 kilometers long, the entire world size amounts to (46340x16)... 741440km x 741440km, which will be 549733273600 km squared for the entire gameworld. Floating point inaccruacies or farlands http://minecraft.gamepedia.com/Far_Lands issues are avoided with this game (which provides 256 world units for 2 meter tile precision) because all coordinates are looped and kept in local coordinate reference to the current zone origin corner so floating point numbers won't go too high from the world origin that'll cause laggy/buggy movement.

### Seamless streaming

The game tries to achieve as much as possible a seamless experience while travelling around in the world even though everything is procedurally generated unlike stored on harddisk. Assuming, you are not teleporting or travelling at fast hyper-speeds, most of the surrounding regions would already have been "preloaded/preprocessed" in the background already, making traveling to any visible area (with new levels of detail), a seamless process without having to see a "loading" prompt. It should be similar to Oblivion/Skyrim level of exploration. Because we're using AS3 workers for multi-threading, it doesn't affect the main runtime code execution of the game. Of course, if you are teleporting or fast-forward traveling, expect loading screens to appear. But traveling at real-life speeds according to the gameworld, would give you enough time to ensure all potentially visitable surrounding terrain gets preprocessed beforehand before entering it in most situations. Sure, it may not beat the ability so quickly stream in content if flying by airplane at low altitude and such in a game like ARMA 3, but we don't have a hard-disk that pre-stores such content to begin with, and this game (being a browser-based one) needs to cater to hardware limitations that may not have the horsepower to procedurally generate content at larger bulks. 