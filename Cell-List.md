This class is a child of NeighbourList_Base [1]. 

CellList partitions the simulation box into cells of size related with the cutoff radius and assigns a hash to each particle based on its cell.
To find the neighbours of each particle, CellList goes through all the particles in the same and its neighbour cells.

The neighbour list itself is constructed by sorting the array containing the hashes in ascendant order. That way, the cell list ends up like this:

[ all particles in cell with hash 0, all particles in cell with hash 1, all particles in cell with hash 2...]

The cell list can be accessed then by constructing two more arrays, containing where each cell starts and ends in the list.

A similar approach to nvidia's "particles" sample[2].

To see more about neighbour list and the sorting process see [4]

## For users

Using CellList

CellList is used as any other list:

```c++
CellList cl(rcut, L, N);

cl.makeNeighbourList();

cl.transverse(tr);

```
Where tr is a transverser, containing what to do with each pair of neighbours. See [3]


## For developers

CellList is a child of NeighbourList_Base, it uses the parent's sorting ability to sort the particle positions by cell hash (using a zorder curve). Then, it uses this sorted position array to identify where the particles of a cell end and the next starts.
The transversal of the list is then done by going, for each particle, through the 27 first neighbour cells of that particle.

Other than that, it is a simple example of how to implement a neighbour list. See [4] for more information.


***
[1] https://github.com/RaulPPelaez/UAMMD/wiki/NeighbourList_Base

[2] http://www.dps.uibk.ac.at/~cosenza/teaching/gpu/nv_particles.pdf

[3] https://github.com/RaulPPelaez/UAMMD/wiki/List-Transverser

[4] https://github.com/RaulPPelaez/UAMMD/wiki/Neighbour-List