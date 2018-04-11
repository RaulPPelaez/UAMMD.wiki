Some modules (PairForces[1]) use a Potential to evaluate forces and energies between two particles.  

A Potential must provide:
  * Transversers[2] that compute the energy and force due to a given potential via ```get*Transverser(Box box, shared_ptr<ParticleData> pd)``` functions.
  * A ```real getCutOff();``` method that returns the maximum interaction distance.
  * Handle particle types via a ```setPotParameters(int typei, int typej, InputParameters p)``` method.   

## Currently implemented potentials

  * RadialPotential. A template for potentials that depend only on the distance. A functor must be provided with the force and energy functions.
  * Potential::LJ is a RadialPotential that will compute the Lennard-Jonnes potential.  
  * Potential::DPD computes the interaction between a pair of particles following the dissipative particle dynamics theory. It should be used with an NVE integrator, like VerletNVE.  
See misc/Potential.cuh for more information.
***  
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Pair-Forces  
[2] https://github.com/RaulPPelaez/UAMMD/wiki/Transverser  