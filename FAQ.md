# Frequently Asked Questions
### 1. [How can I access the different properties of each particle?](https://github.com/RaulPPelaez/UAMMD/wiki#how-can-i-access-the-different-properties-of-each-particle)  
### 2. [How can I perform a simple Brownian Dynamics simulation?](https://github.com/RaulPPelaez/UAMMD/wiki#how-can-i-access-the-different-properties-of-each-particle)  
### 3. [What is all this particle reordering thing?](https://github.com/RaulPPelaez/UAMMD/wiki/FAQ#what-is-all-this-particle-reordering-thing)  
### 4. [Why are the "force" container elements of type real4?](https://github.com/RaulPPelaez/UAMMD/wiki/FAQ/#why-are-the-force-container-elements-of-type-real4)  
### 5. [I need particles to have the X property not provided by UAMMD](https://github.com/RaulPPelaez/UAMMD/wiki/FAQ/#i-need-particles-to-have-the-x-property-not-provided-by-uammd)  
### 6. [How do I use a neighbour list?](https://github.com/RaulPPelaez/UAMMD/wiki/FAQ/#how-do-i-use-a-neighbour-list)  
### 7. [I have an object (such as an Interactor) that needs to know when some state variable changes (temperature, simulation time, box size...)](https://github.com/RaulPPelaez/UAMMD/wiki/FAQ#i-have-an-object-such-as-an-interactor-that-needs-to-know-when-some-state-variable-changes-temperature-simulation-time-box-size)  
### 8. [I need a module acting only on a subset of particles](https://github.com/RaulPPelaez/UAMMD/wiki/FAQ#i-need-a-module-acting-only-on-a-subset-of-particles)  
***


### How can I access the different properties of each particle?  
The information about each particle is handled by the ParticleData[1] class, every UAMMD module needs a pointer to an instance of this class, which is typically created early in the simulation code[2]. This means you will usually have access to a ParticleData instance, usually called "pd".  
ParticleData provides an interface allowing to read and or modify the properties of each individual particle such as the position, force, mass... Refer to [1] for more information on how to do this.  
Here is some copy-pastable example:  
```c++
//In a place where you have access to a ParticleData instance:
//std::shared_ptr<ParticleData> pd;
//Get a handle to particle positions, accesible from the cpu with the intention of reading its contents (no modification allowed):
auto pos = pd->getPos(access::location::cpu, access::mode::read);
//Get the particle masses for writing from the gpu:
auto mass = pd->getMass(access::location::gpu, access::mode::write);
```
**Do not store these handles**, request them every time you need them and destroy them as soon as possible. Requesting a handle takes ownership of the property during the lifetime of the handle, so UAMMD is not allowed to use it while it exists. See [1] for more details.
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

-------  

### Why are the "force" container elements of type real4?  

