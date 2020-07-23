TODO @Mohsen 

This section explains how to verify GPGPU programs in VerCors. The tool supports both OpenCL and CUDA languages. The synchronization feature (i.e., barrier) in these languages is also supported by VerCors. To demonstrate GPGPU verification, we show two examples in both OpenCl and CUDA, one without barrier and the other one with barrier.

## OpenCL/CUDA without Barrier
This simple method shows an OpenCL program that adds two arrays and stores the result in another array:

<!-- testMethod -->
```opencl
1   #include <opencl.h>
2
3   /*@
4   context \pointer_index(a, get_global_id(0), read);
5   context \pointer_index(b, get_global_id(0), read);
6   context \pointer_index(c, get_global_id(0), write);
7   ensures c[get_global_id(0)] == a[get_global_id(0)] + b[get_global_id(0)];
8   @*/
9   __kernel void openCLAdd(int a[], int b[], int c[]) {
10     int tid = get_global_id(0);
11     c[tid] = a[tid] + b[tid];
12  }  
```
and this method shows the same example in CUDA:

<!-- testMethod -->
```cuda
1   #include <cuda.h>
2
3   /*@
4   context \pointer_index(a, blockIdx.x*blockDim.x + threadIdx.x, read);
5   context \pointer_index(b, blockIdx.x*blockDim.x + threadIdx.x, read);
6   context \pointer_index(c, blockIdx.x*blockDim.x + threadIdx.x, write);
7   ensures c[blockIdx.x*blockDim.x + threadIdx.x] == a[blockIdx.x*blockDim.x + threadIdx.x)] + 
8                                                     b[blockIdx.x*blockDim.x + threadIdx.x];
9   @*/
10  __global__ void CUDAAdd(int a[], int b[], int c[]) {
11     int tid = blockIdx.x*blockDim.x + threadIdx.x;
12     c[tid] = a[tid] + b[tid];
13  }  
```

In both examples, first we should include the header files (i.g., opencl.h and cuda.h) as in line 1. Next we obtain thread identifiers and then each thread does the computation (lines 10-11 of OpenCL and 11-12 of CUDA examples). As we can see obtaining the global thread identifiers are different in OpenCL and CUDA. 

In the specification of the methods, we specify read permission for each thread in arrays "_a_" and "_b_" and write permission in array "_c_" as pre- and postcondition. The keyword "\\_pointer_index_" is used with three arguments, array name, index and permission to indicate which thread has what permission to which location. Finally in line 7 we specify the result of the methods that each location in array "_c_" contains the sum of the values in the corresponding locations in arrays "_a_" and "_b_".

## OpenCL/CUDA with Barrier
This example shows an OpenCL program that uses barrier to synchronize threads:

<!-- testMethod -->
```opencl
1   #include <opencl.h>
2
3   /*@
4   context_everywhere opencl_gcount == 1;
5   context_everywhere array.length == size;
6   requires get_local_id(0) != size-1 ==> \pointer_index(array, get_local_id(0)+1, 1\2);
7   requires get_local_id(0) == size-1 ==> \pointer_index(array, 0, 1\2);
8   ensures \pointer_index(array, get_local_id(0), 1);
9   ensures get_local_id(0) != size-1 ==> array[get_local_id(0)] == \old(array[get_local_id(0)+1]);
10  ensures get_local_id(0) == size-1 ==> array[get_local_id(0)] == \old(array[0]);
11  @*/
12  __kernel void openCLLeftRotation(int array[], int size) {
13     int tid = get_local_id(0);
14     int temp;
15     if(tid != size-1){
16	   temp = array[tid+1];
17     }else{
18	   temp = array[0];
19     }
20
21     /*@
22     requires get_local_id(0) != size-1 ==> \pointer_index(array, get_local_id(0)+1, 1\2);
23     requires get_local_id(0) == size-1 ==> \pointer_index(array, 0, 1\2);
24     ensures \pointer_index(array, get_local_id(0), 1);
25     @*/
26     barrier(CLK_LOCAL_MEM_FENCE);
27
28     array[tid] = temp;
29 }  
```
And this is the CUDA version of the example:

<!-- testMethod -->
```cuda
1   #include <cuda.h>
2
3   /*@
4   //context_everywhere opencl_gcount == 1;
5   context_everywhere array.length == size;
6   requires threadIdx.x != size-1 ==> \pointer_index(array, threadIdx.x+1, 1\2);
7   requires threadIdx.x == size-1 ==> \pointer_index(array, 0, 1\2);
8   ensures \pointer_index(array, threadIdx.x, 1);
9   ensures threadIdx.x != size-1 ==> array[threadIdx.x] == \old(array[threadIdx.x+1]);
10  ensures threadIdx.x == size-1 ==> array[threadIdx.x] == \old(array[0]);
11  @*/
12  __kernel void openCLLeftRotation(int array[], int size) {
13     int tid = threadIdx.x;
14     int temp;
15     if(tid != size-1){
16	   temp = array[tid+1];
17     }else{
18	   temp = array[0];
19     }
20
21     /*@
22     requires threadIdx.x != size-1 ==> \pointer_index(array, threadIdx.x+1, 1\2);
23     requires threadIdx.x == size-1 ==> \pointer_index(array, 0, 1\2);
24     ensures \pointer_index(array, threadIdx.x, 1);
25     @*/
26     __syncthreads();
27
28     array[tid] = temp;
29 }  
```

This example illustrates a method named "_leftRotation_" that rotates the elements of an array to the left. In this example, we also have "_size_" threads in range 0 to "_size_-1" and "_tid_" is used to refer to each thread as thread identifier. Inside the parallel block each thread ("_tid_") stores its right neighbor in a temporary location (i.e., "_temp_"), except thread "_size_-1" which stores the first element in the array (lines 15-20). Then each thread synchronizes in a barrier (line 22). The keyword "_barrier_" and the name of the parallel block as an argument (e.g., "_threads_" in the example) are used to define a barrier in PVL. After that, each thread writes the value read into its own location at index "_tid_" in the array (line 29).    