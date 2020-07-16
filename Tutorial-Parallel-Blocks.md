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
8    par thread (int tid = 0 .. size)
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
22      barrier(thread)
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