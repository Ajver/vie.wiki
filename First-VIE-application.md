# Setup VIE with VisualStudio 2017

VIE is based on SDL2 and OpenGL libs, so it is necessary to include them. It use Box2D as well. Those are in vie Repository so all need to do is download the repo and copy 'deps' folder into project directory.

Then in VS create new project, and go to project properies, where select 'Configuration Properties' -> 'VC++ Directories'.
Append `$(SolutionDir)deps/include/` as additional 'Include Directories', and `$(SolutionDir)deps/lib/Debug_v/` (on Debug mode, and ../Release_v/ on Release mode) as additional 'Library Directories'. 

Next go to 'Linker' -> 'Input' and 'Additional Dependencies'. Edit it and place (the order could be important):
* vie.lib
* SDL2.lib
* SDL2main.lib
* SDL2_ttf.lib
* Opengl32.lib
* glew32.lib
* Box2D.lib

At the end of configurations go tu the 'Linker' -> 'System' and set 'Subsystem' as 'Console' or 'Window'. (If set window subsystem no console will run, only application window - best for release versions).

# Run engine
Firstry create MainClass, that extends from vie::Engine.

Example:

[MainClass.h]
```c++
#include <vie/Engine.h>

class MainClass : public vie::Engine
{
public:
	MainClass();
	~MainClass();

	void onCreate();
	void update(float et);
	void render(vie::Graphics* g);

};
```
[MainClass.cpp]
```c++
#include "MainClass.h"

MainClass::MainClass()
{
	runEngine("Example Engine Application", 1280, 728);
}

MainClass::~MainClass() {}

void MainClass::onCreate() {}

void MainClass::update(float et) {}

void MainClass::render(vie::Graphics* g) 
{
	g->setBackgroundColor(vie::COLOR::BLUE);
}
```
And in function `int main(int argc, char *argv[])` create instance of MainClass (do not realy need to keep this object):

```c++
#include "MainClass.h"
#include <SDL/SDL.h>
	
int main(int argc, char *args[])
{
	MainClass();
	return 0;
}
```

Parameters in `int main()` function are important for SDL, so just add them. Otherwise that could give compilation errors like `unresolved external symbol _SDL_main`.

After first compilation, program should run, but gives error with missing *.dll files. All *.dll are in 'required dlls' folder in repo. Just place them into Debug/Release folder near the *.exe file.

# Read more

To learn more about VIE check next pages:

- [Graphics class](https://github.com/Ajver/vie/wiki/Graphics-class)