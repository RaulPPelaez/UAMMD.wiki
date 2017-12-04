TabulatedFunction is an utility that allows to precompute a function on a certain range and access to it later on the GPU using interpolation.  
The default interpolation mechanism is linear (like a cuda texture).  

See misc/TabulatedFunction.cuh  


## USAGE
```c++
thrust::device_vector<real> tableData(ntablePoints); 
real * d_table = thrust::raw_pointer_cast(tableData.data());
real rmin = 0;
real rmax = 1;
TabulatedFunction<real> tableFunction(d_table, ntablePoints, rmin, rmax, foo);
//After this you will be able to call tableFunction(r) as if it were foo(r) inside the interval rmin, rmax
//Below rmin, tableFunction(r) = tableFunction(rmin). Above rmax, tableFunction(r) = 0.
```



When LinearInterpolation is selected, TabulatedFunction behaves as a cuda texture.