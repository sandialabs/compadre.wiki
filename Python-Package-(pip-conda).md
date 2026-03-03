# pip
A subset of Compadre Toolkit functionality is available as a Python module, hosted on [pypi](https://pypi.org/project/pycompadre/).

Calling `pip install packagename` can result in one of two things. If a wheel exists (pre-built binary) and if it matches your platform and version of Python, it will be used. Otherwise, a wheel will be built (from source) and installed. We generally only create wheels for mac, and for the last several years we have not been creating wheels.
 
## mac

If a wheel already exists, calling 
```
>> pip install pycompadre
```
will use the pre-built wheel. Otherwise it will get the source code from pypi, build a wheel, and then install it.

If for some reason you really need to change some CMake setting that would be used in compiling compadre, you will need to follow the instructions in the section **[Non-standard CMake Arguments](#non-standard-cmake-arguments)**. 

## linux

Because there are no pre-built wheels for linux, calling
```
>> pip install pycompadre
```
will get the source code from pypi, build a wheel, and then install it.

Again, if for some reason you really need to change some CMake setting that would be used in compiling compadre, you will need to follow the instructions in the section **[Non-standard CMake Arguments](#non-standard-cmake-arguments)**.


# Non-standard CMake Arguments

For non-traditional LAPACK, BLAS, MKL, CUDA, CUBLAS, etc... locations, the user will need to specify certain CMake variables to help aid in their location. Additionally, enabling OPENMP, PTHREAD, CUDA, certain architectures, etc, uses the same CMake variables as are used [for the C++ project](https://github.com/sandialabs/compadre/wiki/Kokkos-and-KokkosKernels).

The only difference is that the file can be stored anywhere, with CMake variables defined one-per-line.
As an example, consider `example_cmake.txt` located at `/some/absolute/path/to/example_cmake.txt`.


Contents of the example file /some/absolute/path/to/example_cmake.txt:
```
Kokkos_ENABLE_OPENMP:BOOL=ON
Kokkos_ENABLE_CUDA:BOOL=ON
Kokkos_ARCH_AMPERE80:BOOL=ON
CUDA_ROOT=/some/path/to/cuda
```


## linux

The preferred way to build/install using pip and this example_cmake.txt is the following:
```
>> CMAKE_CONFIG_FILE=/some/absolute/path/to/example_cmake.txt pip install pycompadre -v
```
It is a good idea to specify the python that you are hoping for pip to install the package to, i.e.:
```
>> CMAKE_CONFIG_FILE=/some/absolute/path/to/example_cmake.txt python3 -m pip install pycompadre -v
```

## mac

Because there are pre-built wheels for mac, calling
```
>> CMAKE_CONFIG_FILE=example_cmake.txt pip install pycompadre
```
may not work as expected. You will be served the wheel, and your CMAKE_CONFIG_FILE will be ignored. That is why it is necessary to add the `--no-binary pycompadre` flag.

The CMAKE_CONFIG_FILE can be used to configure the python package via:
```
>> CMAKE_CONFIG_FILE=example_cmake.txt pip install pycompadre --no-binary pycompadre -v
```
or similarly:
```
>> CMAKE_CONFIG_FILE=example_cmake.txt python3 -m pip install pycompadre --no-binary pycompadre -v
```


`pycompadre` can have multiple build types {Release, RelWithDebInfo, Debug}. Release will result in the optimization flag `-O3`, while the default ReWithDebInfo will result in `-O2 -g`, and Debug will results in `-O0 -g` (not optimized). We recommend developing with a CMAKE_BUILD_TYPE of `Debug` and after everything is working properly switching to a more performant `Release` build. This can either be set inside of the file indicated by CMAKE_CONFIG_FILE or can be provided as an environment variable like:
```
>> CMAKE_BUILD_TYPE=Debug CMAKE_CONFIG_FILE=example_cmake.txt python3 -m pip install pycompadre --no-binary pycompadre -v
```
Specifying CMAKE_BUILD_TYPE in this way will take precedence over CMAKE_CONFIG_FILE values.


# Documentation for pycompadre
Most functions that exist in pycompadre are wrapped C++ functions from Compadre. So the [C++ documentation](https://sandialabs.github.io/compadre/index.html) is a good place to check. Also, you can type:
```
python
>> import pycompadre
>> help(pycompadre)
```
to see the Python module documentation.