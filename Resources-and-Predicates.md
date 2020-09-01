TODO @Bob 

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
* Advanced usage
  * Recursive predicates
  * Scaling
  * Inline predicates
  * Inheritance
* Reserved/internal predicates
  * ```lock_invariant```
    * See atomics/locks
  * Threads
    * held, idle, running
    * See PVL-Syntax

