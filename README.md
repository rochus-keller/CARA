# Computer Aided Resonance Assignment (CARA)

CARA is a software application for the analysis of NMR spectra and computer aided resonance assignment which is particularly suited for biomacromolecules. Dedicated tools for backbone assignment, side chain assignment, and peak integration support the entire process of structure determination.
For more information about CARA please refer to the official website at http://cara.nmr.ch.

NOTE: This is the Qt5 branch which includes a minimal Qt3 compatibility layer (a subset of the one in Qt4) on top of Qt5. The Lua and Newmat sources are now part of NAF. Expat is no longer required.

## Download and Installation

The following precompiled versions are available at this time:

- [Windows AMD64](http://software.rochus-keller.ch/CARA_win64.zip)
- [Linux x86_64](http://software.rochus-keller.ch/CARA_linux_x64.tar.gz)

Just download, unpack and run. 

See http://cara.nmr.ch/doku.php/cara_downloads for other precompiled versions.

## How to Build CARA

### Preconditions

This CARA version requires Qt5 or [LeanQt](https://github.com/rochus-keller/LeanQt). It compiles and runs on both 32 and 64 bit systems.

The source tree also includes documentation and build instructions.

### Build Steps
Follow these steps if you inted to build CARA yourself (don't forget to meet the preconditions before you start):

#### Qt5 build

1. Create a directory; let's call it BUILD_DIR
2. Download the CARA source code from https://github.com/rochus-keller/CARA/archive/refs/heads/qt5.zip and unpack it to the BUILD_DIR; rename the new directory to "CARA".
3. Download the NAF source code from https://github.com/rochus-keller/NAF/archive/refs/heads/qt5.zip and unpack it to the BUILD_DIR; rename the new directory to "NAF".
7. Goto the BUILD_DIR/CARA subdirectory and execute `QTDIR/bin/qmake Cara2.pro` (see the Qt documentation concerning QTDIR).
8. Run make; after a couple of minutes you will find the executable in the tmp subdirectory.

Alternatively you can open Cara2.pro using QtCreator and build it there.

#### LeanQt BUSY build

1. Create a directory; let's call it BUILD_DIR
2. Download the CARA source code from https://github.com/rochus-keller/CARA/archive/refs/heads/qt5.zip and unpack it to the BUILD_DIR; rename the new directory to "CARA".
3. Download the NAF source code from https://github.com/rochus-keller/NAF/archive/refs/heads/qt5.zip and unpack it to the BUILD_DIR; rename the new directory to "NAF".
1. Download https://github.com/rochus-keller/LeanQt/archive/refs/heads/master.zip and unpack it to the BUILD_DIR directory; rename the resulting directory to "LeanQt".
1. Download https://github.com/rochus-keller/BUSY/archive/refs/heads/master.zip and unpack it to the BUILD_DIR directory; rename the resulting directory to "build".
1. Open a command line in the "build" directory and type `cc *.c -O2 -lm -o lua` or `cl /O2 /MD /Fe:lua.exe *.c` depending on whether you are on a Unix or Windows machine; wait a few seconds until the Lua executable is built.
1. Now type `./lua build.lua ../CARA` (or `lua build.lua ../CARA` on Windows); wait until the CARA executable is built; you find it in the output subdirectory.

Instead of the command line you can run the build using [LeanCreator](https://github.com/rochus-keller/LeanCreator) which uses multiple cores and thus builds faster.

## Support

If you need support or would like to post issues or feature requests please use [the issue list on Github](https://github.com/rochus-keller/CARA/issues)

Documentation is available under http://cara.nmr.ch/doku.php/cara_documentation. 


