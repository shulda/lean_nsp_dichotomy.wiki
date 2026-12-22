# Mathematical definitions

The main definitions and theorem hypotheses can be read in
[FiniteDiagrams.lean](https://github.com/shulda/lean_nsp_dichotomy/blob/main/NspFormalization/FiniteDiagrams.lean).

| Lean name | Mathematical meaning |
| --- | --- |
| `Palette S X` | Sorted carriers with a colour for every ordered pair of elements. Each diagonal sort has an identity colour which holds exactly on equality. A converse map reverses each realized pair colour. |
| `Labels A I` | A complete typed colour diagram on a family of index sets. |
| `FiniteFamily I` | The tagged union of the index sets admits a finite covering list. |
| `ActualTriangles A d` | Each triple of indices has its three edge colours jointly realized in the structure. |
| `Admissible A d` | Correct diagonal colours, converse consistency, and actual triangles. |
| `Separates A d` | Distinct indices in the same sort are prescribed nonidentity colours. |
| `Realizes A d f` | The assignment `f` realizes every prescribed colour. |
| `TriangleNormal A I` | Every finite admissible separating diagram on `I` has a realization. |
| `Relabelling A` | An invertible sort-wise colour-preserving map (an automorphism). |
| `ExtendsFiniteIsomorphisms A J` | Injective finite assignments with identical colours are related by a global relabelling. |

The identity test implies that realizing a separated diagram is an embedding. The finite-family formulation works with finite diagrams inside any family of types of the indicated universe.

## Network problem and complexity

[StandardNetwork.lean](https://github.com/shulda/lean_nsp_dichotomy/blob/main/NspFormalization/StandardNetwork.lean) defines:

- `Rel A`: unary sort guards and binary relations given by a typed Boolean list of allowed colours.
- `sem A`: exact-arity satisfaction of these relations on the tagged union of the actual carriers.
- `problem A`: the set of satisfiable exact-arity CSP inputs with natural-number variable names.
- `encoding A`: an injective bit encoding of these finite inputs, using a fixed encoding of the finite relation alphabet.

Complexity is the pinned CSLib definition using multi-tape Turing machines and polynomial-time reductions. In particular P is a computational bound on the encoded decision problem, not an operation-count bound.
