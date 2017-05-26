UAMMD needs a c++ code as an input. In order for a file to be considered an input file it needs to fulfill the following conditions:

* It must implement the constructor of the class SimulationConfig
* It must implement the function Writer::write_concurrent()

The constructor of SimulationConfig takes care of constructing the simulation (by creating an integrator and adding interactors to it) and then running it.

See [1] on how to compile.

A minimal input file:

input.cpp
```c++
//Compile with: $make INPUT_FILE=input.cpp
#include"SimulationConfig.h"

SimulationConfig::SimulationConfig(int argc, char *argv[]){
/*
You have access to the command line arguments with argc and argv

*/
/*
Construct and run the simulation.
*/

}

void Writer::write_concurrent(){
/*
Using the global vector pos, write the positions to disk
*/

}

```

This input file is the minimum file that will make UAMMD compile, it just wont do a single thing. Just starting and then ending.

A more interesting input file, that constructs and runs a MD simulation of a LJ liquid in the NVT ensemble would look like this:

```c++
//run with:  ./uammd N L
#include "SimulationConfig.h"

SimulationConfig::SimulationConfig(int argc, char *argv[]){

gcnf.N = atoi(argv[1]); //Take N from the first argument

gcnf.L = make_real3(stod(argv[2],NULL)); //Take the box size from the second argument

gcnf.T = 0.3; //Temperature

gcnf.dt = 0.01; //Time step size
gcnf.print_steps = 500; //Write to disk every 500 steps

/*Call setParameters once all needed gcnf parameters are set*/
setParameters();

/*Start in a cubic lattice*/
pos = initLattice(gcnf.L, gcnf.N, sc /*Simple Cubic lattice*/);
/*Upload positions to GPU once the initial conditions are set*/
pos.upload()

/*A short range forces module, using CellList for neighbour search.
Use Lennard-Jonnes potential for interaction*/
real rcut = 2.5;
auto pf = make_shared<PairForces<CellList, Potential::LJ>>(rcut /*Maximum lenght for the neighbour list*/);
real epsilon = 1;
real sigma = 1;
bool shift = true; //Shift the potential so lj(rcut) = 0
     pf->setPotParams(0,0, {epsilon, sigma, rcut, shift}); 

/*A two step velocity verlet MD integrator, with a BBK Langevin thermostat*/ 
integrator = make_shared<VerletNVT>();
/*Add the short range forces to the integrator*/
/*Any number of interactors can be added to integrator in this way*/
integrador->addInteractor(pf);


/*Run the simulation*/
run(10000, true); //Thermalization, no writing to disk

/*You can change the integrator/interactors between run calls!*/

run(20000);
}

/*Write to disk in superpunto format*/
/*During write_concurrent, the positions are available in CPU memory through pos.data*/
void Writer::write_concurrent(){
real3 L = gcnf.L;
uint N = pos.size();
real4* p = pos.data;
cout<<"#Lx="<<L.x*0.5<<";Ly="<<L.y*0.5<<";Lz="<<L.z*0.5<<";\n";

fori(0,N){

cout<<p[i].x<<" "<<p[i].y<<" "<<p[i].z<<" "<<gcnf.sigma*0.5<<" "<<int(p[i].w+0.5)<<"\n";
}
cout<<flush;

}
```

Throughout the project you have access to all the global variables[2]. The global parameters are inside the GlobalConfig gcnf struct.

In general, if a module needs a parameter that wasn't provided to the constructor, it will try to get it from gcnf.


For more info on c++ specific topics (like make_shared<>) see[3].

For more on the available modules and how to use them see their respective wiki page. A list of all available modules can be found in HOME.

***

[1] https://github.com/RaulPPelaez/UAMMD/wiki/Compiling-UAMMD

[2] https://github.com/RaulPPelaez/UAMMD/wiki/Global-Variables

[3] https://github.com/RaulPPelaez/UAMMD/wiki/Programming-Tools



