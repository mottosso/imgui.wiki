
- read the FAQ below this section!
- your code creates the UI, if your code doesn't run the UI is gone! == very dynamic UI, no construction/destructions steps, less data retention on your side, no state duplication, less sync, less bugs.
- call and read ImGui::ShowTestWindow() for demo code demonstrating most features.
- see examples/ folder for standalone sample applications. Prefer reading examples/opengl_example/ first at it is the simplest.
you may be able to grab and copy a ready made imgui_impl_*** file from the examples/.
- customization: PushStyleColor()/PushStyleVar() or the style editor to tweak the look of the interface (e.g. if you want a more compact UI or a different color scheme).

- getting started:
- init: call ImGui::GetIO() to retrieve the ImGuiIO structure and fill the fields marked 'Settings'.
- init: call io.Fonts->GetTexDataAsRGBA32(...) and load the font texture pixels into graphics memory.
- every frame:
  1/ in your mainloop or right after you got your keyboard/mouse info, call ImGui::GetIO() and fill the fields marked 'Input'
  2/ call ImGui::NewFrame() as early as you can!
  3/ use any ImGui function you want between NewFrame() and Render()
  4/ call ImGui::Render() as late as you can to end the frame and finalize render data. it will call your RenderDrawListFn handler that you set in the IO structure.
     (if you don't need to render, you still need to call Render() and ignore the callback, or call EndFrame() instead. if you call neither some aspects of windows focusing/moving will appear broken.)
- all rendering information are stored into command-lists until ImGui::Render() is called.
- ImGui never touches or know about your GPU state. the only function that knows about GPU is the RenderDrawListFn handler that you provide.
- effectively it means you can create widgets at any time in your code, regardless of considerations of being in "update" vs "render" phases of your own application.
- refer to the examples applications in the examples/ folder for instruction on how to setup your code.
- a typical application skeleton may be:

    // Application init
    ImGuiIO& io = ImGui::GetIO();
    io.DisplaySize.x = 1920.0f;
    io.DisplaySize.y = 1280.0f;
    io.IniFilename = "imgui.ini";
    io.RenderDrawListsFn = my_render_function;  // Setup a render function, or set to NULL and call GetDrawData() after Render() to access the render data.
    // TODO: Fill others settings of the io structure

    // Load texture atlas
    // There is a default font so you don't need to care about choosing a font yet
    unsigned char* pixels;
    int width, height;
    io.Fonts->GetTexDataAsRGBA32(pixels, &width, &height);
    // TODO: At this points you've got a texture pointed to by 'pixels' and you need to upload that your your graphic system
    // TODO: Store your texture pointer/identifier (whatever your engine uses) in 'io.Fonts->TexID'

    // Application main loop
    while (true)
    {
        // 1) get low-level inputs (e.g. on Win32, GetKeyboardState(), or poll your events, etc.)
        // TODO: fill all fields of IO structure and call NewFrame
        ImGuiIO& io = ImGui::GetIO();
        io.DeltaTime = 1.0f/60.0f;
        io.MousePos = mouse_pos;
        io.MouseDown[0] = mouse_button_0;
        io.MouseDown[1] = mouse_button_1;
        io.KeysDown[i] = ...

        // 2) call NewFrame(), after this point you can use ImGui::* functions anytime
        ImGui::NewFrame();

        // 3) most of your application code here
        ImGui::Begin("My window");
        ImGui::Text("Hello, world.");
        ImGui::End();
        MyGameUpdate(); // may use ImGui functions
        MyGameRender(); // may use ImGui functions

        // 4) render & swap video buffers
        ImGui::Render();
        SwapBuffers();
    }

- after calling ImGui::NewFrame() you can read back flags from the IO structure to tell how ImGui intends to use your inputs.
 When 'io.WantCaptureMouse' or 'io.WantCaptureKeyboard' flags are set you may want to discard/hide the inputs from the rest of your application.
 When 'io.WantInputsCharacters' is set to may want to notify your OS to popup an on-screen keyboard, if available.



- tip: the construct 'IMGUI_ONCE_UPON_A_FRAME { ... }' will run the block of code only once a frame. You can use it to quickly add custom UI in the middle of a deep nested inner loop in your code.
- tip: you can create widgets without a Begin()/End() block, they will go in an implicit window called "Debug"
- tip: you can call Begin() multiple times with the same name during the same frame, it will keep appending to the same window. this is also useful to set yourself in the context of another window (to get/set other settings)
- tip: you can call Render() multiple times (e.g for VR renders).
- tip: call and read the ShowTestWindow() code in imgui_demo.cpp for more example of how to use ImGui!

