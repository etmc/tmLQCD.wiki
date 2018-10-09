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

Subsequently, QUDA must be installed

```
$ make install
```

## Pascal

The instructions are identical except that ```-DQUDA_GPU_ARCH=sm_60``` should be set.


