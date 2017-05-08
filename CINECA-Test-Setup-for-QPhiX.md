# Observed Problems

The performance of the QPhiX library is not as good as expected.

## Single Node Performance

The single node performance is lacking in comparison to other KNL systems. The following chart shows the single node performance on a single KNL. It uses one MPI rank, 64×4 OpenMP threads with a lattice size of 48³×96. The system *DEEP-ER* is a KNL 7230 machine in Jülich, *Marconi A2* is the KNL 7250 machine, of course.

![](https://i.imgur.com/sFjaMEI.png)

One can see that the performance with the exact same setup is worse. Both have used the Intel C++ 17 compiler, both use the Intel MPI implementation.

During the KNL meeting at Cineca in Casalecchio di Reno in March 2017, Peter Labus and Martin Ueding have given a talk which contained the above diagram. Another speaker from Jülich commented that the DEEP-ER uses water cooling whereas Marconi A2 has air cooling. Other people have said that there were thermal issues and that the clock speed has been lowered.

![](https://i.imgur.com/PNR2i6n.png)

## Multi Node Performance



The strong scaling does not work as expected:

![](https://i.imgur.com/penDZ6s.png)

# Test Setup

## Installing the Software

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