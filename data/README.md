# Data

This directory contains the database dumps and test sets used in this repository.

## Files

- `mathlib_filtered_backup0515.sql.xz`: PostgreSQL dump of the `mathlib_filtered` table. This table contains the filtered Mathlib theorem corpus used as the retrieval candidate library.

- `wl_encodings_new_backup0515.sql.xz`: PostgreSQL dump of the precomputed WL/tree encodings used by the retrieval pipeline.

- `expressions.txt`: Query expressions for Test Set A. Each line is one Lean-style query expression.

- `Prop_name.txt`: Ground-truth theorem names for Test Set A. Line `i` corresponds to line `i` in `expressions.txt`.

- `test_set_B_tactic_step.sql.tar.gz`: Compressed PostgreSQL backup for Test Set B. It contains proof-step records used to reconstruct the evaluation examples.

## Test Set A

Test Set A is a small manually constructed benchmark for premise selection.

It consists of two line-aligned files:

- `expressions.txt`
- `Prop_name.txt`

The correspondence is:

- `expressions.txt` line `i`: query expression
- `Prop_name.txt` line `i`: target theorem name

## Test Set B

Test Set B is provided as a compressed PostgreSQL backup:

- `test_set_B_tactic_step.sql.tar.gz`

It is built from proof-step records extracted from Lean proof traces.

## Notes

Large database files are tracked by Git LFS.

Current LFS patterns include:

- `data/*.sql.xz`
- `data/*.sql.tar.gz`

Do not commit decompressed `.sql` files.
