# Hello World

A C++20 console application for macOS and Linux.

## Build and run

Use CMake 3.16 or newer and a C++20 compiler such as Apple Clang, Clang, or GCC.
Run these commands from the project root using Make or Ninja as the build tool.

```sh
cmake -S . -B build
cmake --build build
./build/hello_world
```

Expected output

```text
Hello from my cross-platform development environment!
```

## Project structure

- `src/main.cpp` contains the program entry point and prints the greeting.
- `CMakeLists.txt` defines the executable and requires C++20 or newer.
- `build/` holds generated build files and the executable.
- `.gitignore` excludes build output, the local Python environment, and macOS metadata.
