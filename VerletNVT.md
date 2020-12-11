VerletNVT is an Integrator[1] module.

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
params.viscosity = 1.0; //the viscosity is related with the relaxation time of the velocity as gamma = 1/(6*pi*viscosity*radius)
//params.is2D = true; //If true, VerletNVT will not modify the Z coordinate of the particles. This parameter defaults to false.
integrator = make_shared<NVT>(pd, pg, sys, params);
...
integrator->addInteractor(my_interactor);

```


***  

[1] https://github.com/RaulPPelaez/UAMMD/wiki/Integrator  
[2] N. Gronbech-Jensen, and O. Farago: "A simple and effective Verlet-type algorithm for simulating Langevin dynamics", Molecular Physics (2013). http://dx.doi.org/10.1080/00268976.2012.760055
