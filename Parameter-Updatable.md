A parameter communication interface, anything that inherits from ParameterUpdatable can be called through update* to communicate a parameter change using a common interface. Parameters related with the particle data are communicated using ParticleData[1] (like number of particles).  

Parameters like a simulation box or the current simulation time are updated through ParameterUpdatable.  

Interactors are ParameterUpdatable objects by default.  

If a module needs to be aware of a parameter change, it should override the particular virtual method. Which will do nothing by default.  

If a module needs to delegate the ParameterUpdatable behavior to a member (i.e ExternalForces to the provided potential) it must then inherit from ParameterUpdatableDelegate and call setDelegate(&member). From that moment, calls to update*() will be called on member.  
This will work (although will do nothing) even when member is not ParameterUpdatable (through SFINAE).  

See ParameterUpdatable.cuh for a list of possible parameters (you can add more if you need there).  

### USAGE
Here you have an example of a class that is ParameterUpdatable:  

```c++
class User: public ParameterUpdatable{
    Box myBox;
    real time;
  public:
    User(){}
    virtual void updateBoxSize(Box newBox) override{
      myBox = Box(newBox.boxSize);
    }
    virtual void updateSimulationTime(real newtime) override{
      time = newtime;
    }
    //All the other update* functions do not need to be overrided, calls to them on User will just be ignored.

};
```

To update some parameter of some ParameterUpdatable entity:  

```c++
//Imagine an Integrator wants to inform all its interactors of the current simulation time after a step
time += dt;
for(auto inte: interactors) inte->updateSimulationTime(time); 
//Now all its interactors have been informed of the new simulation time. Some will do something with this information, some will just ignore the function call (actually the function call will be optimized away altogether), which is the default behavior.   
```
Integrators will call update* on its Interactors with every parameter that changes during the course of the simulation. That means that, among other things, the first thing happening at each step will typically be a call to updateSimulationTime() for each interactor.   

### ADVANCED USAGE  
Sometimes a certain User class may not be ParameterUpdatable itself, but would rather pass the ParameterUpdatable behavior to a member. In this case User will be a ParameterUpdatableDelegate. From the outside the User class will appear to be ParameterUpdatable, but the functionality will be redirected to a certain member.   
Here you have an example of a class that is ParameterUpdatableDelegate:   

```c++
template<class Child>
class User: public ParameterUpdatableDelegate<Child>{
    
  public:
    User(shared_ptr<Child> child){
      //This must be called to register a Child instance to call update* on
      this->setDelegate(child);
    }
    //User may need to handle some update*, 
    //if an update* function is overrided in User it will have the priority over Child.
    virtual void updateSimulationTime(real newtime) override{
      time = newtime;
      //Call the Child update function.
      ParameterUpdatableDelegate<Child>::updateSimulationTime(newtime);
    }
    //All the other update* functions will be calls to the update* functions in Child. If an update* function is not present here nor in Child, the call will be ignored.

};
```
### References

[1] https://github.com/RaulPPelaez/UAMMD/wiki/ParticleData