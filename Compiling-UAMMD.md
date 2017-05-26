UAMMD uses Make for compiling.

In order to compile, you need CUDA=>7.5+ and g++>=4.8+.  
Besides, UAMMD depends on the following libraries external to CUDA:  

1. [CUB](https://github.com/NVlabs/cub): It is a header only library, so just download the source and put it somewhere the Makefile knows (/usr/local/include by default).  
2. [LAPACKE](http://www.netlib.org/lapack/lapacke.html): Intel's MKL will work aswell  
## Compiling for you system  
In order to compile you might have to adapt the Makefile in src/Makefile. You need to make sure that:  
   
1. The CUDA and CUB libs and sources are the ones in the first lines of the Makefile (CUDA_INCLUDE, etc)  
2. The CUDA arch is correct for your GPUs, just make a list of archs in the ARCH variable  


### Specifying an input file  
See [1] about input files.  
By default the makefile will look for the definition of SimulationConfig in Driver/SimulationConfig.cpp.  
You can specify a different input file when compiling by:  
``` $ make INPUT_FILE=my_input.cpp ```  

### Including a new module  
Every file in the project is listed in the Makefile under a particular category. For example, any custom module (maybe implementing new physics or starting with some existing one) has to be included to the variable CUSTOM_OBJS, at the start of the Makefile, changing its extension to .o:  

If a module called UAMMD/src/Custom/MyModule.cu needs to be compiled and included in the project then you have to:

1. Add it to the Makefile: ```CUSTOM_OBJS := Custom/MyModule.o```  
2. Add its header file to global/Modules.h  

## DEBUG Compiling

If you want to compile in debug mode just write:

`$ make clean; make DEBUG=1 -j9`

This will include the flags ```-g -G -O0```

## OPTIONS  

Besides DEBUG, you can specify in the OPTIONS variable the numeric precision of the build.  
The default is SINGLE_PRECISION, but you can write DOUBLE_PRECISION and recompile.  
***  
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Input-File
