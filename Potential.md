This file contains definitions for the potentials that can be used with PairForces[1].

You can include new potentials either here or in the input file [2].  

A Potential must implement a functor that computes the energy and force at some distance due to a given potential. A minimal example of what a potential should look:

```c++
  /*A minimal example of what a potential needs to implement*/
  class TinyPotential{
  public:
    /*The type of the parameters of a certain pair*/
    typedef real TypeParams;
    /*A default constructor*/
    TinyPotential(){};
    /*A constructor that takes the maximum distance two particles will have (the range of the neighbour list)*/
    TinyPotential(real rmax){};

    /*A functor that takes a squared distance and the types of a particle pair*/
    template<bool many_types>
    struct computeFunctor{
      inline __device__ real operator()(real r2, int typei, int typej){
        return 0;
      }
    };
    /*Return a functor that computes f/r*/
    template<bool many_types>
    computeFunctor<many_types> getForceFunctor(){
      return computeFunctor<many_types>();
    }
    /*Return a functor that computes energy*/
    template<bool many_types>
    computeFunctor<many_types> getEnergyFunctor(){
      return computeFunctor<many_types>();
    }

    /*What should i do with the parameters of a type pair*/
    void setPotParams(int namei, int namej, TypeParams tp){
      return;
    }

  };



```   
An instance of this class will be created inside PairForces, and get*Functor() will be issued when needed.  
This means that one can do any king of calculation on construction and on each step, like filling an array of random numbers, fetching the force from a texture...  

Also, any kind of parameters can be specified per pair type. Notice that the type parameters must be handled by the potential class. So you must decide if you want to ignore different types, put the parameters on a texture...

## Currently implemented potentials

Potential::LJ will use the Lennard-Jonnes potential.  
The parameters for a pair type are a real4 containing: {epsilon, sigma, rcut, shift}  
Shift!=0 will cause to the force/energy to be shifted so lj(rcut) = 0.   

This can be easily used as a template for other radial potentials.   

See misc/Potential.cuh for more information.
***  
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Pair-Forces  
[2] https://github.com/RaulPPelaez/UAMMD/wiki/Input-File  