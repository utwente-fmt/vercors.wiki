# Frames & Extract

This page explains how `frame` and `extract` can reduce proof scope and improve robustness.

## What `frame` and `extract` do

- `frame` creates a scoped proof context.
- `extract` verifies a statement/loop as an extracted unit, with explicit contracts.

This is useful when a proof gets brittle or slow because too much local information is visible at once.

## What is possible

### 1. Extracting a block with hidden local knowledge

When only reads happen inside the extracted block, local facts are hidden unless explicitly required.
<!-- test Fail -->
```pvl
void test1() {
    int x = 3;
    extract frame {
        assert x == 3;
    }
}
```

### 2. Adding explicit requirements
<!-- test -->
```pvl
void test2() {
    int x = 3;
    extract frame
    requires x == 3; {
        assert x == 3;
    }
}
```

### 3. Adding explicit ensures for writes
<!-- test -->
```pvl
void test4() {
    int x;
    extract frame
    ensures x == 3; {
        x = 3;
    }
    assert x == 3;
}
```

### 4. Combining requires and ensures

<!-- test -->
```pvl
void test8() {
    int x = 2;
    extract frame
    requires x == 2;
    ensures x == 4; {
        x = x * 2;
        assert x == 4;
    }
    assert x == 4;
}
```

### 5. Extracting loops

<!-- test PassOnLatest -->
```pvl
int test12() {
    int x = 2;
    extract
     loop_invariant 0 <= i && i<=10;
     loop_invariant x == 2+i;
    for(int i=0; i<10; i++) {
        x++;
    }
    assert x==12;
}
```

## Important limitation: extraction hides local knowledge

Without extraction, loops/frames can still use local knowledge more directly.
With extraction, you usually need to provide that knowledge via explicit `requires`/`ensures` or loop invariants.

The following fails.

<!-- test Fail -->
```pvl
int test10() {
    int x = 2;
    extract while(true) {
        assert x == 2;
    }
}
```

However this will verify.
<!-- test -->
```pvl
int test11() {
    int x = 2;
    while(true) {
        assert x == 2;
    }
}
```

## Termination with extracted code

If the surrounding function has a `decreases` obligation, extraction can require an explicit extracted decreases clause.

<!-- test FailOnLatest -->
```pvl
decreases;
int test13() {
    int x = 2;
    extract
     loop_invariant 0 <= i && i<=10;
     loop_invariant x == 2+i;
     decreases 10-i;
    for(int i=0; i<10; i++) {
        x++;
    }
    assert x==12;
}

```

The above will fail, to get this to verify the extract needs a decreases clause.

<!-- test PassOnLatest -->
```pvl
decreases;
int test13() {
    int x = 2;
    extract decreases
     loop_invariant 0 <= i && i<=10;
     loop_invariant x == 2+i;
     decreases 10-i;
    for(int i=0; i<10; i++) {
        x++;
    }
    assert x==12;
}
```

## Recursive case: tuple trick for extracted calls

For recursive methods, a plain extracted decreases clause may fail because the extracted call can keep the main measure unchanged at that level.

### Failing pattern

<!-- test FailOnLatest -->
```pvl
decreases p;
requires p >= 0;
int test14(int p) {
    int res;
    if(p == 0) return 0;
    extract decreases p frame
    requires p > 0;
    {
        res = test14(p-1);
    }
    return res;
}
```

### Working pattern with tuple decreases

<!-- test PassOnLatest-->
```pvl
decreases p, 1;
requires p >= 0;
int test14(int p) {
    int res;
    if(p == 0) return 0;

    extract decreases p, 0 frame
    requires p > 0;
    {
        res = test14(p-1);
    }
    return res;
}
```

This works because the caller has measure `(p,1)` and the extracted unit uses `(p,0)`, so the extracted call is still lexicographically decreasing.
