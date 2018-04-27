To run UAMMD, first compile the input file[1][2]. And then simply run it with:   
```  
$ ./uammd [ARGUMENTS] > output.dat 2> uammd.log   
```

Each argument will be available at runtime in the input file through "argv[]" and the number of arguments is "argc". [3]   

For example, you can make the executable general for a certain parameter by doing something like this in the input file:

```c++
//./uammd 1.0 -> will result in T=1.0
real T = std::stod(argv[1]);

```

Additionally some options are built in:   
  * --device X : UAMMD will run in the GPU with number X.   

***   
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Compiling-UAMMD   
[2] https://github.com/RaulPPelaez/UAMMD/wiki/Simulation-File     
[3] http://www.csegeek.com/csegeek/view/tutorials/cpp_lang/cpp_cmdline_args.php    