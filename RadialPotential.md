This Potential[1] can be used alongside PairForces[2] to compute forces/energies that depend only on the distance between particles.    
RadialPotential allows to have different parameters for different types of particles (a pair with types 0,0 can be different from 0,1 or 1,1 for example).  
## Usage  
A Lennard-Jonnes potential:  
```c++  
  //Potential::LJ is an alias for Potential::RadialPotential<Potential::LJFunctor>
  auto pot = make_shared<Potential::LJ>(sys);
  {
    Potential::LJ::InputPairParameters par;
    par.epsilon = 1.0;
    par.shift = false;
    par.sigma = 1;
    par.cutOff = 2.5*par.sigma;
    pot->setPotParameters(0, 0, par);
    //Add any additional interactions
    pot->setPotParameters(1, 1, par);
    par.epsilon = 0.0;
    pot->setPotParameters(0, 1, par);
  }
```
This "pot" instance can now be passed to PairForces:  
```c++
    PairForces::Parameters params;
    params.box = box;  //Box to work on
    auto pairforces = make_shared<PairForces>(pd, sys, params, pot);
```
### Specialize RadialPotential with other potential function
An arbitrary radial potential:   
```c++
    //RadialPotential needs a struct to be used as a Potential in
    //a module (i.e PairForces, NBodyForces...).
    //RadialPotential expects a functor with the rules of this one:
    //   -InputPairParameters, a type with the necessary parameters to differentiate between type pairs
    //   -PairParameters, a type with type pair parameters that the GPU computation will use (can be an alias of InputPairParameters).
    //   -A force, energy and virial (not yet) functions taking a squared distance and a PairParameters
    //   -A processPairParameters function that transforms between InputPairParameters and PairParameters
    struct MyPotentialFunctor{
      //The input parameters needed for a given pair of types
      struct InputPairParameters{
	real cutOff;
      };
      //The parameters that will be accessible in the GPU for a given pair of types
      //Can be an alias of InputPairParameters
      struct PairParameters{
	real cutOff2;
      };

      //Return the Force/r at a squared distance r2 
      static inline __host__ __device__ real force(const real &r2, const PairParameters &params){
	if(r2 >= params.cutOff2) return 0;
	return 1/r2;      
      }

      //Return the energy at a given squared distance.
      static inline __host__ __device__ real energy(const real &r2, const PairParameters &params){	       
	if(r2 >= params.cutOff2) return 0;
	return 1.0;      
      }

      //Transform between InputPairParameters and PairParameters
      static inline __host__ PairParameters processPairParameters(InputPairParameters in_par){
	PairParameters params;
	params.cutOff2 = in_par.cutOff*in_par.cutOff;
	return params;	
      }
    
    };

  //This is the general interface for setting up a potential
  using MyPotential = Potential::RadialPotential<MyPotentialFunctor>;
  auto pot = make_shared<MyPotential>(sys);
  {
    //Each Potential describes the pair interactions with certain parameters.
    //The needed ones are in InputPairParameters inside each potential, in this case:
    MyPotential::InputPairParameters par;
    par.cutOff = 2.5;
    //Once the InputPairParameters has been filled accordingly for a given pair of types,
    //a potential can be informed like this:
    pot->setPotParameters(0, 0, par);
  }

```
You can use this as a template for implementing a new radial potential.  
For a more complex Potential see examples/customPotentials.cu  
## Currently implemented potentials

  * RadialPotential. A template for potentials that depend only on the distance. A functor must be provided with the force and energy functions.
  * Potential::LJ is a RadialPotential that will compute the Lennard-Jonnes potential.  
  * Potential::DPD computes the interaction between a pair of particles following the dissipative particle dynamics theory. It should be used with an NVE integrator, like VerletNVE.  
See misc/Potential.cuh for more information.  
***  
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Potential    
[2] https://github.com/RaulPPelaez/UAMMD/wiki/Pair-Forces  
[3] https://github.com/RaulPPelaez/UAMMD/wiki/DPD  