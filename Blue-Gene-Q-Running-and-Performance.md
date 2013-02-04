## Running on BG/Q

I obtain best performance when using SPI plus overlapping communication and computation. Please make sure you use

    runjob  --envs "MUSPI_NUMINJFIFOS=8" --envs "MUSPI_NUMRECFIFOS=8" --envs "MUSPI_NUMBATIDS=2" --ranks-per-node 1

to have enough resources for SPI and MPI together. Moreover, use `OMP_NUM_THREADS=64`.

I see a strong dependence on the mapping option. For a 512 node partition with a 48^3x96 global volume it works best if I chose `--mapping EABCDT`, because that is 2x4x4x4x4=8x4x4x4.

## Getting the Mapping right

There is an evironment variable called `LOADL_BG_SHAPE` which gives the dimensions in the form `AxBxCxDxE`. From this variable one can deduce the correct mapping for runjob. So, `E=2` always. A midplane has `AxBxCxD=4x4x4x4`. For any combination of midplanes one needs to properly match the input parameters `NrXprocs`, `NrYProcs` and `NrZProcs` and the resulting `NrTProcs` to the 5-dim torus of the machine.

(page 112 in BG redbook for converting core dump to proper file)

## Latest Results for tmLQCD BG/Q performance

The latest performance numbers are summarised in the following plot:

[performance](http://www.itkp.uni-bonn.de/~urbach/qpxspimap.pdf)

The performance is shown as a function of the local lattice extend, which is identical in all directions.
* **plain C** is the original C version of the code
* **QPX** is the QPX version with communication switched off
* **QPX+MPI** is the QPX version with MPI communication
* **QPX+SPI** is the QPX version with SPI communication
* **QPX+SPI+EABCDT** is the QPX version with SPI communication and `--mapping EABCDT`

Best performance is with 12^4 local lattice 24% of peak. All performance numbers are in double precision.