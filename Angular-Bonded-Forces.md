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
  using AngularBondType = AngularBondedForces_ns::AngularBond;
  using Angular = AngularBondedForces<AngularBondType>;
  //AngularBond needs a simulation box
  Box box(128);
  Angular::Parameters ang_params;
  ang_params.readFile = "angular.bonds";
  auto abf = make_shared<Angular>(pd, sys, ang_params, AngularBondType(box));
  ...
  myIntegrator->addInteractor(abf);
  ...
```