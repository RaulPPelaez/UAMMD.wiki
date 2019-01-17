 UAMMD modules will need to be provided with a reference to a ParticleData instance.  

 ParticleData handles and stores all properties a particle can have. However they are only initialized when they are asked for the first time. It offers several ways to access these properties. See USAGE.  

 ParticleData can change in size and periodically sorts the particles to increase spatial locality. This changes are announced using signals, so code using ParticleData should handle these events as needed.  
 You can subscribe to this signals by asking for them with get*Signal()  

 Entities using this class must take into account that the addresses of the properties and the order/number of the particles can change at any point. The former is solved by asking ParticleData for the address of a property each time it is going to be used, the latter are informed through signals so any needed computation can be performed.  

##  CREATION:
```c++
  auto pd = make_shared<ParticleData>(numberParticles, system);
```
Where system is a shared reference to an instance of System[1].  

##  USAGE:

  To get a certain property:  
  
  You can get a property both in GPU or CPU memory  
  and must specify the kind of access (read, write, readwrite)  
 
  If the mode is set to write, the handle will gain exclusivity and no one else will be able to access it until it is released (the handle is deleted).   
  You cannot write to an array that is currently being read.  
  For this it is important to control the scope of the property handles.  

  When added each particle is assigned an id, while the arrays containing the properties can change in order the particles ids will always be accessible and will never change. You can either ask ParticleData for an array with the id's of each particle in the current order (or even ask for an iterator that will mask this behavior).  
  
```c++
  //Get a handle to it
  auto pos_handle = pd->getPos(access::location::cpu, access::mode::read);
  //Get a raw memory pointer if needed
  real4* pos_ptr = pos_handle.raw();
  //To get the indices of particles in the original order (ordered by ID):
  int * originalOrder = pd->getIndexArrayById(access::location::cpu);
  //The particle that was added in the first index of the array would be: pos.raw()[originalOrder[0]];
  //To get a property only if it has been asked for before (i.e if the mass has been set)
  auto mass = pd->getMassIfAllocated(access::location::gpu, access::mode::read);
  //mass.raw() will be nullptr if mass has not been asked for before (either in GPU or CPU). 
  //Note that this call will never allocate the property
  ```
###  CONNECT TO A SIGNAL:  
  When the particles are reordered, or the number of them changes a signal will be thrown.  

  In order to hear this signals a user class must subscribe to them, see this example class:  
```c++
  class User{
    connection reorderConnection, numParticlesChangedConnection;
    public:
     User(std::shared_ptr<ParticleData> pd){
       reorderConnection = pd->getReorderSignal()->
         connect([this](){this->handle_reorder();});
       numParticlesChangedConnection = pd->getNumParticlesChangedSignal()->
         connect([this](int Nnew){this->handle_numChanged(Nnew);});
     }
     ~User(){
     //Remember to disconnect when the signal is not needed anymore!
       reorderConnection.disconnect();
       numParticlesChangedConnection.disconnect();
     }
     void handle_reorder(){
       std::cout<<"A reorder occured!!"<std::endl;
     }  
     void handle_numChanged(int Nnew){
       std::cout<<"Particle number changed, now it is: "<<Nnew<<std::endl;
     }
  };
```
Note that it is possible that a module does not need to track the specific order of the particles or do anything special when the number of them changes. See for example NbodyForces or PairForces. Actually, most of the time you will get away without needing to connect to the signals.  

### LIST OF AVAILABLE SIGNALS

```  numParticlesChangedSignal() -> int``` : Triggered when the total number of particles changes  
```  reorderSignal() -> void``` : Triggered when the global sorting of particles changes  
```  [PROPERTY]WrittenSignal() -> void```: Triggered when PROPERTY has been requested with the write or readwrite flag. Notice that the signal is emitted at requesting of the property, so the requester has writing rights. These are auto generated for all properties (pos, vel, mass...) .



### References:

[1] https://github.com/RaulPPelaez/UAMMD/wiki/System