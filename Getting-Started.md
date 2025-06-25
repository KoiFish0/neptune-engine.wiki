## Creating a new project

To start using [Neptune](https://github.com/KoiFish0/neptune-engine), you need to clone the repository.

```
git clone https://github.com/KoiFish0/neptune-engine.git ./project-name
```
The project structure will look like this:
```
project/
├── src
│   ├── glad.c
│   ├── main.cpp
│   └── shaders
│       ├── fragment.glsl
│       └── vertex.glsl
└──  include
    ├── camera.h
    ├── engine.h
    ├── glad
    │   └── glad.h
    ├── GLFW
    │   ├── glfw3.h
    │   └── glfw3native.h
    ├── globals.h
    ├── input.h
    ├── shader.h
    ├── shapes.h
    ├── stb_image
    │   └── stb_image.h
    └── texture.h

```

The src/ directory is where you should put your code. The include/ directory is where you will find the engine (top-level header files) and it's dependencies such as [GLFW](https://www.glfw.org/). From here, you can actually use the engine.

## Creating a window

Creating a window with [Neptune](https://github.com/KoiFish0/neptune-engine) is rather easy. Here is some example "Hello, world!" code:

```cpp
// Include the engine
#include "engine.h"

int width = 1000;
int height = 1000;

int main(void) {
  // Initialize Neptune
  Engine::initialize();

  // Create a window
  window = Engine::createWindow(width, height, "Test");

  // Main loop
  while (!glfwWindowShouldClose(window)) {
    Engine::refresh();
  }

  // Terminate the window
  Engine::terminate();
  return 0;
}
```

The code is importing the engine (`#include "engine.h"`), creating a window (`window = Engine::createWindow(width, height, "Test");`), refreshing each frame (`Engine::refresh();`), and finally terminating the window when a 'close' call is received. 

Calling `Engine::initialize()` will initialize the dependencies and load the graphics API used by this engine, [OpenGL](https://opengl.org/).

When calling `Engine::createWindow()`, you need to specify the height, width, and window title. This method will return a handle to the window of type `GLFWwindow*`.

Calling `Engine::refresh()` will draw elements to the screen and poll for user inputs. In this example, it doesn't really do anything, however, once elements are added, it is required for drawing them.

Finally, `Engine::terminate()` will free memory and terminate the context window (The area in which pixels are drawn).