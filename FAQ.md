# Frequently Asked Questions

## Why does the CNF conversion `cnf()` yield variables like `@RESERVED_CNF_0`?

Per default the method `cnf()` on a formula applies a combined procedure of standard factorization and [Tseitin transformation](https://en.wikipedia.org/wiki/Tseytin_transformation). First factorization is applied. If certain boundaries are exceeded Tseitin transformation takes place isntead. Tseitin transformation introduces auxiliary variables which have the prefix `@RESERVED_CNF_`. Auxiliary variables are necessary for an efficient conversion of a formula to a CNF. The resulting CNF is in general [equisatisfiable](https://en.wikipedia.org/wiki/Equisatisfiability) to the original formula, which means that the original formula is satisfiable _if and only_ if the resulting CNF is satisfiable.

If the introduction of auxiliary variables is unwanted, you can change the underlying CNF algorithm in the `FormulaFactory` by choosing one of the algorithms `FACTORIZATION` or `BDD`, see class `org.logicng.transformations.cnf.CNFConfig.Algorithm`. Both algorithms provide CNF conversions without the introduction of auxiliary variables and the result is a semantically equivalent CNF. Be aware that at some point the CNF of a formula without the introduction of auxiliary variables can get too large (indeed exponential). So if your input formula is too large, the CNF transformation with the factorization method will not be feasible.

