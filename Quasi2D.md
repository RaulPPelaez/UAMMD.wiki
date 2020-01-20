Quasi2D Integrator. This module encodes the algorithm described in [1].  

This integrator solves the Brownian Dynamics with Hydrodynamic interactions equation where particles are restricted to move in a 2D environment.  
The hydrodynamic kernel is free to choose as a kernel argument, mainly:  
 1- **True2D**  -> Pure 2D hydrodynamics, using the 2D FCM kernel (just 3D with z=0)  
 2- **Quasi2D** -> 3D hydrodynamics acting on 2D particles. 3D FCM kernel integrated in z.  
 3- **Saffman** -> Saffman hydrodynamic kernel.  

Any hydrodynamic kernel can be provided as a functor with the following prototype (i.e for True2D):  

```c++
struct True2D{
//This function returns the relation between the gaussian kernel variance and the hydrodynamic radius,
// which varies with the kernel
  static inline __host__ __device__ real getGaussianVariance(real a){
    return pow(a*0.66556976637237890625, 2);
  }
//This function returns whether the kernel needs to spread thermal drift or not
  static inline bool hasThermalDrift(){ return false;}

//This function returns f_k and g_k in the Fourier representation of the hydrodynamic Green function:
// \hat{G}_\vec{k} = 1/\eta [ g_k(k*a)  \vec{k_perp}\dyadic\vec{k_perp} + f_k(k*a\vec{k}\dyadic\vec{k} ]
//See eq.25 in [1].

__device__ real2 operator()(real k2, real a){
  //For True2D:
  real f_k = 0;
  real g_k = 1/(k2*k2)
  return {f_k, g_k};
}
};
```
The spreading/interpolation is currently done via a Gaussian kernel, but any kernel might be chosen in BDHI_quasi2D.cuh.  

## USAGE:  
Create the module as any other integrator with the following parameters:  
```c++
    auto sys = make_shared<System>();
    auto pd = make_shared<ParticleData>(N,sys);
    auto pg = make_shared<ParticleGroup>(pd,sys, "All");

    using Kernel = BDHI::Quasi2D::q2D;
    using Hydro2D = BDHI::Quasi2D<Kernel>;

    Hydro2D::Parameters par;
    par.temperature = temperature;
    par.viscosity = viscosity;
    par.dt = dt;
    par.hydrodynamicRadius = hydrodynamicRadius;
    //par.cells = make_int2(cells_x, cells_y); //Cell dimensions control accuracy, can be forced
    par.tolerance = 1e-5; //Controls accuracy through the number of cells
    par.box = box; //boxSize.z will be ignored if != 0
    //par.hydroKernel = std::make_shared<Kernel>(...) //Optionally you can pass an instance of the hydrodynamic kernel to be used.
    auto q2D = make_shared<Hydro2D>(pd, pg, sys, par);

    //Add any interactor
    q2D->addInteractor(...);
    ...

    //forward simulation 1 dt:
    q2D->forwardTime();

```

### References:  

[1] Hydrodynamic fluctuations in quasi-two dimensional diffusion. Raul P. Pelaez, et. al. JSTAT 2018  
