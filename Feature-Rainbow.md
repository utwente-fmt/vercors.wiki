If you are reading this you are probably frustrated with the feature system, so first allow me to explain *why* we have a feature system :)

## Why have a feature system?
VerCors is a transformation pipeline, consisting of a large number of passes. Currently, many passes make assumptions about the structure of the AST (justly or unjustly). Often this means that passes assume a particular pass has run before it. 

In the absence of a way to make these assumptions explicit, bugs that violate them may survive for dozens of passes before crashing VerCors. Especially for developers that are not well-versed in all of the passes (i.e. everyone), it can then be very hard to diagnose the cause of a bug: the true cause may be a bug in pass #5, violating an implicit assumption in pass #17, crashing VerCors in pass #25!

We have thus chosen to make assumptions about the AST explicit, by way of binary predicates about the AST: features. This introduces a burden on developers writing new passes, because it takes some work to integrate a new pass with the feature system. In particular, usually a feature is needed to convince VerCors that a pass actually does something. Furthermore, the developer must think about the assumptions that their own pass makes, and specify which feature are allowed and introduced. We believe the tradeoff is worth it.

## How does it work?
* **FeatureRainbow** is a collection of binary predicates about the AST. An example is the presence of sections labeled with `spec_ignore`: these sections should be wholly ignored by VerCors, and are removed by the `FilterSpecIgnore` pass. `FeatureRainbow` thus scans the AST for the presence of the `ASTNode` for `spec_ignore`, and returns (along with a lot of other binary predicates) whether it's there.
* **Passes** is the master collection of all rewrite passes that VerCors can do. A pass specifies which features it *permits*, *removes* and *introduces*:
    * **permits** lists all the features that the pass can stomach. For example, many passes cannot deal with `spec_ignore`, since it requires special consideration to ignore those sections. `Feature.DEFAULT_PERMIT` is a list of features that are not especially counter-intuitive or unexpected, and most new passes should permit at least those features.
    * **removes** indicates the effect of a pass. A pass that removes no feature may as well not be executed at all. The final goal of VerCors is to reach its backend, for example `applySilicon`. All VerCors then cares about is to remove enough features such that the remaining features are a subset of `applySilicon.permits`.
    * **introduces** lists the features that are (re)introduced by a pass. Ideally no pass should introduce any feature, and everything is implemented in the smallest set of the AST possible. In practice, it is nice to be able to compose features: maybe a feature would like to use polymorphism to implement something. 
* **Main.silverPassOrder** is the default sequence of passes. `Main` statically verifies that the order is correct: passes do not introduce features that are not permitted by later passes (or: they are removed in time). `Main` also performs the crucial ability enabled by the feature system: run-time checks between every pass. After every rewrite pass, the set of features it has is computed. Given that we have the features before a pass and after a pass, `Main` checks that:
    * `after ∩ pass.removes = ∅`
    * `(after \ before) ⊆ pass.introduces`

## TL;DR
* Make a feature for whatever your new pass simplifies away
* Give it an entry in `Passes`, and try if it works with `permits=Feature.DEFAULT_PERMIT, removes=Seq(your_feature_here), introduces=Feature.DEFAULT_INTRODUCE`. Also consider using Feature.NO_POLY_INTRODUCE or Feature.EXPR_ONLY_INTRODUCE.
* Place your pass in the chain in `Main.silverPassOrder`. Give VerCors the flag `--debug vct.main.Main`, it will explain to you what went wrong with the features if it does not work. Note that most paths through Choices will not work: the errors are okay, **iff it goes on to execute the passes**. If not, there's something wrong!
* Enable `--strict-internal`! This actually does the run-time checking, it is not enabled by default.
* Apply any of these changes until stuff works:
    * Move your pass around in `Main.silverPassOrder`. It helps to be near a pass that is approximately DEFAULT_PERMIT and DEFAULT_INTRODUCE
    * Increase the number of features that you permit (make sure you can deal with them)
    * Decrease the number of features that you introduce (make sure you don't introduce that feature)