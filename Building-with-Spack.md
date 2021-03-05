If you would like to use [Spack](https://spack.readthedocs.io/en/latest/) to build Compadre, it is as simple as (assuming you have your [spack environment setup correctly](https://spack.readthedocs.io/en/latest/getting_started.html)):

Generic:
```
spack install compadre ^kokkos+{parallellism} ^kokkos-kernels
```

where `{parallelism}` is replaced by `pthread`, `openmp`, or `cuda`.


For mac with pthreads:

```
spack install compadre ^kokkos+pthread ^kokkos-kernels
```


For linux with openmp:

```
spack install compadre%gcc ^kokkos+openmp ^kokkos-kernels
```


If using Cuda in Kokkos, you'll also need to set the architecture with something like:


```
spack install compadre ^kokkos+cuda ^kokkos-kernels
```