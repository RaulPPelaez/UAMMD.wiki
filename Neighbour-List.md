A **neighbour list** is an entity that has a cut off distance and is able to determine for each particle in the system the other particles that are closer to it than this cut off.

The core pseudocode of a neighbour list's duties can be summarized as follow:
```
total = initial_value()
for(all particles i)
  for(all neighbours j of particle i)
   quantity = do_something_with(particle i, particle j)
   accumulate(total, quantity)
```

#For developers
This something can be anything from summing forces on particle i to filling matrix elements. Furthermore, accumulate can be anything, like just summing (i.e. to compute the total force acting on each particle or filling the elements of a matrix, using total for something else). 

***
###Using a neighbour list
A neighbour list will work with the global position vector.

A neighbour list must be initialized providing the base constructor parameters, i.e
```c++
auto nl = CellList(rcut, L, N);
```
A neighbour list (nl) can be constructed/updated by calling
```c++
nl.makeNeighbourList()
```
A neighbour list can be used by calling
```c++
nl.transverse(tr)
```
Where tr is called a list transverser. This entity contains information about what to do with each pair of neighbours in the system. See below for more information.
 
This is just a base class, a prototype to construct neighbour lists. It is a virtual class and therefore cannot be used by itself, it must be inherited by new neighbour lists.

In general, a neighbour list built following this page's directives will be compatible with any module using a neighbour list. Except in cases were a particular list type is needed for some reason.

In order to make a new module general for any neighbour list, the NL type must be implemented as a template parameter. This applies whether the module has its own private NL or one is provided through the constructor or any other setter function. See technical restrictions[3].

To see about a particular list see its wiki page. i.e [2]

***

###Sorting the particles to increase locality

Additionally, a neighbour list has the built in capability of sorting the particle positions (and any other needed quantity) through some criterion that increases the data locality of close particles in the array. Note that in any case does this modify any global vector, such as the positions. The new order will be stored inside the class.

Sorting the particles or not relies on the neighbour list, and cannot be instructed from outside. 

Reordering is implemented by partitioning the simulation box in cells of size L/rcut and assigning a hash to each particle based on its cell. Sorting an array using this hash as keys improves data locality if the list is transversed similarly to how the keys increase. i.e. if the cell index is used as hash, when looking for the neighbours of a given particle, all the particles in the same cell and the next will be close in memory. 

Two types or hashes are implemented:
* **Cell index**. Uses the 1D index of the 3D cell coordinates as hash. Data locality is improved a little, and the hash can be computed with very little cost.
* **Morton Z ordered curve**. Interleaves the 3 cell coordinates as 10bit integers in a single 32bit one in such a way that the resulting numbers follow a Z order curve when ordered.[1]. The resulting pattern has a much better data locality for searching neighbours, and the hash is not much expensive to compute. 

In the implementation, this functionality is optional and is controlled by a flag in the constructor and a member accesor function that any Neighbour List must implement, bool needsReorder().

Currently the hash type is hardcoded in NeighbourList_Base::reorderParticles as a template.

The functions in the Sorter:: namespace implement this functionality. See Sorter.cuh

The new ordered positions will be in NeighbourList_Base::sortPos and the old order can be retrieved using NeighbourList_Base::particleIndex (original_index = particleIndex[sortedIndex]).

When using sorting remember to reorder any additional information (besides the pos, which is sorted automatically) by using NeighbourList_Base::reorderProperty 

***

###Implementing a new Neighbour List

Any new Neighbour List must inherit from NeighbourList_Base. See NeighbourList.h

The code skeleton for a new NL would be:

