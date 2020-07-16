TODO @Mohsen (including barriers)

In this section we explain how to verify parallel algorithms by creating parallel blocks in PVL. To demonstrate this, we go through an example as follows:
<!-- testBlock -->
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
This example illustrates a method named "_leftRotation_" that rotates the elements of an array to the left. In this method there is a parallel block (lines 8-30) named "_threads_". The keyword "_par_" is used to define a parallel block and an arbitrary name after that defines the name of that block. Moreover, we should define the number of threads in the parallel block and an arbitrary name as thread identifier. In this example, we have "_size_" threads in range 0 to "_size_-1" and "_tid_" is used to refer to each thread as thread identifier. Inside the parallel block each thread ("_tid_") stores its right neighbor in a temporary location (i.e., "_temp_"), except thread "_size_-1" which stores the first element in the array (lines 15-20). Then each thread synchronizes in a barrier (line 22). The keyword "_barrier_" followed by the name of the block as an argument (e.g., "_threads_" in the example) are used to define a barrier in PVL. After that, each thread writes the value read into its own location at index "_tid_" in the array (line 29).
 
To verify this method in VerCors, in addition to the method itself, we should also add annotations to the parallel block and the barrier. 