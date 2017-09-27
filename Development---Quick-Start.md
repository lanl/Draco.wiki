# Obtaining the source code

To clone draco (read only access)

    $ git clone https://github.com/losalamos/Draco.git

# Compiling

## Prerequisites:

* [cmake-3.9 or later](https://cmake.org/download/) 
  * cmake must be in your PATH
* A modern C++ compiler (g++, icpc, pgCC, clang++, cl) that supports C++11.
* A modern Fortran compiler (gfortran, ifort)
* MPI (openMPI, mpich) that supports version 3.0 (openmpi 1.10 or later)
  * mpirun/mpiexec must be in your PATH
* [Random123](https://www.deshawresearch.com/downloads/download_random123.cgi)
  * export RANDOM123_INC_DIR=/some/path/Random123-1.08/include
* [Gnu Scientific Library](http://www.gnu.org/software/gsl/)
  * gsl-config must be in your PATH
* python 2/3

Only needed for testing:
* [numdiff](https://www.nongnu.org/numdiff)
  * numdiff must be in your PATH

## Configure:
* Use a separate build directory
```
    $ mkdir build
    $ cmake ../Draco.git
```

Optional components:

* Additional libraries will be built if certain features are available in the build environment:
  * `lapack_wrap` will be built if [LAPACK](http://www.netlib.org/lapack) or equivalent is available.
  * `cdi_eospac` will be built if [LANL's libeospac](http://www.lanl.gov/org/padste/adtsc/theoretical/physics-chemistry-materials/sesame-database.php) is available.
  * `device` will be built if the CUDA toolkit is available and the build machine has a GPU.
  * `plot2D` will be built if the Grace headers and library are found.
  * `compton` will be built if the CSK libraries are found.

## Build:
```
   $ make
```

## Test:
```
   $ ctest
```

## Install:
```
   $ make install
```
