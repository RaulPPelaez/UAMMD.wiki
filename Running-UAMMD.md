To run a file containing UAMMD code, first compile the file(s) containing UAMMD code[1][2] and then simply run it as any other binary with:   
```  
$ ./uammd [ARGUMENTS] > output.dat 2> uammd.log   
```
If the log level is >0 uammd will output messages to stderr, otherwise it will be silent unless a crash occurs.

Each argument will be available at runtime in the input file through "argv[]" and the number of arguments is "argc". [3]   

For example, you can make the executable take a parameter by doing something like this in the input file:

```c++
//./uammd 1.0 -> will result in T=1.0
real T = std::stod(argv[1]);

```

Alternatively you can use the InputFile[4] class, which is a simple parser that allows to read options and parameters from a file. It checks if a parameter is not present and it is a cleaner way of getting parameters.

Additionally some options are built in:   
  * --device X : UAMMD will run in the GPU with number X.   
  * --increase_print_limit X : CUDA's printf limit will be increased to X. 

***   
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Compiling-UAMMD   
[2] https://github.com/RaulPPelaez/UAMMD/wiki/Simulation-File     
[3] http://www.csegeek.com/csegeek/view/tutorials/cpp_lang/cpp_cmdline_args.php    
[4] https://github.com/RaulPPelaez/UAMMD/wiki/InputFile  
