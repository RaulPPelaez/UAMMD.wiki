
## Pointers and memory addresses  

## Smart Pointers  

## Structures  

## Functor  

A functor is a struct trick to emulate a "function object". A functor is just a regular struct, but the parenthesis operator, "()", is overloaded to perform an arbitrary computation.  
The benefit of a functor is that it can be passed around as a regular struct, or have it as a template argument.  
An example of a functor:  
```c++
/*A minimal functor*/
/*Just a regular struct*/
struct my_functor{
  inline __device__ __host__ void operator()(/*no inputs*/){
    printf("Hello functor!\n");
  }
};

/*A more complex functor*/
struct my_functor2{
  int a_member; /*A functor can have members and even constructors and other methods*/
  my_functor2(){ a_member = 10} 
  inline __device__ __host__ real operator()(real a, real b, .../*Any number of input arguments*/){
      return a*b; /*Perform some computation with the inputs*/
  }
};

```

In UAMMD, functors are usually used as template parameters to outsource some key computation. 
i.e, in ExternalForces, a functor is used to compute the force on each particle. In this case, the parenthesis operator takes a real4 (pos) and an integer (particle id) and returns a real4 (force) [1].  
BondedForces is another example of the use of a functor as a template parameter [2].    
***    
[1] https://github.com/RaulPPelaez/UAMMD/wiki/External-Forces   
[2] https://github.com/RaulPPelaez/UAMMD/wiki/Bonded-Forces   

## Object Oriented Programming  

## Virtual classes and inheritance  

## Template Oriented Programming  

### SFINAE  
### Variadic templates  
