Any file that includes uammd.cuh and creates an uammd::System[1] and uammd::ParticleData[2] instances is considered an UAMMD simulation code.

See [3] on how to compile a file that includes UAMMD.

A minimal input file that initializes UAMMD and does nothing:
 

```c++
//Compile with: nvcc -std=c++11 -I$(UAMMD_SRC)/src  -I$(UAMMD_SRC)/src/third_party 
#include"uammd.cuh"

using namespace uammd;

int main(int argc, char * argv[]){
int numberParticles = 1<<14;

//Creating a System will initialize uammd. All modules need a system to work
auto sys = make_shared<System>(argc, argv);
//ParticleData will hold arrays for any particle property needed by any module, every module needs a ParticleData
auto pd = make_shared<ParticleData>(numberParticles, sys);

//This call will ensure all UAMMD operations are gracefully terminated. 
//When all modules are out of scope, any remaining memory allocated by UAMMD will be freed.
sys->finish();

return 0;
}

```
ParticleData contains all the properties of the particles (like position, mass, velocity...), every entity that owns a reference to a ParticleData instance has access to all of them, see [2] for more info.

For a more interesting input file, that constructs and runs a MD simulation of a LJ liquid in the NVT ensemble, see examples/benchmark.cu"

After System and ParticleData creation you may create any number of integrators[6] and/or interactors[7].

In general, a module constructor will need:  
   * A System shared_ptr  
   * A ParticleData shared_ptr
   * A Parameters struct of type ModuleName::Parameters (you can see in the modules header or wiki page what each parameter does and what the default value is).  

For more info on c++ specific topics (like make_shared<>) see[4].  

For more on the available modules and how to use them see their respective wiki page. A list of all available modules can be found in the side bar or in the repo's README.md.   

You can easily read parameters/options from a file using InputFile[5].  


***

[1] https://github.com/RaulPPelaez/UAMMD/wiki/System  
[2] https://github.com/RaulPPelaez/UAMMD/wiki/ParticleData  
[3] https://github.com/RaulPPelaez/UAMMD/wiki/Compiling-UAMMD  
[4] https://github.com/RaulPPelaez/UAMMD/wiki/Programming-Tools  
[5] https://github.com/RaulPPelaez/UAMMD/wiki/InputFile  
[6] https://github.com/RaulPPelaez/UAMMD/wiki/Integrator  
[7] https://github.com/RaulPPelaez/UAMMD/wiki/Interactor  