```c++
#include"NeighbourList.h"

class NewList: public NeighbourList_Base{
  public:
    /*TODO Constructors, etc. Remember to initialize base class!*/
    void makeNeighbourList() override; /*Define in .cu, remember to call Base::reorderParticles if(this->needsReorder)!*/
    struct TransverseInfo{
    /*TODO Any needed information 
      In the case of a verlet list this struct would contain pointers to the list of neighbours
       and indices of the first neighbour of each particle in the list.*/
    }
    /*This flag controls if the base sorts the particle positions or not, 
       stores them in sortPos in case it does*/ 
    bool needsReorder() override{ /*TODO return true or false*/}
    /*This function is a caller to transverseList template, specialized for this list,
      It must be declared here and defined below the specialization*/
    template<class Transverser>
    void transverse(Transverser &tr); /*define below transverseList*/    
private:
TransverseInfo nl;
/*TODO*/
};

/*Specialization of the template transverseList for the new list's TransverseInfo*/
namespace NeighbourList{
template<class Transverser>
__global__ void transverseList(NewList::TransverseInfo nl, Transverser T){
 /*TODO use the parameters in nl to go through every pair of neighbours in the system.
   In each pair, use Transverser::compute to sum some quantity with type T::zero()
   See Using a neighbour list.
   You can use the functions of a basic transverser
 */
}
__global__ void transverseListGeneral(NewList::TransverseInfo nl, Transverser T){
/*Same as above, but this time use the functions from a complex transverser. 
  i.e, assume that more information is needed besides position by using getInfo*/
/*See CellList for an example*/
}
}

/*This caller will be very similar for any list, configure the cuda launch and launch the kernel*/
template<class Transverser>
void NewList::transverse(Transverser &tr){
/*TODO*/
/*Template arguments are not necesary, they are infered from the function arguments.
   In this case they would be <NewList::TransverseInfo, Transverser> */
NeighbourList::transverseList<<<nblocks, nthreads>>>(nl, tr);
}

```
See CellList.h for an example of a NL implementation.[2]

###Implementing a List transverser
Transversing a neighbour list requires a list transverser. 
This entity contains information about what to do with a given pair of neighbours, and  what to do with all neighbours of a given particle.

This is the skeleton of a simple list transverser (See i.e PairForces.cu for an example):

```c++
struct myListTransverser{
   myListTransverser(/*TODO all the parameters needed*/): /*Initialize the parameters*/
   {/*Note that this is host code*/}
   /*This returns the initial value of the quantity being summed*/
   inline __device__ real4 zero(){ return make_real4(0);}

   /*What to do with a given pair of particles*/
   inline __device__ real4 compute(const real4 &pi, const real4 &pj){
   /*A simple transverser could ask only for the position of both particles,
     any info can be provided in the form of an additional struct defined inside this one*/
   /*The same happends with the return info, a simple transverser could return only a real4 (i.e the force)
     but any info could be returned, again, by creating a struct inside this one*/
   /*TODO do something with i and j and return!*/
  }
  inline __device__ void accumulate(real4 &total, const real4 &current){
   /*TODO do something with the current value and the total, i.e just summing*/
     total += current; 
  }
  /*This function takes the index of a particle and the total quantity summed for all its neighbours.
  The index is in the original order of the particles*/
  inline __device__ void set(uint pi, const real4 &totalQuantity){
   /*TODO do something with the total summed quantity, i.e write it to global memory*/
  }

};
```
Note that this approach, simple and limited at first, can be extended to implement almost any new behavior.

A more complex transverser could , i.e:

* Make the computation depend on more than the positions. By making compute take a general struct (instead of a real4 with the position,color) and implementing a new member called ```inline __device__ someStruct getInfo(int i)```. Any information can be read and passed to compute, i.e elements of an array with random numbers, mass, radius... Remember to reorder any array in case of a sorted list by using NeighbourList_Base::reorderProperty. In this case, the complex version of transverseList must be used, called NeighbourList::transverseListGeneral.

* Compute a general struct. Instead of a real4, compute and zero could return a struct containing any type of information. the second argument in set would have to be this struct as well.

* Perform any operation to each neighbour of i instead of summing something. By overloading the += operator (also needed in the previous point) any logic could be implemented, like filling the elements of a matrix in global memory instead of summing something for all neighbours of particle i.


You can see an example of a transverser in PairForces.cu, and of a complex transverser in PairForcesDPD.cu. [4][5]



***
[1] [https://en.wikipedia.org/wiki/Z-order_curve](https://en.wikipedia.org/wiki/Z-order_curve)

[2]https://github.com/RaulPPelaez/UAMMD/wiki/Cell-List

[3]https://github.com/RaulPPelaez/UAMMD/wiki/Technical-restrictions

[4]https://github.com/RaulPPelaez/UAMMD/wiki/Pair-Forces

[5]https://github.com/RaulPPelaez/UAMMD/wiki/Pair-Forces-DPD