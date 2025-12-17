# FAQ

## What is PropSD?
PropSD is a diversity metric that targets proportional loss of additive SD ($\sigma_a$), intended to be interpretable over cycles.

## How do I choose PropSDcutoff?
A practical way is to translate it into retained response over k cycles:
$retained = (1 - PropSD)^k$.
(We also recommend showing a small table for k = 5/10/20 in the paper appendix.)

## Does Bulmer effect matter?
Yes. Selection-induced LD can cause realized genetic variance to change faster than LD-free (genic) expectations in some regimes, especially early cycles or under strong selection.

## Can I use ROH instead of PropSD?
ROH-based inbreeding can be useful for individual autozygosity in outbred populations, but it does not directly substitute for controlling expected loss of $\sigma_a$ under a mating plan.

## Where do I ask questions / report bugs?
Open a GitHub issue with:
- minimal reproducible example
- sessionInfo()
- package version / commit hash (if installed from GitHub)
