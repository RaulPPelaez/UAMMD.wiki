Pair Forces is an Interactor[1] Module.  
Computes the forces and energies acting on the particles due to its neighbours via a provided potential[3].  

Two particles are neighbours if their distance is less than a given cutoff radius (which can be infinity).  

PairForces will delegate its ParameterUpdatable[4] behavior to the provided potential.  
# For users

## Example
PairForces is created as any other module:

```c++
#include<uammd.cuh>
#include"Interactor/PairForces.cuh"
#include"Interactor/Potential/Potential.cuh" 
...
int main(int argc, char *argv[]){
...
  int N = 1<<14;
  auto sys = make_shared<System>(arc, argv);
  auto pd = make_shared<ParticleData>(N, sys);          
  auto pg = make_shared<ParticleGroup>(pd, sys, "All"); //A group with all the particles
  using PairForces = PairForces<Potential::LJ>;

  //This is the general interface for setting up a potential
  auto pot = make_shared<Potential::LJ>(sys);
  {
    //Each Potential describes the pair interactions with certain parameters.
    //The needed ones are in InputPairParameters inside each potential, in this case:
    Potential::LJ::InputPairParameters par;
    par.epsilon = 1.0;
    par.shift = false;
    par.sigma = 1.0;
    par.cutOff = 2.5*par.sigma;
    pot->setPotParameters(0, 0, par);
  }

  PairForces::Parameters params;
  params.box = box;  //Box to work on, if no box is provided it defaults to an infinite, non-periodic box.
  //You can provide a neighbour list from the outside and PairForces will use it instead of creating one.
  //auto cl = make_shared<CellList>(pd, pg, sys);
  //params.nl = cl; 
  auto pairforces = make_shared<PairForces>(pd, pg, sys, params, pot);
  //If no box or instance of a neighbour list is needed and/or the potential requires no special initialization the last parameters can be omitted.
  //Similarly if the module acts on all particles the ParticleGroup argument can also be omitted. 
...
return 0;
}
```
A second template argument can be passed to specify a neighbour list, CellList is used by default[2].
Potential can be any Potential[3]. Potential::LJ for example. See [3] on how to implement a potential.  

See examples/generic_simulation.cu or check examples/basic_concepts for an example.   

PairForces will ask its potential for a cut off distance and evaluate the interaction according to it. If the cut off distance is too large, it will fall back to an NBody interaction.  

***
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Interactor   
[2] https://github.com/RaulPPelaez/UAMMD/wiki/CellList  
[3] https://github.com/RaulPPelaez/UAMMD/wiki/Potential   
[4] https://github.com/RaulPPelaez/UAMMD/wiki/Parameter-Updatable    