# Transition Guide
## Breaking syntactical changes
* **static** can no longer be used for specification constructs, or at all in PVL. Instead, declare them to the global scope:
  ```java
  //@ pure boolean eq(Test x, Object y) = x.equals(y);
  class Test { /*@ ensures \result == eq(this, other); @*/ boolean equals(Object other); }
  ```
* **lock invariants** are declared as a contract clause to the class:
  ```java
  //@ lock_invariant Perm(x, 1\2);
  class Test { int x; }
  ```
* (pvl) **constructors** no longer have a name, but use the keyword `constructor`:
  ```pvl
  class Test { constructor(int i) { this.i = i; } } 
  ```
* **with/then** is not used for ghost parameters anymore, instead we use **given/yields** symmetrically:
  ```java
  class Test {
    //@ given int in;
    //@ yields int out;
    void declare(){}

    void use() { int recv; declare /*@ given { in = 3 } @*/ () /*@ yields { recv = out } @*/;
  }
  ```
* (pvl) assume all **specification-level operators** are no longer special-cased in PVL: they are uniform with other languages.
* (pvl) TODO: new-style parallel/sequential regions
* **create** is renamed to **wand_create**

## Breaking semantical changes

An incomplete and yet to be confirmed list:

* Using `\old` in par block contracts no longer refers to the pre-state of the par blocks, but to the pre-state of the method the par-block is in. Workaround: assign values to variables before the par block. In the near future: labeled old.

## Specification types overview
The type system has become a bit more powerful. In particular, a lot of the immutable collection types are now covariant in their argument type (e.g. a `seq<Cat>` is a `seq<Animal>` is a `seq<any>`). This is denoted with a `+` in the heading.

### `nothing`
Nothing is the type that is empty. It is a subtype of every other type. A program that claims to produce a value of type `nothing` can be used to produce `false`: the program must complete abruptly or not terminate. This type is very useful for deriving a type for empty collections, e.g. `{} : seq<nothing>`, `None : option<nothing>`, etc.

### `any`
The type above all other types. This can be used as a concrete type as well, e.g. `seq<any> stuff = [1, null, [2, 3]];` (_Note to developers: while resolving types `TNotAValue` is used for dereferences that are actually namespaces, which are technically unrelated to `any`_)

### numerical
* All integers types of all input languages are the unbounded `int` type.
* `rational` contains all rational numbers and is the supertype of all numeric types (You may also consider this the set of real numbers, since all computable real numbers are rationals :upside_down_face:)
* `frac` is the rationals constrained to the range `(0..1]`
* `zfrac` is the rationals constrained to the range `[0..1]`
* Internally, integer constants are of a special type so that they have a concrete bound.

The relations are then:
* `int` is a subtype of `rational`
* `frac` is a subtype of `zfrac`
* `zfrac` is a subtype of `rational`
* `int` and `zfrac`, `frac` are unrelated, but:
* `\typeof(0) = \typeof(none)` is a subtype of `zfrac`
* `\typeof(1) = \typeof(write)` is a subtype of `frac`, `zfrac`

### `option<+T>`
| Notation | Alternative | |
| --- | --- | --- |
| `opt.get` | | Get the option (this induces a proof obligation that `opt != None`)
| `opt.getOrElse(v)` | | Get the option, but use `v` when it is empty

### `tuple<+T, +U>`
| Notation | Alternative | |
| --- | --- | --- |
| `tup.fst` | | The first element of a 2-tuple, of type `T`
| `tup.snd` | | The second element of a 2-tuple, of type `U`

### `either<+T, +U>`
| Notation | Alternative | |
| --- | --- | --- |
| `e.isLeft` | | Whether `e` contains the left alternative of type `T`
| `e.isRight` | | Whether `e` contains the right alternative of type `U`
| `e.left` | | Get the left alternative of `e` (requires `e.isLeft`)
| `e.right` | | Get the right alternative of `e` (requires `e.isRight`)

### `seq<+T>`
| Notation | Alternative | |
| --- | --- | --- |
| `s.size` | <code>&#124;s&#124;</code> | Size of the sequence, e.g. `[1, 2, 3].size == 3`
| `s.isEmpty` | | Whether the sequence is empty, e.g. `![1, 2, 3].isEmpty`
| `s.head` | `s[0]` | First element of the sequence, e.g. `[1, 2, 3].head == 1`
| `s.tail` | `s[1..]` | All but first elements of the sequence, e.g. `[1, 2, 3].tail == [2, 3]`
| `s.drop(n)` | `s[n..]` | Sequence without the first `n` elements, e.g. `[1, 2, 3].drop(2) == [3]`
| `s.take(n)` | `s[..n]` | Sequence up to the first `n` elements, e.g. `[1, 2, 3].take(2) == [1, 2]`
| `s.slice(start, end)` | `s[start..end]` | The elements from index `start` up to but not including `end`, e.g. `s.slice(s, e) == s.take(e).drop(s)`|
| `s.removeAt(idx)` | `s[..idx] + s[idx+1..]` | Copy of the sequence with the element at `idx` dropped, e.g. `[1, 2, 3].removeAt(1) == [1, 3]`
| `s.concat(t)` | `s + t` | Concatenation of sequences `s` and `t`, e.g. `[1] + [2, 3] == [1, 2, 3]`
| `s.prepend(v)` | `v :: s` | Concatenation of sequences `[v]` and `[s]`, e.g. `1 :: [2, 3] == [1, 2, 3]`
| `s.update(idx, v)` | `s[..idx] + [v] + s[idx+1..]` | The value at index `idx` is replaced with `v`, e.g. `[1, 2, 3].update(1, 38) == [1, 38, 3]`
| `s.contains(v)` | `v \in s` | Whether `s` contains the value `v`, e.g. `[1, 2, 3].contains(2)` (TODO: explain slow, existential)

