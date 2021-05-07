# Building

## Workflow dependenies
Name    | Version
--------|--------
meson   | 0.57.2
ninja   | 1.8.2
git     | 2.17.1
python3 | 3.6.9+

## Platform specific steps
### Linux
First install the required dependencies using the package manager of your distribution

For Debian/Ubuntu, it is:
```sh
sudo apt install build-essential git
```
For Fedora,
```sh
sudo dnf install git
```
For Arch Linux,
```sh
sudo pacman -S git
```
It is preferred to get meson from pip:
```sh
pip3 install meson
```
More info here: https://mesonbuild.com/Getting-meson.html  

Deccan Engine also uses SDL2 and SDL2_ttf, they can be installed as follows (*optional* but *recommended* and in some platforms, this might be a necessary step):
```sh
sudo apt install libsdl2-dev libsdl2-ttf-dev
```
or if using Fedora,
```sh
sudo dnf install SDL2-devel SDL2_ttf-devel
```
or for Arch Linux,
```sh
sudo pacman -S libsdl2-dev libsdl2-ttf-dev
```
If the above step is not done then they are fetched using Meson's WrapDB and compiled and used. (Note that SDL in WrapDB is slightly old and is incomplete, but not too broken for common use cases)

### MacOS
Just install the dependencies using brew
```
brew install git
```

Meson can be installed using pip:
```
pip3 install meson
```

You can also install SDL2 and SDL2_ttf with brew if you want, otherwise WrapDB version is used, see Linux's end instructions for more on potential issues:
```
brew install sdl2
brew install sdl2_ttf
```

### Windows (Non-POSIX)
You need MSVC dev tools or mingw for compilation
For MSVC, You can get it with whatever way it is recommended on windows by Microsoft, 
https://docs.microsoft.com/en-us/cpp/build/building-on-the-command-line

For MinGW, download it and set it up on your %PATH%,
https://sourceforge.net/projects/mingw-w64/

You also need to install Python3 using its official installer,
https://www.python.org/downloads/

Finally, install meson and ninja,
https://mesonbuild.com/Getting-meson.html

For SDL and SDL_ttf dependencies, WrapDB is the only option on Windows as Windows lack a standard system package manager.

## Getting sources
Using git,
```sh
git clone --recursive https://github.com/deccanengine/deccanengine.git
cd deccanengine
```

## Building
Once successfully cloned, generate build files using
```sh
meson builddir
```

And build using
```sh
ninja -C builddir
```

By default, build files are generated for debug mode, switch to release using,
```sh
meson builddir --buildtype=release
```

You can use a different compiler by,
```
env CC=clang CXX=clang++ meson builddir
```
Note: env might not be available on Windows

## Cross-compilation
*To be added soon*
