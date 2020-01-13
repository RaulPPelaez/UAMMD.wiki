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
  using TorsionalBondType = TorsionalBondedForces_ns::TorsionalBond;
  using Torsional = TorsionalBondedForces<TorsionalBondType>;
  //TorsionalBond needs a simulation box
  Box box(128);
  Torsional::Parameters ang_params;
  ang_params.readFile = "torsional.bonds";
  auto abf = make_shared<Torsional>(pd, sys, ang_params, TorsionalBondType(box));
  ...
  myIntegrator->addInteractor(abf);
```