Welcome to the VecMath wiki!

# Documentation

You can find the documentation on how to use the VecMath REPL shell here: [VecMath documentation](https://samynk.github.io/VecMath/)

# Build the C++ source.

VecMath is built with [CMake](https://cmake.org/), which makes it possible to build the C++ project on Windows and Linux.

Prerequisites to build:

* Installed version of **CMake**.
* **Compiler** present (gcc on Linux which should be a given or cl on Windows or any compiler that is supported by CMake).
* **git** command line tool to fetch the ANTLR project.

With CMake it is possible to create a build if you have a compiler installed on your operating system:

```
/VecMath/VecMathREPLCPP>mkdir Build
/VecMath/VecMathREPLCPP>cd Build
/VecMath/VecMathREPLCPP/Build>cmake ..
--> CMake output dependent on platform and found compiler
/VecMath/VecMathREPLCPP/Build>make
--> May take a while the first time.
```
