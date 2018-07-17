A constant energy two step velocity Verlet integrator.  
VerletNVE is used as any other module, just set integrator to a new instance of it and add the interactors as needed.  

```c++
using NVE = VerletNVE;
NVE::Parameters params;
params.energy = 1.0; //Target energy per particle, can be ommited if initVelocities=false
params.dt = 0.1;
params.is2D = false;
params.initVelocities=true; //Modify starting velocities to ensure the target energy
integrator = make_shared<NVE>(pd, pg, sys, params);
...
integrator->addInteractor(my_interactor);


### References  
[1] https://en.wikipedia.org/wiki/Verlet_integration#Velocity_Verlet  