\# Data



This directory contains the database dumps and test sets used in this repository.



\## Files



\- `mathlib\_filtered\_backup0515.sql.xz`  

&#x20; PostgreSQL dump of the `mathlib\_filtered` table. This table contains the filtered Mathlib theorem corpus used as the retrieval candidate library.



\- `wl\_encodings\_new\_backup0515.sql.xz`  

&#x20; PostgreSQL dump of the precomputed WL/tree encodings used by the retrieval pipeline.



\- `expressions.txt`  

&#x20; Query expressions for Test Set A. Each line is one Lean-style query expression.



\- `Prop\_name.txt`  

&#x20; Ground-truth theorem names for Test Set A. Line `i` corresponds to line `i` in `expressions.txt`.



\- `test\_set\_B\_tactic\_step.sql.tar.gz`  

&#x20; Compressed PostgreSQL backup for Test Set B. It contains proof-step records used to reconstruct the evaluation examples.



\## Test Set A



Test Set A is a small manually constructed benchmark for premise selection.



It consists of two line-aligned files:



```text

expressions.txt

Prop\_name.txt



The correspondence is:



expressions.txt line i  -> query expression

Prop\_name.txt   line i  -> target theorem name

Test Set B



Test Set B is provided as a compressed PostgreSQL backup:



test\_set\_B\_tactic\_step.sql.tar.gz



It is built from proof-step records extracted from Lean proof traces.

