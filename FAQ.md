
Q: How can I help?
A: - If you are experienced enough with ImGui and with C/C++, look at the todo list and see how you want/can help!
- Become a Patron/donate. Convince your company to become a Patron or provide serious funding for development time.

Q: How do I update to a newer version of ImGui?
A: Overwrite the following files:
  imgui.cpp
  imgui.h
  imgui_demo.cpp
  imgui_draw.cpp
  imgui_internal.h
  ext/stb_rect_pack.h
  ext/stb_textedit.h
  ext/stb_truetype.h
Don't overwrite imconfig.h if you have made modification to your copy.
Check the "API BREAKING CHANGES" sections for a list of occasional API breaking changes. If you have a problem with a function, search for its name
in the code, there will likely be a comment about it. Please report any issue to the GitHub page!


Q: What is ImTextureID and how do I display an image?
A: ImTextureID is a void* used to pass renderer-agnostic texture references around until it hits your render function.
ImGui knows nothing about what those bits represent, it just passes them around. It is up to you to decide what you want the void* to carry!
It could be an identifier to your OpenGL texture (cast GLuint to void*), a pointer to your custom engine material (cast MyMaterial* to void*), etc.
At the end of the chain, your renderer takes this void* to cast it back into whatever it needs to select a current texture to render.
Refer to examples applications, where each renderer (in a imgui_impl_xxxx.cpp file) is treating ImTextureID as a different thing.
(c++ tip: OpenGL uses integers to identify textures. You can safely store an integer into a void*, just cast it to void*, don't take it's address!)
To display a custom image/texture within an ImGui window, you may use ImGui::Image(), ImGui::ImageButton(), ImDrawList::AddImage() functions.
ImGui will generate the geometry and draw calls using the ImTextureID that you passed and which your renderer can use.
It is your responsibility to get textures uploaded to your GPU.

Q: Can I have multiple widgets with the same label? Can I have widget without a label? (Yes)
A: Yes. A primer on the use of labels/IDs in ImGui..

- Elements that are not clickable, such as Text() items don't need an ID.

- Interactive widgets require state to be carried over multiple frames (most typically ImGui often needs to remember what is the "active" widget).
 to do so they need an unique ID. unique ID are typically derived from a string label, an integer index or a pointer.

   Button("OK");        // Label = "OK",     ID = hash of "OK"
   Button("Cancel");    // Label = "Cancel", ID = hash of "Cancel"

- ID are uniquely scoped within windows, tree nodes, etc. so no conflict can happen if you have two buttons called "OK" in two different windows
 or in two different locations of a tree.

- If you have a same ID twice in the same location, you'll have a conflict:

   Button("OK");
   Button("OK");           // ID collision! Both buttons will be treated as the same.

 Fear not! this is easy to solve and there are many ways to solve it!

- When passing a label you can optionally specify extra unique ID information within string itself. This helps solving the simpler collision cases.
 use "##" to pass a complement to the ID that won't be visible to the end-user:

   Button("Play");         // Label = "Play",   ID = hash of "Play"
   Button("Play##foo1");   // Label = "Play",   ID = hash of "Play##foo1" (different from above)
   Button("Play##foo2");   // Label = "Play",   ID = hash of "Play##foo2" (different from above)

- If you want to completely hide the label, but still need an ID:

   Checkbox("##On", &b);   // Label = "",       ID = hash of "##On" (no label!)

