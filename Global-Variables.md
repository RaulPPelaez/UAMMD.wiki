The variables declared as extern in globals/globals.h will be available throughout all the files in the project.

This variables include:  
* **GlobalConfig gcnf**: A list of parameters such as the number of particles or the temperature.  
* **Xorshift128plus grng**: A random number generator, initialized with gcnf.seed in setParameters.  
* **GlobalConfigGPU**: A GPU constant memory list of parameters.  
* **uint current_step**: The current simulation step.  
* **Vector4 pos**: A GPU/CPU array with the particle positions as x,y,z, color
* **Vector4 force**: A GPU/CPU array with the total forces acting on each particle as fx,fy,fz, unused
* **Vector3 vel**: A GPU/CPU array with the velocities of each particle, only initialized if needed.

See more about the different objects in [1].  
***  
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Utils 