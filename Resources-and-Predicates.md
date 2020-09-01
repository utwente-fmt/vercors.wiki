TODO @Bob 

* Why predicates
  * Permissions are useful for indicating access rights and modifications to data
  * But this leaks implementation details
  * Consider the following example
    * It is clear that the counter class modifies some internal state to the client
    * But when the counter changes implementation, client code will have to be modified as well
  * It is desirable that permissions are managed in such a way that client code does not 

