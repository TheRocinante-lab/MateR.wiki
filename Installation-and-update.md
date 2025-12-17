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



