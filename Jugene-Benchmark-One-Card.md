Testing the current Hybrid code on Jugene I've come to the following results when running on just one compute card. All results are in Mflops from the benchmark application. The local lattice size is chosen to be 2x24x24x24 with j_max preset to 2048. MPI-parallelisation is in 1 dimension only. All these results are from one run only so there could be statistical anomalies present.

## disable-halfspinor

### 4 MPI tasks (-np 4 -mode VN)
645 / 771 (nocom)

Bandwidth ~ 548 MB/s

### 2 MPI tasks / 2 OMP threads (-np 2 -mode DUAL, ompnumthreads=2)
157 per task, 78 per thread (!!)  /  762 per task, 381 per thread (nocom)

Bandwidth ~ 25 MB/s

There seems to be significant overhead in the "pragma omp single" sections as suggested by the nocom result. But also the per-task performance seems very low. Extrapolating from results on intel machines it seems like we should see roughly 1350 Mflops / MPI task in DUAL mode. It could be that the threads are not properly created. 

### 2 MPI tasks / 1 OMP thread (-np 2 -mode DUAL, ompnumthreads=1)
157 per task / 762 per task (nocom)

Bandwidth ~ 27 MB/s

Something seems to be wrong with the threading in DUAL mode. The 2/2 benchmark should have been faster!

### 2 MPI tasks / 1 OMP thread (-np 2 -mode VN, ompnumthreads=1)
152 per MPI task / 738 (nocom)

Bandwidth ~ 27 MB/s

Something in the interplay of OpenMP with MPI is causing severe slowdown.


### 4 MPI tasks / 1 OMP thread (-np 4 -mode VN, ompnumthreads=1)
152 / 738

Bandwidth ~ 27 MB/s

### 4 OMP threads (configure --enable-mpi, -np 1 -mode SMP, ompnumthreads=4)
243 (60 per thread) / 241 (60 per thread)

Bandwidth ~ measurement nonsensical since nocom was slower. (1 MPI task, no surprise)

### 4 OMP threads (configure --disable-mpi, llrun -np 1 -mode SMP, ompnumthreads=4)
This is a special test because it might show whether the coexistence of MPI and OpenMP is causing the severe slowdown.

Time out because bgl_wtime() returns 0 without MPI on the BGP. In the process of rewriting this to do a better job.



