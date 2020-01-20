# Frequently Asked Questions
### 1. [How can I access the different properties of each particle?](https://github.com/RaulPPelaez/UAMMD/wiki/_new#how-can-i-access-the-different-properties-of-each-particle)
### 2. [How can I perform a simple Brownian Dynamics simulation?](https://github.com/RaulPPelaez/UAMMD/wiki/_new#how-can-i-access-the-different-properties-of-each-particle)  
### 3. [What is all this particle reordering thing?](https://github.com/RaulPPelaez/UAMMD/wiki/_new#how-can-i-access-the-different-properties-of-each-particle)
-----
### How can I access the different properties of each particle?  
The information about each particle is handled by the ParticleData[1] class, every UAMMD module needs a pointer to an instance of these class, which is typically created early in the simulation code[2].  
ParticleData provides an interface allowing to read and or modify the properties of each individual particle such as the position, force, mass... Refer to [1] for more information on how to do this.  
#### References:  
 [1]  https://github.com/RaulPPelaez/UAMMD/wiki/ParticleData  
 [2]  https://github.com/RaulPPelaez/UAMMD/wiki/Simulation-File  

-------
### How can I perform a simple Brownian Dynamics simulation?  
1. Create an instance of System and ParticleData[1].  
1. Initialize particle positions.
1. Configure and create an instance of the BD Integrator[2].  
1. Call its forwardTime method as many times as necessary.

```c++
#include"uammd.cuh"
#include"Integrator/BrownianDynamics.cuh"
using namespace uammd;
int main(int argc, char *argv[]){
  auto sys = std::make_shared<System>(argc, argv);
  int numberParticles = 1e6;
  auto pd = std::make_shared<ParticleData>(numberParticles, sys);
  {
    auto pos = pd->getPos(access::location::cpu, access::mode::write);
    fori(0, numberParticles) pos[i] = make_real4(sys->rng().uniform3(-32, 32), 0);
  }
  using BD = BD::EulerMaruyama;
  BD::Parameters par;
  par.temperature=1;
  par.viscosity=1;
  par.hydrodynamicRadius=1;
  par.dt=0.01;
  auto bd = std::make_shared<BD>(pd, sys, par);
  int nsteps = 1e3;
  for(int i = 0; i<nsteps; i++){
    bd->forwardTime();
    //Do whatever between steps
  }
  return 0;
}
```
-------
### What is all this particle reordering thing?  
UAMMD might decide to sort the particles to increase the spatial locality of the data in memory. This causes particles to loose its initial indexing. This initial index of a particle is referred to as its id or name.  
The user can always keep track of particles via their id if needed, ParticleData is in charge of this[1].  
[1] https://github.com/RaulPPelaez/UAMMD/wiki/ParticleData#particle-id-assignation
