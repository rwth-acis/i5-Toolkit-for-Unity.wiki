# Procedural Geometry Kit

The procedural geometry kit streamlines the way how meshes can be built.
It provides the several advantages over working directly with Unity's `Mesh` API:

- **Abstraction from low-level mesh representations**: Meshes are represented by different arrays, e.g. an array for the vertex positions, a vertex index array to determine the triangles, an array for normal vectors, etc.
  The procedural geometry kit abstract from this by providing methods for adding vertices or faces. 
  The required low-level operations on the arrays are automatically handeled by the procedural geometry kit.
  This improves the readability of the code since you are working with named methods instead of numberic arrays.
- **Step by step geometry construction**: You can determine the position of vertices and connection between faces in a step-by-step manner, instead of uploading the full vertex and index arrays at once.
- **Multi-threaded, asynchronous geometry construction**: The procedural geometry kit does not use Unity's API in the construction process.
  Therefore, you can calculate the mesh's geometry in a separate thread.
  Only the generation of the final mesh from the specified geometry data has to happen on the main thread.
- **Uses mesh pooling**: Whenever you do not need to use a mesh anymore, you need to make sure that it does not stay in the memory.
  The geometry creator re-uses meshes which are not needed.
- **Support for polygons**: With Unity's native meshes, faces have to be triangles.
  With the procedural geometry kit, you can add polygons with an arbitrary number of vertices to the geometry.
  They are automatically triangulated so that they work with Unity's mesh.

## Usage
