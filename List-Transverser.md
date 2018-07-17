Transversing a **neighbour list**[1] requires a list transverser. This concept is used by RadialPotential and any other entity that needs to transverse a neighbour list.

# For developers

When transversing the list, NeighbourList outsources the logic independent of the transversing itself to a Transverser. 
A Transverser contains the logic about what to do with each pair of neighbours in the system, and what to do with all neighbours of a certain particle. It is an abstract entity which has no class or struct by itself. 

The core pseudocode of this process is like this. Given a Transverser tr:

```c++
for (all particles i)
   quantity = tr.zero();
   info_i = tr.getInfo(i)
   for (all neighbours j of i)
        info_j = tr.getInfo(j);
        tr.accumulate( quantity, tr.compute(info_i, info_j));
   tr.set(i, quantity) /*Do someghint with the total quantity*/

```

Being an abstract, non-existant template entity. A transverser has to follow very few rules. The code for transversing the list will be created on compile time when a new transverser is passed.  
This means that there are no restrictions about what any of the members of a Transverser do, or even the types involved in each member. As long as the logic can be written as above!  

For example, a Transverser can sum the force (as a real3) for all neighbours of a given particle and then write then total to global memory if:
* zero() returns a real3 as make_real4(0)
* compute() returns a real3 with the force between i,j
* accumulate() takes two real4 and just does first_arg += second_arg;
* set() writes the final results to the position i of a device array.

With this concept in mind any logic that involves passing for each particle through all its neighbours can be implemented.

A transverser is passed as argument to the functions ```transverseList``` of a neighbour list or ```transverse``` of the NBody[2] submodule.  
### Implementing a List transverser  

This is the skeleton of a list transverser (See i.e BDHI_Lanczos.cu for an example):

```c++

struct myListTransverser{
   //A struct containing the necessary data for a pair, it doesnt have to exists, in which case only the positions
   // of the particle pair are passed to compute()
   struct Info{
     real3 vel;
   };
   //A struct containing the computation result for each particle,
   // it can be as complex as necesary, or not exist at all
   struct returnInfo{
    //In this case, a returnInfo struct wont be necessary
    //  and real3 could be used directly!
    real3 quantity;
   };
   myListTransverser(real3* d_ptr, real3*vel/*TODO all the parameters needed*/):device_ptr(d_ptr), vel(vel) //Initialize the parameters
   {//Note that this is host code}

   //This returns the initial value of the quantity being summed
   inline __device__ returnInfo zero(){ return {make_real3(0)};}
   
   //This function is called for each particle and must return the needed data that will be lated used in compute
   //When this function is not present, compute will only take two arguments instead of four
   //pi is the index of a particle in the same order as pd->get*(), i.e 0 means the index of the first particle in pd->getId()
    inline __device__ Info getInfo(int pi){
       return  {vel[pi]};
    }

   //What to do with a given pair of particles, if getInfo() is not present only takes two real4 with the positions
   inline __device__ returnInfo compute(const real4 &pi, const real4 &pj, Info infoi, Info infoj){
   /*A simple transverser could ask only for the position of both particles,
     any info can be provided in the form of an additional struct defined inside this one
   The same happens with the return info, a simple transverser could return only a real4 (i.e the force)
     but any info could be returned, again, by creating a struct inside this one*/
   //TODO do something with i and j and return!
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
real3 *vel;
};
```
Note that this approach, simple and limited at first, can be extended to implement almost any new behavior.

Using a Transverser with a list:
```c++
 MyListTransverser tr(/*Input arguments*/);
 nl.transverseList(tr);

```

Additionally, a transverser may ask for shared memory by defining a method ```size_t getSharedMemorySize()```. If present, the transverser will have the requested shared memory available by defining:
```c++
extern __shared__  char shMem[];
```
when needed.  


You can see an example of a Transverser in RadialPotential.cuh, and of a more general Transverser in BDHI_Lanczos.cu. [4][5]


# Additional notes  

As Transversers use to be critical pieces of code, it is important to hint the compiler whenever possible by making it clear to it what you are trying to do. As it is it who is really writing the code. For example, if the Transverser is just interested in particle pairs, and does not do anything for all neighbours of a particle (i.e sum the forces) zero() and accumulate() must still be implemented, and compute must still return something. But by making zero and compute return int(0) and accumulate do nothing the compiler will probably just drop that code entirely as unused.  

***
[1]https://github.com/RaulPPelaez/UAMMD/wiki/Neighbour-List

[4]https://github.com/RaulPPelaez/UAMMD/wiki/Radial-Potential

[5]https://github.com/RaulPPelaez/UAMMD/wiki/BDHI-Lanczos
