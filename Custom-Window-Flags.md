We use some extra flags for SDL_CreateWindow to allow specifying whether a window should be rendered on the TV, Gamepad or both.

In a nutshell:
- By default, a window will render to both the TV and Gamepad. This is a *mirrored* window.
- If an application passes `SDL_WINDOW_WIIU_TV_ONLY` or `SDL_WINDOW_WIIU_GAMEPAD_ONLY` when creating a window, it will only render to the TV or Gamepad respectively. This is a *non-mirrored* window.

Currently, SDL can only render **one window per display**. This means:
- One mirrored window per application.
- If you have a mirrored window, you can't have any non-mirrored windows.
- You can have a maximum of two non-mirrored windows - one for each display.

Right now, a design challenge in SDL results in all windows individually waiting for the vsync. This means that if you have two windows, your app will wait for the vsync twice - one per window. In other terms, when you have two non-mirrored windows being constantly updated, your application is **capped at 30fps** rather than the usual 60fps. One way around this could involve updating one of the windows more rarely (to eliminate the double-wait). Work is underway to fix this at the SDL level.

Note that waiting for vsync cannot be disabled under GX2 - `SDL_RENDERER_PRESENTVSYNC` will always be set to reflect this. Make sure to check this before implementing your own framerate caps.