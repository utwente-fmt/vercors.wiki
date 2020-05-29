TODO @??
Make the separation between annotations/pvl/java/c clear and what is supported for java and c


In this part of the tutorial, we will take a look at how specifications are expressed in VerCors.
While this tutorial provides more detailed explanations of the various constructs, a concise list can be found at [PVL Syntax].
The specification language is similar to [JML](http://www.eecs.ucf.edu/~leavens/JML/index.shtml).

In VerCors, specifications consist largely of statements, each of which has to end with a semicolon.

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
Given that the syntax is otherwise identical, we will mostly use the commented version in the rest of the tutorial, to make the separation between specifications and target code more obvious.


# Expressions
In principle, the specifications extend the language of the program you analyse (such as Java, C or PVL).
So if you analyse a Java program, you can use expressions like `a&&b` or `x==y+1` in the specifications just like in Java.
However, specifications must be free of side-effects (on the program state), otherwise the compiler ignoring the specifications would compute something different than the analysis tool that takes the specifications into account.
As a result, for example method calls are not allowed.
Note that later on, we will discuss so-called ghost code, such as defining additional variables purely for the sake of specification.
Depending on the circumstances, side-effects on the state of ghost variables are allowed.
But for the beginning, let's only consider specifications without side-effects.

VerCors extends the expressions of the target language by a few more features that you can use in specifications.
One of them is the implication operator `==>`, which works like you would expect from a logical implication.
A common usage is `requires x!=null ==> <some statement about fields of x>`.
Note that the implication binds less than equality or conjunction, so `a==>b&&c` is equivalent to `a==>(b&&c)`. 
You need to use parentheses explicitly if the operators shall associate differently.

Two other new operators are `**` and `-*` from separation logic.
`**` is the separating conjunct, while `-*` is the separating implication (or "magic wand").
For more on this, see the Chapter on Permissions and separation logic.

The target language is also extended to include new data types.
In particular, these include the axiomatic data types `seq<T>`, `set<T>` and `bag<T>`, which describe sequences, sets and multi-sets, respectively.
For more information on them and their supported operations (such as getting the size, and indexing elements), see the respective chapter.
Another important new type are fractions, `frac`. 
VerCors uses concurrent separation logic (CSL) to manage the ownership and permissions to access heap locations.
A permission is a value from the interval [0,1], with 0 meaning no permission, and 1 meaning full write access.
A permission in between those values means only read access.
To express these permission values, the type `frac` is used.
To give a value to a variable of type `frac`, the new operator of _fractional division_ can be used:
While `2/3` indicates the classical integer division, which in this example gives `0`, using the backslash instead gives a fraction: `2\3`.
For more on this topic, including some additional keywords for short-hand notations, see the Chapter on permissions.

## Quantifiers
Note that most target languages, such as Java and C, support array types, such as `int[]`.
Sometimes, you might want to reason about all elements of the array, or need permission to access all those elements.
How do you do that, especially if the size of the array is not known beforehand (e.g. user input)?
To do that, VerCors supports using quantifiers in the specifications: `(\forall varDecls; range; expr)`.
The syntax is similar to the header of a for loop:
`varDecls` declares one or more variables, e.g. `int i`.
`range` is a boolean expression describing a boundary condition, restricting the declared variable(s) to the applicable cases, e.g. defining the range of the integer `0<=i && i<arr.length`.
`expr` is the boolean expression you are interested in, such as a statement you want to assert.
Such a quantified expression typically relates to an array, or an axiomatic data type like a `seq`.
However, it is not restricted to such cases.
Here is an example:
```java
//@ requires (\forall int i ; 0<=i && i<arr.length ; arr[i]>0);
void foo(int[] arr) {...}
```
Note that in practice, you would also have to specify permissions to access the values in the array.
More on that in the next chapter.

A brief glimpse behind the curtain to the inner workings of VerCors:
In the method body, VerCors might encounter a statement like `x = arr[1]`, and it now needs to apply the generic knowledge of the quantifier to the concrete case `arr[1]`. 
This is done by _instantiating_ the quantifier, which basically replaces the quantified variable(s), in this case `i`, with concrete values.
But this is only done when necessary, so when the concrete case `arr[1]` is actually encountered.
If the instantiation would already happen eagerly when the `\forall` is encountered, that might generate a lot of unnecessary overhead, instantiating the expression for values that are never actually needed.
In fact, depending on the type of the quantified variable and the range expression, there might be infinitely many possible instantiations.
Recognising that the quantifier must be instantiated was fairly easy in this case, but for more complex expression it can become rather difficult.
In those cases, VerCors might use heuristics, and even randomisation.
This can lead to VerCors verifying a program successfully, and when you call it again with the exact same program, the analysis takes forever.
So if you experience such behaviour, quantified expressions are a likely cause.

Even worse than `\forall` is the `\exists` quantifier: `(\exists varDecl; range; expr)`, where `varDecl` declares a variable, e.g. `int i`, `range` is a boolean boundary condition like before, and `expr` is the expression of interest.
For instance, we could use a similar example as above, but requiring that _at least one_ array element is positive:
```java
//@ requires (\exits int i ; 0<=i && i<arr.length ; arr[i]>0);
void foo(int[] arr) {...}
```
Because `\exists` quantifiers are even more likely to cause issues than `\forall`, they should be used with care!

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

VerCors also supports a `refute` statement, which is the opposite of `assert`.
Internally, `refute expr;` is transformed into `assert !(expr);`, i.e. asserting the negation.
Note that a failing `assert expr;` is not equivalent to a successful `refute expr;`.
For example, if we know nothing about the value of a variable `a`, then both `assert a>0;` and `refute a>0;` will fail, as `a` _could_ be greater than zero, but it also could be less.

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


# Loop Invariants
So far, we have looked at rather straight-forward programs that progress linearly from the top to the bottom.
For them, it was rather easy to specify "if this holds at the top, then that holds at the bottom".
But what if we use loops?
Now we cannot know at the end of the program whether we did the loop once, 100 times or skipped it completely.
How can we make assertions about such a program?
The answer are _loop invariants_.
A loop invariant is a statement that has to evaluate to `true` right before the loop is entered and at the end of each loop iteration.
Thereby, we can be sure that after the loop, the loop invariant holds, no matter how often it was executed.
In VerCors, loop invariants are specified right above the loop header using the keyword `loop_invariant`:
```java
//@ requires a>0 && b>0;
//@ ensures \result == a*b;
public int mult(int a, int b) {
  int res = 0;
  //@ loop_invariant res == i*a;
  //@ loop_invariant i <= b;
  for (int i=0; i<b; i++) {
    res += a;
  }
  return res;
}
```
Let us examine why this program verifies.
The first loop invariant holds before we start the loop, because we initialise both `i` and `res` to zero, and `0 == 0*a` is true.
Then in each iteration, we increase `i` by one and `res` by `a`, so if `res == i*a` held before the iteration, then it will also hold afterwards.
Note the clear similarity between analysing a method body, where we assume the pre-condition, analyse the body and try to assert the post-condition, and analysing a loop body, where we assume the invariant, analyse the body, and try to assert the invariant again.
Looking at the second invariant, we see that it holds before the loop execution because `i` is initialised to zero and `b` is required to be greater than zero.
To understand why the invariant holds after each iteration, we also have to consider the loop condition, `i<b`.
This condition has to be true at the beginning of the iteration, otherwise the loop would have stopped iterating.
Since `i` and `b` are integers and `i<b` at the beginning of the iteration, an increment of `i` by one during the iteration will ensure that at the end of the iteration, `i<=b` still holds.
Note that if `i` or `b` were floating point numbers, `i` might have gone from `b-0.5` to `b+0.5`, and we would not have been able to assert the loop invariant.
Likewise, any increment by more than one could step over b.
Only the combination of all these factors lets us assert the invariant at the end of the loop iteration.
When the loop stops iterating, we know three things: Each of the two loop invariants holds, and the loop condition does no longer hold (otherwise we would still be iterating).
Note that the combination of the second loop invariant and the negated loop condition, `i<=b && !(i<b)`, ensures that `i==b`. 
Combining that with the first invariant ensures the post-condition of the method.

Remember that VerCors checks for partial correctness, so there is no check whether the loop actually stops iterating at some point. 
It just asserts that _if_ the loop stops, then the post-condition holds.

Note that, because loop bodies are analysed similarly to method bodies, you need to treat heap variables the same:
If you want to use them in the loop body, you have to explicitly allow accessing them by including permissions in the loop invariant.
And if a loop invariant does not mention the value of a heap variable, VerCors has to assume that it can have any arbitrary value after executing the loop.
Note that this does not apply to stack variables, so the primitive boolean variables in our example do not require permissions, and we could `assert a==\old(a);` after the loop despite not asserting anything about the value of `a` in the loop invariant.
Because it is a common issue that you need to specify the same permissions in the method's pre-condition, post-condition and loop invariants, there is a short-hand notation `context_everywhere`.
It extends the semantics of `context`, so `context_everywhere expr;` will add `expr` to the pre- and post-condition (i.e. `requires expr; ensures expr;`) and as an invariant to _all_ loops inside the method's body.
So if you have multiple loops inside your method's body, be careful what you put inside `context_everywhere`: 
You might give a loop permission for a heap variable without realising it, and then wonder why you cannot assert anything about the variable's value after that loop, despite the loop and its explicitly given invariants not touching it.
Since `context_everywhere` also adds the expression to the pre- and post-condition, it can only occur in a method contract (just like `requires`, `ensures` and `context`).