# Alignment with arXiv v2

Reviewed on 4 November 2026 against the official
[submission history](https://arxiv.org/abs/2610.21536) and
[version 2 paper](https://arxiv.org/html/2610.21536v2), revised 27 October 2026.
The versioned arXiv paper is the reference for this repository's manuscript
correspondence and scope.

## Statement comparison

Theorems 1–5, Propositions 1–4, and Lemma 1 retain the mathematical statements
and numbering recorded in `paper_targets.json`. Their hypotheses, conclusions,
and statement/proof destinations were compared with the official v2 text.
The existing [statement guide](../../docs/STATEMENTS.md) and Lean declaration
mappings remain applicable. No mathematical excerpt or Lean proof was changed.

The comparison includes the actual moment set in Theorem 3, noise-dependent
competing designs in Theorem 4, the regular-prior condition in Proposition 3,
and retention of all moment-pair secant constraints in Theorem 5. Existing
coverage exclusions for unnumbered claims and numerical examples remain in
[COVERAGE.md](../COVERAGE.md).

The update changes the active paper links, citation, guide, coverage documents,
and catalog metadata from v1 to v2. It retains the author-supplied statement
excerpts and their historical source-snapshot fingerprint. That fingerprint
is not presented as a hash of a newly downloaded arXiv source archive.

## Verification provenance

The committed [kernel audit](../verification/report.json) records the earlier
complete run with its original v1 catalog metadata and source hashes. It is
historical evidence and has not been relabelled as a new v2 audit. The proof
sources, declaration inventory, compiler, and dependencies are unchanged.
The dated [Gaussian audit](final-gaussian-audit.md) also retains its original
reference.

After reviewing the v2 correspondence, the guide fingerprint was refreshed
with `python3 check_correspondence.py --update`. The following checks passed:

- `python3 check_correspondence.py`: ten statements linked to arXiv v2.
- `python3 -m unittest discover -s tests -v`: all 15 tests passed.
- All ten statement hashes and Lean declaration mappings are unchanged.

This reconciliation is a comparison with the published reference and a local
catalog-integrity check. It is not a new Lean build or independent proof audit.
The standard verification workflow runs on the updated repository and records
its own result; its outcome is separate from the historical committed report.
