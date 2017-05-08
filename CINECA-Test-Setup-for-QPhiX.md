# Observed Problems

The performance of the QPhiX library is not as good as expected.

## Single Node Performance

The single node performance is lacking in comparison to other KNL systems. The following chart shows the single node performance on a single KNL. It uses one MPI rank, 64×4 OpenMP threads with a lattice size of 48³×96. The system *DEEP-ER* is a KNL 7230 machine in Jülich, *Marconi A2* is the KNL 7250 machine, of course.

![](https://i.imgur.com/sFjaMEI.png)

One can see that the performance with the exact same setup is worse. Both have used the Intel C++ 17 compiler, both use the Intel MPI implementation.

During the KNL meeting at Cineca in Casalecchio di Reno in March 2017, Peter Labus and Martin Ueding have given a talk which contained the above diagram. Another speaker from Jülich commented that the DEEP-ER uses water cooling whereas Marconi A2 has air cooling. Other people have said that there were thermal issues and that the clock speed has been lowered.

## Multi Node Performance

The strong scaling does not work as expected, either. We have run 270 jobs with various lattice sizes and number of MPI ranks. In each case we have used 68×4 OpenMP threads. QPhiX supports various 4D domain decompositions (more about that below). We have tried all possible ones have have found a significant difference between good and bad decompositions. Below are the best results for a particular number of nodes.

![](https://i.imgur.com/penDZ6s.png)

One would expect a straight line from the origin, the actual results are rather unsatisfying.

# Test Setup

## Installing the Software

For the tests one need to compile QPhiX and its dependencies QDP++ and libxml2. Easiest is to use the [bootstrap script](https://github.com/martin-ueding/chroma-auxiliary-scripts/blob/master/compilation/bootstrap-marconi.sh). That will load the appropriate compiler module, download and install all the dependencies.

## Testing Parameters

Physical options:

- Lattice size: 48³×96
- Precision: `double`, `float`

Single node options:

- SoA length: 4, 8
- SMT Threads: 4
- Blocking: `-by 4 -bz 4`
- Paddung: `-pxy 1 -pxyz 0`

Multi node options:

- Up to 72 nodes
- Geometries **TODO**