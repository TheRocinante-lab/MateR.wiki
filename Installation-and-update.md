# Installation and update

## Install from GitHub
We recommend `remotes` (lighter than `devtools`):

```r
install.packages("remotes")
remotes::install_github("TheRocinante-lab/MateR")
library(MateR)
```

Optional / suggested dependencies

MateR workflows may rely on companion packages used in the MateR ecosystem (e.g., for training-set design, utilities, etc.).

```r
remotes::install_github("TheRocinante-lab/TrainSel")
```

Update to the latest version
```r
remotes::install_github("TheRocinante-lab/MateR", upgrade = "never")
```

Reproducibility tip
For papers/benchmarks, record:

```r
sessionInfo()
```



and (if installing from GitHub) the package commit hash you used.


---

### Page: **Quick Start**
```markdown
# Quick Start

This page shows the minimal logic of MateR: compute **family mean**, **within-family SD**, then **UC**, and (optionally) optimize a mating plan.

> Tip: once you paste your exact MateR function names here, we’ll convert this into a fully copy-paste working example.

## 1) Load data
You need (at minimum):
- A parent genotype matrix `M` (individuals × markers)
- Marker effects (additive `a`, optional dominance `d`)
- Optional LD / phasing information if using LD-aware within-family variance

```r
library(MateR)

# M <- ...   # parent genotypes
# a <- ...   # additive effects (per marker)
# d <- ...   # dominance effects (optional)





