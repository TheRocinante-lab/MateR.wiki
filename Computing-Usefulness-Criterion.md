# Computing Usefulness Criterion

This page summarizes the core calculations used by MateR to compute the **usefulness criterion (UC)** for a candidate family/cross, following the *Mathematical Development* section of the paper (pp. 2–3).

---

## Family mean from locus-wise genotypic frequencies

For a given family \(F\) and locus \(j\), the expected **locus contribution** to the family mean is computed from the **genotypic frequencies** in the progeny (Eq. 3):

$$\mu_{F,j}
= P_{aa(F,j)}\,(2a_j + 0d_j)
+ P_{Aa(F,j)}\,(1a_j + 1d_j)
+ P_{AA(F,j)}\,(0a_j + 0d_j)$$

where:
- \(P_{aa(F,j)}, P_{Aa(F,j)}, P_{AA(F,j)}\) are the expected genotype frequencies in family \(F\) at locus \(j\),
- \(a_j\) is the additive effect at locus \(j\),
- \(d_j\) is the dominance deviation at locus \(j\).

> **Interpretation:** the expected contribution is a probability-weighted average of the genotype values at that locus.

---

## Genome-wide family mean

Summing across loci gives the expected **genotypic value** (family mean) (Eq. 4):

$$E(g_F) = \sum_{j=1}^{n_j} \mu_{F,j}$$

---

## Within-family variance and LD propagation

The **within-family variance** (and thus the within-family SD used in UC) depends not only on marker effects, but also on **haplotype configuration and LD**, because recombination propagates covariances among loci. This is why prediction accuracy for within-family SD can be substantially lower than for means in realistic settings.

MateR implements these calculations (including LD-aware propagation where applicable) and provides both:
- **breeding-value parameterization** (additive focus), and
- **genotypic-value parameterization** (additive + dominance).

---

## Computing UC in MateR

Use `compute_usefulness()` for the full implementation (mean, within-family SD, and usefulness):

```r
# Example (template) — replace object names with your data
# out <- compute_usefulness(
#   M = M_parents,
#   a = a_effects,
#   d = d_effects,            # optional
#   parametrization = "breeding"  # or "genotypic"
# )
# out$mean
# out$sd
# out$UC
