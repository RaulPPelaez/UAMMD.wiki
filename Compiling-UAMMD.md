UAMMD is header-only, so a module is compiled only when its header is included. See example/ for a tutorial.  

**In order to compile a file that includes an UAMMD module you will need**:  

  * CUDA 7.5+  ([https://developer.nvidia.com/cuda-downloads](https://developer.nvidia.com/cuda-downloads))  
  * A C++ compiler with full C++11 support (g++ 4.8+ will do)  
  * CUB 1.5.2+ ([https://github.com/NVlabs/cub](https://github.com/NVlabs/cub))  
  * Thrust (The version shipped with the cuda release will do)  
  * Boost 1.58+ ([http://www.boost.org/](http://www.boost.org/))  
  * LAPACKE/CBLAS/MKL (For some modules only)

Besides, UAMMD depends on the following libraries external to CUDA:  
Each module might need a different set of libraries and/or compiler flags, specified in the header of each module.

**To compile and link all of the existing modules you would need the following flags in nvcc:**

```
nvcc -std=c++11 --expt-relaxed-constexpr -lcufft -lcurand -lcublas -lcusolver -llapacke -lcblas

```
Lapacke and Cblas can be switched by intel's MKL by adding the define -DUSE_MKL and linking accordingly.


## DEBUG COMPILING

You may encounter issues when trying to use the -G flag as thrust appears to conflict with it.  
https://github.com/thrust/thrust/wiki/Debugging


## OPTIONS  

You can define the following macros to change compile options:

  * -DUSE_MKL Will include mkl.h instead of lapacke.h and cblas.h when using lapack and blas functions.
  * -DDOUBLE_PRECISION Will compile UAMMD in double precision mode (single precision by default)

***  
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Input-File
