# Genomic Mating Optimization

MateR optimizes mate allocation by balancing:
1) **Expected gain** (e.g., via UC or mean)
2) **Diversity conservation**, controlled by **PropSD** (loss of additive SD, $\sigma_a$)

## Why replication matters (and why it becomes non-convex)
Allowing replication (crossing the same pair multiple times) can improve short-term gain because it concentrates resources on the best crosses.  
But replication introduces integer decisions and makes the optimization **non-convex** (combinatorial).

MateR addresses this by returning a **Pareto set** of feasible solutions rather than a single “best practice” plan.

## Typical constraints you can set
- max usage per parent (avoid over-contributing elites)
- total number of families (crosses)
- max replication per family
- hybrid/tester structure constraints (if applicable)
- **PropSDcutoff** threshold (diversity constraint)

## How to choose a plan
1. Set operational constraints (what you can run in the field/greenhouse).
2. Run MateR to obtain the **Pareto front** (gain vs diversity).
3. Pick a solution consistent with your breeding horizon and risk tolerance.

> There is no universally optimal “best practices” setting; the Pareto front is the intended decision tool.
