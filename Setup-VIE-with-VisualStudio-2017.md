# Setup VIE with VisualStudio 2017

VIE is based on SDL2 and OpenGL libs, so it is necessary to include them. It use Box2D as well. Those are in vie Repository so all need to do is download the repo and copy 'deps' folder into project directory.

Then in VS create new project, and go to project properies, where select 'Configuration Properties' -> 'VC++ Directories'.
Append `$(SolutionDir)deps/include/` as additional 'Include Directories', and `$(SolutionDir)deps/lib/Debug_v/` (on Debug mode, and `$(SolutionDir)deps/lib/Release_v/` on Release mode) as additional 'Library Directories'. 

Next go to 'Linker' -> 'Input' and 'Additional Dependencies'. Edit it and place (the order could be important):
* vie.lib
* SDL2.lib
* SDL2main.lib
* SDL2_ttf.lib
* Opengl32.lib
* glew32.lib
* Box2D.lib

At the end of configurations go tu the 'Linker' -> 'System' and set 'Subsystem' as 'Console' or 'Window'. (If set window subsystem no console will run, only application window - best for release versions).

Code for first application: [First VIE application](https://github.com/Ajver/vie/wiki/First-VIE-application)