TODO @Mohsen (including barriers)

In this section we explain how to verify parallel algorithms by creating parallel blocks in PVL. First, we explain an example of a simple method included a parallel block. Then, we illustrate another example with a barrier inside the parallel block. A barrier is used to synchronize threads inside a parallel block.

## Parallel Block without Barrier
This example shows a simple method that adds two arrays in parallel and stores the result in another array:

<!-- testMethod -->
```pvl
1 context_everywhere a != null && b != null && c != null;
2 context_everywhere a.length == size && b.length == size && c.length == size;
3 context (\forall* int i; i >= 0 &&  i < size; Perm(a[i], 1\2));
4 context (\forall* int i; i >= 0 &&  i < size; Perm(b[i], 1\2));
5 context (\forall* int i; i >= 0 &&  i < size; Perm(c[i], 1));
6 ensures (\forall int i; i >= 0 &&  i < size; c[i] == a[i] + b[i]);
7 void Add(int[] a, int[] b, int[] c, int size){
8
9    par threads (int tid = 0 .. size)
10    context Perm(a[tid], 1\2) ** Perm(b[tid], 1\2) ** Perm(c[tid], 1);
11    ensures c[tid] == a[tid] + b[tid];
12   {
13      c[tid] = a[tid] + b[tid];
14   }
15 }
```
In this method there is a parallel block (lines 9-14) named "_threads_". The keyword "_par_" is used to define a parallel block and an arbitrary name after that defines the name of that block. Moreover, we should define the number of threads in the parallel block and an arbitrary name as thread identifier. In this example, we have "_size_" threads in range 0 to "_size_-1" and "_tid_" is used to refer to each thread as thread identifier.

In addition to the specification of the method (lines 1-6), we should add thread-level specification into the parallel block (lines 10-11). The precondition of the method indicates that we have read permission over all locations in arrays "_a_" and "_b_" and write permission in array "_c_" (lines 3-5). In the parallel block, we specify that each thread ("_tid_") has read permission to its own location in arrays "_a_" and "_b_" and write permission to its own location in array "_c_" (line 10). Then, after termination of the parallel block as postcondition (1) we have the same permission (line 10) and (2) the result of each location in array "_c_" is the addition of two corresponding locations in arrays "_a_" and "_b_" (line 11). From the postcondition of the parallel block, we can specify the postcondition of the method using universal quantifier for all locations in the arrays (line 3-6). 

## Parallel Block with Barrier  
We demonstrate an example of a parallel block which needs a barrier to synchronize threads:

<!-- testMethod -->
```pvl
1 context_everywhere array != null && array.length == size;
2 requires (\forall* int i; i >= 0 &&  i < size; Perm(array[i], 1\2));
3 ensures (\forall* int i; i >= 0 &&  i < size; Perm(array[i], 1));
4 ensures (\forall int i; i >= 0 &&  i < size; (i != size-1 ==> array[i] == \old(array[i+1])) && 
5          (i == size-1 ==> array[i] == \old(array[0])) );
6 void leftRotation(int[] array, int size){
7
8    par threads (int tid = 0 .. size)
9     requires tid != size-1 ==> Perm(array[tid+1], 1\2);
10    requires tid == size-1 ==> Perm(array[0], 1\2);
11    ensures Perm(array[tid], 1);
12    ensures tid != size-1 ==> array[tid] == \old(array[tid+1]);
13    ensures tid == size-1 ==> array[tid] == \old(array[0]);
14   {
15      int temp;
16	if(tid != size-1){
17	    temp = array[tid+1];
18	}else{
19	    temp = array[0];
20	}
21
22      barrier(threads)
23      {
24        requires tid != size-1 ==> Perm(array[tid+1], 1\2);
25	  requires tid == size-1 ==> Perm(array[0], 1\2);
26	  ensures Perm(array[tid], 1);
27      }
28
29      array[tid] = temp;
30   }
31 }
```
This example illustrates a method named "_leftRotation_" that rotates the elements of an array to the left. In this example, we also have "_size_" threads in range 0 to "_size_-1" and "_tid_" is used to refer to each thread as thread identifier. Inside the parallel block each thread ("_tid_") stores its right neighbor in a temporary location (i.e., "_temp_"), except thread "_size_-1" which stores the first element in the array (lines 15-20). Then each thread synchronizes in a barrier (line 22). The keyword "_barrier_" and the name of the parallel block as an argument (e.g., "_threads_" in the example) are used to define a barrier in PVL. After that, each thread writes the value read into its own location at index "_tid_" in the array (line 29).

To verify this method in VerCors, We should annotate barrier in addition to the the method and the parallel block. As precondition of the method, we have read permission over all locations in the array (line 2). At the beginning of the parallel block, each thread reads from its right neighbor, except thread "_size_-1" which reads from location 0 (lines 16-20). Therefore, we specify read permissions as precondition of the parallel block in lines 9-10. Since after the barrier each thread ("_tid_") writes into its own location at index ("_tid_"), we change the permissions in the barrier in such that each thread has write permissions into its own location (lines 24-26). When a thread reaches a barrier, it has to fulfill the barrier preconditions, and then it may assume the barrier postconditions. Thus barrier postconditions must follow from barrier preconditions.

As postcondition of the parallel block (1) first each thread has write permission to its own location (comes from the postcondition of the barrier) in line 11 and (2) the elements are truly shifted to the left (lines 12-13). From the postcondition of the parallel block, we can establish the same postcondition for the method (lines 3-5). Note that the keyword "\\_old_" is used for an expression to refer to
the value of that expression before entering a method.