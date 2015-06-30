# What is a blueprint?

Architekton uses blueprint files to assemble its knowledge of various platforms and build tools.
These are the core files that provide a high-level description of how build commands are built up and what exactly is passed to the compiler/linker drivers (programs).
They will also provide a description of various extensions, e.g. Qt support.

# What is the structure of a blueprint file?

> The structure is subject to change, as features get added or changed for the sake of implementation and usability simplicity.

Comments, as in `architekton.txt` files, begin with `#` and run until the end of the line.

`provides` and `requires` allow for specifying dependencies. Currently, `provides` is ignored and `requires` triggers the filenames of the form `<required-blueprint>.blueprint.txt` to be loaded before the rest of the current blueprint is loaded. `provides` will in time provide a mechanism so that the filenames won't matter, and instead, all blueprint files will be searched for a relevant `provides` line.

The full platform-toolchain information is specified in blueprint files:
 - [[architecture]]
 - [[OS]]
 - [[language]]
 - [[toolchain]]
 - ...