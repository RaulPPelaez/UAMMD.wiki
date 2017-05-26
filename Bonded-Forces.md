BondedForces is an interactor[1] Module.

Computes forces between pairs of particles (or a particle with a point in space) due to a bond (like an harmonic or FENE spring).

See Interactor/BondedForces.cuh for more info

## For users

BondedForces is created like any other Interactor module in the input file[2] and then passed to an integrator.

BondedForces needs a functor[3] with the information of what to do with a given bond, i.e the potential.


There are three types of bonds:  

   - particle-particle Bonds (BondedForces)  
   - particle-point Bonds (Fixed Point) (BondedForces)  
   - particle-particle-particle bonds (ThreeBodyBondedForces)  


The format of the input file is the following, just give a list of bonds, the order doesnt matter as long as no bond is repeated:  
```
    nbonds
    i j BONDINFO
    .
    .
    .
    nbondsFixedPoint <- Can be zero or not be in at all in the file
    i px py pz BONDINFO
```
Where i,j are the indices of the particles. BONDINFO can be any number of rows, as described by the bond functor BondedForces is used with. For example, in BondedType::Harmonic BONDINFO must be "k r0", meaning that the file needs 4 columns for particle-particle bonds.    

In the case of ThreeBondedforces i j k are needed instead of i j. The order doesnt matter, but j must always be the central particle.  


Note that a **particle pair has to be added only once**. So if particles 0 and 1 are bonded, only the line 0 1 k r0 (or 1 0 k r0) is needed.https://github.com/RaulPPelaez/UAMMD/wiki/Interactor  
  

**Nbonds** is the number of particle-particle bonds. Note that 0 is a valid number of bonds.  

**NbondsFixedPoint** is the number of particle-point bonds. This bonds will joint a particle with the point xyz.


There are three default implemented potential functors, Harmonic, HarmonicPBC and FENE. You can use Harmonic as a template for new bond forces. See Interactor/BondedForces.cuh for more info.  

```c++
   /*Harmonic bond, a good example on how to implement a bonded force*/
  struct Harmonic{
    /*Needs a struct called BondInfo with
      the parameters that characterize a bond*/
    struct BondInfo{
      real r0, k;
    };
    /*A device function called force with these arguments that returns f/r for a given bond.
      Note that this function will be called for ij and ji*/
    /*In the case of a Fixed Point bond, j will be 0*/
    inline __device__ real force(int i, int j, const real3 &r12, const BondInfo &bi){
      real r2 = dot(r12, r12);
      if(r2==real(0.0)) return real(0.0);
      real invr = rsqrtf(r2);
      real f = -bi.k*(real(1.0)-bi.r0*invr); //F = -k·(r-r0)·rvec/r
      return f;
    }
    /*A function called readbond that reads a bond from in (the bond file).
      This function will be called for every line in the file except for the first*/
    static __host__ BondInfo readBond(std::istream &in){
      /*BondedForces will read i j or i x y z, readBond has to read the rest of the line*/
      BondInfo bi;
      in>>bi.k>>bi.r0;
      return bi;
   }
  };
```  

HarmonicPBC is the same as Harmonic, but applies PBC before computing the force so bonds can be set between particles that start further than L/2.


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
