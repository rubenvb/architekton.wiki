# What is Architekton?

Architekton, the master builder, is a program (and library) to facilitate the building of all your software projects.
It is the natural evolution of my first trial build system, [Ambrosia](https://github.com/rubenvb/ambrosia), which was able to construct itself in the most basic of ways, along with building various Xiph related files as a test for its features. It was too limited by its hardcoded design of various parts, and architekton was born out of the need of extensibility.
Architekton project files provide a simple, efficient, and platform-agnostic description of the components of a project and its dependencies.
This allows for one simple, file to enable building with various tools on various platforms.
Therefore, Architekton is written in standard C++11, with OS-dependent code filled in with specific Win32 and POSIX code.

# Status

Architekton is under heavy development, and currently not in any usable state. You should, however, always be able to build it and if you want even write some code for it.

# Goals

1. Efficiency: Architekton must be fast: quick rebuilds, parallellized execution, ...
2. Simplicity: there should be no need to learn a new language to build your software.
3. Extensibility: Architekton should be extensible (through the [[blueprints system]]) without too many modifications to the source code (once established).

