A constant energy two step velocity Verlet integrator.  
VerletNVE is used as any other module, just set integrator to a new instance of it and add the interactors as needed.  

```c++
using NVE = VerletNVE;
NVE::Parameters params;
params.energy = 1.0; //Target energy per particle, can be ommited if initVelocities=false
params.dt = 0.1;
//params.is2D = true; //If true, VerletNVE will not modify the Z coordinate of the particles. This parameter defaults to false.
//params.initVelocities=true; //Modify starting velocities to ensure the target energy, if not present it defaults to true.
integrator = make_shared<NVE>(pd, pg, sys, params);
...
integrator->addInteractor(my_interactor);
```

Beware that the NVE verlet algorithm will present an energy drift coming from numerical accuracy that will be most visible in single precision mode [2].


### References  
[1] https://en.wikipedia.org/wiki/Verlet_integration#Velocity_Verlet  
[2] [A common, avoidable source of error in molecular dynamics integrators. Ross A. Lippert et. al. Journ. of Chem. Phys. 2007](http://dx.doi.org/10.1063/1.2431176)
