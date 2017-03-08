# Machines
## Jureca

The default (GPU) modules on Jureca don't seem to work very well, use the following set:

```
CUDA/8.0.44 GCCcore/.5.4.0  binutils/.2.27 GCC/5.4.0 Bison/.3.0.4 \ 
MVAPICH2/2.2-GDR flex/2.6.0 ncurses/.6.0  CMake/3.6.2 \
OpenBLAS/0.2.19-LAPACK-3.6.1
```

This allows you to compile QUDA with the MG enabled. For tmLQCD, we still need to figure out if we can use the Intel compiler at the same time.
