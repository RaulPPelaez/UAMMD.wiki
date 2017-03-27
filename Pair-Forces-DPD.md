Similar to PairForces. Computes the force acting on each particle due to its neighbours by using a neighbour list. PairForcesDPD also computes the friction and random force as given by Dissipative Particle Dynamics [1]

# For users

This module is used in the exact same way as PairForces[2]



# For developers

This module can be seen as a general example of the usage of a NeighbourList.
It uses the more general version of transverse, NeighbourList::transverseGeneral(NL nl, TR tr), see [3]

In addition to the positions, PairForcesDPD needs the velocities when computing the interaction between two particles.
For that, its transverser implements additional functionality with respect to PairForces. See PairForcesDPD.cu for more information.

















***
[1] [https://en.wikipedia.org/wiki/Dissipative_particle_dynamics](https://en.wikipedia.org/wiki/Dissipative_particle_dynamics)

[2] [https://github.com/RaulPPelaez/UAMMD/wiki/Pair-Forces](https://github.com/RaulPPelaez/UAMMD/wiki/Pair-Forces)

[3] [https://github.com/RaulPPelaez/UAMMD/wiki/Neighbour-List](https://github.com/RaulPPelaez/UAMMD/wiki/Neighbour-List)