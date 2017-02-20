Transversing a **neighbour list**[1] requires a list transverser. This concept is necessary only when implementing a new module that makes use of a neighbour list.

#For developers

When transversing the list, NeighbourList outsources the logic independent of the transversing itself to a Transverser. 
A Transverser contains the logic about what to do with each pair of neighbours in the system, and what to do with all neighbours of a certain particle. It is an abstract entity which has no class or struct by itself. All the references to a transverser come as part of a template in the versions of NeighbourList::transverseList of each neighbour list. 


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

Being an abstract, non-existant template entity. A transverser has to follow very few rules. The code for transversing the list will be created on precompile time when a new transverser is passed.
This means that there are no restrictions about what any of the members of a Transverser do, or even the types involved in each member. As long as the logic can be written as above! 

For example, a Transverser can sum the force (as a real3) for all neighbours of a given particle and then write then total to global memory if:
* zero() returns a real3 as make_real4(0)
* compute() returns a real3 with the force between i,j
* accumulate() takes two real4 and just does first_arg += second_arg;
* set() writes the final results to the position i of a device array.

With this logic in mind any logic that involves passing for each particle through all its neighbours can be implemented.

A transverser is passed as argument to the functions ```transverse``` or ```transverseGeneral``` of a NeighbourList.


###Implementing a List transverser
Two types of Transverser exist.
* Simple Transverser that only needs the positions of the particles to compute.
* General Transverser that needs more than the position.

This is the skeleton of a simple list transverser (See i.e PairForces.cu for an example):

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
Note that this approach, simple and limited at first, can be extended to implement almost any new behavior.

A general Transverser is very similar to the simple one, but compute takes 4 arguments instead of 2, containing the additional information (besides the position), the compute needs. Furthermore, a general Transverser needs a getInfo function, that returns this additional information.

The skeleton for said general Transverser will be: 

```c++
/*Can be a struct or a class, as long as the functions and arguments are consistent!*/
struct myListGeneralTransverser{
   
    /*A struct containing the computation result for each particle,
      it can be as complex as necesary, or dont exist at all*/
   struct returnInfo{
    /*In this case, a returnInfo struct wont be necessary
      and real3 could be used directly!*/
    real3 quantity;
   };
   /**************************CHANGES WITH RESPECT A SIMPLE TRANSVERSER********************/
   /*A struct containing the additional information needed in the compute,
     as returnInfo, can containg any information, or not exists at all. In which case, 
     getInfo would return a builtin type, like int or real4*/
   struct particleInfo{
     int id; /*particle index i.e*/
   };
   /*Fills and return particleInfo, using the sorted order index.
     For that matter, it can i.e read from a member device array/texture, perform any computation...*/
   inline __device__ particleInfo getInfo(int i){ return {i};}
   /***************************************************************************************/
   myListGeneralTransverser(real3* d_ptr/*TODO all the parameters needed*/):device_ptr(d_ptr) /*Initialize the parameters*/
   {/*Note that this is host code*/}

   /*This returns the initial value of the quantity being summed*/
   inline __device__ returnInfo zero(){ return {make_real3(0)};}
   /**************************CHANGES WITH RESPECT A SIMPLE TRANSVERSER********************/
   /*What to do with a given pair of particles, a simple transverser only takes two real4 with the positions.
     In this case, a general Transverser also has to take in two particleInfo arguments*/
   inline __device__ returnInfo compute(const real4 &pi, const real4 &pj, 
                                        const particleInfo &info_i, const particleInfo &info_j){
   /*TODO do something with i and j and return!*/
     return {make_real3(0)};
  }
  /***************************************************************************************/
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

Remember to reorder any array in case of a sorted list by using NeighbourList_Base::reorderProperty of NeighbourList_Base::reorderTransformProperty.

Using a Transverser with a list is as simple as:
```c++
 MyListTransverser tr(/*Input arguments*/);
 nl.transverse(tr);

 /*OR*/
 /*Note that nothing prevents you from transversing the same list several times in parallel*/ 
 MyListGeneralTransverser tr_gen(/*Input arguments*/);
 nl.transverseGeneral(tr_gen);

```


You can see an example of a Transverser in PairForces.cu, and of a general Transverser in PairForcesDPD.cu. [4][5]


#Additional notes

It is very important that every __device__ function in a Transverser is made inline. The good thing about this approach is that when NeighbourList::transverse is invoked, a new code is generated specifically for that case (through the use of templates), so all inline functions will disappear and the contents embedded into the transverse body. And this will allow for more aggressive optimization.

As Transversers use to be critical pieces of code, it is important to hint the compiler whenever possible by making it clear to it what you are trying to do. As it is it who is really writing the code. For example, if the Transverser is just interested in particle pairs, and does not do anything for all neighbours of a particle (i.e sum the forces) zero() and accumulate() must still be implemented, and compute must still return something. But by making zero and compute return int(0) and accumulate do nothing the compiler will probably just drop that code entirely as unused.  

***
[1]https://github.com/RaulPPelaez/UAMMD/wiki/Neighbour-List

[4]https://github.com/RaulPPelaez/UAMMD/wiki/Pair-Forces

[5]https://github.com/RaulPPelaez/UAMMD/wiki/Pair-Forces-DPD