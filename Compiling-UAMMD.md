UAMMD is header-only, so a module is compiled only when its header is included. See example/Makefile for a tutorial.  

**In order to compile a file that includes an UAMMD module you will need**:  

  1. CUDA 7.5+  ([https://developer.nvidia.com/cuda-downloads](https://developer.nvidia.com/cuda-downloads))  
  1. A C++ compiler with full C++11 support (g++ 4.8+ will do)  
  1. Thrust (The version shipped with the cuda release will do)  
  1. LAPACKE/CBLAS or Intel MKL (For some modules only)  

The newest compiler versions I have tested are g++-5.0 and clang++-3.9 with cuda-9.1  

Additionally, UAMMD makes use of the following external libraries, which are already included in the repo under third_party. You can either compile using these or tell nvcc where your versions of each library are located using the -I flag.  

  * Boost Preprocessor ([http://www.boost.org/](http://www.boost.org/))  
  * CUB 1.5.2+ ([https://github.com/NVlabs/cub](https://github.com/NVlabs/cub))  
  * nod ([https://github.com/fr00b0/nod](https://github.com/fr00b0/nod)) (A C++11 signal/slot library)
  * SaruPRNG ([http://dx.doi.org/10.1016/j.cpc.2012.12.003](http://dx.doi.org/10.1016/j.cpc.2012.12.003))

Each module might need a different set of libraries and/or compiler flags, specified in the header of each module.

**To compile and link all of the existing modules you would need the following flags in nvcc:**

```
nvcc -std=c++11 --expt-relaxed-constexpr -I$(UAMMD_ROOT)/src  -I$(UAMMD_ROOT)/src/third_party -lcufft -lcurand -lcublas -lcusolver -llapacke -lcblas

```
Lapacke and Cblas can be switched by intel's MKL by adding the define -DUSE_MKL and linking accordingly.


## DEBUG COMPILING

You may encounter issues when trying to use the -G flag as thrust appears to conflict with it.  
https://github.com/thrust/thrust/wiki/Debugging


## OPTIONS  

You can define the following macros to change compile options:

  * -DUSE_MKL Will include mkl.h instead of lapacke.h and cblas.h when using lapack and blas functions.  
  * -DDOUBLE_PRECISION Will compile UAMMD in double precision mode (single precision by default)  
  * -DMAXLOGLEVEL=X Will set the maximum log level to X, 0 will print only critical errors, 6 will print some debug messages, 14 is the maximum verbosity and 5 will only print up to information messages (recommended).  
***  
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Simulation-File    
