I'd like to create shaders that work with versions 120, 140, 150, and 450, to support a variety of cases of ease of use, compatibility, and performance.

TODO - investigate needs for WebGL and GLES

| GLSL Version | OpenGL Version | Immediate Mode? | Vertex Buffer Objects? | Geometry Shader? |
|--------------|----------------|-----------------|------------------------|------------------|
| 1.10 | 2.0 | YES | NO | NO |
| 1.20* | 2.1 | YES | YES | NO |
| 1.30 | 3.0 | YES | YES | NO |
| 1.40* | 3.1 | YES | YES | NO |
| 1.50* | 3.2 | NO | YES | YES |
| 3.30 | 3.3 | NO | YES | YES |
| 4.10 | 4.1 | NO | YES | YES |
| 4.50 | 4.5 | NO | YES | YES |