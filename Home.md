# Network satisfaction dichotomy

This Wiki is a guide to the Lean formalization of the **P versus NP-complete dichotomy**, in a finite-coloured, finitely sorted, possibly asymmetric setting. This is separate from the sharper symmetric trichotomy in the LICS paper.

## Where to start

- [Main theorem](Main-theorem) — the exact Lean statement and what it says.
- [Mathematical definitions](Mathematical-definitions) — the hypotheses and the encoded problem.
- [Proof architecture](Proof-architecture) — follow the final proof through the key modules.
- [Verification](Verification) — reproduce the formal check and inspect the axioms.
- [Provenance](Provenance) — AI use and known limitations.
- [Lean file index](Lean-file-index) — imported modules.

The main theorem lives in [StandardNativeAsymmetricDichotomy.lean](https://github.com/shulda/lean_nsp_dichotomy/blob/main/NspFormalization/StandardNativeAsymmetricDichotomy.lean). The root import for readers is `import NspFormalization`.
