The following instruction refers to configure quda and the quda_work branch in tmlqcd on JUWELS.

The following modules have to be loaded (dated 30.01.2019)

module load GCCcore/.7.3.0 <br />
module load MVAPICH2/2.3-GDR <br />
module load flex/2.6.4 <br />
module load CMake/3.13.0 <br />
module load CUDA/9.2.88 <br />

Configuring and compiling the devel branch of lattice/quda:

#!/bin/bash
cmake \\\
-DCMAKE_INSTALL_PREFIX="${PROJECT_chbn28}/hbn28d/libs/quda_gcc7.3.0_mvapich" \\\
-DQUDA_BUILD_ALL_TESTS=OFF \\\
-DQUDA_GPU_ARCH=sm_70 \\\
-DQUDA_INTERFACE_QDP=ON \\\
-DQUDA_INTERFACE_MILC=OFF \\\
-DQUDA_MPI=ON \\\
-DQUDA_DIRAC_WILSON=ON \\\
-DQUDA_DIRAC_TWISTED_MASS=ON \\\
-DQUDA_DIRAC_TWISTED_CLOVER=ON \\\
-DQUDA_DIRAC_NDEG_TWISTED_MASS=ON \\\
-DQUDA_DIRAC_CLOVER=ON \\\
-DQUDA_DYNAMIC_CLOVER=ON \\\
-DQUDA_DIRAC_DOMAIN_WALL=OFF \\\
-DQUDA_MULTIGRID=ON \\\
-DQUDA_DIRAC_STAGGERED=OFF /p/scratch/chbn28/hbn28d/code/quda

After installing quda with make we build the tmlqcd library using the following configure file

MKLROOT=/gpfs/software/juwels/stages/2018b/software/imkl/2019.0.117-pmvapich2c-2018b-GDR/mkl \\\
CC=mpicc CXX=mpic++  \\\
  CFLAGS="-O3 -fopenmp -std=c99 -m64 -I${MKLROOT}/include " \\\
  CXXFLAGS="-O3 -fopenmp -std=c++11 " \\\
  LDFLAGS="-fopenmp"\\\
  ${HOME}/juwels/code/tmlqcd/configure \\\
  --with-limedir=/p/home/jusers/pittler1/juwels/build/lime \\\
  --with-mpidimension=4 --enable-omp --enable-mpi \\\
  --disable-halfspinor --enable-gaugecopy \\\
  --enable-alignment=64 \\\
  --disable-sse2 --disable-sse3 \\\
  --with-qudadir=/p/project/chbn28/hbn28d/libs/quda_gcc7.3.0_mvapich \\\
  --with-cudadir="/gpfs/software/juwels/stages/2018b/software/CUDA/9.2.88/" \\\
  --with-lapack="-Wl,--start-group ${MKLROOT}/lib/intel64/libmkl_intel_lp64.a ${MKLROOT}/lib/intel64/libmkl_gnu_thread.a ${MKLROOT}/lib/intel64/libmkl_core.a -Wl,--end-group -lgomp -lpthread -lm -ldl"

