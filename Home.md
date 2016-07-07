Welcome to the architekton Wiki. This project is currently in its infancy, and therefore the information you find here may be incomplete, incorrect or out of date.

# Goals

> Master builder. Builds your software reliably and fast.

Architekton strives to:

 - obliterate custom build systems in both usability, speed, and simplicity
 - work for a large amount of languages/frameworks/platforms
 - entertain the author

Specifically, this means:

 - support for Windows/Linux/OS X/iOS/Android
 - C,C++,Fortran, and in a later stage C#, java, and many more
 - upstream support for major toolchains
 - platform and toolchain independent project files (as much as possible)
 - integration with native facilities such as pkgconfig/NuGet/environment variables.
 - built-in support for popular frameworks such as Qt/CUDA.
 - IDE integration

As I am well aware, this is a huge 7-point list. It goes without saying all help is welcome.

# Roadmap

## 0.0.1
 - Build and be capable of building itself on Windows, with the GNU toolchain.
 - Have basic functionality as described on the current wiki

## 0.1.0
 - Fix the bugs in 0.0.1.
 - Expand to GCC on Linux.
 - Expand to MSVC and Clang compilers on Linux and Windows.
 - Skip command generation and execution for object files of which the source file is older than the object file. Scanning `#include`s is for much later.

## 0.2.0
 - Add basic install and packaging functionality for Windows and Linux.
 - Add external dependency specification. This includes pkgconfig support.

## 0.3.0
 - Add basic test functionality.
 - Update wiki to reflect architecton's awesomeness.

## 0.4.0
 - Advanced install and packaging functionality. This includes:
   - Seperate source, binary, library, development (headers+import lib), debug and documentation packages
   - Support for any or all of these: zip, deb (Debian and Ubuntu), msi (hopefully native VS installers, otherwise NSIS installers), tar.*
   - Different install directories for binary, library, header, documentation and debug files.
   - Random renaming and symlinking functionality for eg *.so files.

## 0.5.0
 - Initial Mac support. Need to get a [HM]ac(k)intosh first.

## ...

# Release versions

## 1.0.0
 - Be buggy as hell. This is not a goal, but a probable fact.
 - Be tested and usable on Mac with GCC and Clang.
 - Support GNU, Clang, MSVC toolchains on Windows, Linux and Mac on AMD64 and x86 architectures.

## 1.1.0
 - Add tons of new platforms and architectures. This requires the necessary info on compile and link options.
 - Add fancy "if a header changed, recompile all files including that header" functionality.

## 2.0.0
 - Conquer the world.
 - This is not a joke.