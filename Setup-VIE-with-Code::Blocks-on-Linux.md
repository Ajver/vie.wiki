# Setup VIE with Code::Blocks on Linux

Firstly install additional libraries:

$ `sudo apt install libsdl2-dev`

$ `sudo apt install libsdl2-ttf-dev`

$ `sudo apt install libglew-dev`


Create new project (Console Application)

From vie repository download folder 'deps', put it near project files. In folder 'deps/include' create folder 'vie' and paste there all header files from vie. 

Then go to the 'Build options' -> 'Search diretories' -> 'Compiler' and add `deps/include` as additional directory for header files. In Debug mode in 'Build options' -> 'Search diretories' -> 'Linker' add `deps/lib/Debug_v_Linux` as additional directory for libraries, and `deps/lib/Release_v_Linux` in Release mode.

Go to the 'Build options' -> 'Linker settings' -> 'Other link options' and paste those libs:

- -lvie
- -lSDL2
- -lSDL2main
- -lSDL2_ttf
- -lGL
- -lGLEW
- -lBox2D

Code for first application: [First VIE application](https://github.com/Ajver/vie/wiki/First-VIE-application)
