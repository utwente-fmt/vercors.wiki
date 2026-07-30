# Causes of Non-Verification and Countermeasures

This page gives a practical overview of why verification can fail, and what to do about it.

Detailed pages:

- [Frames & Extract](https://github.com/utwente-fmt/vercors/wiki/Frames-&-Extract)
- [Opaque Functions](https://github.com/utwente-fmt/vercors/wiki/Opaque-Functions)
- [Unique Types](https://github.com/utwente-fmt/vercors/wiki/Unique-Types)

## 1. Incorrect or incomplete annotations

A common cause is simply that the specification is wrong, too weak, or too strong.
Typical cases are:

- preconditions that are missing facts needed by the implementation
- postconditions that are stronger than what the code guarantees
- missing loop invariants
- missing intermediate proof steps (assertions or lemmas)

Even when the final goal is true, the prover often needs intermediate facts to connect the dots.

## 2. Missing intermediate annotations: assertions, invariants, and verification lemmas

For non-trivial proofs, you often need to split reasoning into smaller reusable proof steps.
A verification lemma is a ghost/proof method whose main purpose is to establish a logical property used by other code.

A concrete example from this repository is the reachability proof in (`reachability.pvl`)[https://github.com/utwente-fmt/vercors/blob/dev/examples/concepts/algo/reachability.pvl]:

<!-- standaloneSnip lemmaReachability
//:: verdict PassOnLatest
inline pure boolean ValidGraph(int N, seq<set<int>> transitions) =
  N >= 0 &&
  |transitions| == N &&
  (\forall int v, int w; 0 <= v && v < N && {:w in transitions[v]:}; w in transitions[v] ==> 0 <= w && w < N)
  ;

  requires ValidGraph(N, transitions);
  decreases;
pure boolean isAPath(int N, seq<set<int>> transitions, seq<int> path)
{
  return |path| > 0 &&
    (\forall int i; 0 <= i && i < |path| ==> 0 <= {:path[i]:} && path[i] < N) &&
    (\forall int i; 0 <= i && i < |path| - 1 ==> {:path[i + 1]:} in transitions[{:path[i]:}]);
}

  requires ValidGraph(N, transitions);
  requires 0 <= start && start < N;
  requires 0 <= end && end < N;
  decreases;
pure boolean pathExists(int N, seq<set<int>> transitions, int start, int end)
{
  return (start == end) ||
  (start != end &&
    (\exists seq<int> path; {:isAPath(N, transitions, path):} && path[0] == start && path[|path| - 1] == end));
}
-->

<!-- codeSnip lemmaReachability -->
```pvl
// If pathExists(start, v) and u is a direct successor of v, then pathExists(start, u).
  requires ValidGraph(N, transitions);
  requires 0 <= start && start < N;
  requires 0 <= v && v < N;
  requires 0 <= u && u < N;
  requires pathExists(N, transitions, start, v);
  requires u in transitions[v];
  ensures pathExists(N, transitions, start, u);
  decreases;
void ExtendPath(int N, seq<set<int>> transitions, int start, int v, int u)
{
  if(start == u) {
  } else if(start == v) {
    seq<int> path = [v, u];
    assert isAPath(N, transitions, path);
  } else {
    seq<int> path :| isAPath(N, transitions, path) && path[0] == start && path[|path| - 1] == v;
    seq<int> newPath = path + [u];
    assert newPath[|path|] == u;
    assert newPath[|newPath| - 1] == u;
    assert isAPath(N, transitions, newPath);
  }
}
```

This lemma is then used by another lemma (`ExtendPathPrefix`) to lift the argument to all successors, and eventually by the algorithm proof.

Without these intermediate lemma steps, it is often impossible to actually prove the intended properties.

## 3. Proof brittleness

Even correct proofs can be brittle. Small edits such as reordering assertions, changing helper definitions, or adding unrelated facts can change solver behaviour.

Why this happens:

- SMT solving uses heuristics (especially for quantifiers and triggers)
- proof search is sensitive to the set and shape of available facts
- larger proof contexts can cause solver path explosion

In practice, you may observe that:

- a proof suddenly fails after a small unrelated change
- an error appears at different lines over time
- verification intermittently fails under tighter time/resource settings

Resources:

## Reducing proof brittleness by reducing scope size

Even with correct annotations, the SMT solver may struggle when many quantified permissions, branches, loops, and heap facts are active at once.

The main countermeasure is to reduce proof scope with the following measures.

### Reduce quantified permissions cost

Many quantified permission can cause a significant overhead on verification performance. Typically in PVL you want to use `sequences` as much as possible instead of arrays when data is read-only. Only for the written to data use arrays.

For C and GPU verification, there are the `unique` and `const` type qualifiers for pointer types, which help VerCors to use a more efficient encoding.

#### `unique`

`unique` helps separate aliasing classes of pointers. Internally, this can reduce interference between pointer-based obligations (fewer interactions in encoded heap reasoning), which can speed up verification.

#### `const`

`const` marks data as immutable from the relevant perspective. This can reduce the need for write-related and quantified permission reasoning in many proofs.

### Frames & Extract

`frame` and `extract` help isolate reasoning to a smaller local context.
This often improves robustness and performance.

- `frame` limits visible information to what is explicitly framed
- `extract` turns a statement/loop/GPU body into a separately verified fragment with an explicit local contract

### Opaque pure functions and reveal

Another way to reduce solver load is to hide function bodies from the current proof scope.

- Mark pure functions as `opaque`
- Then callers only reason from the function contract/spec
- If you need the body at a specific point, use `reveal`

This technique is useful when inlining bodies introduces too many details or quantifier interactions.

## Practical workflow

When verification fails, try this order:

1. Check annotation correctness first (pre/post/invariants).
2. Add intermediate assertions and, if needed, a verification lemma.
3. In PVL code, consider using sequences over arrays if data is read-only.
4. In C and GPU code, consider `unique` and `const` to reduce aliasing and quantified-permission pressure.
5. Reduce scope with `frame` / `extract`.
6. Hide expensive pure-function bodies with `opaque`, and `reveal` only where needed.
