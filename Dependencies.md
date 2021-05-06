# Dependencies
The table lists all the runtime dependencies. Most of them are single-file header libraries and included as git submodules.

Name      | Version | Mode            | Notes
----------|---------|-----------------|----------------------------------
SDL       | 2.0.14  | External/WrapDB | Window management and input
SDL_ttf   | 2.0.15  | External/WrapDB | Font loading and rendering
flecs     |         | Submodule       | Entity component system
cglm      |         | Submodule       | Math library
stb_image | 2.26    | Submodule       | Image loading library
deimgui   | 1.81    | Submodule       | ImGui sources slightly modified
log.c     | Latest  | Submodule       | Logging library with pretty print
glad      |         | Source          | OpenGL loader library
sokol-gfx |         | Submodule       | Platform independent graphics API
zpl       | 13.2.0  | Submodule       | C Powerkit library

More updated version of the above mentioned dependencies may work but have not been tested.
