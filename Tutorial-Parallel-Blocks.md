TODO @Mohsen (including barriers)
In this section we explain how to verify parallel algorithms by creating parallel blocks in PVL. To demonstrate this, we go through an example as follows:
<!-- testBlock -->
```pvl
context_everywhere array != null && array.length == size;
requires (\forall* int i; i >= 0 &&  i < size; Perm(array[i], 1\2));
ensures (\forall* int i; i >= 0 &&  i < size; Perm(array[i], 1));
ensures (\forall int i; i >= 0 &&  i < size; (i != size-1 ==> array[i] == \old(array[i+1])) && 
          (i == size-1 ==> array[i] == \old(array[0])) );
void leftRotation(int[] array, int size){

    par thread (int tid = 0 .. size)
     requires tid != size-1 ==> Perm(array[tid+1], 1\2);
     requires tid == size-1 ==> Perm(array[0], 1\2);
     ensures Perm(array[tid], 1);
     ensures tid != size-1 ==> array[tid] == \old(array[tid+1]);
     ensures tid == size-1 ==> array[tid] == \old(array[0]);
    {
        int temp;
	if(tid != size-1){
	    temp = array[tid+1];
	}else{
	    temp = array[0];
	}

        barrier(thread)
        {
          requires tid != size-1 ==> Perm(array[tid+1], 1\2);
	  requires tid == size-1 ==> Perm(array[0], 1\2);
	  ensures Perm(array[tid], 1);
        }

        array[tid] = temp;
    }
}
```