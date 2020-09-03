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
* Known problems
  * Using predicates in while loops
-->

This section discusses syntax and semantics of resources and predicates. First a motivating example is given why predicates are needed. Then an overview is given of the syntax and semantics of predicates. The introductory example is then rewritten using predicates. Finally, we discuss some internal and reserved predicates, and finish this part of the tutorial with a brief overview of advanced usages of predicates and known problems.

In this section, the language used for the code examples is Java. However, the concepts presented apply to PVL as well. In PVL, all ghost code delimiters (i.e. `//@` and `/*@`) can be left out.

# Why predicates?

Permissions are useful for indicating access rights and modifications to data. But, adding permissions to private members in the contract leaks implementation details. Consider the following example:

<!-- test Pass -->
```java
class Counter {
  int count;
  
  //@ context Perm(count, write);
  //@ ensures count == \old(count) + n
  void increment(int n);
}

class MyProgram {
  //@ requires c != null;
  //@ requires Perm(c.count, write);
  //@ requires c.count == 0;
  void foo(Counter c) {
    //@ assert c.count == 0;
    c.increment(2);
    //@ assert c.count == 2;
  }
}
```

It is clear from the contract that the `Counter` class modifies internal state to the client. Therefore, when the `Counter` changes its implementation, client code will have to be modified as well. For example, if in the previous example `Counter` adds some internal field, the client code will have to change. This is shown in the next example:

<!-- test Pass -->
```java
class CounterExtended {
  int count;
  int numIncrements;
  
  //@ context Perm(count, write) ** Perm(numIncrements, write);
  //@ ensures count == \old(count) + n
  //@ ensures numIncrements == \old(numIncrements) + 1;
  void increment(int n);
}

class MyProgram {
  //@ requires c != null;
  //@ requires Perm(c.count, write);
  //@ requires c.count == 0;
  void foo(Counter c) {
    //@ assert c.count == 0;
    c.increment(2);
    //@ assert c.count == 2;
  }
}
```

It is desirable that permissions are managed such that client code does not depend on irrelevant details. Predicates help with this.

# Predicate syntax and usage

A predicate is declared as follows:

```java
//@ resource myPredicate(int a, bool b, ...) = body;
```

A predicate consists of zero or more arguments, and a body where arguments can be used. In Java, the declaration must be placed in ghost code. In PVL, it is a plain declaration.

To create a predicate instance, the contents of the body must be exchanged for a predicate instance. This is called "folding". Specifically, folding a predicate means any permissions present in the predicate are removed from the program state. In return, an instance of the predicate is added to the state. In the following example folding is shown:

<!-- testMethod Fail -->
```java
int x;

resource state(int val) = Perm(x, Write) ** x == val;

//@ requires Perm(x, write) ** x == n;
//@ ensures state(n);
void foo(int n) {
    //@ fold state(n);
}
```

A predicate can also be "unfolded". This exchanges a predicate instance for its body. 

<!-- testMethod Pass -->
```java
int x;

//@ resource state(int val) = Perm(x, Write) ** x == val;

//@ requires state(n);
//@ ensures Perm(x, write) ** x == n;
void foo(int n) {
    //@ unfold state(n);
}
```

The previous two examples also show that fields of the current class can be used in the predicate body. This is because a predicate instance is implicitly bound to an instance of the class it is defined in. The following example verifies, because the `this` part of the predicate instance is implicit. It also shows how to name predicates on objects other than `this`.

<!-- test Pass -->
```java
class Cell {
    int x;

    //@ resource state(int val) = Perm(x, Write) ** x == val;

    // "this" is implicit:
    //@ requires this.state(n);
    //@ ensures state(n);
    void foo(int n) {

    }

    // Predicates can appear on distinct objects too:
    //@ given int n;
    //@ given int m;
    //@ context other.state(m);
    //@ requires state(n)
    //@ ensures state(n+m);
    void combine(Cell other) {
        //@ unfold state(n);
        //@ unfold other.state(m);
        x += other.x;
        //@ fold other.state(m);
        //@ fold state(n+m);
    }
}
```

