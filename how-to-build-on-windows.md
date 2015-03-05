It is harder to build blinky on windows thaN it is on a unix system.  Here are some steps:

1. Get MinGW installer, and install the following with the package manager:
  - gcc
  - lua
  - sdl2
1. Install msys
1. Add mingw/bin and msys/bin to system path
1. Open msys/bin/msys to open command line
1. in the repo run `build.sh`