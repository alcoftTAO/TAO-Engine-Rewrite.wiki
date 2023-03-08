# What is this?
TAO Model Data is a very basic language to make 2D and 3D models. With this model you can specify:
* The vertices of the model.
* The colors of the model.
* The texture coordenates of the model.
* The texture of the model.
* The render mode of the model.

# How does it works?
When you run the game engine, the code reads all the lines of the file and apply the values to a TModelData object.

# Instructions
`vert [VECTOR 3D] - Adds a vertex to a list`

`texcoord [VECTOR 2D] - Adds a texture coordenate for a vertex`

`texname [STRING] - Sets the texture of the object`

`color [VECTOR 4D] - Adds a color for a vertex (in float, from 0 to 1)`

`bcolor [VECTOR 4D] - Adds a color for a vertex (in byte, from 0 to 255)`

`renmod [STRING] - Sets the render mode of the object`

Everything else is ignored. The order doesn't matter.

## How many render modes are created?
There are 6 render modes created.

1. Quads
2. Triangles
3. Lines
4. Points
5. Patches
6. Polygon (default)