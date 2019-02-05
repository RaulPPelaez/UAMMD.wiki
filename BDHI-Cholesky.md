See Integrator/BDHI/BDHI_Cholesky.cuh  

BDHI::Cholesky is a Brownian Dynamics with Hydrodynamic Interactions method. It is used with BDHI::EulerMaruyama [1]. 

Computes and stores the full Mobility matrix as a 3N x 3N dense matrix using the Rotne-Prager-Yamakawa tensor.  

**M·F** is computed with cublas gemv (a dense Matrix vector product, taking into account that it is a symmetric matrix)  
**B** is computed with the cholesky factorization of M using cuSolver's potrf. Then B·dW is another Matrix vector product, taking into account that B is a triangular matrix.  

The noise **dW** is computed with cuRAND.  

## USAGE  
Use it alongside a Brownian Hydrodynamics integrator [1].

```c++
  BDHI::Parameters par;
  par.temperature = 1.0;
  par.viscosity = 1.0;
  //If the hydrodynamic radius is not provided, this module will try to get the particle radius from 
  //the global ParticleData radius. If that was not provided either, it will fail with a critical error message.
  //par.hydrodynamicRadius = 1.0;
  par.dt = 0.01;
  
  auto bdhi = make_shared<BDHI::EulerMaruyama<BDHI::Cholesky>>(pd, pg, sys, par);
```
In the case of different sized particles Cholesky uses the RPY approximation given in [2].  

<!--- The div(M) term is computed as an NBody force between all pairs of particles using the analytical derivative of the Rotne-Prager-Yamakawa tensor. --->





***   
### References  

[1] https://github.com/RaulPPelaez/UAMMD/wiki/BDHI-EulerMaruyama   
[2] P.J. Zuk  et al. 2014. Journal of Fluid Dynamics. "Rotne–Prager–Yamakawa approximation for different-sized particles in application to macromolecular bead models." 
