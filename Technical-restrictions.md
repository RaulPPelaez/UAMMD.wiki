This page is about technical restrictions throughout the project. 


##Inline is critical in CUDA.
 Device functions used in intensive code that lead to a function call (AKA not inlined) bear a tremendous overhead. That is why UAMMD keeps away from things like passing around device function pointers and relocatable device code (device functions compiled in a compilation unit different from the kernel using them). 

The quest for inline is currently at templating and #include magic. By forcing the device function and the kernel to be on the same file (by simply including the same inline function in each file is needed or through template parameters), nvcc will almost always decide to inline the function on its own, resulting in much more efficient code, at the cost of compilation time. 