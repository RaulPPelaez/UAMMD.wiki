A Transverser is a concept that refers to the action of going through each element of something.  

For example, you want to compute the interaction between neighbour particles in a custom way, but you dont care about how the neighbour list is constructed or used. Or you want all particles to interact with all the others in some way, without caring about how the NBody Module does or without changing it in any way.  
In this cases, a Transverser is used.  

A Transverser holds information about what to do with a pair of particles, what information is needed to compute this interaction, or what to do when a particle has interacted with all pairs it is involved in.  

Being such a general concept, a Transverser is used as a template argument, and therefore cannot be a base virtual class that can be inherited. This is why it is a "concept". No assumption can be made about the return types of each function, or the input parameters, the only things general are the function names.  

For each particle to be processed the Transverser will be called for:  
   * Setting the initial value of the interaction result (function zero)   
   * Fetching the necesary data to process a pair of particles (function getInfo)  
   * Compute the interaction between the particle and each of its neighbours (function compute)  
   * Accumulate/reduce the result for each neighbour  (function accumulate)  
   * Set/write/handle the accumulated result for all neighbours (function set)  

The same Transverser instance will be used to process every particle in an arbitrary order. Therefore, the Transverser must not assume it is bound to a specific particle.  

### The Transverser interface  
The Transverser interface requires a given class/struct to provide the following public device (unless prepare that must be a host function) member functions:

```Compute compute(real4 position_i, real4 position_j, Info info_i, Info info_j);```
   * For a pair of particles characterized by position and info this function must return the result of the interaction for that pair of particles.
   * The last two arguments must be present only when getInfo is defined.
   * The returning type, Compute, must be a POD type (just an aggregate of plain types), for example a real when computing energy. 

```void set(int particle_index, Compute &total);```
   * After calling compute for all neighbours this function will be called with the contents of "total" after the last call to "accumulate".
   * Can be used to, for example, write the final result to main memory.
 
```Compute zero();   ```
   * This function returns the initial value of the computation, for example {0,0,0} when computing the force. 
   * The returning type, Compute, must be a POD type (just an aggregate of plain types), for example a real when computing energy. Furthemore it must be the same type returned by the "compute" member.
   * **This function is optional** and defaults to zero initialization (it will return Compute() which works even for POD types).
    
```Info getInfo(int particle_index);```
   * Will be called for each particle to be processed and returns the per-particle data necessary for the interaction with another particle (except the position which is always available). For example the mass in a gravitational interaction or the particle index for some custom interaction.
   * The returning type, Info, must be a POD type (just an aggregate of plain types), for example a real for gravitation.
   * **This function is optional** and if not present it is assumed the only per-particle data required is the position. 
       * In this case the function "compute" must only have the first two arguments.

```void accumulate(Compute &total, const Compute &current);```
   * This function will be called after "compute" for each neighbour with its result and the accumulated result.
   * It is expected that this function modifies "total" as necessary given the new data in "current".
   * The first time it is called "total" will be have the value as given by the "zero" function.
   * **This function is optional** and defaults to summation: total = total + current. Notice that this will fail for non trivial types.
     
```void prepare(std::shared_ptr<ParticleData> pd);```
   * This function will be called one time in the CPU side just before processing the particles.
   * **This function is optional** and defaults to simply nothing.

### Example
This Transverser can be used with a neighbour list[3] to count the number of neighbours of each particle:
```c++
  struct NeighbourCounter{
    int *nneigh;
    real rc;
    Box box;
    NeighbourCounter(Box i_box, real i_rc,int *nneigh):
      rc(i_rc),box(i_box),
      nneigh(nneigh){}

    //There is no "zero" function so the total result starts being 0.
    
    //For each pair computes counts a neighbour if the particle is closer than rcut
    __device__ int compute(real4 pi, real4 pj){
      const real3 rij = box.apply_pbc(make_real3(pj)-make_real3(pi));
      const real r2 = dot(rij, rij);
      if(r2>0 and r2< rc*rc){
	return 1;
      }
      return 0;
    }
    //There is no "accumulate" the result of "compute" is added every time.

    //The "set" function will be called with the accumulation of the result of "compute" for all neighbours. 
    __device__ void set(int index, int total){
      nneigh[index] = total;
    }
  };

```
We can now use this with a any neighbour list:  
```c++
int N = 10000;
auto sys = std::make_shared<System>();
auto pd = std::make_shared<ParticleData>(N, sys);
... Initialize particles...
thrust::device_vector<int> numberNeighbours(N);
CellList cl(pd, sys);
real cutOff=3;
Box box({32,32,32});
cl.update(box, cutOff);
cl.transverseList(NeighbourCounter(box, cutOff, thrust::raw_pointer_cast(numberNeighbours.data())));
int nneigh0 = numberNeighbours[0];
std::cout<<"Particle 0 has "<<nneigh0<<" particles closer than "<<cutOff<<std::endl;
```

***
### References
[1] https://github.com/RaulPPelaez/UAMMD/wiki/PairForces

[2] https://github.com/RaulPPelaez/UAMMD/wiki/Nbody-Forces

[3] https://github.com/RaulPPelaez/UAMMD/wiki/NeighbourList