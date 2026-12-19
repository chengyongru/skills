# Maintain a formal check

`$workflow maintain-formal-verification-skill` compares a verifier with current code. Audit only unless edits are requested.

1. Run the existing check and compare covered source against its [recorded revision](../create-formal-verifier/workflow.md), including dirty changes, moved symbols, new writers and changed atomic boundaries. Flag an unknown baseline.
2. Separate model drift from changed requirements. Keep the original property and bounds unless the agreement changed. Replay [Statechart](../../verify/statechart/workflow.md) counterexamples against the implementation before claiming a product bug.
3. Rerun the synchronized check and its broken variant. Update source mapping, revision, hashes and evidence only for completed checks. Leave blocked checks at their prior sync point. Do not bundle product fixes.
