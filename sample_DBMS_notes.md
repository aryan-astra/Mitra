# DBMS notes — normalization

A relation is normalized to reduce duplicate data and avoid update, insertion, and deletion anomalies. Normalization decomposes relations using dependencies while aiming for lossless joins and dependency preservation.

## Functional dependencies

A functional dependency X → Y means that values of attributes X determine values of attributes Y. A candidate key is a minimal set of attributes that determines every attribute in a relation. Prime attributes are members of at least one candidate key.

## First normal form (1NF)

Each cell holds one atomic value; there are no repeating groups or arrays in a field. Rows are identifiable by a key.

## Second normal form (2NF)

The relation is in 1NF, and every non-prime attribute depends on the whole candidate key, not just part of a composite key. This removes partial dependency.

## Third normal form (3NF)

The relation is in 2NF, and non-prime attributes do not depend transitively on candidate keys. A formal condition: for every non-trivial FD X → A, X is a superkey or A is prime.

## Boyce–Codd normal form (BCNF)

For every non-trivial FD X → Y, X must be a superkey. BCNF is stricter than 3NF; some decompositions may not preserve every dependency.

## Decomposition checklist

- Prefer lossless decomposition: joining decomposed relations recreates exactly the original tuples.
- Preserve dependencies when possible so constraints can be checked without joining tables.
- 1NF removes non-atomic values; 2NF removes partial dependencies; 3NF removes transitive dependencies; BCNF requires every determinant to be a superkey.
