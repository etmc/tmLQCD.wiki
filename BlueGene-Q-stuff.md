I found this presentation very enlightening:

http://www.scribd.com/doc/81979623/30/Blue-Gene-Q-extra-MPI-communicators

Note that scalasca does not understand the conditional loop headers in my omp-final branch. Before trying to use scalasca they need to be removed in Hopping_Matrix (3 or 7 depending on halfspinor usage), clover.c and clover_leaf.c.  

**Also note that there seems to be a bug somewhere in the XLC specific OpenMP code because the HMC has no acceptance. This might be the culprit behind the low performance we've been seeing. However, I'm not sure where it could originate. I've removed the only XLC-specific statement from the half-spinor version (the disjoint pragma in deriv_Sb.c) and the code still shows no acceptance. The same code compiled on an intel machine works fine (at least for the small lattice sizes testable there) -> Could this be because we're assuming a certain network geometry which does not correspond to reality? (although it seems like the check exchange routines run through fine...)**

**In a comparative run I saw that the momenta energy is too high in the hybrid version. I will check this on a larger lattice on a different machine.**

Currently the best optimization results seem to come from "--with-alignment=32" and these OPTARGS:

    -O5 -qhot=level=1 -qstrict -qarch=qp -qtune=qp -qmaxmem=-1 -qsimd=auto -qsmp

although funnily enough, -O0 gives the same performance...

Initial scalasca runs of the benchmark executable seem to suggest that the MPI and OpenMP overheads on BG/Q are much lower than on any other architecture so far. Of course these are relative measurements and the indication could well change with improvements to single thread performance.

Here are some of the compiler intrinsic functions that we will probably need for optimising the Dirac operator for the Blue Gene/Q (compiler on juqueen is bgxlc or mpixlc, xlc is the frontend compiler):

add, subtract, multiply:

    d = vec_add(a, b);
    d = vec_sub(a, b);
    d = vec_mul(a, b);

multiply-add operations

    d = vec_nmadd(a, b, c); // d = a*b + c
    d = vec_nmsub(a, b, c); // d = a*b - c

load and store:

    d = vec_ld(a, b);
    d = vec_lda(a, b);
    d = vec_ld2(a, b);
    d = vec_lda2(a, b);
    vec_st(a, b, c);

cross multiply and multiply-add operations:

    d = vec_xmadd(a,b,c);

which does

    d[0] = (a[0] * b[0]) + c[0];
    d[1] = (a[0] * b[1]) + c[1];
    d[2] = (a[2] * b[2]) + c[2];
    d[3] = (a[2] * b[3]) + c[3];

and

    d = vec_xmul(a,b,c);

which does

    d[0] = (a[0] * b[0]); 
    d[1] = (a[0] * b[1]); 
    d[2] = (a[2] * b[2]); 
    d[3] = (a[2] * b[3]); 

and

    d = vec_xxcpnmadd(a, b, c);

which does

    d[0] = +(( a[1] * b[1] ) + c[0]);
    d[1] = -(( a[0] * b[1] ) + c[1]);
    d[2] = +(( a[3] * b[3] ) + c[2]);
    d[3] = -(( a[2] * b[3] ) + c[3]);

and

    d = vec_xxmadd(a, b, c);

which does

    d[0] =  ( a[1] * b[1] ) + c[0];
    d[1] =  ( a[0] * b[1] ) + c[1];
    d[2] =  ( a[3] * b[3] ) + c[2];
    d[3] =  ( a[2] * b[3] ) + c[3];

and

    d = vec_xxnpmadd(a, b, c);

which does

    d[0] =  -(( a[1] * b[1] ) + c[0]);
    d[1] =  +(( a[0] * b[1] ) + c[1]);
    d[2] =  -(( a[3] * b[3] ) + c[2]);
    d[3] =  +(( a[2] * b[3] ) + c[3]);

cores have 32 of 256 bit registers, and no other registers. You need to use

    __align(32)

statement for pointers and the new data type is `vector4double` and possibly 

    #pragma disjoint ...

in order to allow the vector unit to work.
vector4double can be used like a C native type, so you may write `a*b`, `a+b` ...

new feature: thread level speculation with compiler flag `-qsmp=speculative`

    #pragma speculative for
    #pragma speculative section

tries to optimise overhead and conflict probability.

new feature: transactional memory
