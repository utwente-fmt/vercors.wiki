This page discusses the language features of PVL, the Prototypal Verification Language of VerCors. The language is similar to Java, so it has classes, methods, etc. It doesn't have modifiers like public and private. This language is used for research too, so some special constructs like the [par-block](https://github.com/utwente-fmt/vercors/wiki/Tutorial-Parallel-Blocks) have been added to it. This section elaborates on the basic language features of PVL. The more advanced features are described in later sections.


## Basic types and expressions

## Classes, fields, methods

## Control flow: return, if, while, for




#### Prefix and postfix operators
PVL has support for the postfix incremental and decremental operators, which are `x++` and `x--`. However, these two constructs are implemented as statements rather than expressions; they are simply syntactic sugar for `x = x + 1` and `x := x - 1`, respectively. Currently, VerCors does not support expressions with side-effects, and an expression `x++` (actually, `x = x + 1` is also considered an expression in Java) would have the side-effect of updating `x`. For this reason, the prefix versions, `++x` and `--x`, are also not implemented (and implementing them as statements gives the same reduction as with `x++` and `x--`).

Implementing support for expressions with side-effects is mostly an engineering effort, not so much a theoretical problem. One could simply transform Java programs that use expressions with side-effects to equivalent programs without such expressions (as a pre-processing step in VerCors). The ABC library (directed by Stephen Siegel, see https://vsl.cis.udel.edu/trac/civl/wiki/ABC) provides such a transformation mechanism that we can probably directly use. The code of ABC can be obtained by running `svn checkout svn://vsl.cis.udel.edu/abc`.

