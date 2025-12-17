From the paper (Mathematical Development, page 2):

The family mean is computed using genotypic frequencies (Equation 3):
```{r}
μ_{F,j} = P_{aaF,j}(2a_j + 0d_j) + P_{AaF,j}(1a_j + 1d_j) + P_{AAF,j}(0a_j + 0d_j)
```

Extended to the genome (Equation 4):

```{r}
E(g_F) = ∑{j=1}^{n_j} μ{F,j}
```

Within-family variance includes LD propagation (page 3).
Use compute_usefulness() function in MateR for full implementation, supporting breeding and genotypic parameterizations.