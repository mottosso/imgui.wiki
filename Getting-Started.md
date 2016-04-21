This article will guide you through getting up and running with as many assumptions about your system as possible.

![image](https://cloud.githubusercontent.com/assets/2152766/14699172/7591cd04-078d-11e6-83ca-7f95977dd4e8.png)

**You will learn**

- How this project is organised
- How to open a window using GLFW
- How to render an ImGui window into the GLFW window
- How to render text into the ImGui window

**You are**

- On Linux
- Using C++11
- Using OpenGL 3.3 or above, core profile
- Using clang 3.4 or above
- Using glfw 3.0 or above

<br>
<br>
<br>

### Organisation

```
| File               | Description
|--------------------|--------------------
| imgui/             |
|   examples/        | Some examples for various backends and windowing libraries
|   extra_fonts/     | Optional assets*
|   imconfig.h       | Template for mandatory configuration file**
|   imgui.cpp        | 
|   imgui.h          | 
|   imgui_demo.cpp   | An example***
|   imgui_draw.cpp   | A mandatory source file****
|   imgui_internal.h | Internal details, without guarantee of backward compatibility
|   stb_*            | External library

* That should really be contained in its own repository :)
** That should really be optional :)
*** That should really be located in in `examples/` :)
**** That should really be merged with `imgui.cpp` :)
```

<br>
<br>
<br>

### Layout

This is the layout of your code.

```
| Directory           | Description
|---------------------|----------------------------------
| myproject/          |
|   build/            | Output goes here
|   include/          | Any include files you may eventually have
|   ext/              | External projects
|     glfw/           |
|     imgui/          |
|   src/              |
|     main.cpp        | Your single source file
|   build.sh          | Your build script
```

```bash
$ cd myproject/ext
$ git clone https://github.com/ocornut/imgui.git
$ git clone https://github.com/glfw/glfw.git
```
<br>
<br>
<br>

### Build

Here is how your code will be built.

```bash
$ cd myproject
$ ./build.sh
```

**build.sh**

```bash
#!/usr/bin/env bash

mkdir -p build && \
pushd build && \
clang++ \
	-o main \
	../ext/imgui/src/imgui.cpp \
	../ext/imgui/src/draw.cpp \
	../ext/imgui/src/ref/glfw_gl2.cpp \
	../src/main.cpp \
	-Wall \
	-g 						`# Generate complete debug info` \
	-std=c++11 \
	-I ../include \
	-I ../ext/glfw/include \
	-I ../ext/imgui/include \
	-L ../lib \
	-lglfw3 \
	-lGL \
	-lGLU \
	-lX11 \
	-lXxf86vm \
	-lXrandr \
	-lpthread \
	-lXi \
	-lXinerama \
  	-lXcursor && \
popd || exit 1

```

<br>
<br>
<br>

### Source

Here is the source.

**main.cpp**

```cpp
// dear imgui minimal example.

#include <cstdlib>
#include "GLFW/glfw3.h"
#include "imgui/imgui.h"
#include "imgui/ref/glfw.h"

int main(void)
{
    if (!glfwInit())
    {
        exit(EXIT_FAILURE);
    }

    static GLFWwindow* window {
        glfwCreateWindow(320, 240, "Simple example", NULL, NULL) 
    };

    if (!window)
    {
        glfwTerminate();
        exit(EXIT_FAILURE);
    }

    glfwMakeContextCurrent(window);

    // Close window on pressing ESC
    glfwSetKeyCallback(window, [](GLFWwindow* window, int key, int scancode, int action, int mods) {
        if (key == GLFW_KEY_ESCAPE && action == GLFW_PRESS)
            glfwSetWindowShouldClose(window, GL_TRUE);
    });

    Init(window, true);

    glClearColor(0.1f, 0.1f, 0.1f, 1.0f);
    while (!glfwWindowShouldClose(window))
    {
        glClear(GL_COLOR_BUFFER_BIT);

        glfwPollEvents();

        // Use ImGui functions between here and Render()
        NewFrame();

        // This creates a window
        ImGui::SetNextWindowSize({ 200, 100 }, ImGuiSetCond_FirstUseEver);
        ImGui::Begin("Hello..");
        ImGui::Text("..world!");
        ImGui::End();

        // ImGui functions end here
        ImGui::Render();

        glfwSwapBuffers(window);
    }

    Shutdown();
    glfwTerminate();

    exit(EXIT_SUCCESS);
}

```

<br>
<br>
<br>

#### TODO

Here are some ideas for how to improve and shorten this article.

- Add screenshot of result
- Reduce requirements, such as C++11
- Increase compatibility, such as including a cl.exe build script.
- Remove lines that aren't absolutely critical
- Remove `renderer()` - Seems unnecessary and better included with ImGui?
- Remove need to manually upload texture to GPU in `setup()`, can/should be included in ImGui?