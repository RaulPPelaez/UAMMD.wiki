Interactor is one of the base modules of UAMMD[1]. See Interactor.cuh

An Interactor has access to the system state and computes something according to it, without changing it.
This something can be the force, energy and virial according to some kind of interaction.

## For users

This is just a base class that cannot be used by its own. 
Childs of this class are instanciated in an UAMMD input file [2] and added to an integrator to configure a simulation. For example, this code creates a PairForces interactor with a LJ potential and adds it to an existing integrator:  
```c++
#include<uammd.cuh>
...
auto pot = make_shared<Potential::LJ>(sys);
using PairForces = PairForces<Potential::LJ>;
PairForces::Parameters params;
params.box = Box(10,10,10);
auto an_interactor = make_shared<PairForces>(pd, pg, sys, params, pot);
...
integrator->addInteractor(an_interactor);
...
```
Where make_shared creates a shared_ptr[3], a kind of smart pointer.  

You can see a list of currently implemented Interactors below, you have multitude of examples in the examples folder on how to use the different Interactors.  

## For developers

In order to create a new Interactor module, just write a class that inherits from it and overrides its virtual functions. You will then have access to all its members, and will be able to use it as an Interactor.
See PairForces[4] for a simple example of an interactor.

**An Interactor is expected to write to the  ```pd->getForce()``` array when sumForces is called**. Always maintaining the previous contents. In other words, the force computed by sumForces must be summed to the global array force.  
sumEnergy may sum to pd->getEnergy() or just return the total energy per particle of the system due to its effect.  
See [5] on how to access particle properties through ParticleData. 
# Currently implemented Interactors  
See the wiki page for each case for more information.

* PairForces  
* PairForcesDPD  
* NBodyForces  
* ExternalForces  
* BondedForces  
* AngularForces  

***  
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Base-Modules  
[2] https://github.com/RaulPPelaez/UAMMD/wiki/Simulation-File    
[3] https://en.wikipedia.org/wiki/Smart_pointer#shared_ptr_and_weak_ptr  
[4] https://github.com/RaulPPelaez/UAMMD/wiki/Pair-Forces  
[5] https://github.com/RaulPPelaez/UAMMD/wiki/ParticleData  