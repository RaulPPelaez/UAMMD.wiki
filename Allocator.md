UAMMD provides a c++17 style allocator infrastructure for device (gpu) memory in misc/allocator.h.  
It consist of two memory resources:  
```c++ 
//Resource for regular cuda memory, allocated via cudaMalloc
device_memory_resource
//Resource for cuda managed memory, allocated via cudaMallocManaged. Allows to access the allocated memory from CPU and GPU
managed_memory_resource
```  
Additionally a pool memory resource can be created from one of them to achieve a cached allocator. UAMMDs pool memory resource will allocate chunks of memory but in general will not free them on deallocation, rather will keep track of them to serve them directly if a similar chunk is allocated in the future. This allows to use this allocator for fast allocation/deallocation of temporary buffers.
```c++
//Cached resources for managed or regular cuda memory. When the same chunk of memory is allocated/freed using this resource only the first time will result in an actual cudaMalloc call. All chunks will be freed at once when the program exits. 
pool_memory_resource_adaptor<device_memory_resource>
pool_memory_resource_adaptor<managed_memory_resource>
```

Finally a c++17 friendly polymorphic allocator is available, here are some examples of allocators you can make with these tools. A little verbose I know...
```c++
using namespace uammd;
template<class T, class resource>
using cached_allocator<T, resource> = polymorphic_allocator<T, pool_memory_resource_adaptor<resource>>;
//This allocator will allocate and cache global memory to reduce calls to cudaMalloc/cudaFree. The second time the same chunk of memory is requested is virtually free.
template<class T> 
using global_cached_allocator<T> = cached_allocator<T, device_memory_resource>;
//Same thing using managed memory (generates pointers accessible from the cpu and gpu interchangeably).
template<class T> 
using managed_cached_allocator<T> = cached_allocator<T, managed_memory_resource>;
//A shared_ptr that uses the pool allocator:
std::shared_ptr<int> device_ptr(Container(cached_allocator<int>().allocate(s), [](T* ptr){cached_allocator<int>().deallocate(ptr);});
//A thrust vector that uses managed memory
template<class T>
using managed_vector<T> = thrust::device_vector<T, polymorphic_allocator<T, managed_memory_resource, thrust::cuda::pointer<T>>;
//A thrust vector using a cached allocator
template<class T>
using cached_vector<T> = thrust::device_vector<T, polymorphic_allocator<T, pool_memory_resource_adaptor<device_memory_resource>, thrust::cuda::pointer<T>>;
``` 