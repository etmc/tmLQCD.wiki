I was recently (26.06.2013) granted access to a Xeon Phi machine at CSC in Finland. This page documents my efforts to get the code running in the various modes and some benchmarks.

### Compilation

One first needs to adjust configure.in to enable 64 byte alignment. Also, I was unable to make the zheev test work so I just disabled it.

In Finland, this seems to build a native MIC application with OpenMP:

```
../configure --enable-omp --disable-mpi --enable-gaugecopy --disable-halfspinor --enable-alignment=64
 --with-limedir=/home/users/bartek/local_mic_native --with-lapack="-L/share/apps/intel/mkl/lib/mic 
-lmkl_lapack95_lp64 -lmkl_blas95_lp64 -lmkl_intel_lp64 -lmkl_intel_thread -lmkl_core -liomp5 -lpthread 
-lifcore" F77=ifort LIBS="-L/share/apps/intel/mkl/lib/mic -lifcore"
 CC="/share/apps/intel/composer_xe_2013.3.163/bin/intel64_mic/icc -mmic"
```

### Running

In interactive mode, this seems to run a job:

```
PHI_KMP_AFFINITY="verbose,compact" PHI_KMP_PLACE_THREADS=60c,3t PHI_OMP_NUM_THREADS=180  MIC_PPN=1 MIC_OMP_NUM_THREADS=180 srun -v -N 1 /home/users/bartek/code/tmLQCD/build_mic_native_openmp/benchmark
```

Still investigating whether it is correct to do so...

### Performance

Performance is absolutely abysmal:

```
# Instructing OpenMP to use 240 threads.
# The code was compiled with -D_GAUGE_COPY

# The number of processes is 1 
# The lattice size is 48 x 24 x 24 x 24
# The local lattice size is 48 x 24 x 24 x 24
# benchmarking the even/odd preconditioned Dirac operator
# The lattice is correctly mapped by the index arrays

# The following result is just to make sure that the calculation is not optimized away: 8.533125e+02
# Total compute time 5.241630e-02 sec, variance of the time -nan sec. (2048 iterations).
# Communication switched on:
# (30677 Mflops [64 bit arithmetic])
# Mflops per OpenMP thread ~ 127
```

but this is probably due to a lack of autovectorization...

A kernel with AVX inlines would probably make this substantially faster (note, multiply-add is available!). One also has to keep in mind that the SIMD unit requires 64 byte alignment! Decreasing the number of threads decreases total performance so running at the maximum 240 seems to be optimal, at least for this memory load. The theoretical maximum when not in L2 cache (which is essentially impossible in pure OpenMP mode because it is only 30 MB (512KB per thread!) ) should be less than 200 GFlop/s.

When I reduce the lattice size to 12^4 so that the working set fits into L2, performance does not go up, indicating that we either have a massive overhead somewhere, or that we're simply not vectorizing and this is the performance without the possible x8 speedup from SIMD.