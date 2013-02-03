**Running on BG/Q**

I obtain best performance when using SPI plus overlapping communication and computation. Please make sure you use

    runjob  --envs "MUSPI_NUMINJFIFOS=8" --envs "MUSPI_NUMRECFIFOS=8" --envs "MUSPI_NUMBATIDS=2" --ranks-per-node 1

to have enough resources for SPI and MPI together. Moreover, use `OMP_NUM_THREADS=64`.

I see a strong dependence on the mapping option. It works best if I chose `--mapping EABCDT`. This is for FERMI and might be different on another machine.

**Latest Results for tmLQCD BG/Q performance**

