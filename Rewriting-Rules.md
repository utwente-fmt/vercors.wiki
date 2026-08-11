VerCors allows you to define your own term rewriting rules via `pvl` files.
This section shows you how.

The current simplification rules VerCors uses are present at the [res/universal/res/simplify](https://github.com/utwente-fmt/vercors/tree/dev/res/universal/res/simplify) directory.

However, with the options `paths-simplify DIR` or `paths-simplify-after-relations DIR` you can specify a directory `DIR` which contain PVL files which will simplify expressions. The first option will do the simplification pass before quantifiers are simplified in an internal VerCors pass, the second option after these are simplified.

## Structure of simplification files

Each simplification rule should be put as an axiom in the PVL file.
See for example the following rule which simplifies an expression which adds a zero.

```pvl
axiom add_zero { (∀rational i; i + 0 == i) }
```

It is quantified over any `rational` number i (a fractional number). Since integers can be coerced to rationals, this rule will also work for integers. Thus any expression integer or rational expression `i` towards which is `0` is added is simplified towards `i`. In general, the left hand side is replaced by the right hand side, if the left hand side can be matched.

Note that the simplification rules do not take into account commutativity and associativity.
So we would need the following extra rule to cover commutativity.

```pvl
axiom zero_add { (∀rational i; 0 + i == i) }
```

And the following two rules are needed to cover cancelling an addition with a subtraction, since we do not have associativity.

```pvl
axiom add_sub_cancel_1 { (∀rational i, rational j; (j + i) - j == i) }
axiom add_sub_cancel_2 { (∀rational i, rational j; j + (i - j) == i) }
```

> [!Caution] Axioms are not check for validity. So if they are in fact incorrect, you can introduce unsoundness, thus wrong verification results.

You can not add conditions for a rewrite rule, however with using the `then` keyword you can still simplify division results as follows.

```pvl
axiom zero_div { (∀rational i; 0 \ i == (0 then 1 \ i;)) }
```

Since the verifier will throw a division by zero error if `i` can be zero.
