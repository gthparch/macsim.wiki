## How to build Macsim with SST

The Structural Simulation Toolkit (SST) is a simulation framework designed by Sandia National Lab. It
was developed to explore innovations in highly concurrent systems where the ISA, microarchitecture, and memory interact with the programming model and communications system. More information about SST can be found at [SST-Website](https://sst-simulator.org/)

## Requirement

- Compiler
 * GCC with C++0x support
 * autotools

- Library
 * OpenMPI 1.8
 * Boost 1.56
 * Python devel

## Compile Configuration

SST and Macsim provides several environment variables that can configure the framework compiling.

-  CC:          C compiler command
-  CFLAGS:      C compiler flags
-  LDFLAGS:     linker flags, e.g. -L<lib dir> if you have libraries in a
              nonstandard directory <lib dir>
-  LIBS:        libraries to pass to the linker, e.g. -l<library>
-  CPPFLAGS:    (Objective) C/C++ preprocessor flags, e.g. -I<include dir> if
              you have headers in a nonstandard directory <include dir>
-  CXX:         C++ compiler command
-  CXXFLAGS:    C++ compiler flags
-  MPICC:       MPI C compiler command
-  MPICPP:      MPI C preprocessor command
-  MPICXX:      MPI C++ compiler command
-  MPICXXCPP:   MPI C++ preprocessor command
-  CPP:         C preprocessor
-  CXXCPP:      C++ preprocessor

More information about SST compiling can found be at [SST-website](https://sst-simulator.org)

## Building Steps
1. Obtain SST code from github

  ```sh
  $ git clone --recursive https://github.com/sstsimulator/sst.git
  ```
2. move macsim source code into sst/elements directory and rename it as __macsimComponent__

3. configure compiling environment accordingly
4. configure
 
  ```sh
  $ cd <sst top directory>
  $ ./autogen.sh
  $ ./configure --prefix=<sst install directory>  
  ```
5. compile

  ```sh
  $ make all -j4; make install
  ``` 


