<!--

## Example folders of interest for atomics/locks writing

- atomics
    - Only chalice examples, should these be deleted?
    - Or maybe ported?
- synchronizers
    - Only chalice examples, delete or port?
- parallel
- carp
- demo
- futures
- layers
    - Java6Lock.java?
    - Some still use "Value" instead of "read"
- waitnotify
- manual
    - Worker.pvl?
    - OwickiGries.java?

## Subjects

- General:
    - `lock_invariant`
        - explain where the lock_invariant holds/can be used as an assumption, e.g. before/after wait this, lock this, unlock this, notify this
- Advanced:
    - "Atomic..." syntax?
        - This is used in the "Layers" paper, so also in the layers example folder
        - Seems to work for both Java & PVL
        - For the Java syntax, maybe require "synchronized"?
- PVL:
    - lock x/unlock x
    - invariant inv(assertion) { ... }
    - atomic(inv) { ... }
    - wait/notify
- Java
    - synchronized

-->

VerCors supports three forms of synchronization primitives. Two can only be used in PVL: intrinsic locks, and atomics. One can only be used in Java: the `synchronized` block. Each form will be discussed individually in the next sections.

# PVL: Intrinsic locks

<!-- 

- 3 parts:
    - lock invariant
    - lock statement
    - unlock statement
- lock invariant
    - specified on a class, therefore tied to an object instance
    - could be, permission for a field, and field > 2
    - established at end of constructor
- lock statement
    - gives access to the lock invariant
    - relies on runtime guarantee: exclusive access
        - blocks if lock is not available
- unlock statement
    - releases the lock
    - before release, the lock invariant must be established again
        - this ensures that the next time a thread acquires the lock, the lock invariant can be assumed
    - runtime guarantee: other threads can now acquire the lock
- caveats:
    - locks cannot be locked in the constructor, but vercors does not check for this
    - non-reentrant: deadlock if acquired twice
    - some interleavings might deadlock; vercors does not check for this either
    - VerCors does not require unlocking

-->

Intrinsic locking in PVL consists of three parts:

- Lock invariants
- The `lock` statement
- The `unlock` statement

## Lock invariants

A lock invariant can be defined within a class with the following syntax:

<!-- test Pass -->
```pvl
class C {
    // ... 
    resource lock_invariant() = /* resource expression involving permissions and boolean assertions */ ;
    // ...
}
```

This syntax is very similar to the syntax used for defining predicates. You can find more info about predicates [here](https://github.com/utwente-fmt/vercors/wiki/Predicates). However, knowledge of predicates is not needed to understand and use locks in VerCors.

Because a lock invariant is defined in a class, it is always related to a specific class instance. Therefore, it is possible to make assertions about instance fields in the lock invariant. For example, a lock invariant could be specified that contains the permissions for a field, and also the fact that that field must have a value greater than 10, using the following syntax:

<!-- test Pass -->
```pvl
class C {
    int f;

    resource lock_invariant() = Perm(f, write) ** f > 10;

    C() {
        f = 11;
        // Lock invariant is established here!
    }
}
```
        
Additionally, the lock invariant must hold after the constructor has finished executing. If VerCors cannot prove this, the program will be rejected. 

Using Java terminology, in the above example the field `f` is "guarded" by the intrinsic lock of the object that has the field `f`. That is, to write permission for `this.f`, and hence access to `this.f`, first the lock on `this` needs to be acquired. This is done using the `lock` statement, which is described in the next section.

## The `lock` statement

The lock statement has the following syntax:

```pvl
lock o;
```

Where `o` can be an arbitrary expression. The only constraints are that `o` is not nullable and must be of a class type, where the specific class must also have a `lock_invariant`. This can be the trivial lock invariant `true`, but it must still be explicitly declared.

The lock statement ensures that only one thread at a time can lock on an object. Once the lock has been acquired, the lock invariant of the object `o` may be assumed. For example, after the `lock` statement, often fields of the object `o` can be accessed. For example, consider the code snippet below. It is similar to the previous example, with the addition of an increment method:

<!-- test Pass -->
```pvl
class C {
    int f;

    resource lock_invariant() = Perm(f, write);

    void increment() {
        lock this;
        assert Perm(f, write);
        f = f + 1;
    }
}
```

Notice how the lock is acquired before `f` is incremented. Because after lock statement the lock invariant may be assumed, this ensures the thread that is executing `increment` has `write` permission for `f`, which in turn allows reading and writing to `f`. Additionally, this excludes any data races on `f`, as the thread that has the lock will be the only thread currently incrementing `f`.

The above example is still incomplete: when `f` has been incremented, the lock should be unlocked again. This is done with the `unlock` statement, which we describe next.

## The `unlock` statement

The unlock statement has the following syntax:

```pvl
unlock o;
```

Similar to the `lock` statement, `o` must be non-null and of a class type that has the `lock_invariant` predicate defined.

The `unlock` statement behaves as the inverse of the `lock` statement. For the program to progress beyond `unlock`, the lock invariant must be re-established. If this is not possible, VerCors will reject the program. If the lock invariant can be re-established, the lock is unlocked, and the program proceeds. Because the lock is now unlocked, other threads can lock it, and gain access to the resources protected by the lock.

In the code snippet, the previous code snippet is completed with the missing `unlock` statement:

<!-- test Pass -->
```pvl
class C {
    int f;

    resource lock_invariant() = Perm(f, write);

    void increment() {
        lock this;
        assert Perm(f, write);
        f = f + 1;
        unlock this;
    }
}
```

Because the only thing we did between `lock` and `unlock` was increment `f`, the write permission for `f` is still available, and hence VerCors can trivially prove that the lock invariant can be re-established. Hence, this example verifies.

## Intrinsic locks: caveats

<!--
- caveats:
    - locks cannot be locked in the constructor, but vercors does not check for this
    - non-reentrant: deadlock if acquired twice
    - some interleavings might deadlock; vercors does not check for this either
    - VerCors does not require unlocking
-->

### Locking in the constructor

# PVL: Atomics

# Java: Synchronized
