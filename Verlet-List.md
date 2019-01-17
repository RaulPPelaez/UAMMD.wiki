VerletList is a type of NeighbourList[1].
Uses CellList[2] to generate a Verlet neighbour list[3]. List generation is more expensive for VerletList than CellList, but transversal is faster and a VerletList does not necessarily need to be updated every time the positions change:
VerletList constructs a list of neighbours with a distance, rmax,  larger than the necessary cut off, rcut, so the list only needs to be rebuild when a particle has traveled more than rmax-rcut. This rmax value is dynamically optimized to achieve the best performance. See [3] for more information.




### REFERENCES

[1] https://github.com/RaulPPelaez/UAMMD/wiki/Neighbour-List  
[2] https://github.com/RaulPPelaez/UAMMD/wiki/Cell-List  
[3] https://en.wikipedia.org/wiki/Verlet_list  