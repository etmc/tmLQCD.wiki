**Running on BG/Q**

I obtain best performance when using SPI plus overlapping communication and computation. Please make sure you use

    runjob  --envs "MUSPI_NUMINJFIFOS=8" --envs "MUSPI_NUMRECFIFOS=8" --envs "MUSPI_NUMBATIDS=2" --ranks-per-node 1

to have enough resources for SPI and MPI together. Moreover, use `OMP_NUM_THREADS=64`.

I see a strong dependence on the mapping option. It works best if I chose `--mapping EABCDT`. This is for FERMI and might be different on another machine.

**Latest Results for tmLQCD BG/Q performance**

The latest performance numbers are summarised in the following plot:

[performance](http://www.itkp.uni-bonn.de/~urbach/qpxspimap.pdf)

The performance is shown as a function of the local lattice extend, which is identical in all directions. * **plain C** is the original C version of the code
* **QPX** is the QPX version with communication switched off
* **QPX+MPI** is the QPX version with MPI communication
* **QPX+SPI** is the QPX version with SPI communication
* **QPX+SPI+EABCDT** is the QPX version with SPI communication and `--mapping EABCDT`

Best performance is with 12^4 local lattice 24% of peak. All performance numbers are in double precision.