Integrator is a Base Module [1] of UAMMD. It is defined in Integrator/Integrator.cuh.

An Integrator has the ability to move the simulation one step forward in time.    
For that, it can use any number of Interactors[2], which are added using the ```addInteractor()``` method.  
Additionally, Integrators can hold objects derived from the ParameterUpdatable[5] interface in order to inform them when a certain parameter changes (for instance the simulation time).  
C++ wise, Integrator is a pure virtual class.

## For users

This is just a base class that cannot be used by its own.  
Childs of this class are instanced in a code using UAMMD [3] and interactors are added to it to configure a simulation. 
The simulation is then advanced by calling the method ```forwardTime``` any number of times.  

Example:
```c++
#include<uammd.cuh>
...
//Modules often need parameters, which are set by passing an struct of the type ModuleName::Parameters
//See the wiki for each particular module for a list of parameters.
BD::EulerMaruyama::Parameters params;
params.dt = 0.01;
...
//In general an integrator needs a ParticleData, a ParticleGroup(optional), a System and a Parameters
auto bd = make_shared<BD::EulerMaruyama>(pd, pg, sys, params);
...
//Now bd will take into account the interaction described by "an_interactor".  
bd->addInteractor(an_interactor);
...
//Run 1000 steps
fori(0,1000) bd->forwardTime();
```
Where make_shared creates a shared_ptr[3], a kind of smart pointer.

You can see a list of currently implemented Integrators in the sidebar.  

## Methods available in any Integrator

```c++
    //Take the simulation to the next time step
    void forwardTime();
    //Add to each particle (via ParticleData::getEnergy) the energy due to the Integrator (typically the kinetic energy) 
    void sumEnergy();

    //Add an Interactor to the Integrator.
    //This also adds it as an updatable, so there is no need to also call addUpdatable for Interactors.
    void addInteractor(shared_ptr<Interactor> an_interactor);
    //Get a list of all the interactors in the Integrator
    std::vector<std::shared_ptr<Interactor>> getInteractors();

    //Adds a ParameterUpdatable to the Integrator.    
    void addUpdatable(shared_ptr<ParameterUpdatable> an_updatable);
    //Get a list of all the updatables in the Integrator
    std::vector<std::shared_ptr<ParameterUpdatable>> getUpdatables();

```

## Writing a new Integrator module

In order to create a new Integrator module, write a class that inherits from it and overrides its virtual functions. You will then have access to all its members, and will be able to use it as an Integrator.
See VerletNVE.cuh[4] for an example of an integrator.

Whenever a module needs a particle property (i.e the position of the particles). It must ask for it to ParticleData[6] in the following way:
```c++
//The scope of pos must be the scope of the usage of pos_ptr, never store pos or any other particle property reference, always ask pd for them when you need them and release then when you are done using them.
auto pos = pd->getPos(access::location::gpu, access::mode::readwrite);
real4* pos_ptr= pos.raw();
```
You can go through every Interactor with this construction, for example to sum the forces:  
```c++
for(auto forceComp: interactors) forceComp->sumForce(cudaStream);
```  
Where ```cudaStream``` is a CUDA stream [7]. 0, also known as the default stream, is a valid CUDA stream and will result in all GPU operations running one after the other. If a different stream is passed it is advisable for it to be the same for all Interactors.  
In a similar manner you can inform the interactors of changes in parameters using the ParameterUpdatable[5] interface.
The "updatables" member holds a list of ParameterUpdatable-derived objects in the Integrator, including the Interactors and any other ParameterUpdatable object added:   
```c++
for(auto updatable: updatables){
updatable->updateSimulationTime(steps*dt);
updatable->updateTemperature(temperature);
...
}
```
Here you have the basic template an Integrator could follow:  
```c++
class MyIntegrator: public Integrator{
  real time, dt=0.1;
public:
  MyIntegrator(shared_ptr<ParticleData> pd,
	       shared_ptr<ParticleGroup> pg,
               shared_ptr<System> sys, ...Whatever I need...): Integrator(pd, pg, sys, "MyIntegrator"){
  ...
  }
  //Take the simulation to the next time step
  virtual void forwardTime() override{
    time += dt;
    auto pos = pd->getPos(access::location::cpu, access::mode::readwrite);
    auto vel = pd->getVel(access::location::cpu, access::mode::readwrite);
    //Integrators have access to the member "updatables", holding a list of ParameterUpdatables.
    //Note that this includes the Interactors as well.
    for(auto updatable: updatables) updatable->updateSimulationTime(time);
    //Integrators have access to the member "interactors", holding a list of Interactors
    for(auto forceComp: interactors){
      //forceComp->updateSimulationTime(time); //This call is redundant, since the interactor is already added in updatables
      forceComp->sumForce(0);
    }
    auto force = pd->getForce(access::location::cpu, access::mode::read);
    //Update positions and velocities
    ...
  }
  //Sum any energy due to the integrator (i.e kinetic energy)
  virtual real sumEnergy()override { return 0;}

};
```

# Currently implemented Integrators  
See the sidebar  

***  
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Base-Modules  
[2] https://github.com/RaulPPelaez/UAMMD/wiki/Interactor  
[3] https://github.com/RaulPPelaez/UAMMD/wiki/Simulation-File     
[4] https://en.wikipedia.org/wiki/Smart_pointer#shared_ptr_and_weak_ptr  
[5] https://github.com/RaulPPelaez/UAMMD/wiki/Parameter-Updatable  
[6] https://github.com/RaulPPelaez/UAMMD/wiki/Particle-Data  
[7] https://developer.nvidia.com/blog/gpu-pro-tip-cuda-7-streams-simplify-concurrency/  
