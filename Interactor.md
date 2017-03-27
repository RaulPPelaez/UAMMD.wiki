Interactor is one of the base modules of UAMMD[1]. See Interactor.cpp

An Interactor has access to the system state and computes something according to it, without changing it.
This something can be the force, energy and virial according to some kind of interaction.

## For users

This is just a base class that cannot be used by its own. 
Childs of this class are created in SimulationConfig.cpp and added to an integrator to configure a simulation. For example:

In SimulationConfig.cpp
```c++
...
auto an_interactor = make_shared<PairForces<CellList>>();
...
integrator->addInteractor(an_interactor);
...
```
Where make_shared creates a shared_ptr[3], a kind of smart pointer.

You can see a list of currently implemented Interactors below. 

## For developers

In order to create a new Interactor module, just write a class that inherits from it and overrides its virtual functions. You will then have access to all its members, and will be able to use it as an Interactor.
See ExternalForces[2] for a simple example of an interactor.

**An Interactor is expected to write to the global array ```forces``` when sumForces is called**. Always maintaining the previous contents. In other words, the force computed by sumForces must be summed to the global array force.

# Currently implemented Interactors
See the wiki page for each case for more information.

* PairForces
* PairForcesDPD
* NBodyForces
* ExternalForces
* BondedForces

***
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Base-Modules

[2] https://github.com/RaulPPelaez/UAMMD/wiki/External-Forces

[3] https://en.wikipedia.org/wiki/Smart_pointer#shared_ptr_and_weak_ptr