- Occasionally/rarely you might want change a label while preserving a constant ID. This allows you to animate labels.
 For example you may want to include varying information in a window title bar (and windows are uniquely identified by their ID.. obviously)
 Use "###" to pass a label that isn't part of ID:

   Button("Hello###ID";   // Label = "Hello",  ID = hash of "ID"
   Button("World###ID";   // Label = "World",  ID = hash of "ID" (same as above)

   sprintf(buf, "My game (%f FPS)###MyGame");
   Begin(buf);            // Variable label,   ID = hash of "MyGame"

- Use PushID() / PopID() to create scopes and avoid ID conflicts within the same Window.
 This is the most convenient way of distinguishing ID if you are iterating and creating many UI elements.
 You can push a pointer, a string or an integer value. Remember that ID are formed from the concatenation of everything in the ID stack!

   for (int i = 0; i < 100; i++)
   {
     PushID(i);
     Button("Click");   // Label = "Click",  ID = hash of integer + "label" (unique)
     PopID();
   }

   for (int i = 0; i < 100; i++)
   {
     MyObject* obj = Objects[i];
     PushID(obj);
     Button("Click");   // Label = "Click",  ID = hash of pointer + "label" (unique)
     PopID();
   }

   for (int i = 0; i < 100; i++)
   {
     MyObject* obj = Objects[i];
     PushID(obj->Name);
     Button("Click");   // Label = "Click",  ID = hash of string + "label" (unique)
     PopID();
   }

- More example showing that you can stack multiple prefixes into the ID stack:

   Button("Click");     // Label = "Click",  ID = hash of "Click"
   PushID("node");
   Button("Click");     // Label = "Click",  ID = hash of "node" + "Click"
     PushID(my_ptr);
       Button("Click"); // Label = "Click",  ID = hash of "node" + ptr + "Click"
     PopID();
   PopID();

- Tree nodes implicitly creates a scope for you by calling PushID().

   Button("Click");     // Label = "Click",  ID = hash of "Click"
   if (TreeNode("node"))
   {
     Button("Click");   // Label = "Click",  ID = hash of "node" + "Click"
     TreePop();
   }

- When working with trees, ID are used to preserve the opened/closed state of each tree node.
 Depending on your use cases you may want to use strings, indices or pointers as ID.
  e.g. when displaying a single object that may change over time (1-1 relationship), using a static string as ID will preserve your node open/closed state when the targeted object change.
  e.g. when displaying a list of objects, using indices or pointers as ID will preserve the node open/closed state differently. experiment and see what makes more sense!

Q: I integrated ImGui in my engine and the text or lines are blurry..
A: In your Render function, try translating your projection matrix by (0.5f,0.5f) or (0.375f,0.375f).
Also make sure your orthographic projection matrix and io.DisplaySize matches your actual framebuffer dimension.

Q: I integrated ImGui in my engine and some elements are clipping or disappearing when I move windows around..
A: Most likely you are mishandling the clipping rectangles in your render function. Rectangles provided by ImGui are defined as (x1,y1,x2,y2) and NOT as (x1,y1,width,height).

Q: How can I load a different font than the default? (default is an embedded version of ProggyClean.ttf, rendered at size 13)
A: Use the font atlas to load the TTF file you want:

  ImGuiIO& io = ImGui::GetIO();
  io.Fonts->AddFontFromFileTTF("myfontfile.ttf", size_in_pixels);
  io.Fonts->GetTexDataAsRGBA32() or GetTexDataAsAlpha8()

Q: How can I load multiple fonts?
A: Use the font atlas to pack them into a single texture:
(Read extra_fonts/README.txt and the code in ImFontAtlas for more details.)

  ImGuiIO& io = ImGui::GetIO();
  ImFont* font0 = io.Fonts->AddFontDefault();
  ImFont* font1 = io.Fonts->AddFontFromFileTTF("myfontfile.ttf", size_in_pixels);
  ImFont* font2 = io.Fonts->AddFontFromFileTTF("myfontfile2.ttf", size_in_pixels);
  io.Fonts->GetTexDataAsRGBA32() or GetTexDataAsAlpha8()
  // the first loaded font gets used by default
  // use ImGui::PushFont()/ImGui::PopFont() to change the font at runtime

  // Options
  ImFontConfig config;
  config.OversampleH = 3;
  config.OversampleV = 1;
  config.GlyphExtraSpacing.x = 1.0f;
  io.Fonts->LoadFromFileTTF("myfontfile.ttf", size_pixels, &config);

  // Combine multiple fonts into one
  ImWchar ranges[] = { 0xf000, 0xf3ff, 0 };
  ImFontConfig config;
  config.MergeMode = true;
  io.Fonts->AddFontDefault();
  io.Fonts->LoadFromFileTTF("fontawesome-webfont.ttf", 16.0f, &config, ranges);
  io.Fonts->LoadFromFileTTF("myfontfile.ttf", size_pixels, NULL, &config, io.Fonts->GetGlyphRangesJapanese());

Q: How can I display and input non-Latin characters such as Chinese, Japanese, Korean, Cyrillic?
A: When loading a font, pass custom Unicode ranges to specify the glyphs to load. ImGui will support UTF-8 encoding across the board.
Character input depends on you passing the right character code to io.AddInputCharacter(). The example applications do that.

  io.Fonts->AddFontFromFileTTF("myfontfile.ttf", size_in_pixels, NULL, io.Fonts->GetGlyphRangesJapanese());  // Load Japanese characters
  io.Fonts->GetTexDataAsRGBA32() or GetTexDataAsAlpha8()
  io.ImeWindowHandle = MY_HWND;      // To input using Microsoft IME, give ImGui the hwnd of your application