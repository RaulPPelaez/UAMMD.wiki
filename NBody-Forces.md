NBody Forces is an interactor Module [1].
It makes all particle in the system interact with all the others directly, as an NxN computation.

# For users

Nbody is used as any other interactor module. The customization of what to do with each pair of particles and what to do with all particles interacting with particle i is communicated using the Tansverser [3] concept. Passing it as a template parameter.

In SimulationConfig.cpp
```c++
struct MyTransverser{
/*Your transverser*/
...
};

SimulationConfig::SimulationConfig(...){

MyTransverser tr(/*all info needed*/);
auto interactor = make_shared<NBodyForces<MyTransverser>>(tr);
...
integrator->addInteractor(interactor);
}
```
See below for how to implement a Transverser.


# For developers

NBody is a very simple class in which the main kernel, NBody_ns::computeGPU contains the NVIDIA nbody algorithm [2]. The transversal of the system by each particle is performed by this function. While the logic of what to do with each pair of particles and with all the pairs involving particle i its outsourced using the Transversed concept [3].

# Implementing a NBody Transverser
See [3] for more info on the Trnasverser concept.

This is the skeleton of a Nbody Trnasverser:

```c++
/*Can be a struct or a class, as long as the functions and arguments are consistent!*/
struct myTransverser{
    /*A struct containing the computation result for each particle,
      it can be as complex as necesary, or dont exist at all*/
   struct returnInfo{
    /*In this case, a returnInfo struct wont be necessary
      and real3 could be used directly!*/
    real3 quantity;
   };
   myTransverser(real3* d_ptr/*TODO all the parameters needed*/):device_ptr(d_ptr) /*Initialize the parameters*/
   {/*Note that this is host code*/}

   /*This returns the initial value of the quantity being summed*/
   inline __device__ returnInfo zero(){ return {make_real3(0)};}

   /*What to do with a given pair of particles, a simple transverser only takes two real4 with the positions*/
   inline __device__ returnInfo compute(const real4 &pi, const real4 &pj){
   /*TODO do something with i and j and return!*/
     return {make_real3(0)};
  }
  /*The returnInfo for all neighbours (all particles in this case) will pass through the second argument of this function,
     one at a time. The first time, total will be the value returned by zero()*/
  inline __device__ void accumulate(returnInfo &total, const returnInfo &current){
   /*TODO do something with the current value and the total, i.e just summing*/
     total.quantity += current.quantity; 
  }
  /*This function takes the index of a particle and the total quantity summed for all the others*/
  inline __device__ void set(uint pi, const returnInfo &total){
   /*TODO do something with the total summed quantity, i.e write it to global memory*/
     device_ptr[pi] = total.quantity;
  }
private:
real3* device_ptr;
};

```

Notice how this works for any general NxN computation, i.e summing the forces of all particles acting on each other or performing a matrix vector multiplication.



***


[1] https://github.com/RaulPPelaez/UAMMD/wiki/Interactor

[2]http://http.developer.nvidia.com/GPUGems3/gpugems3_ch31.html

[3] https://github.com/RaulPPelaez/UAMMD/wiki/Transverser











