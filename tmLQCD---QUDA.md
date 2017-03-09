# Machines
## Jureca

The default (GPU) modules on Jureca don't seem to work very well, use the following set:

```
CUDA/8.0.44 GCCcore/.5.4.0  binutils/.2.27 GCC/5.4.0 Bison/.3.0.4 \
MVAPICH2/2.2-GDR flex/2.6.0 ncurses/.6.0  CMake/3.6.2 \
OpenBLAS/0.2.19-LAPACK-3.6.1
```

This allows you to compile QUDA with the MG enabled. Use ```/usr/bin/g++``` as a host compiler. For whatever reason, if you use mpicxx as a host on Jureca, things start breaking (linking errors, libraries that cannot befound, etc..). An alternative might be to use ```/usr/local/software/jureca/Stages/2016b/software/GCCcore/5.4.0/bin/g++``` to get a more consistent setup.


For tmLQCD, we still need to figure out if we can use the Intel compiler at the same time. For now, this configure line gets it built with GCC:

```
${path_to}/configure --enable-halfspinor --enable-gaugecopy \
--with-limedir=${path_to}/lime --enable-mpi --with-mpidimension=4 \
--enable-omp --disable-sse2 --disable-sse3 --enable-alignment=32 \
--with-lapack="-lopenblas" F77=gfortran CC=mpicc CXX=mpicxx \
--with-qudadir=${path_to}/quda/build \
--with-cudadir=/usr/local/software/jureca/Stages/2016b/software/CUDA/8.0.44 \
LDFLAGS=-lcuda
```
### Notes

 * OpenBlas used for MAGMA ease of building

