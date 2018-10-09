# QUDA

We use the ```develop``` branch of https://github.com/lattice/quda. The instructions have been compiled for commit hash ```712c4396c7d17b920277f66e680c6f9fb450f674```, keeping in mind that we will need to patch this slightly to add additional instantiations of block sizes for the restrictors and transfer operators, which are instantiated via the macros defined in ```include/launch_kernel.cuh```.

For QBIG, two versions of the library need to be compiled for our kepler (lnode02-lnode12) and pascal (lnode13-lnode15) nodes.

We first clone the QUDA source code and then create a build directory (outside of the source).

## Kepler

In the build directory, run the following to configure the build. The installation directory should be chosen such as to be able to differentiate GPU architectures (either ```sm_35``` or ```kepler``` would be appropriate choices)

```
#!/bin/bash
MPI_HOME=/opt/openmpi-2.0.2a1-with-pmi 
LD_LIBRARY_PATH=${MPI_HOME}/lib:${LD_LIBRARY_PATH} \
CXX=${MPI_HOME}/bin/mpicxx \
CC=${MPI_HOME}/bin/mpicc \
cmake \
-DCMAKE_INSTALL_PREFIX="${QUDA_INSTALLATION_DIRECTORY}" \
-DMPI_CXX_COMPILER=${MPI_HOME}/bin/mpicxx \
-DMPI_C_COMPILER=${MPI_HOME}/bin/mpicc \
-DQUDA_BUILD_ALL_TESTS=OFF \
-DQUDA_GPU_ARCH=sm_35 \
-DQUDA_INTERFACE_QDP=ON \
-DQUDA_INTERFACE_MILC=OFF \
-DQUDA_MPI=ON \
-DQUDA_DIRAC_WILSON=ON \
-DQUDA_DIRAC_TWISTED_MASS=ON \
-DQUDA_DIRAC_TWISTED_CLOVER=ON \
-DQUDA_DIRAC_NDEG_TWISTED_MASS=ON \
-DQUDA_DIRAC_CLOVER=ON \
-DQUDA_DYNAMIC_CLOVER=ON \
-DQUDA_DIRAC_DOMAIN_WALL=OFF \
-DQUDA_MULTIGRID=ON \
-DQUDA_DIRAC_STAGGERED=OFF ${PATH_TO_QUDA_SOURCE}
```

```
$ make -j12
```

will compile the code. Grab a cup of coffee, this takes about 20 minutes or so. Subsequently, QUDA must be installed

```
$ make install
```

## Pascal

The instructions are identical except that ```-DQUDA_GPU_ARCH=sm_60``` should be set.

# tmLQCD

Since everything has been merged, commit ```7b163ea795a3593f67c2268591107ac0c61bb752``` of https://github.com/etmc/tmLQCD is the commit of choice.

Configuration is done via:

```
$ cd ${TMLQCD_SOURCE_PATH}
$ autoconf
```

Then a build directory should be created (outside of the source directory). There, the following will configure the code.

## Kepler

```
LD_LIBRARY_PATH=/opt/openmpi-2.0.2a1-with-pmi/lib:${LD_LIBRARY_PATH} \
CC=/opt/openmpi-2.0.2a1-with-pmi/bin/mpicc \
CXX=/opt/openmpi-2.0.2a1-with-pmi/bin/mpicxx \
LD=/opt/openmpi-2.0.2a1-with-pmi/bin/mpicxx \
CFLAGS="-O3 -fopenmp -std=c99 -march=sandybridge -mtune=sandybridge" \
CXXFLAGS="-O3 -fopenmp -std=c++11 -march=sandybridge -mtune=sandybridge" \
LDFLAGS="-fopenmp -L/opt/openmpi-2.0.2a1-with-pmi/lib" \
${TMLQCD_SOURCE_PATH}/configure \
  --enable-halfspinor --enable-gaugecopy \
  --with-limedir=${PATH_TO_LIME_COMPILED_FOR_SANDYBRIDGE} \
  --with-lemondir=${PATH_TO_LEMON_COMPILED_FOR_SANDYBRIDGE} \
  --enable-mpi --with-mpidimension=4 --enable-omp \
  --disable-sse2 --disable-sse3 \
  --with-qudadir=${KEPLER_QUDA_INSTALLATION_DIRECTORY} \
  --enable-alignment=32 --with-lapack="-llapack -lblas" \
  --with-cudadir=/opt/cuda-8.0/lib64
```

## Pascal

```
LD_LIBRARY_PATH=/opt/openmpi-2.0.2a1-with-pmi/lib:${LD_LIBRARY_PATH} \
CC=/opt/openmpi-2.0.2a1-with-pmi/bin/mpicc \
CXX=/opt/openmpi-2.0.2a1-with-pmi/bin/mpicxx \
LD=/opt/openmpi-2.0.2a1-with-pmi/bin/mpicxx \
CFLAGS="-O3 -fopenmp -std=c99 -march=broadwell -mtune=broadwell" \
CXXFLAGS="-O3 -fopenmp -std=c++11 -march=broadwell -mtune=broadwell" \
LDFLAGS="-fopenmp -L/opt/openmpi-2.0.2a1-with-pmi/lib" \
${TMLQCD_SOURCE_PATH}/configure \
  --enable-halfspinor --enable-gaugecopy \
  --with-limedir=${PATH_TO_LIME_COMPILED_FOR_BROADWELL} \
  --with-lemondir=${PATH_TO_LEMON_COMPILED_FOR_BROADWELL} \
  --enable-mpi --with-mpidimension=4 --enable-omp \
  --disable-sse2 --disable-sse3 \
  --with-qudadir=${PASCAL_QUDA_INSTALLATION_DIRECTORY} \
  --enable-alignment=32 --with-lapack="-llapack -lblas" \
  --with-cudadir=/opt/cuda-8.0/lib64
```

