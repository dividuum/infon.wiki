# Available rendering Plugins

# Renderer

The current infon version seperates all client logic from the rendering code. Rendering code is instead loaded by the infon client and is interfaced by a [very small API](http://code.google.com/p/infon/source/browse/trunk/renderer.h). There are 5 renderers at the moment. There are no binaries yet, but the code is available in the [repository](http://code.google.com/p/infon/source/browse/trunk/). 

### Null Renderer

Enjoy the nice printf output ;-)

It serves as an example for the API. See [null_gui.c](http://code.google.com/p/infon/source/browse/trunk/null_gui.c).

### SDL Renderer

This is the known graphical output ported to the new API.

### OpenGL Renderer

A very limited OpenGL Renderer. It is a port of old C++ graphic code I wrote for a (never finished) game 2 years ago. 

http://infon.dividuum.de/d/opengl2-small.jpg

### Lilith Renderer

The [Lilith Renderer](http://code.google.com/p/infon/source/browse/trunk/lilith_gui.cpp) uses the [Lilith3D Engine](http://www.grinninglizard.com/lilith/) to generate quite nice graphics. The code is not maintained at the moment an will probably not compile with a current lilith release.

http://infon.dividuum.de/d/opengl3-small.jpg

### aalib Renderer

http://infon.dividuum.de/d/aalib.png

### Cube 2 Engine Renderer

It tried to use the [Cube 2 Engine](http://www.cubeengine.com/) for yet another Renderer. No success so far :-(