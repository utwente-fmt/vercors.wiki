_This section describes the syntax of the specification language, which is independent of the target language. Thus, unless otherwise stated, all features are supported for all languages._

In this part of the tutorial, we will take a look at how specifications are expressed in VerCors.
While this tutorial provides more detailed explanations of the various constructs, a concise list can be found in the [PVL Syntax Reference](https://github.com/utwente-fmt/vercors/wiki/PVL-Syntax) in the annex.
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
Since these are simply a type of comment, regular compilers ignore them and can still compile the program.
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
Given that the syntax is otherwise identical, we will use the commented version in the rest of the tutorial, to make the separation between specifications and target code more obvious.
The examples in this chapter are in Java, but you can find the respective examples in other languages on the [website](https://vercors.ewi.utwente.nl/try_online/examples?ExampleSearch%5Bid%5D=&ExampleSearch%5Btitle%5D=&ExampleSearch%5Bfeature%5D=&ExampleSearch%5Bsource%5D=1&ExampleSearch%5Blanguagename%5D=) (as well as a Java file of all the examples below).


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
You need to explicitly use parentheses if the operators shall associate differently.

Two other new operators are `**` and `-*` from separation logic.
`**` is the separating conjunct, while `-*` is the separating implication (or "magic wand").
For more on this, see the Chapters on [Permissions](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Permissions) and [Magic Wands](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Magic-Wands).

The target language is also extended to include new data types.
A simple case is the boolean type `bool`, which can be useful in specifications if the target language has no boolean type (e.g. old C).
If the target language does support boolean (e.g. Java), this is not needed (but can be used nonetheless).
More interestingly, the new types include the generic axiomatic data types `seq<T>`, `set<T>` and `bag<T>` (with `T` being a type), which describe sequences, sets and multi-sets, respectively.
For more information on them and their supported operations (such as getting the size, and indexing elements), see the [respective chapter](https://github.com/utwente-fmt/vercors/wiki/Axiomatic-Data-Types).
Another new container type is `option<T>`.
It can either take the predefined value `None`, or it is `Some(val)` with `val` being an expression of type `T`.
For example, you might use
```java
/*@
ghost option<int> x = (arr==null ? None : Some(arr.length);
@*/
```
(You can for now ignore the `ghost` keyword, it will be discussed later in this chapter).

An important new type are fractions, `frac`. 
VerCors uses concurrent separation logic (CSL) to manage the ownership and permissions to access heap locations.
A permission is a value from the interval [0,1], with 0 meaning no permission, and 1 meaning full write access.
A permission in between those values means only read access.
To express these permission values, the type `frac` is used.
To give a value to a variable of type `frac`, the new operator of _fractional division_ can be used:
While `2/3` indicates the classical integer division, which in this example gives `0`, using the backslash instead gives a fraction: `2\3`.
For more on this topic, including some additional keywords for short-hand notations, see the chapter on [permissions](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Permissions).

Sometimes, you might create complicated expressions and want to use helper variables to simplify them.
However, certain constructs only allow for expressions, and not for statements such as variable declarations.
To alleviate that, there is the `\let` construct, which defines a variable just for a single expression: 
`( \let type name = expr1 ; expr2 )`, where `type` is the type of the helper variable, `name` its name, `expr1` defines its value, and `expr2` the complicated expression that you can now simplify by using the helper variable.
Example:
```java
//@ assert (\let int abs_x = (x<0 ? -x : x); y==(z==null ? abs_x : 5*abs_x));
```

## Quantifiers
Note that most target languages, such as Java and C, support array types, such as `int[]`.
Sometimes, you might want to reason about all elements of the array, or need permission to access all those elements.
How do you do that, especially if the size of the array is not known beforehand (e.g. user input)?
To do that, VerCors supports using _quantifiers_ in the specifications: `(\forall varDecl; cond; expr)`.
The syntax is similar to the header of a for loop:
`varDecl` declares a variable, e.g. `int i`.
`cond` is a boolean expression describing a boundary condition, restricting the declared variable to the applicable cases, e.g. defining the range of the integer `0<=i && i<arr.length`.
`expr` is the boolean expression you are interested in, such as a statement you want to assert.
Note that the parentheses are mandatory.
Such a quantified expression typically relates to an array, or an axiomatic data type like a `seq`.
However, it is not restricted to such cases.
Here is an example:
```java
//@ requires (\forall int i ; 0<=i && i<arr.length ; arr[i]>0);
void foo(int[] arr) {...}
```
Note that in practice, you would also have to specify permissions to access the values in the array.
More on that in the [next chapter](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Permissions).

**Tip** If you want to quantify over more than one variable (e.g. saying `arr1[i] != arr2[j]` for all `i` and `j`), use nesting: `(\forall int i; 0<=i && i<arr1.length; (\forall int j; 0<=j && j<arr2.length; arr1[i]!=arr2[j]))`.

If your boundary condition is an interval (like in the examples above), you can use the shorter notation `(\forall type name = e1 .. e2 ; expr)`, where `type` is a type that supports comparison with `<` (e.g. integer, fraction), `name` is the name of the quantified variable, `e1` and `e2` are expressions defining the interval bounds (lower bound inclusive, upper bound exclusive) and `expr` is the expression you are interested in: `(\forall int i = 0 .. arr.length ; arr[i]>0)`.
Note that, depending on the circumstances, spaces are necessary around the `..`.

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

Even worse than `\forall` is the `\exists` quantifier: `(\exists varDecl; cond; expr)`, where `varDecl` declares a variable, e.g. `int i`, `cond` is a boolean boundary condition like before, and `expr` is the expression of interest.
For instance, we could use a similar example as above, but requiring that _at least one_ array element is positive:
```java
//@ requires (\exists int i ; 0<=i && i<arr.length ; arr[i]>0);
void foo(int[] arr) {...}
```
Because `\exists` quantifiers are even more likely to cause issues than `\forall`, they should be used with care!

Another construct, which is somewhat related to quantifiers, is `\sum`, that allows you to add up all elements of a certain kind: `(\sum type name ; cond ; valExpr )`, with `type name` declaring an iteration variable similar to the quantified variable, `cond` being a boolean expression restricting the iteration (e.g. a range), and `valExpr` being the expression defining the summand.
Example:
```java
assert x == (\sum int i; 0<i && i<arr.length; arr[i]*arr[i]);
```
This is particularly useful regarding arrays (but not limited to that), and there are several related constructs specifically for arrays (see Chapter [Arrays](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Arrays-and-Pointers)).
**Note: Support for `\sum` is questionable.**


# Assumptions and Assertions
Two of the most important specification elements are _assumptions_ and _assertions_.
These are expressions that can evaluate to either `true` or `false`, depending on the program state.
As explained in the [introductory chapter](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Introduction), VerCors tries to verify that, if the assumptions hold before executing a piece of code, then the assertions hold afterwards.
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
To verify the body of a method, we can do localised reasoning and check: 
Assuming that the method's pre-conditions are true, does the method then behave correctly and generate the expected output, i.e. can the post-condition be asserted?
We do not need to concern ourselves with all the different program locations where the method is called, and check all the different states the program can be in.
For example we do not need to check all call sites to see what values a method parameter might have, we just assume that its value satisfies the pre-condition and focus our analysis on the method itself.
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
Note that in reality, permissions would be required to access global variables (see [following chapter](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Permissions)).
We omitted these here for simplicity.

The example above verifies successfully.
Changing the post-condition to `y==6` would cause VerCors to raise an error, due to the post-condition not being a consequence of combining the pre-condition and the method body.

Whenever the method is called, VerCors checks that the program state right before the method invocation satisfies the pre-condition, and raises an error if that is not the case.
Then, it assumes that the specifications of the post-condition hold after the invocation, without considering what the method body actually does internally:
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
Therefore, the author of `foo` should specify what happens to all the variables it has access to, even if they remain unchanged, in order to allow the developer of `bar` to make reasonable statements about their own method.
While you might now fear that you have to specify huge contracts about all the things your method does _not_ do, rest assured: 
In practice, the permissions, which a method has, restrict heavily what it can do, and it is simply impossible for `foo` to do anything bad to most of your precious variables, because it does not have access to them.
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

Pre- and post-conditions are processed in-order, so swapping the order of two pre-conditions could result in a failed verification (e.g. you need to specify the permissions first, before you can use the respective heap variable in a pre-condition).

Two other interesting constructs that are often used in method contracts are `\result` and `\old`.
When dealing with a non-void method like the example above, `\result` can be used in the post-condition to refer to the return value of the method.
So we could move the assert statement in the example into the method contract as a post condition `ensures \result == x+10;`.
The `\old` construct can be used to refer to the value of an expression before executing the method.
This can be especially useful in post-conditions, when you want to relate the value after the method's execution to the one before, e.g. `ensures y == \old(y);`.
However, it can also be used at any point in the body of the method to refer back to the value that the expression had at the beginning of the method.
Note that you can also place more complicated expressions within `\old` than just a simple variable, for example an in-place algorithm to remove an element from a list might say `ensures list.length == \old(list.length - 1)`.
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
    res = res + a;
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
Note that this does not apply to stack variables, so the primitive integer variables in our example do not require permissions.

Because it is a common issue that you need to specify the same permissions in the method's pre-condition, post-condition and loop invariants, there is a short-hand notation `context_everywhere`.
It extends the semantics of `context`, so `context_everywhere expr;` will add `expr` to the pre- and post-condition (i.e. `requires expr; ensures expr;`) and as an invariant to _all_ loops inside the method's body.
So if you have multiple loops inside your method's body, be careful what you put inside `context_everywhere`: 
You might give a loop permission for a heap variable without realising it, and then wonder why you cannot assert anything about the variable's value after that loop, despite the loop and its explicitly given invariants not touching it.
Since `context_everywhere` also adds the expression to the pre- and post-condition, it can only occur in a method contract (just like `requires`, `ensures` and `context`).


# Ghost Code
Sometimes, it is useful to write actual code just for the sake of specifications, for example to declare a helper variable.
Such code is called _ghost code_.
It is written in the framework of specifications, so for most languages, that is within the `/*@` comments.
As a direct consequence of that, the regular compiler is not aware of it, and the "real" code cannot reference e.g. ghost variables.
Since the specification language extends the target language, any expression that is possible in the target language is also possible in ghost code, for example method definitions, variable declarations, loops, etc.
Additionally, the ghost code can use the extensions that the specification language adds to the target language, so you can for instance declare a variable of type `seq<T>`, which is defined explicitly for specifications (see above).
Like any specification, ghost code must not affect the state of the "real" program.
For that reason, it is not possible to change the values of "regular" variables or call "regular" methods, as the latter may have side effects on the program state.
However, it is possible to read from "regular" variables (e.g. create a ghost variable with the same value), if you have permission to access that variable.
Also, it is allowed to affect the _ghost state_, i.e. the state of the ghost variables (e.g. change their value).
So while calling a "regular" method is forbidden due to potential side effects on the program state, calling a ghost method is allowed, even if it has side effects on ghost variables.
Therefore, it is important that you keep in your mind a clear separation between ghost state and "real" program state.

This is all rather abstract, so let's look at an example:
```java
/*@
  requires arr != null ** Perm(arr[*], read);
@*/
public void whatever(int x, int y, int[] arr) {
  x = 2;
  //@ ghost int min = (x<y ? x : y);
  //@ assert (\forall int i; 0<=i && i<arr.length; min<=arr[i] && arr[i] < 2*min);
  if (arr.length > 0) {
    x = 4;
  }
  /*@ ghost 
  if (min < x) {
    assert (\forall int i; 0<=i && i<arr.length; min<=arr[i] && arr[i] < 2*min);
  }
  @*/
}

```
As you can see, we introduce a ghost variable `min`, which captures minimum of the values of `x` and `y` at a specific point in the computation (after assigning 2 to `x`).
We already know the `\old` keyword to reference the state at the beginning of a method, but referencing the state in the middle of the execution is more difficult.
Thus, a helper variable is an easy solution.
Using this helper, the quantified assertion becomes much easier to formulate and to understand.
After the first `if`, we use a ghost `if` to check our previous assertion again, but only in certain cases.
Note that we have changed the value of `x` inside the first `if`, but `min` was not changed and thus is still based on the earlier value of `x` (just like a regular variable would be).
Instead of the ghost `if`, we could have also used an implication `assert boolExpr ==> expr;`, but that would not showcase the use of ghost code ;)

## Ghost Methods and Functions
You can use ghost code not only within regular methods: 
As mentioned above, ghost code supports everything the target language supports, so you can declare entire ghost methods.
Here is an example of a ghost method:
```java
/*@
requires x > 0;
ghost static int cond_add(bool cond, int x, int y) {
  if (cond) {
    return x+y;
  } else {
    return x;
  }
}
@*/

//@ requires val1 > 0 && val2>0 && z==val1+val2;
void some_method(int val1, int val2, int z) {
  //@ ghost int z2 = cond_add(val2>0, val1, val2);
  //@ assert z == z2;
}
```
The conditional addition `cond_add` is defined as a ghost method.
Otherwise, it looks like any normal method, including having a method contract (in this case, just a single precondition).
Note that the precondition is not wrapped in the special comment `//@`, like the precondition of `some_method` is.
This is due to the fact that the entire ghost method already is inside a special comment `/*@`, so no additional comment is needed.
We then use this ghost method in the body of `some_method`. 
If `cond_add` were a regular method, this would not be allowed, due to the potential of side effects (even though this particular method does not have any side effects).
Note that `some_method` has as part of its pre-condition `val>0`. 
Without this, calling `cond_add` would result in a failed verification, as its pre-condition might not be fulfilled at the time of the call.

_Pure functions_ are, in a way, a special kind of ghost methods.
They have the form `modifiers pure return_type name(args) = expr;`, where `modifiers` is a potentially empty set of modifiers like `public` or `static`, the `return_type` and `name` are exactly what they say, `args` is a potentially empty list of arguments, and `expr` is a single expression defining the return value of the function.
So it looks like any method, except the additional keyword `pure` and the fact that the body is a single expression following an `=`, rather than a block of statements.
The important distinction to normal methods, apart from the fact that they have just one expression, is that pure functions _must be without side-effects_, even on the ghost state.
Thus, the body `expr` cannot contain for instance calls to methods or variable assignments.
Another consequence is that, while regular methods must return permissions explicitly in the post-condition, pure functions automatically return all their permissions, and the post-condition must _not_ include permissions (see next chapter on [Permissions](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Permissions)).
Since the example ghost method above actually does not have side-effects, we can turn it into a pure function using a ternary expression:
```java
/*@
requires x > 0;
static pure int cond_add(bool cond, int x, int y) 
  = cond ? x+y : x;
@*/
```
Note that the `ghost` keyword is not used.
It is only required when using a statement or declaration from the target language (e.g. `if`, method definitions, etc), _not_ for specification-internal constructs like defining a pure function.
However, calling the pure function as a stand-alone statement (e.g. invoking a lemma) is seen as a method call from the target language, and therefore needs the `ghost` keyword: `//@ ghost myLemma();`.

Remember that in VerCors, only the contract of a method is used to reason about the behaviour of a method call, the actual behaviour of the method body is not taken into account at this point.
For functions, this restriction is not as strict: 
For simple functions like the one above, VerCors actually uses the "real" behaviour of the function to analyse the behaviour of a call to that function.
Thus, the behaviour does not need to be specified explicitly in a post-condition, like it does for other methods.
However, this only works for simple functions, and for example a recursive function may still need a post-condition specifying its behaviour.

### Abstract Methods and Functions
Ghost functions and methods do not require a body.
Sometimes, you are only interested in the assertions that a function or method gives in its post-condition, and do not care about the actual implementation.
In such a case, you can omit the body, turning the method or function _abstract_.
Given that method calls are usually reasoned about only based on the contract and not on the body, the call site does not see a difference between an abstract method and a "real" method.
However, this removes the assurance that it is actually possible to derive the post-condition from the pre-condition by some computation.
Consider a post-condition of `false`.
The call site will simply assume that the method establishes its post-condition, and treat it as a known fact.
Normally, verifying the method body will check that the post-condition is actually fulfilled; but for an abstract method, this check is missing.
Since `false` implies everything, this can easily lead to unsoundness.
Therefore, from the perspective of correctness, it is always better to have a body proving that the post-condition can actually be established based on the pre-condition.

However, making a method abstract relieves VerCors from the effort to check that the method body actually adheres to the contract.
Therefore, if you modified parts of your code and want to re-run the analysis, this can be an interesting option to speed up the repeated analysis:
You first check the part of your program that you will not touch with the respective bodies in place. 
Once that verifies and you are certain that the post-conditions are realistic, you can make the methods abstract while you focus on the rest of your program.
Thereby, VerCors does not have to re-analyse those methods every time you change other parts of your code.

Syntactically, an abstract method or function has a semicolon in place of its body (similar to method declarations e.g. in C header files):
```java
//@ requires a>0 && b>0;
//@ ensures \result == a*b;
public int mult(int a, int b);
// commented out body for the sake of speeding up the analysis:
//{
//  int res = 0;
//  //@ loop_invariant res == i*a;
//  //@ loop_invariant i <= b;
//  for (int i=0; i<b; i++) {
//    res += a;
//  }
//  return res;
//}

/*@
requires a>0 && b>0;
ensures \result == a+b;
public pure int add(int a, int b);
@*/
```
Note that VerCors can also work with abstract methods that are not ghost methods (like `mult` in the example above), but your compiler may complain about missing method definitions.


### Inline Functions
Programmers, who are familiar with for example C, know about the existence and the power of `#define`:
You can write an expression that occurs frequently in your code as a define and then use it as if it were a function.
However, the pre-processor of the compiler replaces every call to that function with the respective expression, so no real function call occurs, reducing e.g. performance overhead.
A similar concept in VerCors are _inline functions_:
Before verifying the program, VerCors also replaces every call to an inline function with the function's body as if you had written out the body in place of the function call.
Therefore, during the analysis, the "real" behaviour of the function is taken into account, rather than just the specification of the function's contract.
However, inline functions are only possible if the body of the function is simple enough; for example a recursive function cannot be used in that way, otherwise there would be an infinite loop of replacing a function call with the body, which again contains a call.
Inline functions are declared using the `inline` keyword.
```java
//@ pure inline int min(int x, int y) = (x<y ? x : y);
```
Note that the `inline` keyword is also used for inlining resources (see chapter on [resources](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Resources-and-Predicates)), where boolean conditions that often occur together (e.g. permissions for all the fields of an object of a certain type) are grouped together and are treated similarly to inline functions.

## Ghost Parameters and Results
So far, we have seen ghost code extending the body of an existing method, and being an entire method.
You can also extend the header of an existing method, by adding additional parameters and return values to a method.
This is done by using the `given` and `yields` keywords in the method contract, respectively.
To assign and retrieve the values when calling the method, use `with` and `then`, respectively:
```java
/*@
given int x;
given int y;
yields int modified_x;
requires x > 0;
ensures modified_x > 0;
@*/
int some_method(boolean real_arg) {
  int res = 0;
  ...
  //@ ghost modified_x = x + 1;
  ...
  return res;
}

void other_method() {
  //@ ghost int some_ghost;
  int some_result = some_method(true) /*@ with {y=3; x=2;} then {some_ghost=modified_x;} @*/;
}
```
There are several points of interest in this example:
Note that the pre- and post-condition of `some_method` can reference the ghost parameter and result just like normal parameters. 
However, as stated before, the method contract is processed in the order it is given, so the `given int x;` must appear before the `requires` that mentions `x`.
If the ghost parameters and results are not just primitive integers, but heap objects, then permissions are needed to access them, just like with normal parameters and results (see [following chapter](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Permissions)).
There is no explicit `return` statement for the ghost result; instead, the ghost result is whatever value the variable has when the method returns.
Therefore, make sure when your method returns that you always have a defined value assigned to your ghost result variable!
In `other_method`, the `with` keyword is followed by a block of statements that assign values to the ghost parameters. 
The parameters are named, so the assignment can be in any order, and need not adhere to the order in which the ghost parameters are defined. 
Make sure to assign a value to each ghost parameter!
Otherwise, the method will be missing a parameter, just as if you called a method `void foo(int x)` as `foo();`.
Similarly, the `then` keyword is followed by a block of statements that can use the ghost result, in particular storing their value in local variables.
The respective local variable, `who_cares`, must be a ghost variable, otherwise you would affect the state of the "real" program.
Both the `with` and the `then` are placed in a specification comment between the method call and the respective semicolon.