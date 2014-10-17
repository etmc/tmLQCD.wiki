The HLRN-III Cray XC30 Systems in Berlin and Hanover are described in detail here: [HLRN-III Hardware Summary](https://www.hlrn.de/home/view/System3/CrayHardware)

In the following a summary of how to compile and achieve good performance will be presented. The situation is complicated by the fact that one has to analyze the combinations of (MPI,OpenMP-MPI,ICC,CRAYCC).

# CRAYCC

The Cray compiler seems to offer the most painless set-up process because it is part of the default environment and seems to "just work". Whether it provides the fastest code remains to be seen, however!

## Compiling

You first need to compile lime and lemon, the compilation of which goes through without problems by specifying ```CC=cc``` in their configure steps.

The current test has been done without explicit inline SSE. There seems to be a peculiarity with the Cray compiler in that passing ```--disable-omp``` -- even though one is going to run with pure MPI in almost all cases -- causes the code to produce NaN and inf.

```
configure --enable-alignment=32 --enable-omp --disable-sse2 --disable-sse3 --enable-halfspinor --enable-gaugecopy --with-mpidimension=4 --with-limedir=/home/b/bbpkostr/libs/cray/lime --with-lemondir=/home/b/bbpkostr/libs/cray/lemon --with-lapack=-L/opt/cray/libsci/13.0.1/cray/83/ivybridge/lib CC=cc F77=ftn CFLAGS=-O3
```

With a little tweak to configure in which was submitted as a pull-request at 1400 on the 17th October 2014, SSE inline assembly seems to work also with the Cray compiler:

```
configure --enable-alignment=32 --enable-omp --enable-sse2 --enable-sse3 --enable-halfspinor --enable-gaugecopy --with-mpidimension=4 --with-limedir=$limedir --with-lemondir=$lemondir --with-lapack=-L/opt/cray/libsci/13.0.1/cray/83/ivybridge/lib CC=cc F77=ftn CFLAGS=-O3
```

## Running

## Performance

# ICC

## Compiling

This is not the default programming environment so it needs to be loaded first. Further, the Intel compiler is a bit temperamental in that it uses processor specializations throughout and requires the correct craype-[sandybridge/ivybridge/haswell] to be used for the CPU that it will be run on. This means that for running configure, which compiles and runs a number of small test programs, you need to load the CrayPE for Sandybridge. Note that at the time of writing I have not tried out whether Haswell (MPP2) requires the haswell PE (it probably does).

```
module swap PrgEnv-cray PrgEnv-intel
module swap craype-ivybridge craype-sandybridge
./configure [...]
module swap craype-sandybridge craype-[ivybridge/haswell]
make
```

After building lime and lemon (keeping in mind that you have to switch PE in the configure, make process, you can move on to configuring tmLQCD.

```
```


# GCC