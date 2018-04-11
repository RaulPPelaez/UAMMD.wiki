A helper class to sort particles according to their positions following a certain rule. It can also be used to perform general key/value sorting using cub.  

This rule can be a Morton hash[1], so the particle positions are sorted to follow a Z-order curve[2], a cell hash, particle ID...  


## USAGE  
```c++
   //Create an instance of ParticleSorter:
   ParticleSorter ps;
   //Update/create a sorted index list from the positions using a certain hash
   ps.updateOrderByHash<Sorter::MortonHash>(pos, numberParticles, BoxSize, cudaStream);
   //Apply new order to some array
   ps.applyCurrentOrder(array_in, array_out, numberParticles, cudaStream);

   //Sort a key/value pair list with cub
   ps.sortByKey(key_dobleBuffer, value_dobleBuffer, numberParticles, cudaStream);

   //Order the id array (without changing it) as keys and a 0..numberparticles array as values,
   //return this device array. It does not affect the current order.
   int *indexById = ps.getIndexArrayById(id, numberParticles, cudaStream);
```
More hashes are available in ParticleSorter.cuh. See there for the rules to create a new hash.  

### REFERENCES   

[1] https://stackoverflow.com/questions/18529057/produce-interleaving-bit-patterns-morton-keys-for-32-bit-64-bit-and-128bit  
[2] https://en.wikipedia.org/wiki/Z-order_curve
