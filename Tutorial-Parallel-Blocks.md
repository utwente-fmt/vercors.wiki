TODO @Mohsen (including barriers)

In this section we explain how to verify parallel algorithms by creating parallel blocks in PVL. To demonstrate this, we go through an example as follows:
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
This example illustrates a method named "_leftRotation_" that rotates the elements of an array to the left. In this method there is a parallel block (lines 8-30) named "_threads_". The keyword "_par_" is used to define a parallel block and an arbitrary name after that defines the name of that block. Moreover, we should define the number of threads in the parallel block and an arbitrary name as thread identifier. In this example, we have "_size_" threads in range 0 to "_size_-1" and "_tid_" is used to refer to each thread as thread identifier. Inside the parallel block each thread ("_tid_") stores its right neighbor in a temporary location (i.e., "_temp_"), except thread "_size_-1" which stores the first element in the array (lines 15-20). Then each thread synchronizes in a barrier (line 22). The keyword "_barrier_" and the name of the parallel block as an argument (e.g., "_threads_" in the example) are used to define a barrier in PVL. After that, each thread writes the value read into its own location at index "_tid_" in the array (line 29).

To verify this method in VerCors, We should annotate the parallel block and barrier in addition to the the method itself. As precondition of the method, we have read permission over all locations in the array (line 2). At the beginning of the parallel block, each thread reads from its right neighbor, except thread "_size_-1" which reads from location 0 (lines 16-20). Therefore, we specify read permissions as precondition of the parallel block in lines 9-10. Since after the barrier each thread ("_tid_") writes into its own location at index ("_tid_"), we change the permissions in the barrier in such that each thread has write permissions into its own location (lines 24-26). When a thread reaches a barrier, it has to fulfill the barrier preconditions, and then it may assume the barrier postconditions. Thus barrier postconditions must follow from barrier preconditions.

As postcondition of the parallel block (1) first each thread has write permission to its own location (comes from the postcondition of the barrier) in line 11 and (2) the elements are truly shifted to the left (lines 12-13). From the postcondition of the parallel block, we can establish the same post condition for the method (lines 3-5). Note that the keyword "\\_old_" is used for an expression to refer to
the value of that expression before entering a method.