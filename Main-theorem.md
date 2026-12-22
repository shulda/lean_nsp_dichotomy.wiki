# Main theorem

**Mathematical statement.** Fix finitely many sorts, each with a nonempty countable carrier, and a finite colour set for every ordered pair of sorts. Suppose the colour structure is homogeneous and triangle-normal (finite admissible separated colour diagrams are realizable). Its native network problem, with arbitrary typed binary lists of colours and unary sort guards, is in P or NP-complete.

The proof does not assume symmetry, strong amalgamation, primitivity, a Siggers polymorphism, a finite CSP dichotomy oracle or an extra geometric contract.

[Source: StandardNativeAsymmetricDichotomy.lean](https://github.com/shulda/lean_nsp_dichotomy/blob/main/NspFormalization/StandardNativeAsymmetricDichotomy.lean)

```lean
import NspFormalization
#check NspFormalization.StandardNativeProductSchedule.dichotomy
#print axioms NspFormalization.StandardNativeProductSchedule.dichotomy
```

The declaration has implicit palette and type parameters and these hypotheses:

```lean
variable {S : Type} {X : S → Type v} {A : Palette.{0, v, 0} S X}
variable [Finite S] [DecidableEq S] [∀ s t, Finite (A.Colour s t)]
variable [∀ s, Countable (X s)] [∀ s, Nonempty (X s)]
variable (hom : ∀ F : S → Type v, ExtendsFiniteIsomorphisms A F)
variable (normal : ∀ F : S → Type v, TriangleNormal A F)

theorem dichotomy :
    StandardNetwork.problem A ∈ Cslib.Complexity.P (StandardNetwork.encoding A) ∨
      NPComplete (StandardNetwork.encoding A) (StandardNetwork.problem A)
```

The direct proof is [StandardNativeStrictBatchDichotomy.dichotomy](https://github.com/shulda/lean_nsp_dichotomy/blob/main/NspFormalization/StandardNativeStrictBatchDichotomy.lean).

A companion theorem, `dichotomy_and_nonhard_cases`, additionally says that if the problem is not NP-hard, then either the realized fine table has a conservative Siggers polymorphism or there is a nonempty ordered rank, no such fine Siggers polymorphism, and a schedule for its native oriented recursion.

## Scope of the announcement

For a single sort the palette specializes to the familiar finite partition of ordered pairs, including equality, with converse. A countable normal representation of a finite relation algebra gives such a palette; the many-sorted formulation is more general. The native problem is written as an exact-arity CSP with unary sort guards and typed binary colour lists, rather than via an abstract relation-algebra datatype. Identifying that problem with the usual network satisfaction problem is the ordinary translation of representations and network constraints; this repository's main theorem does not independently formalize the full abstract relation-algebra representation theory.

This is a dichotomy, not the proof of the sharper symmetric trichotomy or a claim about all first-order reducts.
