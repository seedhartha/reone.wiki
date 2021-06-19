Requirements:
* Compiler with C++14 support (VS2019, GCC, Clang, etc.)
* [CMake](https://cmake.org/)

Dependencies:
* [Boost](https://www.boost.org/) ≥ 1.65
    * algorithm
    * endian
    * filesystem
    * format
    * iostreams
    * program_options
    * property_tree (tools only)
    * unit_test_framework (tests only)
* [SDL2](https://www.libsdl.org/download-2.0.php)
* [GLM](https://glm.g-truc.net/0.9.9/index.html)
* [GLEW](http://glew.sourceforge.net/)
* [OpenAL](https://github.com/kcat/openal-soft)
* [MAD](https://www.underbit.com/products/mad/)
* [FFmpeg](https://ffmpeg.org/download.html#releases)
* [wxWidgets](https://www.wxwidgets.org/downloads/) (launcher only)

## Windows

1. Install Visual Studio 2019
1. Install CMake
1. Install [vcpkg](https://github.com/microsoft/vcpkg)
1. Install dependencies: `./vcpkg install boost-algorithm boost-filesystem boost-format boost-iostreams boost-program-options boost-property-tree glm sdl2 glew openal-soft libmad ffmpeg wxwidgets --triplet x64-windows`
1. Create a *build* directory inside the project directory and *cd* into it
1. Generate project files: `cmake .. -DCMAKE_TOOLCHAIN_FILE=C:\vcpkg\scripts\buildsystems\vcpkg.cmake`

## Linux

### Debian / Ubuntu

1. Install Clang or GCC
1. Install CMake
1. Install dependencies: `sudo apt install libboost-all-dev libsdl2-dev libglew-dev libopenal-dev libmad0-dev libavcodec-dev libavformat-dev libavutil-dev libswresample-dev libswscale-dev libwxgtk3.0-dev`
1. Create a *build* directory inside the project directory and *cd* into it
1. Generate Makefiles: `cmake ..`

### Fedora

1. Install Clang or GCC
1. Install CMake
1. Install dependencies: `sudo dnf install boost-devel SDL2-devel glew-devel openal-soft-devel libmad-devel ffmpeg-devel wxGTK3-devel`
1. Create a *build* directory inside the project directory and *cd* into it
1. Generate Makefiles: `cmake ..`

### openSUSE

Build from source or install [this](https://build.opensuse.org/package/show/home:mnhauke:games/reone) package.

## MacOS

1. Install Clang or GCC
1. Install CMake
1. Install Xcode Command Line Tools and Homebrew
1. Install dependencies: `brew install boost bjam sdl2 glew openal-soft mad ffmpeg wxwidgets gcc`
1. Add [these](#macos-zshrc) lines to your `~/.zshrc` file (optional, if all else fails)
1. Create a *build* directory inside the project directory and cd into it
1. Generate Makefiles: `cmake ..`

### .zshrc <a name="macos-zshrc"></a>

#### Apple M1

```
export PATH="$PATH:/opt/homebrew/bin:/opt/homebrew/opt/openal-soft/bin"
export CPPFLAGS="-I/opt/homebrew/include -I/opt/homebrew/opt/openal-soft/include"
export LDFLAGS="-L/opt/homebrew/lib -L/opt/homebrew/opt/openal-soft/lib -L/opt/homebrew/Cellar/ffmpeg/4.4_1/lib -L/opt/homebrew/Cellar/gcc/11.1.0_1/lib/gcc/11"
export PKG_CONFIG_PATH="$PKG_CONFIG_PATH:/opt/homebrew/lib/pkgconfig:/opt/homebrew/Cellar/sdl2/2.0.14_1/lib/pkgconfig:/opt/homebrew/opt/openal-soft/lib/pkgconfig:/opt/homebrew/Cellar/ffmpeg/4.4_1/lib/pkgconfig"
```

**Note**: replace library versions according to your system configuration