## more_openmp 1 - 0efd6407f9a9f3c425f0c08044c04510dfe408f1

### Full histories
<table>
<tr>
<td>hmc0</td>
<td>All histories look correct. However, the MPI run shows a significantly higher variance than all other runs.</td>
</tr>
<tr>
<td>hmc1</td>
<td>Again, all histories look compatible except for the new MPI run which shows a higher variance than all other runs.</td>
</tr>
<tr>
<td>hmc2 (incomplete)</td>
<td>All histories look compatible. This also applies to the rectangle history.</td>
</tr>
<tr>
<td>hmc3 (incomplete)</td>
<td>All histories look compatible but it appears that the new MPI run seems to have a slightly greater variance.</td>
</tr>
<tr>
<td>hmc_cloverdet</td>
<td>The MPI run shows the same problem as before.</td>
</tr>
<tr>
<td>hmc_tmcloverdet</td>
<td>As above.</td>
</tr>
<tr>
<td>hmc_tmcloverdetratio</td>
<td>As above.</td>
</tr>
</table>

### Acceptance rate
<table>
<tr>
<td>hmc0</td>
<td>All acceptance rates are 92.6 +- 0.1 except for the new MPI run which is 89.58 .</td>
</tr>
<tr>
<td>hmc1</td>
<td>All acceptance rates are 89.5 +- 0.1</td>
</tr>
<tr>
<td>hmc2 (incomplete)</td>
<td>no acceptance rate yet</td>
</tr>
<tr>
<td>hmc3 (incomplete)</td>
<td>no acceptance rate yet</td>
</tr>
<tr>
<td>hmc_cloverdet</td>
<td>All acceptance rates are 96.5 +- 0.1</td>
</tr>
<tr>
<td>hmc_tmcloverdet</td>
<td>All acceptance rates are 96.4 +- 0.1</td>
</tr>
<tr>
<td>hmc_tmcloverdetratio</td>
<td>All acceptance rates are 91.55 +- 0.05. The MPI run had an acceptance rate of 90.16...</td>
</tr>
</table>

### Plaquette Expectation Value

<table>
<tr>
<td>hmc0</td>
<td>All points except the new MPI run are compatible. It is many sigmas too high. The starting history for the MPI run is much noisier than the others.</td>
</tr>
<tr>
<td>hmc1</td>
<td>All serial and openmp points are fully compatible. The 5.1.6_mpi and hybrid run are one sigma too high while the MPI run is many sigmas too high.</td>
</tr>
<tr>
<td>hmc2 (incomplete)</td>
<td>All points look compatible.</td>
</tr>
<tr>
<td>hmc3 (incomplete)</td>
<td>The MPI run expectation value is about 50 sigma from the reference value!</td>
</tr>
<tr>
<td>hmc_cloverdet</td>
<td>Given the coarseness of the reference result all runs are compatible but the hybrid and MPI run are slightly higher than the other two.</td>
</tr>
<tr>
<td>hmc_tmcloverdet</td>
<td>The MPI run is about 4 sigma above the reference result. The other runs are in principle compatible but the errors overlap only on the edge. </td>
</tr>
<tr>
<td>hmc_tmcloverdetratio</td>
<td>The MPI run is far too high again. The hybrid run is a little high.</td>
</tr>
</table>

One feature shared by all suspicious points is that the median lies far above the mean. (several error bars worth)

## more_openmp 2 - 0c96bb4c174aabeac18f7684f13d6ddf1a74a38b

With the few bugfixes since the last version the code now performs as expected. There is some variation between the different runs but in general it is within errors. For hmc3, the expectation values are above the reference result by one and a half sigma except for the new pure mpi run, which is two and a half sigma away! (perhaps a bug in the functions relating to rectangle gauge terms?)

The clover runs look good except tmcloverdetratio in which the mpi run is still a bit high.

The acceptance rates are now all compatible, as are the autocorrelation times. OpenMP is always a little shorter while MPI and hybrid are always a little longer.

Another run with a very different seed will clear this up.