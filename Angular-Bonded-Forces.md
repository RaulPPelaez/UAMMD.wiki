Three bonded forces, AKA three body springs.  
  Joins three particles with an angle bond i---j---k  
  Needs an input file containing the bond information as:  
```
  nbonds
  i j k BONDINFO
  .
  .
  .
```
  K is the harmonic spring constant, r0 its eq. distance and ang0 the eq angle between ijk.   
  The order doesnt matter as long as j is always the central particle in the bond.  
  Where i,j,k are the indices of the particles. BONDINFO can be any number of rows, as described by the BondedType AngularBondedForces is used with, see AngularBondedForces_ns::AngularBond for an example.  
  A bond type can be ParameterUpdatable.  
 ## USAGE:
```c++
  //Choose a bond type
  using Potential = AngularBondedForces_ns::AngularBond;
  using Angular = AngularBondedForces<Potential>;
  //AngularBond needs a simulation box
  Box box(128);
  auto pot = make_shared<Potential>(box);
  Angular::Parameters ang_params;
  ang_params.readFile = "angular.bonds";
  auto abf = make_shared<Angular>(pd, sys, ang_params, pot);
  ...
  myIntegrator->addInteractor(abf);
  ...
```
## Defining a new bond potential  
You can take the default bond potential in AngularBondedForces.cuh, copy it and modify it with your own special interaction.  
Note that a bond potential can be ParameterUpdatable[1].  

```c++
   struct MyAngularBond{ //: public ParameterUpdatable {
      Box box;
      MyAngularBond(Box box): box(box){}
      struct BondInfo{
	real ang0, k;
      };

 //   void updateSimulationTime(real newt){
//      This function will be called at the beginning of each step if this struct inherits ParameterUpdatable.
//    }

      inline __device__ real3 force(int i, int j, int k,
				    int bond_index,
				    real3 posi,
				    real3 posj,
				    real3 posk,
				    BondInfo bond_info){
	//const real ang0 = bond_info.ang0;
	//const real kspring = bond_info.k;
        //Your force goes here
        //bond_index can be either i,j or k depending on the current particle being computed.
        //i,j,k and bond_index are indices of the different particles in the current order in ParticleData
        //If you need particle id (names, indices in the original order) instead you have to transform it with a pointer to "id" provided by ParticleData, original_index_i = index2id[i].
        return real3();
      }

      static BondInfo readBond(std::istream &in){
	BondInfo bi;
	in>>bi.k>>bi.ang0;
	return bi;
      }

    };    
```  

### References  

[1] https://github.com/RaulPPelaez/UAMMD/wiki/Parameter-Updatable  