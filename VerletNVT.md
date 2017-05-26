VerletNVT is an Integrator[1] module.

It is a two step velocity Verlet integrator with a BBK thermostat.   

It is a simple example on how to implement an integrator. See Integrator/VerletNVT.cuh.  

### Using VerletNVT  
VerletNVT is used as any other module, just set integrator to a new instance of it and add the interactors.  

```c++
integrator = make_shared<VerletNVT>();
...
integrator->addInteractor(my_interactor);

run(nsteps);
```


***  

[1] https://github.com/RaulPPelaez/UAMMD/wiki/Integrator