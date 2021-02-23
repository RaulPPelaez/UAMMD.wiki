VerletNVT is an Integrator[1] module. Solves the following Langevin equation for each particle:

mass*\dot{v} = forces - friction*mass*v + sqrt(2*mass*friction*kT)*Normal(0,1)  

Two thermostats are provided:   
  * Basic: A simple velocity rescaling algorithm.  
  * Gronbech-Jensen: A more sophisticated thermostat for Langevin dynamics [2].  


### Using VerletNVT  
VerletNVT is used as any other module, just set integrator to a new instance of it and add the interactors as needed.  

```c++
using NVT = VerletNVT::GronbechJensen;
NVT::Parameters params;
params.temperature = 1.0;
params.dt = 0.1;
params.friction = 1.0;
//If set to false particle velocities will not be initialized by the module
//The default is true and sets particle velocities following the Boltzmann distribution.
//par.initVelocities = false;
//If mass is specified all particles will be assumed to have this mass. If unspecified ParticleData::getMass will be used, if it has not been requested at the time VerletNVT is created, all particles are assumed to have mass=1.
//par.mass = 1.0;
//params.is2D = true; //If true, VerletNVT will not modify the Z coordinate of the particles. This parameter defaults to false.
integrator = make_shared<NVT>(pd, pg, sys, params);
...
integrator->addInteractor(my_interactor);

```


***  

[1] https://github.com/RaulPPelaez/UAMMD/wiki/Integrator  
[2] N. Gronbech-Jensen, and O. Farago: "A simple and effective Verlet-type algorithm for simulating Langevin dynamics", Molecular Physics (2013). http://dx.doi.org/10.1080/00268976.2012.760055  
[3] https://github.com/RaulPPelaez/UAMMD/wiki/FAQ#how-can-i-access-the-different-properties-of-each-particle