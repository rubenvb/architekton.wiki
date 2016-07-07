# The Architekton Project

## What is Architekton?

Architekton is the master builder.
It builds your software reliably, and fast!

## Planned features

Note that some of the below features are either work-in-progress or planned. Ambrosia will support:

* GNU, LLVM, Microsoft, Intel and other toolchains supported.
* Cross-compiling by GNU/LLVM triple and toolchain prefix
* External dependencies through transparent `--with-<dependency>[=<location>]`.
* `pkg-config` support.
* Parallellized build process, across computers
* Ninja-quick rebuilds.
* Header dependency tracking for toolchains supporting include file dependency output (GNU, Intel, Microsoft, LLVM all support this).
* C, C++, Fortran, Java... source support
* Support for x86, AMD64, ARM, ...

And all this in a human readable, yet swift-parseable project file format.

## Current status

This project is in early development, and any help and input is much appreciated.
It will be Done When It's Done®, so no asking for release dates.
If you can't figure out how to build it, feel free to ask, but it's quite easy `;)`

# Contents

1. Architecture: from blueprints to polished projects

2. Project file syntax

3. Guts and glory: the gory internals 
