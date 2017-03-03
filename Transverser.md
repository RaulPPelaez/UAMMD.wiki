A Transverser is a concept that refers to the action of going through each element of something. It is used throughout the project to outsource the logic of some computation from the transversing itself.

For example, you want to compute the interaction between neighbour particles in a custom way, but you dont want to care about how the neighbour list is constructed or used. Or you want all particles to interact with all the others in some way, without caring about how the NBody Module does or without changing it in any way.
In this cases, a transverser is used.

A Transverser holds information about what to do with a pair of particles, what information is needed to compute this interaction, or what to do when a particle has interacted with all pairs it is involved in.

Being such a general concept, a Transverser is usually used as a template argument, and therefore cannot be a base virtual class that can be inherited. This is why it is a "concept". No assumption can be made about the return types of each function, or the input parameters, the only things general are the function names and the number of arguments.



Refer to each module to know how to implement a valid Transverser.

Usually, the skeleton for a Transverser will be something like:

```c++
/*Can be a struct or a class, as long as the functions and arguments are consistent!*/
struct myListTransverser{
    /*A struct containing the computation result for each particle,
      it can be as complex as necesary, or dont exist at all*/
   struct returnInfo{
    /*In this case, a returnInfo struct wont be necessary
      and real3 could be used directly!*/
    real3 quantity;
   };
   myListTransverser(real3* d_ptr/*TODO all the parameters needed*/):device_ptr(d_ptr) /*Initialize the parameters*/
   {/*Note that this is host code*/}

   /*This returns the initial value of the quantity being summed*/
   inline __device__ returnInfo zero(){ return {make_real3(0)};}

   /*What to do with a given pair of particles, a simple transverser only takes two real4 with the positions*/
   inline __device__ returnInfo compute(const real4 &pi, const real4 &pj){
   /*A simple transverser could ask only for the position of both particles,
     any info can be provided in the form of an additional struct defined inside this one*/
   /*The same happends with the return info, a simple transverser could return only a real4 (i.e the force)
     but any info could be returned, again, by creating a struct inside this one*/
   /*TODO do something with i and j and return!*/
     return {make_real3(0)};
  }
  /*The returnInfo for all neighbours will pass through the second argument of this function,
     one at a time. The first time, total will be the value returned by zero()*/
  inline __device__ void accumulate(returnInfo &total, const returnInfo &current){
   /*TODO do something with the current value and the total, i.e just summing*/
     total.quantity += current.quantity; 
  }
  /*This function takes the index of a particle and the total quantity summed for all its neighbours.
  The index is in the original order of the particles*/
  inline __device__ void set(uint pi, const returnInfo &total){
   /*TODO do something with the total summed quantity, i.e write it to global memory*/
     device_ptr[pi] = total.quantity;
  }
private:
real3* device_ptr;
};
```
***
[1] https://github.com/RaulPPelaez/UAMMD/wiki/List-Transverser

[2] https://github.com/RaulPPelaez/UAMMD/wiki/Nbody-Forces

[3] https://github.com/RaulPPelaez/UAMMD/wiki/External-Forces