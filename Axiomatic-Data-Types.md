This page discusses the axiomatic data types (ADTs) that are supported by VerCors. Some of these ADTs like sequences and sets are natively supported by the Viper toolset, the main back-end of VerCors. ADTs that are not natively supported, like matrices, vectors, and option types, are specified as _domains_ in the `config/prelude.sil` file (specified in the Silver language). During the translation steps in VerCors, the `SilverClassReduction` class includes all domains that are needed to verify the input program.

## Bags
The notation `bag<T>` is used by VerCors to denote the type of _bags_ with elements of type `T`. Bags are immutable and similar to sets; in fact they are _multi-sets_, meaning that bags permit duplicate elements. For instance, unlike ordinary sets the multi-set `{1,1,2,4}` is not equal to `{1,2,4}`. An integer bag can be declared in VerCors using the following syntax:
```java
bag<int> b = bag<int> { 1, 1, 2, 4 };
```

The notation `bag<T> { }` is used to denote an _empty bag_ of type `T`. Given a bag `b`, the notation `|b|` is used to denote the _size_ of `b`, that is, the number of elements in `b`. For example, one could verify:
```java
bag<int> b = bag<int> { 1, 1, 2, 4 };
assert |b| == 4;
assert |bag<int> { 7, 8 }| == 2;
```
Please note that in some languages (like Java), `|=` is an operator. It is therefore recommended to put spaces between the size operator and any subsequent comparison or implication (`==>`), i.e. `|b| == n` instead of `|b|==n`. This avoids ambiguity for the parser.

#### Bag multiplicity
Given an integer bag `b`, the notation `2 in b` can be used to test whether `2` occurs in `b` (similar to testing for set membership, see also the section on Sets). However, bags may contain duplicate elements. Therefore, `2 in b` does not give a boolean value (like with set membership), but instead yields an integer value denoting the number of occurrences of `2` in `b`. In other words, `2 in b` denotes the _multiplicity_ of `2` in `b`. For example, one may verify:
```java
bag<int> b = bag<int> { 1, 2, 2, 2, 4 };
assert (2 in b) == 3;
assert (1 in b) == 1;
assert (3 in b) == 0;
```

#### Bag union
Given two bags `bag<T> b1` and `bag<T> b2` of the same type `T`, the _union_ of `b1` and `b2` is written `b1 + b2` and denotes the bag containing all elements of `b1` and `b2` (and thereby allowing duplicates). For example:
```java
bag<int> b1 = bag<int> { 1, 2 };
bag<int> b2 = bag<int> { 2, 3 };
assert |b1 + b2| == 4;
assert b1 + b2 == bag<int> { 1, 2, 2, 3 };
assert (1 in b1 + b2) == 1;
assert (2 in b1 + b2) == 2;
```

#### Bag difference
Given two bags `b1` and `b2` of the same type, the _bag difference_ (i.e. the relative complement) of `b1` and `b2` is written `b1 - b2`. In other words, `b1 - b2` denotes the set `b1` with all elements occurring in `b2` removed (of course by keeping multiple occurrences of elements into account). For instance:
```java
bag<int> b1 = bag<int> { 1, 2, 2, 3 };
bag<int> b2 = bag<int> { 2, 3 };
assert b1 - b2 == bag<int> { 1, 2 };
```

#### Bag intersection
Given two bags `bag<T> b1` and `bag<T> b2` of equal type `T`, the _intersection_ of `b1` and `b2` is written `b1 * b2` and denotes the bag containing all elements that occur both in `b1` and `b2` and thereby keeping multiplicity into account (unlike ordinary set intersection). As an example, one may verify the following program:
```java
bag<int> b1 = bag<int> { 1, 2, 2, 3 };
bag<int> b2 = bag<int> { 1, 2, 4 };
assert b1 * b2 == bag<int> { 1, 2 };
assert b1 * bag<int> { 2, 2, 4 } == bag<int> { 2, 2 };
```

#### Future enhancements
Given a bag `b`, VerCors currently does not support shorthand notations for adding or removing elements from `b`, like `b += 3` and `b -= 2`. In essence, the notation `b += 3` can be rewritten to `b += bag<int> { 3 }` (by inferring the bag type, in this case `int`), which can in turn be defined as shorthand for `b = b + bag<int> { 3 }`. The same reduction pattern would apply for `-=`.

