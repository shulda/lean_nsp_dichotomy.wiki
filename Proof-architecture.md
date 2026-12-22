# Proof architecture

The final statement is a short wrapper around a complexity proof for the native network problem. The following is a reading guide, not a reconstruction of every intermediate lemma.

## Top-level proof

1. [StandardNativeAsymmetricDichotomy.lean](https://github.com/shulda/lean_nsp_dichotomy/blob/main/NspFormalization/StandardNativeAsymmetricDichotomy.lean) — `StandardNativeProductSchedule.dichotomy` invokes the final strict-batch theorem.
2. [StandardNativeStrictBatchDichotomy.lean](https://github.com/shulda/lean_nsp_dichotomy/blob/main/NspFormalization/StandardNativeStrictBatchDichotomy.lean) — `dichotomy` reduces to deciding the infinite part in the nonhard case. `native_mem_P` combines schedule existence, a polynomial leaf solver, correctness and the polynomial runtime bound.
3. [StandardFiniteDetachmentEndgame.lean](https://github.com/shulda/lean_nsp_dichotomy/blob/main/NspFormalization/StandardFiniteDetachmentEndgame.lean) — `dichotomy_of_infinite` handles finite sorts and reattaches them to the infinite-part solver. `finite_mem_P` proves finite-side tractability from native nonhardness; `infinite_hypotheses` passes the hypotheses to the restriction. Empty sides are dealt with here.

## The nonhard infinite branch

- [HierarchicalRankCoverage.lean](https://github.com/shulda/lean_nsp_dichotomy/blob/main/NspFormalization/HierarchicalRankCoverage.lean): finite hierarchical rank infrastructure.
- [StandardNativeStrictBatchSearch.lean](https://github.com/shulda/lean_nsp_dichotomy/blob/main/NspFormalization/StandardNativeStrictBatchSearch.lean): `exists_leaf_time` supplies the bottom solver, `solve` recursively processes a fixed level schedule, and `solve_correct` verifies satisfaction equivalence.
- [StandardNativeStrictBatchSearchTime.lean](https://github.com/shulda/lean_nsp_dichotomy/blob/main/NspFormalization/StandardNativeStrictBatchSearchTime.lean): `answer_time`, `rank_time`, and `solve_time` give actual polynomial bit-time bounds, composed with the input encoding.
- [StandardParentBatchControllerTime.lean](https://github.com/shulda/lean_nsp_dichotomy/blob/main/NspFormalization/StandardParentBatchControllerTime.lean) and [StandardStrictChildTime.lean](https://github.com/shulda/lean_nsp_dichotomy/blob/main/NspFormalization/StandardStrictChildTime.lean): time bounds used by the batched rank decision.

## Additional classification

The same main module proves `dichotomy_and_nonhard_cases`, via `fine_siggers_iff_no_ranks` in [StandardAsymmetricDichotomy.lean](https://github.com/shulda/lean_nsp_dichotomy/blob/main/NspFormalization/StandardAsymmetricDichotomy.lean). Some earlier intermediate theorems in that module are conditional; those are not the final theorem. The final theorem invokes the unconditional strict-batch proof, not the earlier conditional dichotomy.

Most individual modules are small formal steps in these reductions. The [file index](Lean-file-index) lists the retained import closure.
