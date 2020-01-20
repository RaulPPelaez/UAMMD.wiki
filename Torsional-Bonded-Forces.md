Four bonded forces, AKA torsional springs.  
  Joins four particles with a torsional bond i---j---k---l  
  Needs an input file containing the bond information as:  
```  
nbonds
  i j k l BONDINFO
  .
  .
  .
```


  Where i,j,k,l are the indices of the particles. BONDINFO can be any number of rows, as described by the BondedType TorsionalBondedForces is used with, see TorsionalBondedForces_ns::TorsionalBond for an example.  
  The order doesnt matter.  
  A bond type can be ParameterUpdatable.  
##  USAGE:  
```c++
  //Choose a bond type
  using Potential = TorsionalBondedForces_ns::TorsionalBond;
  using Torsional = TorsionalBondedForces<Potential>;
  //TorsionalBond needs a simulation box
  Box box(128);
  auto pot = make_shared<Potential>(box);
  Torsional::Parameters ang_params;
  ang_params.readFile = "torsional.bonds";
  auto abf = make_shared<Torsional>(pd, sys, ang_params, pot);
  ...
  myIntegrator->addInteractor(abf);
```
## Defining a new bond potential  
You can take the default bond potential in TorsionalBondedForces.cuh, copy it and modify it with your own special interaction.
Note that a bond potential can be ParameterUpdatable[1].
```c++
  struct MyTorsionalBond{ //: public ParameterUpdatable {
      Box box;
      MyTorsionalBond(Box box): box(box){}
      struct BondInfo{
	real ang0, k;
      };

 //   void updateSimulationTime(real newt){
//      This function will be called at the beginning of each step if this struct inherits ParameterUpdatable.
//    }

      inline __device__ real3 force(int i, int j, int k, int l,
				    int bond_index,
				    real3 posi,
				    real3 posj,
				    real3 posk,
                                    real3 posl,
				    BondInfo bond_info){
	//const real ang0 = bond_info.ang0;
	//const real kspring = bond_info.k;
        //Your force goes here
        //bond_index can be either i,j,k or l depending on the current particle being computed.
        //i,j,k,l and bond_index are indices of the different particles in the current order in ParticleData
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