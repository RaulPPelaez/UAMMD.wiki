External Forces is an interactor[1] Module.

It computes some interaction (force or energy) that acts on the particles independently of each other. Like gravity, an harmonic confinement or a potential wall.

## For users

ExternalForces is created like any other Interactor module and then passed to an integrator.

ExternalForces needs a potential functor to compute the forces and energies. This structure can be ParameterUpdatable[2] and any particle property can be requested like this:  
 
```c++
//An HarmonicWall transverser to be used in a ExternalForces module (See ExternalForces.cuh)
struct HarmonicWall: public ParameterUpdatable{ //Note that this functor may or may not be ParameterUpdatable[2]
  real zwall;
  real k = 0.1;
  HarmonicWall(real zwall):zwall(zwall){
  }
  
  __device__ __forceinline__ real3 force(const real4 &pos){

    return make_real3(0.0f, 0.0f, -k*(pos.z-zwall));

  }

  //If this function is not present, energy is assumed to be zero
  // __device__ __forceinline__ real energy(const real4 &pos){
    
  //   return real(0.5)*k*pow(pos.z-zwall, 2);
  // }
  //Return a tuple containing any particle array needed, and it will be passed to force() and energy() functions
//If the radius is included in the tuple, the above force and anergy functions will need a second argument of real type, ans so on 
  std::tuple<const real4 * /*,const real * */> getArrays(ParticleData *pd){
    auto pos = pd->getPos(access::location::gpu, access::mode::read);
    //auto radius = pd->getRadius(access::location::gpu, access::mode::read);
    return std::make_tuple(pos.raw() /*, radius.raw() */);
  }
  //An example of a ParameterUpdatable override, see the available ones in [2]
  void updateSimulationTime(real time){
    //You can be aware of changes in some parameters by making the functor ParameterUpdatable
    //and overriding the update function you want, see misc/ParameterUpdatable.h for a list    
  }
};

...
auto sys = make_shared<System>(argc, argv);
auto pd = make_shared<ParticleData>(sys, N);
auto pg = make_shared<ParticleGroup>(pd, sys, "All");
...
auto wall = make_shared<HarmonicWall>(1.0);

auto extf = make_shared<ExternalForces<HarmonicWall>>(pd, pg, sys, wall);
...
integrator->addInteractor(extf);
...
```
## For developers

This is a simple array transverser, it just iterates though each particle position in the GPU, and sums to the force the result of functor::force. It is all implemented in ExternalForces.cuh.  
It heavily relies on the SFINAE technique and variadic templates[3].  

***

[1]https://github.com/RaulPPelaez/UAMMD/wiki/Interactor  
[2]https://github.com/RaulPPelaez/UAMMD/wiki/Parameter-Updatable  
[3]https://github.com/RaulPPelaez/UAMMD/wiki/Programming-Tools  
