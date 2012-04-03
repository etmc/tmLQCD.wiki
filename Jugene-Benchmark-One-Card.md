Testing the current Hybrid code on Jugene I've come to the following results when running on just one compute card. All results are in Mflops from the benchmark application. The local lattice size is chosen to be 2x24x24x24 with j_max preset to 2048. MPI-parallelisation is in 1 dimension only. All these results are from one run only so there could be statistical anomalies present.

## disable-halfspinor

### 4 MPI tasks (VN mode)
645 / 771 (nocom)

Bandwidth ~ 548 MB/s

### 2 MPI tasks / 2 OMP threads (DUAL mode)
157 per task, 78 per thread (!!)  /  762 per task, 381 per thread (nocom)

Bandwidth ~ 25 MB/s

There seems to be significant overhead in the "pragma omp single" sections as suggested by the nocom result. But also the per-task performance seems very low. Extrapolating from results on intel machines it seems like we should see roughly 1350 Mflops / MPI task in DUAL mode. It could be that the threads are not properly created. 

### 2 MPI tasks / 1 OMP thread (DUAL mode)
157 per task / 762 per task (nocom)

Bandwidth ~ 27 MB/s

Something seems to be wrong with the threading in DUAL mode. The 2/2 benchmark should have been faster!

### 4 OMP threads (--enable-mpi, llrun -np 1 -mode SMP)
243 (60 per thread) / 241 (60 per thread)

Bandwidth ~ measurement nonsensical since nocom was slower. (1 MPI task, no surprise)

### 4 OMP threads (--disable-mpi, llrun -np 1 -mode SMP)
Times out for some reason!



