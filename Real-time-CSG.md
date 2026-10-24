# Real-time CSG

Chisel builds your level out of **brushes**: convex shapes that are added to, or removed from, the level. Its Constructive Solid Geometry (CSG) algorithm turns them into the meshes your level is made of while you edit, so what you see in the scene view is always the finished result.

- Only the brushes an edit touches, and the brushes they touch, are rebuilt.
- The output is ordinary Unity meshes: MeshRenderers to draw with and MeshColliders to collide with. It works with Unity's lightmapping, occlusion culling and navigation meshes.
- The generated meshes are kept under the model's **<[generated]>** GameObject.
- The CSG is exact: brush planes are snapped once, every vertex is where planes intersect, and the meshes are made from those exact points, so touching and overlapping brushes meet without cracks.

The algorithm is explained in this GDC 2020 talk:

[![Geometry in Milliseconds: Real-Time Constructive Solid Geometry](http://img.youtube.com/vi/Iqmg4gblreo/0.jpg)](http://www.youtube.com/watch?v=Iqmg4gblreo)

## Models

At the root of your hierarchy is a **Chisel Model**. A model holds all the meshes generated from the brushes and generators under it. A model is created for you when you create your first brush or generator, and new ones go into the active model.

![Model](https://github.com/RadicalCSG/com.chisel/raw/main/Documentation~/Images/hierarchy_model.png)

See also [[Operations]], [[Generators]] and [[Chunking]].
