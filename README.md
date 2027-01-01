# OpenGL Superbible 4th Edition Examples

This repository contains 13 standalone C examples from *OpenGL Superbible,
4th Edition*. The examples use the fixed-function pipeline and target the
legacy OpenGL API available with OpenGL 2.1-compatible implementations.

## Requirements

- CMake 3.16 or newer
- A C compiler (Visual Studio, GCC, or Clang)
- OpenGL development files
- GLUT on macOS, or FreeGLUT on Linux and Windows

On macOS, the examples use the system OpenGL and GLUT frameworks. On Linux and
Windows, install the OpenGL development files and FreeGLUT using the package
manager or toolchain appropriate for your system. For example, on Ubuntu:

```sh
sudo apt-get install freeglut3-dev libgl1-mesa-dev libglu1-mesa-dev
```

On Windows, install FreeGLUT with vcpkg (`vcpkg install freeglut:x64-windows`)
and pass the vcpkg toolchain file when configuring CMake.

## Configure and build

From the repository root, configure and compile all examples:

```sh
cmake -S . -B build
cmake --build build
```

For a Windows vcpkg installation, configure with its toolchain file (in
PowerShell):

```powershell
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE="$env:VCPKG_INSTALLATION_ROOT/scripts/buildsystems/vcpkg.cmake"
cmake --build build --config Release
```

To build only one example, pass its CMake target name. For example:

```sh
cmake --build build --target bounce
```

Available targets include `gl_rect`, `bounce`, `points_example`,
`points_size_example`, `lines_example`, `line_strips_example`,
`line_stippled_example`, `triangle_culling_example`, `polygon_stippling`,
`solid_and_outlined_star`, `opengl_single_buffered`, `opengl_scissor`, and
`stencil_test`.

The generated executable locations depend on the selected CMake generator and
build configuration.

## Clean the build

To remove generated build outputs while keeping the configured build directory:

```sh
cmake --build build --target clean
```

To remove the entire build directory and its CMake configuration:

```sh
cmake -E remove_directory build
```

Re-run the configure command after removing the build directory.
