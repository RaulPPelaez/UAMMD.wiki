BondedForces is an interactor[1] Module.

Computes forces between pairs of particles (or a particle with a point in space) due to a bond (like an harmonic or FENE spring).

## For users

BondedForces is created like any other Interactor module in the input file[2] and then passed to an integrator.

BondedForces needs a little functor[3] with the information of what to do with a given bond, i.e the potential.

Additionally, a file containing the bond information is needed. The format of this file is:

```
Nbonds
i j K r0
.
.
.
NbondsFixedPoint
i x y z K r0
.
.
.
```

Where K is the strength of the bond and r0 its equilibrium distance. The meaning of K and r0 will ultimately be determined by the BondType. For example with FENE r0 will be the maximum distance.   

Note that a **particle pair has to be added only once**. So if particles 0 and 1 are bonded, only the line 0 1 k r0 (or 1 0 k r0) is needed.https://github.com/RaulPPelaez/UAMMD/wiki/Interactor
  

**Nbonds** is the number of particle-particle bonds. Note that 0 is a valid number of bonds.

**NbondsFixedPoint** is the number of particle-point bonds. This bonds will joint a particle with the point xyz.


There are two default implemented potential functors, Harmonic and FENE:

```c++
namespace BondType{
  struct Harmonic{

    inline __device__ real operator()(const real3 &r12, const real &k, const $
#ifdef SINGLE_PRECISION
      real invr = rsqrtf(dot(r12, r12));
#else
      real invr = rsqrt(dot(r12, r12));
#endif    
      return -k*(real(1.0)-r0*invr); //F = -k·(r-r0)·rvec/r          


    }
    
  };

  struct FENE{
    inline __device__ real operator()(const real3 &r12, const real &k, const $
      real r2 = dot(r12, r12);
      real r02 = r0*r0;
    
      return -r02*k/(r02-r2); 
    }
  };
  
}
```

In order to use BondedForces:

```c++
SimulationConfig::SimulationConfig(){
...


auto bondf = make_shared<BondedForces<BondType::Harmonic>>("file.2bonds");
...
integrator->addInteractor(bondf);
...
```

## For developers

BondedForces uses a kind of neighbour list (similar to CellList[4]). In this case, the list is given through the file in form of particle pairs. Therefore the "list" is computed only once when initializing.

***

[1]https://github.com/RaulPPelaez/UAMMD/wiki/Interactor

[2]https://github.com/RaulPPelaez/UAMMD/wiki/Input-File

[3]https://github.com/RaulPPelaez/UAMMD/wiki/Programming-Tools

[4]https://github.com/RaulPPelaez/UAMMD/wiki/CellList
