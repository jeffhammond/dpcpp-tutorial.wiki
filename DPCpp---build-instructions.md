# ALCF ThetaGPU

This is documentation for building DPC++ on the [ThetaGPU](https://www.alcf.anl.gov/support-center/theta/theta-thetagpu-overview#theta-gpu) system.

## Prerequisites

1. Install CMake 3.14+.  I recommend using the [pre-built binaries](https://cmake.org/download/).
2. Install [Ninja](https://ninja-build.org/).

## Environment

You need internet access to build DPC++ because the build system downloads dependencies during both the configure and compile steps.
1. `qsub -I -n 1 -A ${PROJECT} -t 6:00:00 --attrs pubnet=true`

## Build

1. `export CC=/usr/bin/gcc ; export CXX=/usr/bin/g++`
2. `python3 ./builtbot/configure.py --cuda`
3. `python3 ./builtbot/compile.py`