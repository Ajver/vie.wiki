# Engine class

`Engine` is main class in VIE. SDL is initialized in here. It also creates instances of `Graphics`, `Camera2D`, and calls methods from other classes for creating window and so on… All in one method - `runEngine`.

### runEngine

There are a few versions of that method:

```c++
runEngine( 
		/* No parameters */ 
)
```

That method require no parameters, so Window size, title and type will be default (Default title is "vie Application", screen size is 728 x 480, and flags are `vie::WindowFlags::DEFAULT`).

```c++
runEngine(
		const char * title /* Title of the window */,
		vie::WindowFlags windowFlags /* optional, default vie::WindowFlags::DEFAULT */
)
```

That method requires only title parameter. Screen size will be setted as default (728 x 480).

```c++
runEngine(
		const char * title /* Title of the window */,
		unsigned int screenWidth,
		unsigned int screenHeight,
		vie::WindowFlags windowFlags /* optional, default vie::WindowFlags::DEFAULT */
)
```

That method allows to set screen size by passing width and height in pixels.

***

Engine is virtual class and should be base for MainClass (more in [First VIE application](https://github.com/Ajver/vie/wiki/First-VIE-application)). 

After all initializations `onCreate` virtual method is called. This is the best place to create all stuff for application, because every needed objects (like `mainCamera` or `graphics`) are redy to use.

# Objects to use in MainClass

Engine automaticly creates insteances of those classes. Them may be used in `onCreate` method:

- `vie::Graphics * graphics`
- `vie::Camera2D * mainCamera`
- `vie::ObjectsManager * objectsManager`
- `b2World * b_world` - that object will be created after call `createWorld` method

### createWorld

```c++
createWorld(
		glm::vec2 gravityVector /* optional, default 0 (no gravity) */
)
```

```c++
createWorld(
		b2Vec2 gravityVector
)
```

Those methods are actually the same, but takes default type of vector.

# Main loop

Engine keeps main loop, where those virtual methods are called: `update` and `render`. 

```c++
update(
		float et /* Elapsed time from previous frame in seconds */
)
```

```c++
render(
		vie::Graphics * g /* pointer to object for rendering stuff on screen */
)
```

Update method is called firstly, then render, wbere all stuff should be prepared to draw on the screen with object of Graphics class (more about how to use it: [Graphics class](https://github.com/Ajver/vie/wiki/Graphics-class)). Engine created that object, and it should be the only one instance of that class in one application. 

# Events

Engine catches user inputs, as mouse and key events. If catch something, runs for example: onMouseMove virtual method. 

Here is list of all events methods that is in Engine (no parameters there. For know where mouse cursor is, or which key was pressed use Input class):

`onMouseMove` - mouse changed position on the application window.

`onMouseDrag` - mouse moved, but one or more mouse buttons were holding.

`onMousePress` - some mouse button goes down. Use `vie::Input::getLastKey()` to know which one.

`onMouseRelese` - some mouse button goes up. Use `vie::Input::getLastKey()` to know which one.

`onMouseClick` - some mouse button goes down and up in the same place (without calling onMouseDrag method). Use 
`vie::Input::getLastKey()` to know which one.

`onKeyPress` - some key from keyboard goes down. Use `vie::Input::getLastKey()` to know which one.

`onKeyRelease` - some key from keyboard goes up. Use `vie::Input::getLastKey()` to know which one.

# Errors and Logs

Engine catches errors and logs. When it catch one, it calls virtual method onFatalError, or onLog().

```c++
onFatalError(
		std::string errorMessage
)
```

```c++
onLog(
		std::string logMessage
)
```

By default those methods prints messages on the console. If they will be overridden programmer may write his own management. 

Note that onFatalError is called just before engine has been destroyed. It's not possible to turn off destroying engine after that.

# Destroing Engine

By default the only way to destroy (close / exit) vie application is to click X button (just normal closing action). But if there should be some special situation, where engine should be destroyed, `destroyEngine` may be useful. It's safe to destroy Engine in that way, because it only stops the main loop.

### destroyEngine

```c++
destroyEngine(
		/* No parameters */
)
``` 

