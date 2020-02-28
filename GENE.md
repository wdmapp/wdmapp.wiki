## GENE repos / versions

Ideally the GENE version to work with is the current development branch of the GPU version, which is in the [gene-dev gitlab (private)](https://gitlab.mpcdf.mpg.de/GENE/gene-dev) as `cuda_under_the_hood` branch.

Gabriele has forwarded ported the electric potential based coupling capabilities to `cuda_under_the_hood` and maintains that in his [gene-dev fork](https://gitlab.mpcdf.mpg.de/g-gabrielemerlo/gene-dev).

## Building GENE

### Building with cmake

Caveat first: The cmake build is not officially supported, only the Makefile based build is. Nevertheless some of the developers are using it successfully for their daily work on Summit, Ubuntu 18.04 and Macs.

#### Building on Summit

Setting up the environment:
```sh
module load gcc/8.1.1
module load cuda/10.1.168
module load fftw/3.3.8
module load netlib-lapack/3.8.0
module load netlib-scalapack/2.0.2
module load cmake/3.15.2

export PFUNIT=/ccs/proj/fus123/pfunit/gcc-8.1.1/
export FC=mpifort
export CC=mpicc
export CXX=mpicxx
```

You can then follow the usual cmake process, ie., make a build directory and call
```sh
cmake \
	-DCMAKE_BUILD_TYPE=Release \
	-DGPU=OFF \
        <gene-src-dir>
```


