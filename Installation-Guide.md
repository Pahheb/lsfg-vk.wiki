The current version of lsfg-vk is installed as a Vulkan layer. If you don't know what that means, that is totally fine, just follow the instructions carefully.

>[!CAUTION]
> The build process changes a lot. Make sure you re-read this document before updating the project and also make sure to read the "Cleaning up previous versions" section at the end.

## Installing lsfg-vk

### Preparing your system

Before you can compile lsfg-vk, you will need to install the following components:
- Traditional build tools, including **sed** and **git**.
- **Clang** compiler (compiling with GCC is not currently supported) 
- Vulkan headers
- **CMake**, **meson** and **ninja** build systems
- **SDL2** or **SDL3** or **GLFW** (for DXVK’s WSI backends)
- **glslang** (provides `glslangValidator`)

On an Arch Linux-based systems, the following command would install everything that is required:
```bash
$ sudo pacman -S base-devel clang llvm vulkan-headers cmake meson ninja git sdl2 glslang
```

If you're building on the Steam Deck, you might encounter some more issues due to the stripped nature of SteamOS. Try reinstalling essential system packages, or build from another Linux machine entirely.

### Obtaining Lossless Scaling and lsfg-vk

Download Lossless Scaling on Steam and switch to the `legacy_2.13` branch in the settings.\
Then, download lsfg-vk using the terminal:
```bash
$ git clone --depth 1 https://github.com/PancakeTAS/lsfg-vk
$ cd lsfg-vk
```

### Compiling lsfg-vk

Here's a list of variables influencing the build process:

|CMake Variable|Recommended Value|Description|Requirement|
|-|-|-|-|
|CMAKE_BUILD_TYPE|Release|When set to "Debug", further logging is enabled and debug symbols are included in the build. This is useful for debugging issues.|**Required**
|CMAKE_INSTALL_PREFIX|`~/.local`|Changes where the program is installed to. If you want a system-wide build you can change it to `/usr` or `/usr/local`, but this is not recommended.|**Required**
|CMAKE_INTERPROCEDURAL_OPTIMIZATION|ON|Enables LTO. This drastically reduces the filesize and improves performance by a tad bit. LTO can also lead to issues, so turn it off if you encounter any.|Recommended
|CMAKE_CXX_CLANG_TIDY|""|Disables clang-tidy. Skips code review/analysis, which you don't need..|Recommended

The recommended way to build is this:
```
$ cmake -B build -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=~/.local \
    -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=ON \
    -DCMAKE_CXX_CLANG_TIDY=""
$ cmake --build build
```

Finally, type this to install the project:
```
$ cmake --install build
```

Make sure the files are installed by running these two commands and comparing the output to mine:
```
$ file ~/.local/share/vulkan/implicit_layer.d/VkLayer_LS_frame_generation.json
(...)/VkLayer_LS_frame_generation.json: JSON text data
$ file ~/.local/lib/liblsfg-vk.so                                              
(...)/liblsfg-vk.so: ELF 64-bit LSB shared object, x86-64, version 1 (SYSV), dynamically linked (...)
```

If they are not, go back to the build commands, examine their output and ask for help in the LS discord (do not create a GitHub issue for this!).

### Checking if it works

Next, let's try running the famous vkcube example with frame generation. Make sure it is installed:
```bash
$ sudo pacman -S vulkan-tools # on Arch Linux-based systems
```

Run the program normally and make a mental note of how quickly the cube spins:
```
$ vkcube
# (stop it with ctrl-c in the terminal, or Escape in the window)
```

Next, run it with 4x FG and see if the cube spins slower:
```
$ ENABLE_LSFG=1 LSFG_MULTIPLIER=4 vkcube
```

If you don't have Lossless Scaling in the default Steam path, specify the Lossless.dll path like this:
```
(...) LSFG_DLL_PATH="/path/to/Lossless Scaling/Lossless.dll" vkcube
```

If it spins slower, it absolutely works. If it doesn't, move to the troubleshooting page.

## Cleaning up previous versions

As the build process has changed, some leftover files may hinder the project from working. It's always good to clean up your old files.

Before building an updated repository, always delete the build directory:
```
# inside of the lsfg-vk directory
$ rm -rf build
```

If you've installed previous versions, follow the next two guides.

### If you installed the original LD_PRELOAD version.

In the original version you had to specify a path yourself.\
If you chose to use `~/.lsfg-vk` for example, delete that directory.\
If you installed to `/usr` or `/usr/local`, you will need to find and delete these files within `lib`:
```
liblsfg-vk.so
liblsfg-vk-gen.so
libpe-parse.so
libdxvk_d3d11.so.0
libdxvk_dxgi.so.0
libdxbc.so
```

### If you installed the newer, Vulkan layer version.

If the last version you installed was insatlled prior to this Wiki page existing, you will need to delete the explicit layer installed by CMake.\
Once again, if you installed to the default path `~/.local`, delete the following files:
```
~/.local/share/vulkan/explicit_layer.d/VkLayer_LS_frame_generation.json
~/.local/lib/liblsfg-vk.so
```

If you installed to somewhere else, simply replace the `~/.local/` part, with where you actually installed to.
