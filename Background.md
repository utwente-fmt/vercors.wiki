In this section, we explain some of the terms related to VerCors, for example _static analysis_.
If you are already an experienced user of software verification tools, feel free to skip it.
If you are new to the topic, we recommend reading this section to better understand the other sections.

## Software Verification

Nowadays, we as a society rely heavily on software, and software errors can have a major impact, even causing deaths.
Thus, software developers strive to reduce the number of software errors as much as possible.
_Software verification_ is the task of reasoning about the behaviour of the software, in order to ensure that it behaves correctly.
The most basic case could be considered to be the compiler, which checks that the program e.g. does not misspell a name.
Only if the compiler does not find any errors, then the program can be executed.
However, many errors that are more intricate can slip past the compiler.
To catch these, there are two possibilities: _static analysis_ and _dynamic analysis_.
Dynamic analysis runs the program and watches its behaviour.
One example is testing, where you provide the software with a concrete input, let it compute an output and check that it is the expected one.
While this can show errors, it cannot guarantee the absence of errors: maybe it only works for this specific input, and even that only in non-leap years.
_Static analysis_ looks at the source code itself, and can thus reason in more general terms.
The compiler is part of this category, and so is VerCors.

Different tools provide different levels of analysis.
As an example, let's take a division by zero, which is not allowed in mathematics and would cause the software to misbehave.
In the most simple case, we could search for expressions like `1/0`, which we recognise as bad immediately.
But what about `1/x`?
Maybe `x` is zero, maybe not.
Some tools will check the program to find all possible values that `x` can take.
But this is often difficult to decide, and the tools often approximate (e.g. instead of saying "-1, 1 or 2", they say "the interval [-1,2]", thereby also including the value 0 even though it cannot occur in reality).
This can lead to false results, e.g. complaining about programs that are actually correct.
Other tools require the user (meaning the software developer) to specify which values `x` can take.
This requires much more effort by the user, who has to _annotate_ the code, i.e. provide additional information inside the program that is not needed to run the program, but only for analysing it.
As a reward for the additional effort, the user can get more accurate results.
VerCors follows this approach, requiring the user to provide specifications as annotations.
The section [Specification Syntax](https://github.com/utwente-fmt/vercors/wiki/Specification-Syntax) of this tutorial describes the syntax for these annotations.

Annotations can have different purposes, and two are particularly relevant:
_Assertions_ or _proof obligations_ are properties the user wants to be proven, for instance that a function computes the correct value.
_Assumptions_ provide the tool with additional knowledge to help its proof; the tool takes them as given facts and does _not_ prove them.
A common example is method preconditions, where the user specifies the context in which the method is called.
That way, when analysing the method itself, the tool can reason more accurately e.g. about the values of input parameters.
However, that means that the analysis result is only applicable if the respective assumptions are met.
So users (particularly new users) should pay attention what facts were actually proven, and what was assumed, and be aware under which conditions the analysis result holds.

> [!WARNING]
> Assumptions are not proved by the tool. If an assumption is too strong, contradictory, or simply wrong, the proof result may still look successful while no real program behaviour has been established.

As an example, consider the following code:

<!-- test Fail -->
```C
int foo(int arg) {
  return 10/arg;
}
```

If we _assume_ that the method is only invoked with arguments `arg > 0`, then we can _assert_ (or _prove_) that no division by zero occurs, and even that the result is between 0 and 10.

> [!Warning] If the assumption is unsatisfiable (e.g. two contradictory conditions, or a simple `false`), then we can derive any boolean statement, because the implication "if assumption then statement" is trivially true.

For instance, the following has two contradictory preconditions (`arg>1` and  `arg==1`), meaning we can derive that the result of `foo` is always `20`.

<!-- test Fail -->
```pvl
 requires arg>1 && arg==1;
 ensures \result == 20;
int foo(int arg) {
  return 10/arg;
}
```

Thus, users must be careful in their choice of assumptions.

> [!Note] Luckily VerCors will warn you that these preconditions are contradictory. VerCors will often be able to deduce this, but not always, for instance when the preconditions heavily use [quantifiers](https://github.com/utwente-fmt/vercors/wiki/Specification-Syntax-Expressions-&-Quantifiers-in-Annotations#quantifiers) or [non-linear arithmetic](https://github.com/utwente-fmt/vercors/wiki/Proof-Brittleness-and-Countermeasures#cause-non-linear-arithmetic).

## Separation Logic

VerCors particularly targets parallel and concurrent programs, as they are more difficult to understand intuitively and thus are more error-prone than sequential programs.
One typical example is two parts of the program accessing the same memory location at the same time.
This can lead to the unintuitive fact that, right after one thread wrote a value to a variable, that variable might already have an entirely different value due to the other thread jumping in between and changing it.
To avoid one thread invalidating the properties and invariants maintained and observed by the other threads, VerCors uses _Permission-Based Separation Logic (PBSL)_ as its logical foundation.
PBSL is a program logic that has a strong notion of _ownership_ in the form of _(fractional) permissions_:
A thread can only read from, or write to, shared memory if it owns enough permission to do so.
So just because a variable is on the heap, shared and technically accessible by everyone, that does not mean that just anyone can go ahead and use it; they need to coordinate with the others by getting permission first.
The specification language of VerCors has constructs to deal with ownership and permissions (see the section ["Permissions"](https://github.com/utwente-fmt/vercors/wiki/Permissions)).
<!-- proselint-ignore -->
An advantage of this approach is that, due to the explicit handling of ownership, we get properties like data-race freedom and memory safety for free; these properties are consequences of the soundness argument of the logic.
You will notice that the handling of permissions makes up a significant part of the verification effort, and _Insufficient Permissions_ is a frequent complaint by VerCors in the beginning.
And while VerCors can be used to analyse sequential programs, it always requires this overhead of managing permissions.
Therefore, if you only wish to verify sequential algorithms, it may be worthwhile to look at alternative tools such as [OpenJML](http://www.openjml.org/) and [KeY](https://www.key-project.org/), which do not use PBSL as their logical foundation.