### `set<+T>`
By subset we mean to include equality. (_Note to developers: this is opposite in the node naming, e.g. SubSet/SubSetEq mirrors Greater/GreaterEq_)

| Notation | Alternative | |
| --- | --- | --- |
| `s.size` | <code>&#124;s&#124;</code> | Size of the sequence, e.g. `{1, 2, 3}.size == 3`
| `s.isEmpty` | | Whether the sequence is empty, e.g. `!{1, 2, 3}.isEmpty`
| `s.contains(v)` | `v \in s` | Whether `s` contains the value `v`, e.g. `2 \in {1, 2, 3}`
| `s.subsetOf(t)` | `s <= t` `t >= s` | Whether `s` is a subset of `t`, e.g. `{1} <= {1, 2, 3}`
| `s.strictSubsetOf(t)` | `s < t` `t > s` | Whether `s` is a proper subset of `t`, e.g. `!({1, 2} < {1, 2})`
| `s.intersect(t)` | `s * t` | The greatest set that is a subset of both `s` and `t`, e.g. `{1, 2, 3} * {2, 3, 4} == {2, 3}`
| `s.difference(t)` | `s - t` | The set difference of `s` to `t`: all elements in `s` that are not in `t`. E.g. `{1, 2, 3} - {2, 3} == {1}`
| `s.union(t)` | `s + t` | The union of `s` and `t`, e.g. `{1, 2, 3} + {2, 3, 4} == {1, 2, 3, 4}`

### `bag<+T>`
A `bag` is also referred to as a `multiset`, and allows for multiple occurrences of an element. It is also equivalent to a list without an order. `b` is a subbag of `c` when each element in `b` occurs at least as many times in `c`.

| Notation | Alternative | |
| --- | --- | --- |
| `b.size` | <code>&#124;b&#124;</code> | Size of the sequence, e.g. `b{1, 2, 2}.size == 3`
| `b.isEmpty` | | Whether the sequence is empty, e.g. `!b{1, 2, 2}.isEmpty`
| `b.count(v)` | `v \in b` | The number of occurrences of `v` in `b`, e.g. `b{1, 2, 2}.count(2) == 2`. (Note that `v \in b` is also an integer)
| `b.sum(c)` | `b + c` | The concatenation of `b` and `c`, e.g. `b.size + c.size == (b+c).size`
| `b.intersect(c)` | `b * c` | The largest bag that is a subbag of both `b` and `c`, e.g. `v \in (b*c) ==> (b*c).count(v) == min(b.count(v), c.count(v))`
| `b.difference(c)` | `b - c` | `b` with the elements of `c` removed, taking into account multiplicity, e.g. `b{1, 1, 1} - b{1, 1, 2} == b{1}`
| `b.subbagOf(c)` | `b <= c` `c >= b` | each element of `b` has lower count than in `c`, e.g. `b{1, 1, 2} <= b{1, 1, 1, 2, 3}`
| `b.strictSubbagOf(c)` | `b < c` `c > b` | idem, but `b` and `c` are inequal

### `map<K, +V>`
Map is not covariant in its key type.

| Notation | Alternative | |
| --- | --- | --- |
| `m.size` | <code>&#124;m&#124;</code> | Size of the map, e.g. `map<int, int>{1 -> 2}.size == 1`
| `m.isEmpty` | | Whether the map is empty, e.g. `!map<int, int>{1 -> 2}.isEmpty`
| `m.values` | | The set of values in the map
| `m.keys` | | The set of keys in the map
| `m.items` | | The set of mappings (2-tuples) in the map
| | `k \in m` | Whether map `m` contains the key `k`
| `m.get(k)` | `m[k]` | The value at key `k` in map `m` (requires `k \in m`)
| `m.add(k, v)` | | `m` with mapping `k -> v` added or replaced
| `m.remove(k)` | | `m` with mapping `k -> _` removed (does not require `k \in m`)
| `m.equals(n)` | | Whether `m` equals `n` (Logically equivalent to `m == n`)
| `m.disjoint(n)` | | Whether `m` does not contain any keys in `n`
