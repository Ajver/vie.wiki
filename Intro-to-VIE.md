# How is VIE working?
It has tree main classes: 
## abstract class Engine 
- Manages main loop
- Limits and counts FPS
- Setups SDL and OpenGL
- Creates Window
- Creates and setup all necessary classes
- Manages inputs (mouse and keyboard)
## class Graphics
- Gives easy-use methods for rendering textures on screen 
- Gives methods for rendering basic shapes
- Manages layers, that helps keep order with rendered stuff
## class ObjectsManager
- Keeps all objects 
- Renders and updates them
- Manages mouse events on those objects (for example: checks if mouse is hover the object)
# How to run engine?
Firstly need to create main program class, that will extends from Engine class (Note that all VIE elements exist in namespace `vie`):

`class MainClass : public vie::Engine`

Engine is abstract class so need to override two methods:

`void update(float)`

`void render(vie::Graphics*)`

Both of them will be runs in every main loop tick that is manages by base class. Do not worry about this. 
Firstly update method is run. After update all objects, render method is run, where all objects will be rendered.

to run Engine, in constructor of MainClass just run method:

`runEngine()`

That will setup all SDL and OpenGL stuff, create Window and run main loop.
It is possible (but not required) to override also method `onCreate()` that is run once, after all setups and just before enter main loop. I recommend to create all need things in that method, not in constructor, because some necessary objects may not be created yet (for example ObjectsManager)

Note that it is not needed to create any VIE stuff. Graphics, ObjectsManager, Camera2D and objects of other classes will be automaticly created by Engine.

# How to use update and render methods?
Let me explain what is that float parram in update method: this is elapsed time from previous frame given in seconds. If want to move some object 100px per second, just increase the position by 100*elapsedTime. It does not matter in how many FPS the program works, object will move 100px per second. 

Update is method, where can move all objects, detect collisions and so on.

Now render method. It takes vie::Graphics* param, that is pointer to main graphics object. Here can render all objects and any other things.