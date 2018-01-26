Compilation on Jureca and the Booster module currently requires the following module collection because QPhiX cannot (apparently) be linked using ICC 18. See https://github.com/JeffersonLab/qphix/issues/115 for details.

The required version combinations are only available in ```Stage/2017a```, see http://www.fz-juelich.de/ias/jsc/EN/Expertise/Supercomputers/JURECA/Software/Software.html?nn=1803760#Stages for details on how to switch.

```
Currently Loaded Modules:
  1) Stages/2017a                (S)  18) freetype/.2.7.1    (H)
  2) GCCcore/.5.4.0              (H)  19) fontconfig/.2.12.1 (H)
  3) binutils/.2.28              (H)  20) X11/20170129
  4) StdEnv                      (H)  21) Tk/.8.6.6          (H)
  5) icc/.2017.2.174-GCC-5.4.0   (H)  22) GMP/6.1.2
  6) ifort/.2017.2.174-GCC-5.4.0 (H)  23) XZ/.5.2.3          (H)
  7) Intel/2017.2.174-GCC-5.4.0       24) libxml2/.2.9.4     (H)
  8) IntelMPI/2017.2.174              25) libxslt/.1.1.29    (H)
  9) ncurses/.6.0                (H)  26) libffi/.3.2.1      (H)
 10) CMake/3.7.2                      27) libyaml/.0.1.7     (H)
 11) bzip2/.1.0.6                (H)  28) Java/1.8.0_121
 12) zlib/.1.2.11                (H)  29) PostgreSQL/9.6.2
 13) libreadline/.7.0            (H)  30) protobuf/.3.3.0    (H)
 14) Tcl/.8.6.6                  (H)  31) gflags/.2.2.0      (H)
 15) SQLite/.3.17.0              (H)  32) Python/3.6.1
 16) expat/.2.2.0                (H)  33) Bison/.3.0.4       (H)
 17) libpng/.1.6.28              (H)  34) flex/2.6.3
```

