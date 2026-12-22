# Verification

The source is pinned to Lean **4.37.0-rc1**. The exact CSLib Frontier, CSLib, and Mathlib revisions are in [lake-manifest.json](https://github.com/shulda/lean_nsp_dichotomy/blob/main/lake-manifest.json) and [the toolchain lock](https://github.com/shulda/lean_nsp_dichotomy/blob/main/tools/toolchain-lock.json).

With elan installed, run:

```bash
bash tools/prepare-dependencies.sh
lake --wfail --rehash build
set -o pipefail
lake env lean Audit.lean | tee audit.log
python3 tools/check-external-axioms.py Audit.lean audit.log
```

The dependency script checks pinned Git revisions and the Lean compiler and retrieves only the external modules needed by the proof. The build rejects warnings. The audit explicitly checks the final dichotomy, the extended nonhard classification and the underlying strict-batch theorem: the only permitted axioms are `propext`, `Classical.choice`, and `Quot.sound`. The CI also runs a transitive axiom audit of the root import.

The original complete source snapshot passed its strict build and axiom checks before migration. This repository's own [Actions](https://github.com/shulda/lean_nsp_dichotomy/actions) must independently establish the migrated snapshot's build status. A green check establishes typechecking and the audited axiom policy, not informal statement fidelity.

No version upgrade or mathematical proof rewrite was performed in the migration. The retained proof files are byte-for-byte identical to the originating snapshot.
