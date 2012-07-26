# Blue Gene Performance

Just to collect the current performance measures on the BG/Q we are seeing: We use 

* a volume of 64^4
* `bg_size = 32`

Hybrid version:
* using 4 threads per MPI process
* NrXProcs=8, NrYProcs=8, NrZProcs=2

Numbers are quoted per node:

1. MPI: 8704 Mflops
2. MPI + intrinsics: 12160 Mflops
3. MPI + OMP: 10048 Mflops
4. MPI + OMP + XLC prefetch: 12160 Mflops
5. MPI + OMP + intrinsics: 14528 Mflops

Note that the mapping of the machine was not yet optimised.