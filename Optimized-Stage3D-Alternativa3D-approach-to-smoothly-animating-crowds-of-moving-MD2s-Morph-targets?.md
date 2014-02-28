### Single MD2/Morph target draw call:

APPROACH #1: (The Standard Approach)

**Pair vertex buffer blending (From current animation between 2 keyframe states)**

State A - STate B<br/>
1. Blend in between constant (c0.x)

APPROACH #2: (If smooth animation blending changes is required)

**Triplet vertex buffer blending. (From current animation between 2 keyframe states, to completley new 3rd keyframe state)**

State A - State B - State C<br/>
  Current Blend betwen State A and B  -  intepolate to -   Target State C

1. Current blend constant from State A to State B to represent current frame state  (c0.x)
2. Blend constant to State C  (c0.y)



Vertex attributes being used in Vertex shader routine ( getTransformProcedure() ):

1. First vertex Set a0 position  (position offset) for first vertex buffer
2. Second vertex set a1 position  (position offset + 3) (Custom POSITIOn2 at some VertexAtributes index registered at 16) for second vertex buffer
3. 3rd Vertex Set a2 position (if using  Triplet vertex buffer blending) (Custom POSITIOn2 at some VertexAtributes index registered at 17) for third vertex buffer
 

The standard is Pair vertex buffer blending (ie. intepolate between 2 keyframe states).

Triplet vertex buffer blending allows MD2 to support smooth transitions from the currently animated frame to a completely new keyframe state (ie. 3 keyframe states in total). This might not necessarily happen in most cases, thus it'll revert to the standard case if a 3rd keyframe state isn't available. Such a feature can be omitted entirely if smooth animation blending isn't so required.


### Batched draw calls:

Group of animating similar MD2s that are running within the same keyframe ranges, can be batched to share the same draw call, since they'll be using the same vertex buffers. An MD2Manager class will consolidate renderable MD2KeyFramePairSet and MD2KeyFrameTripletSet instances on the fly  (or can be pre-initialzied manually), based on the list of visible MD2 object entities (an optional seperate ICuller implementation) and what animations are called from them. A suitable  "duplicate vertex positions jointCount++" batch buffer amount is pre-allocated within these keyframe-range instances to be uploaded to Stage3D. Then, set the index buffer range accordingly to determine how many of these buffered "clones" are visible. Users get to define beforehand how much batch clone amounts they wish to use for the various keyframe ranges, depending on how common those sequences could occur.

It's possible to batch up to 120 similar key-frame ranged animating MD2s into a single draw call using this approach, leaving behind 8 vertex constants as a "safe margin". Or if you use all 4 constant fields to determine the clone index, (ie. c0.x,y,z,w), you could actually batch up 480 of such MD2s into a single draw call (4x, rather unnecessary overkill here especially with a slightly more complicated AGAL division/4 logic to get the correct joint index, and this doesn't take into account vertex count of the frames, which can still be capped to Stage3D hard limits). Basically, up to 120 MD2s batched within a signle draw call is already worth it.