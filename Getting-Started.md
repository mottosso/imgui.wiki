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

**build.bat**

```cmd
@echo off

:: Prepare build directory
pushd build

cl^
  -Zi^
  -EHsc^
  -nologo^
  -I "../include"^
  -I "../ext/imgui/include"^
  ../src/main.cpp^
  ../ext/imgui/src/imgui.cpp^
  ../ext/imgui/src/draw.cpp^
  ../ext/imgui/src/ref/glfw_gl3.cpp^
  glfw3.lib^
  opengl32.lib^
  user32.lib^
  gdi32.lib^
  comdlg32.lib^
  advapi32.lib^
  shell32.lib^
  ole32.lib^
  oleaut32.lib^
  -link^
    /OUT:main.exe^
    /LIBPATH:"../lib"^
    /NODEFAULTLIB:LIBCMT &&^
popd || popd && exit /b 1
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