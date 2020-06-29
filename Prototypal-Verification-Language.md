_Maybe this page should be merged with https://github.com/utwente-fmt/vercors/wiki/PVL-Syntax_ ?

This page discusses the language features of PVL, the Prototypal Verification Language of VerCors. In particular, it elaborates on design choices and gives implementation details.

#### Syntax highlighting

VerCors provides syntax highlighting support for PVL in [TextMate 2](https://macromates.com/download) (MacOS X) and [Sublime Text](https://www.sublimetext.com) (Linux and Windows) as a TextMate Bundle. The bundle is located at `./util/VercorsPVL.tmbundle`. On MacOS X for TextMate 2 you can simply double click the `.tmbundle` file to install it. Sublime Text requires you to copy the bundle content to some directory:

1. In Sublime Text, click on the `Preferences > Browse Packages…` menu.
2. Create a new directory and name it `VercorsPVL`.
3. Move the contents of `VercorsPVL.tmbundle` (that is, the `./Syntaxes` directory) into the directory you just created.
4. Restart Sublime Text.

[Visual Studio Code](https://code.visualstudio.com) (VS Code) also has support for TextMate bundles to do syntax highlighting (VS Code runs on Windows, Linux and OSX). Click [here](https://code.visualstudio.com/docs/extensions/themes-snippets-colorizers) for instructions on how to install this (I have not tested this however).

## Language features

#### Prefix and postfix operators
PVL has support for the postfix incremental and decremental operators, which are `x++` and `x--`. However, these two constructs are implemented as statements rather than expressions; they are simply syntactic sugar for `x = x + 1` and `x := x - 1`, respectively. Currently, VerCors does not support expressions with side-effects, and an expression `x++` (actually, `x = x + 1` is also considered an expression in Java) would have the side-effect of updating `x`. For this reason, the prefix versions, `++x` and `--x`, are also not implemented (and implementing them as statements gives the same reduction as with `x++` and `x--`).

Implementing support for expressions with side-effects is mostly an engineering effort, not so much a theoretical problem. One could simply transform Java programs that use expressions with side-effects to equivalent programs without such expressions (as a pre-processing step in VerCors). The ABC library (directed by Stephen Siegel, see https://vsl.cis.udel.edu/trac/civl/wiki/ABC) provides such a transformation mechanism that we can probably directly use. The code of ABC can be obtained by running `svn checkout svn://vsl.cis.udel.edu/abc`.

#### Goto and labels

PVL has support for `goto` and `labels`. The semantics are standard: when the `goto l` statement is encountered, control flow is immediately transferred to the location indicated by the label `l`. For example, the following program verifies:

<!-- snip-begin
class C {

void m() {
-->
``` pvl
int x = 3;
goto l;
x = 4;
label l;
assert x == 3;
```
<!-- snip-end
}

}
-->

As PVL does not have a construct like `finally` in Java, there are no exceptions for the semantics of `goto` in PVL. However, while using `goto` to exit a `while` loop is supported, the result can be counterintuitive. This is because the loop invariant is not checked when the while loop is exited with `goto`. For example, the following program verifies:

<!-- snip-begin
class D {
  int m() {
-->
``` pvl
    int r = 10;

    loop_invariant r == 10;
    while (true) {
      r = 20;
      goto lbl2;
    }
    assert r == 10;
    label lbl2;
    assert r == 20;
```
<!-- snip-end
  }
}
-->

The reason for this is that it allows PVL to model more programs. If `goto`s that exit a `while` loop would check the loop invariant, it would be hard to model programs where this is not the case. If it is desired that the loop invariant is checked at `goto` as well, this can be modeled by adding asserts at the exit labels of the `while` loop.
