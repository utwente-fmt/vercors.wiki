TODO @??
Make the separation between annotations/pvl/java/c clear and what is supported for java and c


In this part of the tutorial, we will take a look at how specifications are expressed in VerCors.
While this tutorial provides more detailed explanations of the various constructs, a concise list can be found at [PVL Syntax].
The specification language is similar to [JML](http://www.eecs.ucf.edu/~leavens/JML/index.shtml).

Depending on the input language, specification are integrated in two different ways:
In most languages, such as Java and C, the specifications are provided in special comments.
These special comments are either line comments starting with `//@`, or block comments wrapped in `/*@` and `@*/`.
```java
int x = 2;
//@ assert x == 2;
int y = x + 3;
/*@
assert y == 5;
@*/
```
Since these are simply a type of comments, regular compilers ignore them and can still compile the program.
However, VerCors can interpret them.
Note that this style of comment matches the JML definition, so VerCors is not the only tool using them.
However, the exact interpretation of the comments may vary between tools, so a valid specification in VerCors may not be recognised by another tool and vice versa.

**Tip** Always remember to place the `@`! It can be aggravating to spend significant time debugging, just to realise that parts of the specification were put in regular comments and ignored by the tool.

For PVL, the specifications are inserted directly into the code, _without_ the special comments around them:
```java
int x = 2;
assert x == 2;
int y = x + 3;
assert y == 5;
```
Given that the syntax is otherwise identical, we will mostly use the commented version in the rest of the tutorial.

In VerCors, specifications consist largely of statements, each of which ends with a semicolon.
However, specifications must be free of side-effects (on the program state), otherwise the compiler ignoring the specifications would compute something different from the analysis tool that takes the specifications into account.
As a result, for example method calls are not allowed.
Note that later on, we will discuss so-called ghost code, such as defining additional variables purely for the sake of specification.
Depending on the circumstances, side-effects on the state of ghost variables are allowed.
But for the beginning, let's only consider specifications without side-effects.


# Assumptions and Assertions
Two of the most important specification elements are _assumptions_ and _assertions_.
These are expressions that can evaluate to either `true` or `false`, depending on the program state.
As explained in the introductory chapter, VerCors tries to verify that, if the assumptions hold before executing a piece of code, then the assertions hold afterwards.
While other, more complex specification constructs might have a similar meaning to assumptions or assertions in certain contexts, you can explicitly provide them using the `assume` keyword and the `assert` keyword, respectively:
```java
int x = 2;
//@ assume x == 1;
int y = x + 3;
//@ assert y == 4;
```
This example verifies successfully, because under the provided assumption of Line 2, the assertion in Line 4 is indeed true.
Note that the assumption of Line 2 is actually contradicting the "real" state at this point.
This can easily lead to "wrong" verification results, such as VerCors asserting the statement in the example despite it not actually being true.
This is not an error in VerCors, it is how the concept of pre- and post-conditions works.
One particularly noteworthy case is when the assumption cannot actually be true, such as two contradictory conditions (e.g. `x>0 && x<0`) or simply `false`.
From such an unsatisfiable state, anything can be derived, and any assertion verifies successfully.
Therefore, users have to be careful in what they specify in assumptions, and explicit `assume` statements should be avoided.
However, they can be helpful e.g. for debugging.
`assert` statements can also help debugging.
Additionally, they can actually help in the verification process:
Asserting intermediate results of a complex computation can help proving valid results that would otherwise be difficult to prove.

## Pre- and Post-Conditions
The concept of _pre-conditions_ and _post-conditions_ of methods is closely related to assumptions and assertions.
Pre-conditions specify in what state the program is expected to be whenever the method is called, and post-conditions describe the state in which the method leaves the program when it is done.
This leads to a modular approach to verification:
To verify the body of a method, we can do localised reasoning and check that, assuming that the method's pre-conditions are true, then behaves correctly and generates the expected output, and the post-condition can be asserted.
We do not need to concern ourselves with all the different program locations where the method is called, and check all the different states the program can be in.
In VerCors, pre-conditions are statements using the `requires` keyword, and post-conditions use `ensures`.
They are placed above the method header, and these keywords can only be used in combination with a method header:
```java
/*@ 
 requires x == 2;
 ensures y == 5;
@*/
public void foo(int x) {
  y = x + 3;
}
```
In this example, `y` is a global variable.
Note that in reality, permissions would be required to access global variables (see following Chapter).
We omitted these here for simplicity.

The example above verifies successfully.
Changing the post-condition to `y==6` would cause VerCors to raise an error, due to the post-condition not being a consequence of pre-condition and method body.

Whenever the method is called, VerCors checks that the program state right before the method invocation satisfies the pre-condition, and raises an error if that is not the case.
Then, it assumes that the specifications of the post-condition hold after the invocation, without considering what the method body actually does:
```java
void bar() {
  int a = 2;
  foo(a);
  a = y + 5;
  //@ assert a == 10;
}
```
This example verifies successfully, because when the method `foo` is called, the value of the parameter `a` fulfils the pre-condition of being 2; and the post-condition implies that in Line 5, `a` indeed has the value 10.
If we changed the initial assignment to `a=1`, then the pre-condition of `foo` would not be satisfied, and `bar` would fail to verify, while `foo` itself would still pass the checks successfully.

This leads to a modular approach to verification, where each method body can be verified independently, only relying on the pre- and post-conditions of the methods it uses, but not caring what they do internally.
The pre- and post-condition of a method together form its _contract_.
The method's behaviour is bound to be as specified in the contract, but no commitment is made regarding things not mentioned in the contract.
For example, if a method `foo` has permission to access a global variable `z` and the contract does not mention the value of `z`, then the method is allowed to do whatever it likes to that variable.
Consequently, any method `bar` calling `foo` must take into account that `z` could have any arbitrary value after the call to `foo` returns.
Therefore, the author of `foo` should specify what happens to all the variables it has access to, even if it remains unchanged, in order to allow the developer of `bar` to make reasonable statements about their own method.
While you might now fear that you have to specify huge contracts about all the things your method does _not_ do, rest assured: 
In practice, the permissions that a method has restrict heavily what it can do, and it is simply impossible for `foo` to do anything to most of your precious variables, because it does not have access to them.
But let this be a lesson to not be too generous with your permissions, and only give a method access to the variables it actually needs.

If something remains unchanged and you want to add it to both pre- and post-condition, you can use the short-hand notation `context expr;`. 
This is an abbreviation for `requires expr; ensures expr;`:
```java
//@ context y == 5;
int incr(int x) {
  int res = x + 2*y;
  //@ assert res == x + 10;
  return res;
}
```
This is particularly useful when dealing with permissions, as a method will often require access to a variable, and then return this permission back to the call site.

Two other interesting constructs that are often used in method contracts are `\result` and `\old`.
When dealing with a non-void method like the example above, `\result` can be used in the post-condition to refer to the return value of the method.
So we could move the assert statement in the example into the method contract as a post condition `ensures \result == x+10;`.
The `\old` construct can be used to refer to the value of an expression before executing the method.
This can be especially useful in post-conditions, when you want to relate the value after the method's execution to the one before, e.g. `ensures y == \old(y);`.
However, it can also be used at any point in the body of the method to refer back to the value that the expression had at the beginning of the method.
Note that you can also place more complicated expressions within the `\old` than just a simple variable, for example an in-place algorithm to remove an element from a list might say `ensures list.length == \old(list.length - 1)`.
But one important restriction is that the expression has to be free of side effects, even on the ghost state.
Obviously, `\result` cannot occur inside `\old`, as the return value is not known at the beginning of the method.
So we can adapt the previous example:
```java
//@ ensures y == \old(y);
//@ ensures \result == x + 2*y;
int incr(int x) {
  return = x + 2*y;
}
```
Comparing the post-condition on Line 2 with the method body, you might start to wonder whether you will now have to write everything twice, once "for real" and once for the specification.
And indeed, there can be considerable overlap, sometimes to a frustrating extent.
This could lead to the problem of doing the same mistakes twice:
A program verifies in VerCors, thus you can be sure that it adheres to its specifications, but still it does not do what you want because the specifications contain the same error as the code.
However, in many cases the specifications will be simpler than the executable code, avoiding the duplication of code and errors.
Nevertheless, it can sometimes be useful to have one person write the specifications (e.g. the developer who wants to use the method), and another person writing the implementation.