# The `Counter` example, now with predicates

In the next snippet we redefine the `Counter` class to use predicates, instead of plain permissions:

<!-- test Pass -->
```java
class Counter {
  int count;

  //@ resource state(int val) = Perm(count, write) ** count == val;
  
  //@ given int oldCount;
  //@ requires state(oldCount);
  //@ ensures state(oldCount + n);
  void increment(int n);
}

class MyProgram {
  //@ requires c != null ** c.state(0);
  //@ ensures c.state(2);
  void foo(Counter c) {
    //@ assert c.state(0);
    c.increment(2) /* with { oldCount = 0 } */;
    //@ assert c.state(2);
  }
}
```

The client only uses the predicate when expressing how it manipulates the counter. Therefore, the counter class is now free to change its internal composition without affecting any of its clients. This is possible because only relevant details are exposed through the predicate. In this case, this is the value of the counter. For example, adding a plain field does not break the client.

If the interface of `Counter` changes, the client code will have to change too. However, the client code does not have to manage any extra permissions: it only has to specify how it uses the interface from `CounterExtended`. The next example shows this.

<!-- test Pass -->
```java
class CounterExtended {
  int count;
  int numIncrements;

  /*@ resource state(int val, int val2) = Perm(count, write) ** count == val 
        ** Perm(numIncrements, write) ** numIncrements = val2;
    @*/
  
  //@ given int oldCount;
  //@ given int oldIncrements;
  //@ requires state(oldCount, oldIncrements);
  //@ ensures state(oldCount + n, oldIncrements + 1);
  void increment(int n);
}

class MyProgram {
  //@ given int oldIncrements
  //@ requires c != null ** c.state(0, oldIncrements);
  //@ ensures c.state(2, oldIncrements + 1);
  void foo(Counter c) {
    //@ assert c.state(0, oldIncrements);
    c.increment(2) /* with { oldCount = 0; oldIncrements = oldIncrements; } */;
    //@ assert c.state(2, oldIncrements + 1);
  }
}
```

To summarise, predicates are very effective at hiding implementation details. They allow encapsulation. However, predicates do not protect the client from breaking changes. If the interface changes, any clients will have to change too.

# Reserved/internal predicates

There are a few situations where VerCors attaches special meanings to certain predicate names.

## For atomics/locks

For atomics and locks a predicate ```lock_invariant``` is defined. This predicate cannot be folded/unfolded, and has to be manipulated through locking and unlocking. 

Additionally, it can be checked if a lock is currently held through the `held(x)` syntax. `held` is in this case effectively a predicate that cannot be unfolded. Therefore, any semantics and techniques for manipulating predicates discussed in this part of the tutorial can be applied to `held` (such as splitting and scaling).

For more information, see the [Atomics and Locks](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Atomics-and-Locks) section.

## Threads

A thread can be in several states, such as idle and running. The syntax for this is `idle(thread)` and `running(thread)`. `idle` and `running` are effectively predicates that cannot be unfolded. Therefore, any semantics and techniques for manipulating predicates discussed in this part of the tutorial can be applied to `held` (such as splitting and scaling).

