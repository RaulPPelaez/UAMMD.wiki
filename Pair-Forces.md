Pair Forces is an Interactor[1] Module.
Computes the force acting on the particles due to its neighbours.

Two particles are neighbours if their distance is less than rcut.

# For users

## Creating and using the PairForces module
PairForces is created as any other module:

```c++
auto pf_interactor = make_shared<PairForces<NL>>(args)
```
NL can be the name of any NeighbourList (see [2] for a list of available NeighbourList modules). CellList for example.

PairForces needs a cut off radius (real), a box size (real3) and a number of particles (int). It will take the global positions and write to the global forces. 

PairForces will use the LJ potential by default, but a custom force and energy functions can be provided. 

In case no arguments are provided, PairForces will take its arguments from GlobalConfig.

**Usage examples**
```c++
in SimulationConfig.cpp
...
//Define integrator and needed parameters
...
auto interactor = make_shared<PairForces<CellList>>(rcut, L, N);
OR
auto interactor = make_shared<PairForces<CellList>>();

integrator->addInteractor(interactor)
```
### Providing a custom potential
```c++
real myForce(real r2, real rcut){
  return exp(-10*r2/(rcut*rcut))
}
real myEnergy(real r2, real rcut){ return 0;}

SimulationConfig::SimulationConfig(){
...
auto interactor = make_shared<PairForces<CellList>>(myForce, myEnergy, rcut, L, N);
...

```
Note that this strategy can be easily hacked to use a tabulated force or energy functions, just fill an array that can be accessed by myForce and use r2/(rcut*rcut) to infer the element asked. 

# For developers

PairForces can be seen as a minimal example of how to use a neighbour list. The only thing this module does is maintain a neighbour list updated and transverse it summing, for each particle i, the force for all its neighbours j. You can see more about how this works in [2][3][4].

For that PairForces defines ```forceTransverser``` that computes the force between two positions and sums it for all neighbours. Finally it writes the total force to global memory, to the force global extern array.

***
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Interactor  
[2] https://github.com/RaulPPelaez/UAMMD/wiki/Neighbour-List  
[3] https://github.com/RaulPPelaez/UAMMD/wiki/Transverser  
[4] https://github.com/RaulPPelaez/UAMMD/wiki/List-Transverser  
[5] https://github.com/RaulPPelaez/UAMMD/wiki/Potential  