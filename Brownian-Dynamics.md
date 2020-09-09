A Brownian Dynamics integrator[1].  See BrownianDynamics.cuh

BD::EulerMaruyama solves the following differential equation:  
  
``` dX = K·X·dt + M·F·dt + sqrt(2·kb·T·dt)·B·dW```  

Where:
  * X - Positions  
  * M - Mobility matrix -> M = D/kT  
  * K - Shear matrix  
  * dW- Brownian noise vector (gaussian numbers with mean=0, std=1)  
  * B - B*B^T = M -> i.e Cholesky decomposition B=chol(M) or Square root B=sqrt(M)  

Using a simple forward Euler scheme. The mobility is just a number (no hydrodynamic interactions). 

## USAGE  
Use it as any other integrator module.  

BD::EulerMaruyama

The following parameters are available in BD::EulerMaruyama::Parameters:

  * ```std::vector<real3> K``` Shear matrix where K[0] = {Kxx, Kxy, Kxz}, ... Defaults to 0
  * ```real temperature``` Temperature of the solvent
  * ```real viscosity``` Viscosity of the solvent
  * ```real hydrodynamicRadius``` Hydrodynamic radius of the particles (same for all particles)*
  * ```real dt```  Time step
  * ```bool is2D = false``` Set to true if the system is 2D  

\* If this parameter is not provided, the module will try to use the particle's radius as the hydrodynamic radius of each particle. If particle radius has not been allocated prior construction of EulerMaruyama it will fail.  
## EXAMPLE  

```c++
#include"uammd.cuh"
using namespace uammd;
int main(int argc, char *argv[]){
...
using BD = BD::EulerMaruyama;

BD::Parameters par;
par.temperature=1;
par.viscosity=1;
par.hydrodynamicRadius=1;
par.dt=0.01;
...
auto bd = make_shared<BD>(pd, pg, sys, par);
...
//Add any interactor[2]
bd->addInteractor(myInteractor);
...
//Take simulation to the next step
bd->forwardTime();
...
return 0;
}

```

***

References:  
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Integrator  
[2] https://github.com/RaulPPelaez/UAMMD/wiki/Interactor   
[3] Temporal Integrators for Fluctuating Hydrodynamics. Delong et. al. (2013) Phys. Rev. E 87, 033302.  
[4] Brownian dynamics of confined suspensions of active microrollers. Balboa et. al. (2017) J. Chem. Phys. 146; https://doi.org/10.1063/1.4979494  
