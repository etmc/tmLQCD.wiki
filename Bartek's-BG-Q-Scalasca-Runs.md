## Study of sample files with scalasca on BG/Q
It is difficult to estimate the effect of not OpenMP parallelizing a given function. This is especially true when trying to compare what happens on Intel machines with at most 4 threads and BG/Q with 64 threads. For this reason I will be doing a systematic set of runs of the various hmc sample files and ompnumthreads=64.

I want to identify further avenues for optimization, especially in light of the amount of work required to get OpenMP parallelization working for functions with reductions.

In each of these runs the global volume is **48x24^3 and bg_size=32**.