We could introduce the notation `v member b` as a shorthand for `(v in b) > 0`, thereby returning a boolean result. We may even reuse the notation `v in b` for this, perhaps depending on the context.

## Maps
VerCors does not have support for maps yet. As a future enhancement we may implement support for maps, for example using the notation `map<T,U> m`, where `T` denotes the type of all _keys_ of `m` (i.e. the type of the _domain_ of `m`) and `U` denotes the type of the _values_ of `m` (i.e. the codomain type). 

## Option Types
The notation `option<T>` is used to denote the _option data type_: the type that extends the given type `T` with an extra element named `None`. More specifically, elements of type `option<T>` are either `None` or `Some(e)`, where `e` is of type `T`. For example, the option integer type can be declared in VerCors using the following notation:
```java
option<int> field1 = None;
option<int> field2 = Some(3);
```

Axioms are provided so that `None != Some(e)` for every element `e`, and for every `e1` and `e2` we have `Some(e1) == Some(e1)` only if `e1 == e2`.

## Sequences

VerCors uses the notation `seq<T>` to denote sequence types: the type of sequences with elements of type `T`. Sequences  represent ordered lists and are immutable; once created they cannot be altered.

#### Construction
Sequences of type `T` can be constructed using the notation `seq<T> { E_0, ..., E_n }`, where `E_i` is of type `T` for every `i`. For example, `seq<int> { 1, 2, 3 }` is the _constant sequence_ of three elements: 1, 2, and 3. In PVL this sequence can be constructed by writing:
```java
seq<int> s = seq<int> { 1, 2, 3 };
```

Naturally, the notation `seq<T> { }` is used to denote the _empty sequence_ of type `T`. 

Two sequences `s1` and `s2` are _equal_ if they are: of equal length, of equal type, and if their elements are equal pair-wise. To test for equality the standard operator for equality `s1 == s2` can be used. The notation `|s|` is used to obtain the _length_ of the sequence `s`. As with bags, it is recommended to put a space between the length operator and any subsequent comparison or implication, to avoid ambiguity with the `|=` operator when the code is parsed. In PVL one may for example verify:
```java
seq<int> s = seq<int> { 1, 2, 3 };
assert |s| == 3;
assert |seq<int> { 1, 2, 3, 4 }| == 4;
```

#### Indexing
A sequence `seq<T> xs` may be _indexed_ at position `i`, written `xs[i]`, to retrieve the `i`-th element of `xs`. For example, the following should verify:
```java
seq<int> xs = seq<int> { 1, 2, 3 };
assert xs[0] == 1;
assert xs[2] == 3;
```
However, the current version of VerCors is rather limited in its indexing support. For example, the line `assert seq<int> { 1, 2, 3 }[0] == 1` gives a syntax error. This is because the left-hand side `E1` of any indexing notation `E1[E2]` can not be an arbitrary expression of type `seq<T>`, but most be _exactly_ a sequence of type `T`. To solve this, one can either declare the sequence explicitly, like in the code example given above, or define an auxiliary `get` function as given below, and write `get(seq<int> { 1, 2, 3 }, i)` instead.
```java
static pure int get(seq<int> xs, int n) = xs[n];
```

#### Concatenation
Two sequences `seq<T> s1` and `seq<T> s2` of the same type `T` can be _concatenated_ by using the plus operator: `s1 + s2`. For example in PVL one may verify:
```java
seq<int> s1 = seq<int> { 1, 2 };
seq<int> s2 = seq<int> { 3, 4 };
assert s1 + s2 == seq<int> { 1, 2, 3, 4 };
```

Axioms are provided to make sequence concatenation associative, `s1 + (s2 + s3) == (s1 + s2) + s3`, and to make the empty sequence neutral in the sense that `s + seq<T> { } == s` and `seq<T> { } + s == s`.

