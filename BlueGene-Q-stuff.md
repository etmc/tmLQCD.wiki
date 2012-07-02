I found this presentation very enlightening:

http://www.scribd.com/doc/81979623/30/Blue-Gene-Q-extra-MPI-communicators

Note that scalasca does not understand the conditional loop headers in my omp-final branch. Before trying to use scalasca they need to be removed in Hopping_Matrix (XLC version), clover.c and clover_leaf.c.  

Currently the best optimization results seem to come from 

    -O5 -qhot=level=1 -qstrict -qarch=qp -qtune=qp -qmaxmem=-1 -qsimd=auto -qsmp



