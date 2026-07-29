# Data

This directory contains the database dumps and test sets used in this repository.

## Files

- `mathlib_filtered_backup0515.sql.xz`: PostgreSQL dump of the `mathlib_filtered` table. This table contains the filtered Mathlib theorem corpus used as the retrieval candidate library.

- `wl_encodings_new_backup0515.sql.xz`: PostgreSQL dump of the precomputed WL/tree encodings used by the retrieval pipeline.

- `expressions.txt`: Query expressions for Test Set A. Each line is one Lean-style query expression.

- `Prop_name.txt`: Ground-truth theorem names for Test Set A. Line `i` corresponds to line `i` in `expressions.txt`.

- `test_set_B_tactic_step.sql.tar.gz`: Compressed PostgreSQL backup for Test Set B. It contains proof-step records used to reconstruct the evaluation examples.

- `test_sets_B_C_tactic_steps.sql.gz`: Combined PostgreSQL export for Test Sets B and C. It contains the `tactic_step` table for Test-B and the `tactic_step_2` table for Test-C. This is the recommended archive for evaluations that use both test sets.

## Test Set A

Test Set A is a small manually constructed benchmark for premise selection.

It consists of two line-aligned files:

- `expressions.txt`
- `Prop_name.txt`

The correspondence is:

- `expressions.txt` line `i`: query expression
- `Prop_name.txt` line `i`: target theorem name

## Test Sets B and C

The combined archive preserves the two test sets as separate PostgreSQL tables:

| Test set | PostgreSQL table | Rows | Schema |
| --- | --- | ---: | --- |
| Test-B | `tactic_step` | 8,288 | `id integer`, `data jsonb` |
| Test-C | `tactic_step_2` | 12,494 | `id integer`, `data jsonb` |

The archive is a plain PostgreSQL SQL dump compressed with gzip. Database owner and ACL statements are omitted. Source-machine prefixes in Test-C's `uri` field are normalized to repository-relative paths beginning with `./`; the proof-step content and split membership are unchanged.

Verify the archive before restoring it:

```bash
gzip -t data/test_sets_B_C_tactic_steps.sql.gz
shasum -a 256 data/test_sets_B_C_tactic_steps.sql.gz
```

Expected SHA-256:

```text
a26170707fbf63cf32c4597e9f63d2b050b1c9807eb0bf1c9e88839e7b64e036
```

Restore both tables into an existing PostgreSQL database:

```bash
gzip -dc data/test_sets_B_C_tactic_steps.sql.gz | psql -d <database>
```

After restoration, the row counts can be checked with:

```sql
SELECT count(*) FROM public.tactic_step;
SELECT count(*) FROM public.tactic_step_2;
```

### Legacy Test-B-only archive

Test Set B is provided as a compressed PostgreSQL backup:

- `test_set_B_tactic_step.sql.tar.gz`

It is built from proof-step records extracted from Lean proof traces and is retained for backward compatibility. New users who need both Test-B and Test-C should use `test_sets_B_C_tactic_steps.sql.gz`.

## Notes

Large database files are tracked by Git LFS.

Current LFS patterns include:

- `data/*.sql.xz`
- `data/*.sql.tar.gz`
- `data/*.sql.gz`

Do not commit decompressed `.sql` files.
