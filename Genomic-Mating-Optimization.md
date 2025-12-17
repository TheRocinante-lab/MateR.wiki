MateR optimizes mate allocation balancing usefulness and PropSD (proportion of additive SD lost).
Example call:

```r
opt_plan <- optimize_mating(parents, effects, PropSD_cutoff=0.05, max_replication=5)
```

Handles constraints like parent usage, hybrid testers, and non-convex replication (paper page 6).

```r
#### Page Title: Examples: Diploid Schemes
```