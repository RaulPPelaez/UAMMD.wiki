VerletNVT is an Integrator[1] module.

It is a two step velocity Verlet integrator with a BBK thermostat.   

It is a simple example on how to implement an integrator. See Integrator/VerletNVT.cuh.  

### Using VerletNVT  
VerletNVT is used as any other module, just set integrator to a new instance of it and add the interactors.  

```c++
VerletNVT::Parameters params;
params.temperature = 1.0;
params.dt = 0.1;
params.damping = 1.0;  
params.is2D = false;
integrator = make_shared<VerletNVT>(pd, pg, sys, params);
...
integrator->addInteractor(my_interactor);

```


***  

[1] https://github.com/RaulPPelaez/UAMMD/wiki/Integrator