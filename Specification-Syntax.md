_This section describes the syntax of the specification language, which is independent of the target language. Thus, unless otherwise stated, all features are supported for all input languages._

In this part of the tutorial, we will take a look at how specifications are expressed in VerCors.
While this tutorial provides more detailed explanations of the various constructs, a concise list can be found in the [PVL Syntax Reference](https://github.com/utwente-fmt/vercors/wiki/PVL-Syntax-Reference) in the annex.
The specification language is similar to [JML](https://www.cs.ucf.edu/~leavens/JML/index.shtml).

Depending on the input language, specification are embedded into the target code in two different ways:
In most languages, such as Java and C, the specifications are provided in special comments.
These special comments are either line comments starting with `//@`, or block comments wrapped in `/*@` and `@*/`.
Since these are simply a kind of comment, regular compilers ignore them and can still compile the program.
However, the `@` signals VerCors to interpret them as annotations.
Note that this style of comment comes from JML, so VerCors is not the only tool using them.
However, the exact interpretation of the comments may vary between tools, so a valid specification in VerCors may not be recognised by another tool and vice versa.

As an example, a method pre-condition (see following section) can look like this:
<!-- testMethod -->
```java
//@ requires x>0;
public int increment(int x) { /* ... */ }

/*@
requires x>0;
requires y>0;
@*/
public int add(int x, int y) { /* ... */ }
```

> [!Tip] Always remember to place the `@`!
> It can be aggravating to spend significant time debugging, just to realise that parts of the specification were put in regular comments and ignored by the tool.

For PVL, the specifications are inserted directly into the code, _without_ the special comments around them:
<!-- test -->
```pvl
requires x>0;
int increment(int x) { /* ... */ }

requires x>0;
requires y>0;
int add(int x, int y) { /* ... */ }
```

Given that the syntax is otherwise identical, we will use the commented version in the rest of the tutorial, to make the separation between specifications and target code more obvious.
The examples in this section are in Java, but you can find the respective examples in other languages on the [website](https://vercors.ewi.utwente.nl/try_online/examples?ExampleSearch%5Bid%5D=&ExampleSearch%5Btitle%5D=&ExampleSearch%5Bfeature%5D=&ExampleSearch%5Bsource%5D=1&ExampleSearch%5Blanguagename%5D=) (as well as a Java file of all the examples below).

Most annotation constructs have to end with a semicolon.

In principle, we can distinguish two kinds of annotations:
Specifications in the form of [_method contracts_](https://github.com/utwente-fmt/vercors/wiki/Specification-Syntax-Method-Contracts) that specify the observable behaviour of the respective method; and [_auxiliary annotations_](https://github.com/utwente-fmt/vercors/wiki/Specification-Syntax-Auxiliary-Annotations-&-Ghost-Code) that guide the prover towards its goal and are for example used inside a method's body, or to define helper functions.
We will first look at the former, then at the latter, and conclude with a description of the kind of [expressions]((https://github.com/utwente-fmt/vercors/wiki/Specification-Syntax-Expressions-&-Quantifiers-in-Annotations)) that VerCors supports (e.g. boolean connectives, and forall or exists quantifiers) inside of annotations.

For the earlier parts, it suffices to know that expressions in VerCors specifications are an extension of whatever expressions the target language supports.
