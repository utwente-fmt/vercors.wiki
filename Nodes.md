This page describes the structure of the AST ("abstract syntax tree") of COL ("common object language"). 

# Definition
Let's start by looking at the anatomy of a node:

<img src="https://user-images.githubusercontent.com/901022/194063866-71fd2621-1608-488f-80f6-473fd8ae0a1a.svg" width="100%" alt="final case class FloorDiv[G](left: Expr[G], right: Expr[G])(val blame: Blame[DivByZero])(implicit val o: Origin) extends Expr[G] with FloorDivImpl[G]">

* `final`: It's not encouraged to further specialize the behaviour of a node, so we mark concrete nodes final.
* `case class`: We maintain the invariant that equal nodes are semantically equivalent. For most nodes, this means that they should define equality structurally, which is implicit for case classes.
* `FloorDiv`: Node names should be short but descriptive. Too long: `FlooringDivision`, too short: `FDiv`, okay: `FlooringDiv`.
* `[G]`: A type parameter without concrete meaning: it should be propagated into all subnodes.
* `(left: Expr[G], right: Expr[G])`: the properties and subnodes of the node. For case classes it is not necessary to specify `val` in the first parameter list.
* `(val blame: Blame[DivByZero])`: nodes that are responsible for an error can optionally have an extra parameter list with one `blame` parameter.
* `(implicit val o: Origin)`: origins loosely describe the reason a node is in the tree. One simple reason is that it existed in the supplied files.
* `extends Expr[G]`: denotes the node family the node belongs to, in this case the expressions.
* `with FloorDivImpl[G]`: to keep the file shorter, the implementation of nodes is moved into a trait in a different file.

# Hierarchy
All nodes are defined in one file, `Node.scala`. This is because we want `Node` to be a sealed type: this means the compiler knows the type is closed, and `match` expressions can be checked for completeness.

`Node` is at the top of the node hierarchy. Its direct descendants are:
* `NodeFamily`: A marker trait. Its immediate descendants constitute the "node families".
* `Declaration`: The declarations are all nodes that can be referred to. Its immediate descendants constitute the "declaration kinds".

Node families and declaration kinds act very similarly in rewriters. Rewriting a node family always requires that you return a node from the same node family. For example, an expression node is always rewritten to an expression node, a statement node always to a statement node, and so on. Similarly, declarations are always collected at the granularity of a declaration kind. A program collects global declarations (but not class declarations), a class collects class declarations (but not variables), etc.

From the other side, there is also a restriction on the types you may mention in nodes. If a node contains further node, the type used may only be one of the node families or declaration kinds. E.g. we cannot have a `case class Addition[G](inner: Plus[G])...`, since `Plus` is part of the node family `Expr`, and it may be rewritten to a different kind of `Expr`.

# Adding a node
**TL;DR**: Copy a similar node in `Node.scala`, edit `CoercingRewriter`, implement `CoercionUtils.getCoercion` and `Types.leastCommonSuperType` for types, edit `ColDefs` for new declaration kinds, edit `Printer`.