#### Head-tail notation
VerCors has built-in functions for obtaining the _head_ and _tail_ of a sequence, which are named `head` and `tail`. The `head(s)` function simply gives the first element of `s`, provided that such an element exists, and `tail(s)` gives the tail sequence of `s`. For example:
```java
seq<int> s = seq<int> { 1, 2, 3 };
assert head(s) == 1;
assert tail(s) == seq<int> { 2, 3 };
```

The head of an empty sequence is undefined. The tail of an empty sequence is empty:
```java
seq<int> s = seq<int> { };
assert tail(s) == seq<int> { };
```

#### Future enhancements

There is currently no alternative notation to construct sequences from elements, like `[1,2,3]`, but this would be a nice enhancement. 

VerCors does not yet permit slicing notations for sequences. For example, `s[2..]` should denote the subsequence of `s` starting from index 2. The Viper toolset currently supports these notations.

Another enhancement would be an append operator `::`, so that `2 :: s` would be equal to `seq<int> { 2 } + s`. Then `head(2 :: s) == 2` and `tail(2 :: s) == s`. Providing support for `::` does not seem that hard, merely a matter of syntactic transformation.

Like in Dafny we could give support for the _membership operators_ `in` and `!in`, so that `v in s` equals `true` only if `v` is contained in `s` (and likewise `v !in s` only if `!(v in s)`).

## Sets
The notation `set<T>` is used by VerCors to denote the type of _sets_ with elements of type `T`. Sets are immutable, orderless (meaning that the elements are not ordered), and do not allow duplicates (the sets `{1,1,2}` and `{1,2}` are equivalent). As an example, a set of integers can be declared as follows:
```java
set<int> s = set<int> { 1, 2, 3 };
```

The _empty set_ of type `T` is denoted `set<T> { }`, the _singleton set_ is denoted `set<T> { e }` (with `e` of type `T`), et cetera. As said before, sets do not permit duplicate elements and are orderless:
```java
assert set<int> { 1, 1, 2, 3 } == set<int> { 1, 2, 3 };
assert set<int> { 1, 2, 3 } == set<int> { 3, 2, 1 };
```

#### Set membership
Given a set `set<T> s` of type `T` and an element `T e` (an element `e` of type `T`), we may test whether `e` is a _member_ of `s` by writing `(e in s)`. The `in` operation yields a Boolean result when applied to sets, indicating whether the given element (e.g. `e`) occurs in the specified set (e.g. `s`). For example:
```java
set<int> s = set<int> { 1, 2, 3 };
assert (2 in s);
assert !(8 in s);
```

#### Set union
The _union_ of two sets `set<T> s1` and `set<T> s2` of the same type `T` is written `s1 + s2` and denotes the set containing all elements of both `s1` and `s2` (that is, without duplicates). For example:
```java
set<int> s1 = set<int> { 1, 2 };
set<int> s2 = set<int> { 2, 3 };
assert s1 + s2 == set<int> { 1, 2, 3 };
```

#### Set difference
Given two sets `set<T> s1` and `set<T> s2` of the same type `T`, the _set difference_ of `s1` and `s2` is written `s1 - s2` and denotes the set of all elements that are in `s1` but not in `s2`. A simple verification example is given below.
```java
set<int> s1 = set<int> { 1, 2, 3, 4 };
set<int> s2 = set<int> { 2, 3, 5 };
assert s1 - s2 == set<int> { 1, 4 };
```

#### Set intersection
Given two sets `set<T> s1` and `set<T> s2` of the same type `T`, the _intersection_ of `s1` and `s2` is written `s1 * s2` and denotes the set containing all elements that are in both `s1` and `s2`. For example:
```java
set<int> s1 = set<int> { 1, 2, 3 };
set<int> s2 = set<int> { 2, 3, 4 };
assert s1 * s2 == set<int> { 2, 3 };
```

#### Future enhancements
We do not have a _subset_ notation yet. For example, given two sets `s1` and `s2` of equal type, VerCors might be extended with the notation `s1 <= s2` to test whether `s1` is a subset of `s2`. In the same way, `s1 < s2` might be used as notation for _strict subset_ testing.

Another nice extension would be a notation for _set comprehension_. For example, the notation `set<int> { n | n >= 0 }` might denote the set of all non-negative integers. 