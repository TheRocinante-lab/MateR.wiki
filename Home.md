# Welcome to the MateR Wiki

$\color{#FF0000}{\text{This Wiki is work in progress. Extensive working examples are available in the vignette!}}$

**MateR** is an R package for computing the **usefulness criterion (UC)** and performing **genomic mating / mate allocation** while controlling diversity loss via **PropSD** (proportional loss of additive SD, $\sigma_a$).

MateR supports:
- **Diploids and autopolyploids**
- **Hybrid-oriented schemes** (e.g., tester-based designs)
- **Additive and dominance effects**
- Multiple within-family variance engines (e.g., LD-aware vs independence approximations), depending on available genotype/phasing information.

## Where to start
1. [[Installation and update]]  
2. [[Quick Start]] (minimum working workflow)  
3. [[Computing Usefulness Criterion]] (math + assumptions)  
4. [[Genomic Mating Optimization]] (constraints, replication, Pareto front)

## Typical workflow (conceptual)
1. Prepare **parent genotypes** (and optional LD/phasing inputs).
2. Specify **marker effects** (additive ± dominance; genotypic vs breeding parametrization).
3. Compute **family mean** and **within-family SD**, then **UC**.
4. Optimize a mating plan under:
   - parent usage limits,
   - number of families,
   - replication caps,
   - **PropSDcutoff** diversity constraint.
5. Inspect the **Pareto front** (gain vs diversity) and choose a plan consistent with your breeding horizon.

## Links
- Code repository: MateR (GitHub)
- Issues / questions: open a GitHub issue with a minimal reproducible example
- Paper: Genetics submission (2025)
