# Inhale and exhale

The statements `inhale` and `exhale` are low-level proof primitives in VerCors.
They operate directly on the current proof state rather than expressing ordinary program behaviour.

`inhale expr;` adds the permissions described by `expr` to the current proof state and assumes any boolean facts contained in `expr`.
`exhale expr;` checks that the permissions and boolean facts described by `expr` are currently available, and then removes the specified permissions from the current proof state.

> [!WARNING]
> `inhale` can introduce permissions or facts without proving where they came from. Used carelessly, it can make a verification result unsound.
<!-- markdownlint-disable-next-line MD028 -->
> [!IMPORTANT]
> `exhale` does two things at once: it proves the requested facts at the current program point, and it consumes the corresponding resources afterwards.

In everyday verification tasks, it is usually better to prefer structured specification constructs such as `requires`, `ensures`, `assert`, `fold`, and `unfold`.
Those constructs make the flow of permissions and facts easier to read and harder to misuse.

> [!TIP]
> Reach for `inhale` and `exhale` only when you need precise manual control over the proof state, for example in advanced encodings or when modelling derived proof steps explicitly.
