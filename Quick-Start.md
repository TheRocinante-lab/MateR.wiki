Load the package:




Compute usefulness for a simple cross (example from paper's diploid simulation):

```{r}
# Assume marker effects (additive a, dominance d) and genotypes
genotypes <- matrix(c(0,1,2), nrow=2)  # Simplified for parents P1 and P2
a_effects <- c(0.5, 0.3)
d_effects <- c(0.2, 0.1)

family_mean <- compute_family_mean(genotypes, a_effects, d_effects)
family_sd <- compute_family_sd(genotypes, a_effects, d_effects, LD_matrix)  # LD from GRM

usefulness <- family_mean + 1.28 * 0.8 * family_sd  # i=1.28 (top 10%), r=0.8
```


See the paper's Equation 3-5 for details on locus-specific calculations
