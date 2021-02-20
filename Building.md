# Building

## Core dependencies
Name      | Version | Source included | Notes
----------|---------|-----------------|--------------------------------------
SDL       | 2.0.14  | No              | Window management and input
SDL_ttf   | 2.0.15  | No              | Font loading and rendering
flecs     |         | Yes             | Entity component system
cglm      |         | Yes             | Math library
stb_image | 2.26    | Yes             | Image loading library
log.c     | Latest  | Yes             | Logging library with pretty print

## Workflow dependenies
Name  | Version
------|--------
meson | 0.51.2
ninja | 1.8.2

(*More updated version of the above mentioned dependencies may work but have not been tested*)