See the [PVL Syntax Reference](https://github.com/utwente-fmt/vercors/wiki/PVL-Syntax) section for more details.

# Advanced usage of predicates

## Recursive predicates

## Scaling & splitting

## Inline predicates

## Inheritance

# Known problems

## VerCors crashes when predicates are unfolded

When using predicates, VerCors might yield the following error:

```
Verification aborted exceptionally: java.util.concurrent.ExecutionException: java.util.concurrent.ExecutionException: java.util.NoSuchElementException: None.get
  Cause: java.util.concurrent.ExecutionException: java.util.NoSuchElementException: None.get
```

This is because the current implementation of Java inheritance in VerCors is incomplete. There are two workarounds for this.

First, a predicate declaration can be marked as `final`. This ensures that the inheritance-related logic in VerCors is not applied to that predicate, which means it can be used as described in this chapter. In the code below we show an example usage of this workaround.

<!-- testMethod Pass -->
```java
int x;

//@ final resource state(int val) = Perm(x, Write) ** x == val;

//@ requires Perm(x, write) ** x == n;
//@ ensures state(n);
void foo(int n) {
    //@ fold state(n);
}
```

Second, if a class has many predicates, or the first workaround does not seem to work, the whole class can be marked as `final`. This ensures the inheritance-related logic in VerCors is not applied to the class at all.

Both workarounds do not change the semantics of Java code that does not use inheritance.

Finally, if neither of the workarounds work, please file an issue.

## Interaction between loop conditions and predicates

Consider the following example:

<!-- testMethod Fail -->
```java
//@ resource wrapX(int val) = Perm(x, write) ** x == val;
int x;

//@ requires wrapX(5);
void m() {
  //@ ghost int i = 5;

  //@ loop_invariant wrapX(i);
  //@ loop_invariant \unfolding wrapX(i) \in 5 <= x && x <= 10;
  while (x < 10) {
    //@ unfold wrapX(i);
    x++;
    //@ ghost i++;
    //@ fold wrapX(i);
  } 
}
```

This will give an error on the `while` condition, stating that there is no permission for `x`. This is to be expected, since permission for `x` is contained in the predicate `wrapX(i)`. Since we did not give instructions to `unfold` it, the loop condition cannot access `x`. Intuitively, the following extra syntax should work:

<!-- testMethod Error -->
```java
//@ resource wrapX(int val) = Perm(x, write) ** x == val;
int x;

//@ requires wrapX(5);
void m() {
  //@ ghost int i = 5;

  //@ loop_invariant wrapX(i);
  //@ loop_invariant \unfolding wrapX(i) \in 5 <= x && x <= 10;
  while (/*@ \unfolding wrapX(i) \in @*/ x < 10) {
    //@ unfold wrapX(i);
    x++;
    //@ ghost i++;
    //@ fold wrapX(i);
  } 
}
```

However, this syntax is currently *not* supported by VerCors. Instead, it is recommended to use an inline predicate if possible (see the [Inline Predicates](#inline-predicates) section for more info). Applying this workaround results in the following program:

<!-- testMethod Pass -->
```java
//@ inline resource wrapX(int val) = Perm(x, write) ** x == val;
int x;

//@ requires wrapX(5);
void m() {
  //@ ghost int i = 5;

  //@ loop_invariant wrapX(i);
  //@ loop_invariant 5 <= x && x <= 10;
  while (x < 10) {
    x++;
    //@ ghost i++;
  } 
}
```

Alternatively, the condition can be lifted into its own boolean variable as in the example below. However, this 1) leads to verbose code, and 2) requires modification of non-ghost code.

<!-- testMethod Pass -->
```java
//@ resource wrapX(int val) = Perm(x, write) ** x == val;
int x;

//@ requires wrapX(5);
void m() {
  // Put the loop condition in a separate variable. This requires unfolding the predicate temporarily.
  //@ unfold wrapX(5);
  boolean p = 5 <= x && x < 10;
  //@ fold wrapX(5);

  //@ ghost int i = 5;

  //@ loop_invariant wrapX(i);
  //@ loop_invariant \unfolding wrapX(i) \in 5 <= x && x <= 10;
  // Require that loop maintains that p equals the previous loop condition
  //@ loop_invariant p == \unfolding wrapX(i) \in (5 <= x && x < 10);
  while (p) {
    //@ unfold wrapX(i);
    x++;
    //@ ghost i++;

    // Before the while loop ends, check the loop condition manually
    // And put the result in p again.
    p = 5 <= x && x < 10;
    //@ fold wrapX(i);
  }

  //@ assert wrapX(10);
}

```
