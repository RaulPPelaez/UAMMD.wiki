Brownian Dynamics with Hydrodynamic Interactions (BDHI).  
Besides having a self mobility, particles now have a cross mobility that dictates how it will move when a force is applied on the rest of particles. The mobility is no longer a number but a 3Nx3N tensor:

``` c++
dX/dt = M·F + sqrt(2kT M/dt)·dW
```
Where **M** is the mobility tensor, **F** the the forces acting on each particle and **dW** a vector of random gaussian numbers with zero mean and unit variance.  
Currently only one Integrator is available, BDHI::EulerMaruyama[2].


***  
References:  

[1] Brownian dynamics with hydrodynamic interactions. Donald L. Ermak and J. A. McCammon.  J. Chem. Phys. 69, 1352 (1978); doi: 10.1063/1.436761

[2] https://github.com/RaulPPelaez/UAMMD/wiki/BDHI-EulerMaruyama