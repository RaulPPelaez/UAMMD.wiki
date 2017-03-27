External Forces is an interactor[1] Module.

It computes some force that acts on the particles independently of each other. Like gravity, an harmonic confinement or a potential wall.

## For users

ExternalForces is created like any other Interactor module in SimulationConfig.cpp and then passed to an integrator.

ExternalForces needs a little functor transverser to compute the forces, in which the () operator is overloaded to take the position and particle index, and return a real4 with the force. for example:

In SimulationConfig.cpp
```c++
struct ExtTor{
  /*You will have device access to any member of this struct in the force compute!*/
  ExtTor(real param, real3* array): param(param), array(array){}
  /*This function takes the position and returns the force acting on particle i!*/
  /*This overload must be written like this, with this input/output parameters*/
  inline __device__ real4 operator()(const real4 &pos, int i){
     real4 f = make_real4(0);
     f += pos*array[i]*param;
     return f;
  }
private:
 real param; /*A parameter*/
 real3* array; /*Some additional array, i.e random numbers for each particle*/
};

SimulationConfig::SimulationConfig(){
...
ExtTor tr(1.0, some_vector3.d_m);

auto extf = make_shared<ExternalForces<ExtTor>>(tr);
...
integrator->addInteractor(extf);
...
```
##For developers

This is a simple array transverser, it just iterates though each particle position in the GPU, an sums to the force the result of a functor. It is all implemented in ExternalForces.cuh.
***

[1]https://github.com/RaulPPelaez/UAMMD/wiki/Interactor