# pip 

A subset of Compadre Toolkit functionality is available as a Python module, hosted on [pypi](https://pypi.org/project/compadre/).

It may be as simply as calling:
```
>> pip install compadre
```
A `-v` option (verbosity) can be added to the previous call if the user wants to see the progress of the installation.

For non-traditional LAPACK, BLAS, MKL, CUDA, CUBLAS, etc... locations, the user will need to specify certain CMake variables to help aid in their location. Additionally, enabling OPENMP, PTHREAD, CUDA, certain architectures, etc, the same as is done [for the C++ project](https://github.com/SNLComputation/compadre/wiki/Kokkos-and-KokkosKernels).

The only difference is that the file can be stored anywhere, with CMake variables defined one-per-line.
As an example, consider `example_cmake.txt` located at `/some/absolute/path/to/example_cmake.txt`.


/some/absolute/path/to/example_cmake.txt
```
Kokkos_ENABLE_OPENMP:BOOL=ON
Kokkos_ENABLE_CUDA:BOOL=ON
Kokkos_ARCH_POWER8:BOOL=ON
Kokkos_ARCH_PASCAL60:BOOL=ON
CUDA_ROOT=/some/path/to/cuda
```
This file can then be used to configure the python package via:
```
>> pip install compadre --install-option="--cmake-file=/some/absolute/path/to/example_cmake.txt" -v
```

It is a good idea to specify the python that you are hoping for pip to install the package to, i.e.:
```
>> python3 -m pip install compadre --install-option="--cmake-file=/some/absolute/path/to/example_cmake.txt" -v
```
# conda

If you are using [Anaconda](https://www.anaconda.com/distribution/), the Compadre toolkit exists as a package ("compadre") which can be installed using:
```
>> conda install -n your_environment_name -c pkuberry compadre
```
The `-c pkuberry` defines the channel on which the package is hosted.

Users will not have the ability to change CMake options that were used to build the toolkit in this way, but may find that it is easier to get going with this package. 

Currently, only linux-64 versions of the package are available.