Originally it was designed this way for the performance befits of this type in the CUDA architecture as opposed to float3. The fourth element is currently unused by UAMMD, although some modules might set it to zero when summing their force contributions. You might be able to use it for your purpose, but keep in mind that it is not guaranteed to be untouched by UAMMD.  
If you need a new per particle property you should append it to ALL_PROPERTIES_LIST in ParticleData[1] as explained [here](https://github.com/RaulPPelaez/UAMMD/wiki/ParticleData#list-of-available-properties).  
[1] https://github.com/RaulPPelaez/UAMMD/wiki/ParticleData  

--------

### I need particles to have the X property not provided by UAMMD  

Say you implement a new Integrator which needs a currently not present property of a particle, for example the torque. You might just treat this as an internal implementation detail of your Integrator and be done with it. But now you realize that this new Interactor you are writing also needs the same torque to compute the force/energy.  

The UAMMD way to do this would be to add the property "torque" to ParticleData as described [here](https://github.com/RaulPPelaez/UAMMD/wiki/ParticleData#list-of-available-properties).  
By doing so, a family of functions will be auto generated to allow access to the new property "torque". These are, among others described in [1], getTorque(), isTorqueAllocated(), etc.  
Now you can write to pd->getTorque() in your Integrator and make use of it in your Interactor through the UAMMD provided interface.  
Adding new properties is not expected to have a negative performance impact, and no memory will be wasted when the property is unused so do not fear adding new properties to this list.   
[1] https://github.com/RaulPPelaez/UAMMD/wiki/ParticleData  


--------

### How do I use a neighbour list?

You can find the workings of UAMMD's neighbour lists in [1].
UAMMD offers several ways to interface with a neighbour list. The prefered way is to use a so-called "Transverser" [2]. This structure provides the building blocks for a very generic computation using a neighbour list, in the below example you have a simple "neighbour counter" you can adapt.  

Here you have some copy pastable example on how to use a CellList (although any NeighbourList will behave the same).
```c++
#include"uammd.cuh"
#include"Interactor/NeighbourList/CellList.cuh"
#include<thrust/device_vector.h>
using namespace uammd;
struct NeighbourCounter{
  struct Info{
    real3 nothingUseful;
  };
  
  struct returnInfo{
    int quantity;
  };
  
  NeighbourCounter(int* perParticleNeighbourCounter):
    perParticleNeighbourCounter(perParticleNeighbourCounter){}

  inline __device__ returnInfo zero(){ return {make_real3(0)};}
   
  inline __device__ Info getInfo(int pi){
    real3 somePerParticleQuantity = real3();
    Info info;
    info.nothingUseful = somePerParticleQuantity;
    return info;
  }
  
  inline __device__ returnInfo compute(real4 position_i, real4 position_j, Info infoi, Info infoj){
    int iJustCountANeighbour = 1;
    return {iJustCountANeighbour};
  }
  
  inline __device__ void accumulate(returnInfo &total, const returnInfo &current){
    total.quantity += current.quantity; 
  }
  
  inline __device__ void set(uint pi, returnInfo total){
    perParticleNeighbourCounter[pi] = total.quantity;
  }
private:
  int* perParticleNeighbourCounter;
};

int main(){
  int numberParticles = 16384;
  real boxSize = 128;
  real cutOffDistance = 2.5;
  auto sys = std::make_shared<System>();
  auto pd = std::make_shared<ParticleData>(sys, numberParticles);
  //... Initialization of positions, etc would go here
  auto nl = std::make_shared<CellList>(pd, sys);
  cudaStream_t st = 0;
  Box box(boxSize);
  nl.updateNeighbourList(box, cutoffDistance, st);
  thrust::device_vector<int> perParticleNeighbourCounter(numberParticles);
  thrust::fill(perParticleNeighbourCounter.begin(), perParticleNeighbourCounter.end(), 0);
  NeighbourCounter neighbourCounter(thrust::raw_pointer_cast(perParticleNeighbourCounter.data()));
  nl.transverse(neighbourCounter, st);
  int numberOfNeighboursOfTheFirstParticle = perParticleNeighbourCounter[0];
  std::cerr<<"Number of neighbours of particle i=0: "<<numberOfNeighboursOfTheFirstParticle<<std::endl;
  return 0;
}
```
There are other ways to get use a neighbour list besides a Transverser. Mainly you can call ```getNeighbourList()``` to get linear arrays with the information of neighbours or you can use the [NeighbourListIterator](https://github.com/RaulPPelaez/UAMMD/blob/development/examples/NeighbourListIterator.cu) interface (which is usually the fastest and CellList internally uses).  

[1] https://github.com/RaulPPelaez/UAMMD/wiki/Neighbour-List  
[2] https://github.com/RaulPPelaez/UAMMD/wiki/List-Transverser  

-----  

### I have an object (such as an Interactor) that needs to know when some state variable changes (temperature, simulation time, box size...)
Use the ParameterUpdatable[1] interface. Inheriting from Interactor will automatically inherit this capability and Integrators assume their Interactors need to be aware of any state variable they change, including the current simulation time (which is updated each time step).  
Furthermore you can add any ParameterUpdatable derived object to an Integrator. This will make that object aware of any changes [2]. 

[1] https://github.com/RaulPPelaez/UAMMD/wiki/Parameter-Updatable  
[2] https://github.com/RaulPPelaez/UAMMD/wiki/Integrator  

-----  

### I need a module acting only on a subset of particles
In modules (mostly Interactors and Integratos) where it makes sense for them to act only on a subset of particles will have an optional argument of the type ParticleGroup [1] in their constructor.  
For example say that you have particles of two types (0 and 1), you may want an ExternalForce[2], say a potential wall, acting only on type 0 particles.  
You would achieve this by creating a ParticleGroup[1] containing only the type 0 particles and passing it to ExternalForces[2] as an argument:  
```c++
auto sys = make_shared<System>(argc, argv);
auto pd = make_shared<ParticleData>(sys, N);
//There are several selectors available and you can easily create new ones.
auto pg = make_shared<ParticleGroup>(particle_selector::Type(0), pd, sys, "Type 0");
//Only particles in group pg will exist for extf
auto wall =...
auto extf = make_shared<ExternalForces<MyWall>>(pd, pg, sys, wall);
...
integrator->addInteractor(extf);
...
```  
  
[1] https://github.com/RaulPPelaez/UAMMD/wiki/ParticleGroup  
[2] https://github.com/RaulPPelaez/UAMMD/wiki/ExternalForces   

-----