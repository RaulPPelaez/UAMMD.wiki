TabulatedFunction is an utility that allows to precompute a function on a certain range and access to it later on the GPU using interpolation.  
Use this if you believe that it would be cheaper to read a memory address than computing the function in the GPU.  
The default interpolation mechanism is linear (like a cuda texture).  

See misc/TabulatedFunction.cuh  


## USAGE
```c++
thrust::device_vector<real> tableData(ntablePoints); 
real * d_table = thrust::raw_pointer_cast(tableData.data());
real rmin = 0;
real rmax = 1;
auto foo = [](real r){ return r*r;}; //Or any callable object that takes a real distance, really.
TabulatedFunction<real> tableFunction(d_table, ntablePoints, rmin, rmax, foo);
//After this you will be able to call tableFunction(r) as if it were foo(r) inside the interval rmin, rmax
//Below rmin, tableFunction(r) = tableFunction(rmin). Above rmax, tableFunction(r) = 0.
//Alternatively you can use  tableFunction.get<cubCacheModifier>(r) to read the table elements using a certain GPU cache (such as LDG by using cub::LOAD_LDG).
```


When LinearInterpolation is selected, TabulatedFunction behaves as a cuda texture (except for the interpolation having more precision).
