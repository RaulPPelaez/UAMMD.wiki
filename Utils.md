This page contains a description of several programming utils UAMMD implements. Such as a Vector class or a CPU RNG.

## Vector<T>   
See utils/Vector.h   

## GPUVector<T>   
See utils/Vector.h   

## Xorshift128plus   
A xorshift random number generator[1].
One instance of this object is initialized with gcnf.seed as seed and is available as a global[1] as "grng".

***   
[1] https://en.wikipedia.org/wiki/Xorshift#xorshift.2B   
[2] https://github.com/RaulPPelaez/UAMMD/wiki/Global-Variables


## Transform  
This template takes a functor as third parameter with the third argument's () operator overloaded to take an element of the first argument's type and return an element of the second's type.   
See misc/Transform.cuh  