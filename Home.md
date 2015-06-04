Welcome to the swcimposters wiki!

Here are some notes I need to convert into actual documentation:

SWC imposters

Composed of spheres and truncated cones
Surround sphere with cube imposter geometry
Surround truncated cone with oriented hexahedron
Imposter geometry could be computed in geometry shader, or on CPU
  seems like CPU might be fastest

Render with depth buffer enabled
Render alongside standard sphere mesh, while testing depth buffer
Put small project on github with shaders

Two shader sets: one for spheres, one for cones

Spheres
  input: pos, rad
  output: depth, normal

Cones
  input: pos1, pos2, rad1, rad2
  output: depth, normal

The process of rendering imposterized spheres and cones requires five steps:

### 1 Construct imposter geometry 
For each sphere or cone or whatever, a simplified mesh is needed, on which to paint the imposter image. The most convenient and simple approach is to construct a bounding box around the item being imposterized. In general, the primary requirement is that the imposter geometry fully occludes the region occupied by the imposterized item, from the viewpoint of the camera. Performance considerations include: the complexity of constructing the imposter geometry, the complexity of the resulting geometry itself, and the amount of overdraw caused by portions of the imposter geometry which extend beyond the true boundaries of the imposterized object. The imposter geometry can be created either in the host CPU program, in older versions of OpenGL, or in a geometry shader, in OpenGL versions 4 and higher.
    INPUT: location, radius, (camera location...)
    OUTPUT: imposter mesh

### 2 Attach linear coefficients to bounding vertices
 - vertex shader or geometry shader
    INPUT: imposter mesh vertices
    OUTPUT: imposter mesh vertices with more attributes

### 3 Cast ray through imposter surface
 - fragment shader
    INPUT: fragment xyz+attributes
    OUTPUT: surface xyz, normal xyz

### 4 Update depth buffer
 - fragment shader
    INPUT: surface xyz, znear, zfar
    OUTPUT: glFragDepth value

### 5 Compute lighting
 - fragment shader
    INPUT: fragment normal, material(diffuse color, specular color, emissive color), light probe
    OUTPUT: color
