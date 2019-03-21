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

To learn more about VIE check list in home page: [List of classes](https://github.com/Ajver/vie/wiki/Home/_edit#learn-vie)