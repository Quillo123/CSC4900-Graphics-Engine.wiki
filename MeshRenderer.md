# MeshRenderer
SceneObject used for rendering a mesh

#### Implements: [SceneObject](https://github.com/Quillo123/CSC4900-Graphics-Engine/wiki/SceneObject)

### Public Constructors (Non-Default)
Signature                                       | Description
:-----                                          | :-----
MeshRenderer(Material* material)                | Creates a MeshRenderer with the given material
MeshRenderer(Material* material, Mesh* mesh)    | Creates a MeshRenderer with the given mesh and material
MeshRenderer(Material* material, vec3 vertices[], int vertexCount, int triangles[], int triangleCount) | Creates a MeshRenderer from the given mesh data