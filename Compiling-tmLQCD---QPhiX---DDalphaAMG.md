# Required sources

As of 2017/10/15, the relevant repositories which need to be cloned are as follows:

```
git clone -b qphix_devel_hmc https://github.com/kostrzewa/tmLQCD
git clone -b TM2p1p1 https://github.com/sbacchio/DDalphaAMG
git clone -b tm_functor_merge_two-flav-mshift_backport https://github.com/kostrzewa/qphix
git clone https://github.com/etmc/lemon
git clone https://github.com/usqcd-software/c-lime
git clone https://github.com/usqcd-software/qmp
```

The branches of QPhiX, DDalphaAMG and tmLQCD should eventually end up in the various devel and/or master branches.

## SuperMUC

The restrictive firewall on SuperMUC is a real pain to work with. You should thus mirror your code directories on your local machine and then transfer them to SuperMUC.

### Modules

```
module load intel git cmake python/3.5_intel
```

We will be using the default Intel compiler (16.0) as well as IBM MPI.

Note that python/3.5_intel *luckily* includes Jinja2.

### QMP



