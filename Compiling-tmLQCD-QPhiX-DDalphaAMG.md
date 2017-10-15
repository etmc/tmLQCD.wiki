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

Note that python/3.5_intel ***luckily*** includes Jinja2.

### QMP

```
$ cd ~/code/qmp
$ autoreconf
$ mkdir -p ~/build/qmp && cd ~/build/qmp
$ ~/code/qmp/configure \
  --prefix=${HOME}/local/qmp \
  --with-qmp-comms-type=MPI \
  CC=mpicc \
  CFLAGS=-std=c99

$ make -j10 && make install
```

### LIME

```
$ cd ~/code/c-lime
$ ./autogen.sh
$ mkdir -p ~/build/lime && cd ~/build/lime
$ ~/code/c-lime/configure \
  --prefix=$HOME/local/lime \
  CC=icc

$ make -j10 && make install
```

### LEMON

```
$ cd ~/code/lemon
$ autoreconf
$ mkdir -p ~/build/lemon && cd ~/build/lemon
$ ~/code/lemon/configure \
  --prefix=${HOME}/local/lemon \
  CC=mpicc

$ make -j10 && make install
```

### QPHIX

```
$ mkdir -p ~/build/qphix && cd ~/build/qphix
$ CXX=mpiCC \
CXXFLAGS="-xCORE-AVX2 -fma -std=c++11 -O3 -qopenmp" \
cmake -Disa=avx2  \
      -DQMP_DIR=${HOME}/local/qmp \
      -Dparallel_arch=parscalar \
      -Dhost_cxx=g++ \
      -Dhost_cxxflags="-std=c++11 -O3" \
      -Dtwisted_mass=TRUE \
      -Dtm_clover=TRUE \
      -Dclover=TRUE \
      -Drecursive_jN=10 \
      -Dtesting=FALSE  \
      -DCMAKE_INSTALL_PREFIX=${HOME}/local/qphix/avx2 ~/code/qphix

$ make -j10 && make install
```

### DDalphaAMG

Unfortunately, DDalphaAMG has no proper build system to allow out-of-source builds. Edit the ```Makefile``` as such:

* add ```PREFIX = ${HOME}/local/DDalphaAMG```
* change to ```CC = mpicc```
* for ```LIMEFLAGS``` and ```LIMELIB```, you can comment out the values
  * ```LIMEFLAGS=#-DHAVE_LIME -I$(LIMEDIR)/include```
  * ```LIMELIB=# -L$(LIMEDIR)/lib -llime```
  * you should actually provide ```LIMEDIR``` if you want to use the binaries that come with DDalphaAMG

In the source directory, then:

```
make -j10 && make install
```

### tmLQCD

The tmLQCD build system unfortunately does not do a proper installation (to be fixed at some point) and you should copy the resulting executables manually.

***IMPORTANT***: do do use ```autoreconf``` in the tmLQCD source directory. The tmLQCD build system is based on "incomplete" autotools support and the command will break your source directory.

```
$ cd ~/code/tmLQCD
$ autoconf         # see note above!!
$ mkdir -p ~/build/tmLQCD && cd ~/build/tmLQCD
$ ~/code/tmLQCD/configure \
  --with-limedir=$HOME/local/lime \
  --with-lemondir=$HOME/local/lemon \
  --with-qphixdir=$HOME/local/qphix/avx2 --with-qmpdir=$HOME/local/qmp \
  --with-DDalphaAMG=${HOME}/local/DDalphaAMG \
  --with-lapack=" -Wl,--start-group ${MKLROOT}/lib/intel64/libmkl_intel_lp64.a ${MKLROOT}/lib/intel64/libmkl_core.a ${MKLROOT}/lib/intel64/libmkl_intel_thread.a -Wl,--end-group -lpthread -lm -ldl" \
  --with-mpidimension=4 --enable-omp --enable-mpi \
  --disable-sse2 --disable-sse3 \
  --enable-halfspinor --enable-gaugecopy \
  CC=mpicc CXX=mpiCC F77=ifort \
  CFLAGS="-O3 -std=c99 -qopenmp -xCORE-AVX2 -fma" \
  CXXFLAGS="-O3 -std=c++11 -qopenmp -xCORE-AVX2 -fma" \
  LDFLAGS="-qopenmp

$ make -j10
```


