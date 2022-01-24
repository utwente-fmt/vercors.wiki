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

VerCors supports three forms of synchronization primitives. Two can only be used in PVL, one can only be used in Java. Each form will be discussed individually.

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

-->

Intrinsic locking in PVL consists of three parts:

- Lock invariants
- The `lock` statement
- The `unlock` statement

## Lock invariants

A lock invariant can be defined within a class with the following syntax:

```pvl
class C {
    ...
    resource lock_invariant() = /* resource expression involving permissions and boolean assertions */ ;
    ...
}
```

This syntax is very similar to the syntax used for defining predicates. You can find more info about predicates [here](https://github.com/utwente-fmt/vercors/wiki/Predicates). However, knowledge of predicates is not needed to understand and use locks in VerCors.

Because a lock invariant is defined in a class, it is always related to a specific class instance. Therefore, it is possible to make assertions about instance fields in the lock invariant. For example, a lock invariant could be specified that contains the permissions for a field, and also the fact that that field must have a value greater than 10, using the following syntax:

<!-- test Pass -->
```pvl
class C {
    int f;

    resource lock_invariant() = Perm(f, write) ** f > 10;
}
```

A lock 


# PVL: Atomics

# Java: Synchronized
