Some modules (PairForces[1]) use a Potential to evaluate forces and energies between two particles.  

A Potential must provide:
  * Transversers[2] that compute the energy and force due to a given potential via ```get*Transverser(Box box, shared_ptr<ParticleData> pd)``` functions.
  * A ```real getCutOff();``` method that returns the maximum interaction distance.
  * Handle particle types via a ```setPotParameters(int typei, int typej, InputParameters p)``` method.   
## Example  
A Lennard-Jonnes potential:  
```c++  
  //This is the general interface for setting up a potential
  auto pot = make_shared<Potential::LJ>(sys);
  {
    //Each Potential describes the pair interactions with certain parameters.
    //The needed ones are in InputPairParameters inside each potential, in this case:
    Potential::LJ::InputPairParameters par;
    par.epsilon = 1.0;
    par.shift = false;

    par.sigma = 1;
    par.cutOff = 2.5*par.sigma;
    //Once the InputPairParameters has been filled accordingly for a given pair of types,
    //a potential can be informed like this:
    pot->setPotParameters(0, 0, par);
  }
```
This "pot" instance can now be passed to PairForces for example.  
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
For a more complex Potential that requires the velocities, id's and positions of each pair see DPD.cuh[3].  
## Currently implemented potentials

  * RadialPotential. A template for potentials that depend only on the distance. A functor must be provided with the force and energy functions.
  * Potential::LJ is a RadialPotential that will compute the Lennard-Jonnes potential.  
  * Potential::DPD computes the interaction between a pair of particles following the dissipative particle dynamics theory. It should be used with an NVE integrator, like VerletNVE.  
See misc/Potential.cuh for more information.
***  
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Pair-Forces  
[2] https://github.com/RaulPPelaez/UAMMD/wiki/Transverser  
[3] https://github.com/RaulPPelaez/UAMMD/wiki/DPD  