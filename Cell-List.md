CellList is a type of NeighbourList[1].  

CellList partitions the simulation box into cells of size related with a cutoff radius and assigns a hash to each particle based on its cell (currently a morton Z-order curve hash).  
To transverse the neighbours of each particle, CellList goes through all the particles in the same and its neighbour cells.

The cell list itself is constructed by sorting the array containing the hashes in ascendant order. That way, the cell list ends up like this:

[ all particles in cell with hash 0, all particles in cell with hash 1, all particles in cell with hash 2...]

The cell list can be accessed then by constructing two more arrays, containing where each cell starts and ends in the list.  

A similar approach to nvidia's "particles" sample[2].  

To read more about the sorting process see [4]

## For users

### Using CellList

CellList is used as any other list:

```c++
//Create list
auto cl = make_shared<CellList>(pd, pg, sys);

//CellList will only update the list if the position of the particles has changed since the last call to update,
// so call this function every time you need the neighbour list to be up to date and dont worry about it hurting performance. 
cl->updateNeighbourList(box, cutOffDistance, cudaStream);

//See [3] for a guide on list transversers
cl->transverseList(myListTransverser, cudaStream);

//Get a reference to the internal data of CellList to handle manually:
auto list_data = cl->getCellList();
//list_data contains the following information:
    struct CellListData{
      //[all particles in cell 0, all particles in cell 1,..., all particles in cell ncells]
      //cellStart[i] stores the index of the first particle in cell i (in internal index)
      //cellEnd[i] stores the last particle in cell i (in internal index)
      //So the number of particles in cell i is cellEnd[i]-cellStart[i]
      const int * cellStart, *cellEnd;
      const real4 *sortPos;   //Particle positions in internal index
      const int* groupIndex; //Transformation between internal indexes and group indexes
      Grid grid;
    };


```
Where tr is a transverser, containing what to do with each pair of neighbours. See [3]  

transverseList will provide the neighbour list with the information of the most recent call to updateNeighbourList. It will take care of re computing the list only when needed.  

Note that Neighbour lists transverse also the pair i-i, so handle accordingly the case of self interactions.  
It is not guaranteed that transverseList will only provide pairs of particles with a distance equal or inferior to cutOffDistance, so check the distance if you need particles only inside the cutOffDistance range. It is only guaranteed to provice AT LEAST all pairs inside the range 0-cutOffDistance.



## For developers

CellList is a NeighbourList compliant class, it uses ParticleSorter to sort the particle positions by cell hash (using a zorder curve). Then, it uses this sorted position array to identify where the particles of a cell end and the next starts.  
The transversal of the list is then done by going, for each particle, through the 27 first neighbour cells of that particle.  

Other than that, it is a simple example of how to implement a neighbour list. See [1] for more information.  


***
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Neighbour-List

[2] http://www.dps.uibk.ac.at/~cosenza/teaching/gpu/nv_particles.pdf

[3] https://github.com/RaulPPelaez/UAMMD/wiki/List-Transverser

[4] https://github.com/RaulPPelaez/UAMMD/wiki/Particle-Sorter