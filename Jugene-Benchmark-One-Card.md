Testing the current Hybrid code on Jugene I've come to the following results when running on just one compute card. All results are in Mflops from the benchmark application. The local lattice size is chosen to be 2x24x24x24 with j_max preset to 2048. MPI-parallelisation is in 1 dimension only. All these results are from one run only so there could be statistical anomalies present.

The hybrid / OMP version of the code only compiles cleanly with **-O2** or **-O3 -qstrict**. (Just -O3 stalls in the IPA step and just sits there for hours, using more and more memory)

## disable-halfspinor

So far, the halfspinor version of the BG/X code does not seem to work with OpenMP

### 4 MPI tasks (-np 4 -mode VN)
645 / nocom: 771

Bandwidth ~ 548 MB/s

### 2 MPI tasks (-np 2 -mode VN)
N/A

### 2 MPI tasks / 2 OMP threads (-np 2 -mode DUAL, ompnumthreads=2)
469 per task (234 per thread)  / nocom: 1466 per task (766 per thread)

Bandwidth ~ 96 MB/s

There seems to be significant overhead in the "pragma omp single" sections as suggested by the nocom result. But also the per-task performance seems very low.

### 2 MPI tasks / 1 OMP thread (-np 2 -mode DUAL, ompnumthreads=1)
243 / nocom: 756

Bandwidth ~ 50 MB/s

### 2 MPI tasks / 1 OMP thread (-np 2 -mode VN, ompnumthreads=1)
239 / nocom: 749

Bandwidth ~ 49 MB/s

### 4 MPI tasks / 1 OMP thread (-np 4 -mode VN, ompnumthreads=1)

### 4 OMP threads (configure --enable-mpi, -np 1 -mode SMP, ompnumthreads=4)
874 (218 per thread) / nocom: 2916 (729 per thread) 

The bandwidth measurement is clearly nonsensical.

### 2 OMP threads (configure --enable-mpi, -np 1 -mode SMP, ompnumthreads=2)
457 (228 per thread) / nocom: 1495 (747 per thread)

The bandwidth measurement is clearly nonsensical.

### 1 OMP thread (configure --enable-mpi, -np 1 -mode SMP, ompnumthreads=1)
233 / nocom: 761

The bandwidth measurement is clearly nonsensical.

### 4 OMP threads (configure --disable-mpi, llrun -np 1 -mode SMP, ompnumthreads=4)
This is a special test because it might show whether the coexistence of MPI and OpenMP is causing the severe slowdown.

3331 (832 per thread)

It seems as though this is by far the fastest setup on one compute card, but I'm not sure how good the time measurement is since without MPI I'm forced to use clock() to measure the times.

### 2 OMP threads (configure --disable-mpi, llrun -np 1 -mode SMP, ompnumthreads=2)
This is to check whether we get a reasonable number when reducing the number of threads.

1594 (797 per thread)

### 1 OMP thread (configure --disable-mpi, llrun -np 1 -mode SMP, ompnumthreads=1)
As above.

808


