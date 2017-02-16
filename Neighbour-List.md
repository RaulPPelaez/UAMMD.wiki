A **neighbour list** is an entity that has a cut off distance and is able to determine for each particle in the system the other particles that are closer to it than this cut off.
***
###Sorting the particles to increase locality

Additionally, a neighbour list has the built in capability of sorting the particle positions (and any other needed quantity) through some criterion that increases the data locality of close particles in the array.

This is implemented by partitioning the simulation box in cells of size L/rcut and assigning a hash to each particle based on its cell. Sorting and array using this hash as keys improves data locality if the list is transversed similarly to how the keys increase. i.e. if the cell index is used as hash, when looking for the neighbours of a given particle, all the particles in the same cell and the next will be close in memory. 

Two types or hashes are implemented:
* **Cell index**. Uses the 1D index of the 3D cell coordinates as hash. Data locality is improved a little, and the hash can be computed with very little cost.
* **Morton Z ordered curve**. Interleaves the 3 cell coordinates as 10bit integers in a single 32bit one in such a way that the resulting numbers follow a Z order curve when ordered.[1]. The resulting pattern has a much better data locality for searching neighbours, and the hash is not much expensive to compute. 

In the implementation, this functionality is optional and is controlled by a flag in the constructor and a member accesor function that any Neighbour List must implement, bool needsReorder().

Currently the hash type is hardcoded in NeighbourList_Base::reorderParticles as a template.

The functions in the Sorter:: namespace implement this functionality. See Sorter.cuh

***

###Implementing a new Neighbour List

Any new Neighbour List must inherit from NeighbourList_Base. See NeighbourList.h

Additionally, it must override the following:

1. A member **bool needsReorder()** that returns true if the list uses the particle sorting functionality.

2. A member **void makeNeighbourList()** overriding the one in NeighbourList_Base. In case needsReorder returns true, this function must call the base function NeighbourList_Base::reorderParticles();.

3. A specialization of the first argument for **template\<class NL, class Transverser\> __global__ void NeighbourList::transverseList(NL nl, Transverser tr)**;. This specialization must be inside NeighbourList namespace and located in the new list's header.

See CellList.h for an example of a NL implementation.[2]



***
[1] [https://en.wikipedia.org/wiki/Z-order_curve](https://en.wikipedia.org/wiki/Z-order_curve)

[2]https://github.com/RaulPPelaez/UAMMD/wiki/CellList