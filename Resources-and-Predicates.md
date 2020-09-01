<!-- 
* Why predicates?
  * Permissions are useful for indicating access rights and modifications to data
  * But this leaks implementation details
  * Consider the following example
    * It is clear that the counter class modifies some internal state to the client
    * But when the counter changes implementation, client code will have to be modified as well
  * It is desirable that permissions are managed such that client code does not depend on irrelevant details
  * Predicates allow this.
* Predicate syntax and usage
  * A predicate is defined as follows
    * Consists of arguments and a body where arguments can be used
  * To gain a predicate, the contents of the body must be exchanged for a predicate instance
    * This is called "folding"
  * A predicate can also be "unfolded"
    * This exchanges a predicate instance for its body
* Previous example, with predicates
  * Note how the counter class is now free to change its internal composition
  * Only relevant details are exposed through the predicate
    * In this case, the value of the counter
* Reserved/internal predicates
  * ```lock_invariant```
    * See atomics/locks
  * Threads
    * held, idle, running
    * See PVL-Syntax
* Advanced usage
  * Recursive predicates
  * Scaling & splitting
  * Inline predicates
  * Inheritance
-->

This section discusses syntax and semantics of resources and predicates. First a motivating example is given why predicates are needed. Then an overview is given of the syntax and semantics of predicates. The introductory example is then rewritten using predicates. Finally, we discuss some internal and reserved predicates, and finish this part of the tutorial with a brief overview of advanced usages of predicates.

# Why predicates?

Permissions are useful for indicating access rights and modifications to data. But this leaks implementation details. Consider the following example

```
class Counter {

}
```

It is clear that the counter class modifies some internal state to the client. But, when the counter changes implementation, client code will have to be modified as well. For example, if in the previous example `Counter` adds some internal field, the client code will have to change. Observe:

```
class CounterExtended {

}
```

It is desirable that permissions are managed such that client code does not depend on irrelevant details. Predicates help with this.

# Predicate syntax and usage

A predicate is defined as follows:

```
resource myPredicate(int a, bool b, ...) = body;
```

Consists of arguments and a body where arguments can be used. To create a predicate, the contents of the body must be exchanged for a predicate instance. This is called "folding". (Example please)

A predicate can also be "unfolded". This exchanges a predicate instance for its body. (Example please)

# The `Counter` example, now with predicates

In the next snippet we redefine the `Counter` class to use predicates, instead of plain permissions:

```
class CounterEncapsulated {

}
```

The client only uses the predicate when expressing how it manipulates the counter. Therefore, the counter class is now free to change its internal composition without affecting any of its clients. This is possible because only relevant details are exposed through the predicate. In this case, this is the value of the counter.

# Reserved/internal predicates

## For atomics/locks

For atomics and locks a predicate ```lock_invariant``` is defined. This predicate cannot be folded/unfolded, and has to be manipulated through locking and unlocking. 

Additionally, it can be checked if a lock is currently held through the `held(x)` syntax. `held` is in this case effectively a predicate that cannot be unfolded. Therefore, any semantics and techniques for manipulating predicates discussed in this part of the tutorial can be applied to `held` (such as splitting and scaling).

For more information, see the section on atomics/locks.

## Threads

A thread can be in several states, such as idle and running. The syntax for this is `idle(thread)` and `running(thread)`. `idle` and `running` are effectively predicates that cannot be unfolded. Therefore, any semantics and techniques for manipulating predicates discussed in this part of the tutorial can be applied to `held` (such as splitting and scaling).

See PVL-Syntax for more details.

# Advanced usage of predicates

## Recursive predicates

## Scaling & splitting

## Inline predicates

## Inheritance