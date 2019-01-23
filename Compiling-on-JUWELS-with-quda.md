The following instruction refers to configure quda and the quda_work branch in tmlqcd on JUWELS.

The following modules have to be loaded (dated 23.01.2019)

module load Intel/2019.0.117-GCC-7.3.0
module load IntelMPI/2019.0.117
module load flex/2.6.4
module load imkl/2019.0.117
module load CMake/3.13.0
module load CUDA/9.2.88

Configuring and compiling the devel branch of lattice/quda:

#!/bin/bash
CXX=g++ \
CC=cc \
MPI_C=mpicc
MPI_CXX=mpicxx
cmake \
-DCMAKE_INSTALL_PREFIX="${HOME}/build/quda_develop" \
-DMPI_C_COMPILER=mpicc \
-DMPI_CXX_COMPILER=mpicxx \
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
-DQUDA_DIRAC_STAGGERED=OFF ${HOME}code/quda

After installing quda with make we build the tmlqcd library using the following configure file
CC=mpicc CXX=mpicxx F77=ifort \
  CFLAGS="-O3 -std=c99 -fopenmp " \
  CXXFLAGS="-O3 -std=c++11 -fopenmp " \
  LDFLAGS="-fopenmp"\
  ${HOME}/code/tmlqcd/configure \
  --with-limedir=${HOME}/build/lime \
  --with-mpidimension=4 --enable-omp --enable-mpi \
  --disable-halfspinor --enable-gaugecopy \
  --enable-alignment=64 \
  --enable-qphix-soalen=8 \
  --disable-sse2 --disable-sse3 \
  --with-qudadir=${HOME}/build/quda \
  --with-cudadir=/gpfs/software/juwels/stages/2018b/software/CUDA/9.2.88 \
  --with-lapack=" -Wl,--start-group ${MKLROOT}/lib/intel64/libmkl_intel_lp64.a ${MKLROOT}/lib/intel64/libmkl_core.a ${MKLROOT}/lib/intel64/libmkl_intel_thread.a -Wl,--end-group -lpthread -lm -ldl"



