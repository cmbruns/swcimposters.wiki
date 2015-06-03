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

Separate GLSL functions for:
  1. convert locations to bounding geometry - host CPU or geometry shader
    INPUT: location, radius, (camera location...)
    OUTPUT: imposter mesh
  2. attach linear coefficients to bounding vertices - vertex shader or geometry shader
    INPUT: imposter mesh vertices
    OUTPUT: imposter mesh vertices with more attributes
  3. ray cast imposter surface - fragment shader
    INPUT: fragment xyz+attributes
    OUTPUT: surface xyz, normal xyz
  4. update depth buffer - fragment shader
    INPUT: surface xyz, znear, zfar
    OUTPUT: glFragDepth value
  5. lighting - fragment shader
    INPUT: fragment normal, material(diffuse color, specular color, emissive color), light probe
    OUTPUT: color
