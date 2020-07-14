**Welcome** to the VerCors tutorial!
In this tutorial, we will look at what VerCors is, what it can do, and how _you_ can use it.

VerCors is a toolset for software verification.
It can be used to reason about programs written in Java, C, OpenCL and PVL, which is a _Prototypal Verification Language_ that is often used to demonstrate and test the capabilities of VerCors.

In this tutorial, we will first take a brief look at what software verification is, and where VerCors fits in.
Then, we will discuss the syntax of [PVL](https://github.com/utwente-fmt/vercors/wiki/Prototypal-Verification-Language) and [VerCors](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Syntax).
Once we have a basic idea of how things work, we look at several more advanced concepts, either of VerCors (e.g. [resources](https://github.com/utwente-fmt/vercors/wiki/Resources-and-Predicates)) or of the input languages (e.g. [inheritance](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Inheritance)).
You can find an overview of the chapters on the right.

# Software Verification
Nowadays, we as a society rely heavily on software, and software errors can have a major impact, even causing deaths.
Thus, software developers strive to reduce the number of software errors as much as possible.
_Software verification_ is the task of reasoning about the behaviour of the software, in order to ensure that it behaves correctly.
The most basic case could be considered to be the compiler, which checks that the program e.g. does not misspell a name. 
Only if the compiler does not find any errors, then the program can be executed.
However, many errors that are more intricate can slip past the compiler.
To catch these, there are two possibilities: _Static analysis_ and _dynamic analysis_. 
Dynamic analysis runs the program and watches its behaviour.
One example is testing, where you provide the software with a concrete input, let it compute an output and check that it is the expected one. 
While this can show errors, it cannot guarantee the absence of errors: Maybe it only works for this specific input, and even that only when the sun is shining.
_Static analysis_ looks at the source code itself, and can thus reason in more general terms.
The compiler is part of this category, and so is VerCors.

Different tools provide different levels of analysis.
As an example, let's take a division by zero, which is not allowed in mathematics and would cause the software to misbehave. 
In the most simple case, we could search for expressions like `1/0`, which we recognise as bad immediately. 
But what about `1/x`?
Maybe `x` is zero, maybe not. 
Some tools will check the program to find all possible values that `x` can take.
But this is often difficult to decide, and the tools often approximate (e.g. instead of saying "1, 2 or 4", they say "the interval [1,4]", thereby also including the value 3).
This can lead to false results, e.g. complaining about programs that are actually correct.
Other tools require the user (meaning the software developer) to specify which values `x` can take.
This requires much more effort by the user, who has to _annotate_ the code, i.e. provide additional information inside the program that is not needed to run the program, but only for analysing it.
As a reward for the additional effort, the user can get more accurate results.
VerCors follows this approach, requiring the user to provide specifications as annotations.
[Chapter 3](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Syntax) of this tutorial describes the syntax for these annotations.

Two important categories of annotations are _assumptions_ and _assertions_.
The tools then try to prove: If before executing a piece of code, the assumptions hold, then afterwards the assertions hold.
As an example, consider the following code:
<!-- testMethod -->
```java
int foo(int arg) {
  return 10/arg;
}
```
If we _assume_ that the method is only invoked with arguments `arg>0`, then we can _assert_ that no division by zero occurs, and even that the result is between 0 and 10. 
These specifications are the _pre-condition_ and _post-condition_ of the method, respectively.
When analysing the method's body, the pre-condition is assumed, and the tool tries to assert the post-condition.
When the method is used, i.e. another part of the code invokes for instance `foo(42)`, then the tool tries to assert the pre-condition before the method invocation (i.e. check that it is allowed to call the method like this), and then assumes the post-condition.
This makes the analysis modular.
Note that if the pre-condition is unsatisfiable (e.g. two contradictory conditions, or a simple `false`), then verifying the method will succeed with any post-condition, because the implication "if pre-condition then post-condition" is trivially true. 
Thus, users must be careful in their choice of assumptions.


# VerCors
As mentioned above, VerCors is a static verification tool that relies on annotations in the code specifying its behaviour.
It particularly targets parallel and concurrent programs, as they are more difficult to understand intuitively and thus are more error-prone than sequential programs.
One typical example is two parts of the program accessing the same memory location at the same time.
This can lead to the unintuitive fact that, right after one thread wrote a value to a variable, that variable might already have an entirely different value due to the other thread jumping in between and changing it.
To avoid one thread invalidating the properties and invariants maintained and observed by all the other threads, VerCors uses _Concurrent Separation Logic (CSL)_ as its logical foundation. 
CSL is a program logic that has a very strong notion of _ownership_ in the form of _(fractional) permissions_: 
A thread can only read from, or write to, shared memory if it owns enough permission to do so. 
So just because a variable is on the heap, shared and technically accessible by everyone, that does not mean that just anyone can go ahead and use it; they need to coordinate with the others by getting permission first.
The specification language of VerCors has constructs to deal with ownership and permissions. 
An advantage of concurrent separation logic is that, due to the explicit handling of ownership, we get properties like data-race freedom and memory safety for free; these properties are consequences of the soundness argument of the logic. 
You will notice that the handling of permissions makes up a significant part of the verification effort, and _"Insufficient Permissions"_ is a frequent complaint by VerCors in the beginning.
So while VerCors can be used to analyse sequential programs, it always requires this overhead of managing permissions.
Therefore, if you only wish to verify sequential algorithms, it may be worthwhile to look at alternative tools such as OpenJML and KeY, which do not use CSL as their logical foundation.
For more info on CSL, ownership and permissions, see [Chapter 4](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Permissions).

While VerCors currently supports Java, C (incl. OpenMP), OpenCL and PVL, it is designed to be modular, in the sense that extensions to other input languages (like, for example, C#) with parallel and concurrent language constructs can be added without much difficulty.
For that, the aim for VerCors is to allow reasoning over many different general concurrency structures, like statically-scoped concurrency (e.g. GPU kernels), dynamically-scoped concurrency (e.g. fork/join parallelism), and automated parallelism (e.g. programs that are automatically parallelised using OpenMP).

Note that VerCors checks for _partial correctness_, meaning that if the program terminates, then it satisfies its post-conditions. 
No proof is attempted to check whether the program actually terminates.

It is worth noting that VerCors is not the only tool that can perform static verification on annotated programs; there are actually many tools that can do a very similar job. 
Examples of such tools are: Dafny, OpenJML, KeY, VeriFast, and VCC. 
However, VerCors distinguishes itself by focussing on _different parallel and concurrent language constructs_ (e.g. Dafny, OpenJML, and KeY only allow verifying sequential programs) of _high-level programming languages_ (e.g. VCC only allows to verify C programs). 
Moreover, VerCors is not designed to be language-dependent, but instead focusses on verification techniques for _general_ concurrency patterns.


## Underneath the Hood
In case that you are interested in the architecture within VerCors, here is a brief introduction:
VerCors parses your input file(s), which contain the program in the target language (e.g. Java) as well as the specifications, into an _abstract syntax tree (AST)_.
It then traverses the AST multiple times to perform various checks (e.g. type check) and transformations.
It then passes the modified AST on to the [Viper backend](https://www.pm.inf.ethz.ch/research/viper.html) (some of the transformations are for example needed to turn your program into something Viper understands).
Viper then performs the actual analysis, using the SMT solver _Z3_.
The results from Z3 / Viper are then related back to your original input file(s) and presented to you in a more human-understandable way.