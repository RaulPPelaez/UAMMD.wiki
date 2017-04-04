To run UAMMD, first compile the project[1] with a valid input file[2]. And then simply run it with:   
```  $ ./uammd [ARGUMENTS] > output.dat 2> uammd.log   
```

Each argument will be available at runtime in the input file through "argv[]" and the number of arguments is "argc". [3]   

Additionally some options are built in:   
  * --device X : UAMMD will run in the GPU with number X.   

***   
[1] https://github.com/RaulPPelaez/UAMMD/wiki/Compiling-UAMMD   
[2] https://github.com/RaulPPelaez/UAMMD/wiki/Input-File   
[3] http://www.csegeek.com/csegeek/view/tutorials/cpp_lang/cpp_cmdline_args.php    