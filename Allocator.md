UAMMD provides a c++17 style allocator infrastructure for device (gpu) memory in misc/allocator.h.  
It consist of two memory resources:  
```c++ 
//Resource for regular cuda memory, allocated via cudaMalloc
device_memory_resource
//Resource for cuda managed memory, allocated via cudaMallocManaged. Allows to access the allocated memory from CPU and GPU
managed_memory_resource
```  
Additionally a pool memory resource can be created from one of them to achieve a cached allocator. UAMMDs pool memory resource will allocate chunks of memory but in general will not free them on deallocation, rather will keep track of them to serve them directly if a similar chunk is allocated in the future. This allows to use this allocator for fast allocation/deallocation temporary buffers.
```c++
//Cached resources for managed or regular cuda memory. When the same chunk of memory is allocated/freed using this resource only the first time will result in an actual cudaMalloc call. All chunks will be freed at once when the program exits. 
pool_memory_resource_adaptor<device_memory_resource>
pool_memory_resource_adaptor<managed_memory_resource>
```

Finally c++17 friendly allocators are available
```c++

``` 