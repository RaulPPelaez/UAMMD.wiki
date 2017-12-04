A Brownian Dynamics with Hydrodynamic Interactions integrator[1].  See BDHI_EulerMaruyama.cuh

BDHI::EulerMaruyama solves the following differential equation:  
 
``` dX = K·X·dt + M·F·dt + sqrt(2·kb·T·dt)·B·dW + T·div(M)·dt```  

Where:
  * X - Positions                                                                                                                                               
  * M - Mobility matrix -> M = D/kT                                                                                                                             
  * K - Shear matrix                                                                                                                                            
  * dW- Brownian noise vector (gaussian numbers with mean=0, std=1)                                                                                                                                   
  * B - B*B^T = M -> i.e Cholesky decomposition B=chol(M) or Square root B=sqrt(M)                                                                              
  * divM - Divergence of the mobility matrix, zero in 3D.  

## USAGE  
Use it as any other integrator module.

BDHI::EulerMaruyama needs a BDHI Method template argument, see below for a list of available methods.  

The following parameters are available in BDHI::EulerMaruyama::Parameters:

  * ```std::vector<real3> K``` Shear matrix where K[0] = {Kxx, Kxy, Kxz}, ... Defaults to 0
  * ```real temperature``` Temperature of the solvent
  * ```real viscosity``` Viscosity of the solvent
  * ```real hydrodynamicRadius``` Hydrodynamic radius of the particles (same for all particles)
  * ```real tolerance = 1e-3``` For BDHI_Lanczos and BDHI_PSE, error tolerance in iterative methods
  * ```real dt```  Time step
  * ```bool is2D = false``` Set to true if the system is 2D
  * ```Box box``` Box size for periodic methods like BDHI_PSE. It is ignored in infinite box methods (Cholesky, Lanczos)  


## BDHI Methods  
BDHI::EulerMaruyama needs a method with the methods:  
  * setup_step(cudaStream); Any computation needed at the start of a step
  * computeMF(real3* d_MF, cudaStream); Computes M·F and stores it in device array d_MF
  * computeBdW(d_BdW, cudaStream); Computes B·dW and stores it in device array d_BdW
  * computeDivM(d_divM, cudastream); Computes div(M), only if the system is 2D
  * finish_step(cudaStream); Performs any needed computation at the end of a step.  

See BDHI_Colesky.cuh for an example.  

Currently implemented methods:  
  * Cholesky [2] 
  * Lanczos [3]
  * PSE [4]  

## EXAMPLE  

```c++
#include"uammd.cuh"
using namespace uammd;
int main(int argc, char *argv[]){
...
using BDHI_Euler = BDHI::EulerMaruyama<BDHI::Cholesky>;

BDHI_Euler::Parameters params;
...
auto integrator = make_shared<BDHI_Euler>(pd, pg, sys, params);
...
return 0;
}

```

***

References:  
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Integrator  
[2] https://github.com/RaulPPelaez/UAMMD/wiki/BDHI_Cholesky  
[3] https://github.com/RaulPPelaez/UAMMD/wiki/BDHI_Lanczos   
[4] https://github.com/RaulPPelaez/UAMMD/wiki/BDHI_PSE  